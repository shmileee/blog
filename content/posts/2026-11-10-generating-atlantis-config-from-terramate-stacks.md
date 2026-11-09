---
title: Generating Atlantis config from Terramate stacks
description: Atlantis learns which Terramate stacks to plan, and how, from the stacks themselves.
date: 2026-11-10 09:00:00
categories:
  - terraform
  - terramate
---

I have run Terraform through [Atlantis](https://www.runatlantis.io/) for
years. When the repository behind this series moved to
[Terramate](https://terramate.io/docs/cli/), Atlantis kept working. But it
only worked because its config file listed every stack, and people kept that
list up to date by hand.

This post replaces the hand-written list with
[terramate-atlantis-config](https://github.com/devops-roast/terramate-atlantis-config),
a small Go program that writes it from the stacks. Atlantis runs the program
on every pull request, so nobody writes or commits the file, and a new stack
is planned as soon as it exists.

> [!NOTE] Series and demo
>
> Sixth post in a series on Terraform and Terramate, after
> [Building an interactive TUI for Terramate stacks](/blog/posts/building-an-interactive-tui-for-terramate-stacks/).
> Every example comes from
> [shmileee/terramate-atlantis-demo](https://github.com/shmileee/terramate-atlantis-demo),
> a small public repository with a pull request per example. Tool versions
> are pinned in its `mise.toml`, and account names are placeholders.

## The two tools in this setup

**Terramate generates code.** The repository is split into **stacks**, one
Terraform root module per directory. Terramate writes the repetitive parts of
each stack from shared templates. The values in those templates come from
**globals**: a directory declares them, and every stack below it inherits
them. Set `account_name` once in an account's directory, and every stack in
that account can use it. As in the earlier posts, the generated files are
committed next to the code.

**Atlantis runs Terraform.** It is a small server that listens to pull
requests:

1. A pull request changes Terraform code. Atlantis runs `terraform plan` and
   posts the plan as a comment.
2. Reviewers read the plan. Someone comments `atlantis apply`, and Atlantis
   applies it.
3. The pull request merges.

Nobody runs Terraform from a laptop.

Terramate can run Terraform too, with `terramate run`, or through its paid
service, [Terramate Cloud](https://terramate.io/). I leave that job to
Atlantis. Two tools deciding what runs, and in which order, is one too many.
So each tool does one job, and one piece is missing between them:

<figure class="concept-diagram" data-concept-diagram>
  <div class="diagram-exhibit" data-exhibit role="img"
       aria-label="Terramate describes the stacks and their globals, terramate-atlantis-config turns them into atlantis.yaml, and Atlantis reads that file to plan and apply">
    <div class="diagram-exhibit-label">WHO DOES WHAT</div>
    <div>
      <span>Terramate: stacks, globals</span><i aria-hidden="true">→</i>
      <span>terramate-atlantis-config</span><i aria-hidden="true">→</i>
      <span>atlantis.yaml</span><i aria-hidden="true">→</i>
      <span>Atlantis: plan, apply</span>
    </div>
  </div>
  <figcaption class="exhibit-caption">Terramate knows the stacks; Atlantis needs them as a list of projects. The generator is the step in between.</figcaption>
</figure>

## What Atlantis needs to know

Atlantis works in **projects**. A project is a directory to run Terraform in,
plus settings for how to run it:

- the **workflow**, which is the list of steps for plan and apply;
- the Terraform version;
- the **apply requirements**, which must all be true before apply is allowed.

In a Terramate repository, each stack is one project.

With no config, Atlantis guesses the projects. It looks at the files a pull
request changes, and plans the directories they sit in, all with the same
default settings. That works until some stacks need different treatment. In
this series, production stacks run an extra check during plan, and must be
up to date with `main` before apply. Those are project settings, and the only
place to declare projects is an `atlantis.yaml` file at the repository root.

The catch is that the file is all or nothing. Once it lists any project,
Atlantis stops guessing. In the default `auto` mode,
[the Atlantis docs](https://www.runatlantis.io/docs/repo-level-atlantis-yaml#autodiscovery-config)
put it plainly: "projects will be discovered only if the repo has no
`projects` configured." So every stack must be in the file, and a missing one
fails without a sound:

1. Someone adds a stack and forgets to add it to `atlantis.yaml`.
2. Atlantis plans nothing for it, and says nothing.
3. The pull request looks clean, and merges.
4. The new stack never reaches the cloud.

In the repository behind this series, with roughly five hundred stacks, the
file is a second copy of the whole stack tree, kept in sync by hand. Yet
Terramate already knows every stack, and the globals already say which
account each one belongs to. The file should be generated from them.

## Generating atlantis.yaml from the stacks

terramate-atlantis-config is that generator. It follows
[terragrunt-atlantis-config](https://github.com/transcend-io/terragrunt-atlantis-config),
which does the same job for Terragrunt repositories. It reads the repository
with Terramate's own Go packages, as the stacks explorer in the previous post
did. So it sees exactly what Terramate sees: every stack, and the final
globals of each. Then it writes one Atlantis project per stack.

Install it with Homebrew, `go install` or [mise](https://mise.jdx.dev/), and
run it from the repository root:

```bash
brew install --cask devops-roast/tap/terramate-atlantis-config
terramate-atlantis-config generate --output atlantis.yaml
# Generated atlantis.yaml with 5 projects
```

A stack with no Atlantis settings of its own comes out as:

```yaml title="atlantis.yaml"
  - name: acme-development-eu-west-1-app
    dir: stacks/aws/acme-development/eu-west-1/app
    apply_requirements:
      - mergeable
    autoplan:
      enabled: true
      when_modified:
        - '*.tf'
        - '*.tf.json'
        - .terraform.lock.hcl
```

Field by field:

- `name` is what you type in a comment, as in
  `atlantis plan -p acme-development-eu-west-1-app`. It is the stack's path
  without `stacks/aws/`, the prefix every stack shares.
- `dir` is where Atlantis runs Terraform.
- `autoplan` makes Atlantis plan the project without being asked, when the
  pull request changes a file that matches one of the `when_modified`
  patterns. The patterns are relative to `dir`. These three are the defaults.
- `apply_requirements` lists what must be true before `atlantis apply` runs.
  Here, `mergeable` comes from a repository-wide default,
  [shown later](#defaults-for-the-whole-repository).

## Per-stack settings as globals

Most stacks need nothing more. For the ones that do, the settings go where
Terramate already keeps per-stack values: in globals. Any global whose name
starts with `atlantis_` becomes a setting on that stack's project. And since
globals pass down the directory tree, one setting on an account reaches every
stack in it.

The demo's production account sets two:

```hcl title="stacks/aws/acme-production/account.tm.hcl"
globals {
  environment  = "production"
  account_name = "acme-production"

  # Every production stack uses the server's "production" workflow
  # and needs more checks before apply.
  atlantis_workflow           = "production"
  atlantis_apply_requirements = ["mergeable", "undiverged"]
}
```

- `atlantis_workflow` picks the `production` workflow. The workflow itself
  is defined on the Atlantis server,
  [further down](#generating-the-file-inside-atlantis).
- `atlantis_apply_requirements` asks for two checks. `mergeable` means the
  pull request has no conflicts. `undiverged` means it is up to date with
  `main`, so the plan was made against the latest code.

A single stack can also set something for itself. In the same account, one
stack is left out of Atlantis, and another is planned only on request:

```hcl title="stacks/aws/acme-production/eu-west-1/skipped/stack.tm.hcl"
globals {
  # Not an Atlantis project at all.
  atlantis_skip = true
}
```

```hcl title="stacks/aws/acme-production/eu-west-1/manual/stack.tm.hcl"
globals {
  # An Atlantis project that is planned only when someone asks for it.
  atlantis_autoplan = false
}
```

As a result, `skipped` gets no project. `manual` gets one that mixes its own
setting with the ones it inherits from its account:

<figure class="concept-diagram wide" data-concept-diagram>
  <div class="diagram-exhibit" data-exhibit>
    <svg viewBox="0 0 640 248" role="img" aria-label="Three sources feed the manual project. The stack's directory, acme-production/eu-west-1/manual, gives the project its name and dir. The account's account.tm.hcl sets atlantis_workflow and atlantis_apply_requirements, which become the project's workflow and apply_requirements. The stack's own stack.tm.hcl sets atlantis_autoplan to false, which becomes autoplan enabled false.">
      <defs>
        <marker id="tac-arrow-a" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto">
          <path d="M0 0 L10 5 L0 10 z" fill="var(--color-border)" />
        </marker>
      </defs>
      <rect x="8" y="8" width="268" height="52" rx="6" fill="var(--color-surface)" stroke="var(--color-border)" />
      <text x="20" y="29" font-family="var(--font-mono)" font-size="12" fill="var(--color-text)">acme-production/</text>
      <text x="20" y="47" font-family="var(--font-mono)" font-size="11" fill="var(--color-text-muted)">eu-west-1/manual</text>
      <path d="M18 60 V116 H26" stroke="var(--color-border)" fill="none" />
      <rect x="28" y="90" width="248" height="52" rx="6" fill="var(--color-surface)" stroke="var(--color-border)" />
      <text x="40" y="111" font-family="var(--font-mono)" font-size="12" fill="var(--color-text)">account.tm.hcl</text>
      <text x="40" y="129" font-family="var(--font-mono)" font-size="11" fill="var(--color-text-muted)">workflow, apply requirements</text>
      <path d="M38 142 V198 H46" stroke="var(--color-border)" fill="none" />
      <rect x="48" y="172" width="228" height="52" rx="6" fill="var(--color-surface)" stroke="var(--color-border)" />
      <text x="60" y="193" font-family="var(--font-mono)" font-size="12" fill="var(--color-text)">manual/stack.tm.hcl</text>
      <text x="60" y="211" font-family="var(--font-mono)" font-size="11" fill="var(--color-text-muted)">atlantis_autoplan = false</text>
      <path d="M276 34 C 330 34, 330 85, 384 85" stroke="var(--color-border)" fill="none" marker-end="url(#tac-arrow-a)" />
      <path d="M276 116 C 330 116, 330 127, 384 127" stroke="var(--color-border)" fill="none" marker-end="url(#tac-arrow-a)" />
      <path d="M276 116 C 330 116, 330 169, 384 169" stroke="var(--color-border)" fill="none" marker-end="url(#tac-arrow-a)" />
      <path d="M276 198 C 330 198, 330 211, 384 211" stroke="var(--color-border)" fill="none" marker-end="url(#tac-arrow-a)" />
      <rect x="372" y="8" width="260" height="232" rx="6" fill="var(--color-surface)" stroke="var(--color-border)" />
      <text x="388" y="32" font-family="var(--font-mono)" font-size="12" fill="var(--color-text)">manual project</text>
      <text x="388" y="49" font-family="var(--font-mono)" font-size="11" fill="var(--color-text-muted)">in the generated atlantis.yaml</text>
      <rect x="388" y="70" width="228" height="30" rx="4" fill="var(--color-accent-surface)" stroke="var(--color-accent-border)" />
      <text x="402" y="90" font-family="var(--font-mono)" font-size="12" fill="var(--color-accent)">name, dir</text>
      <rect x="388" y="112" width="228" height="30" rx="4" fill="var(--color-accent-surface)" stroke="var(--color-accent-border)" />
      <text x="402" y="132" font-family="var(--font-mono)" font-size="12" fill="var(--color-accent)">workflow: production</text>
      <rect x="388" y="154" width="228" height="30" rx="4" fill="var(--color-accent-surface)" stroke="var(--color-accent-border)" />
      <text x="402" y="174" font-family="var(--font-mono)" font-size="12" fill="var(--color-accent)">apply_requirements</text>
      <rect x="388" y="196" width="228" height="30" rx="4" fill="var(--color-accent-surface)" stroke="var(--color-accent-border)" />
      <text x="402" y="216" font-family="var(--font-mono)" font-size="12" fill="var(--color-accent)">autoplan.enabled: false</text>
    </svg>
  </div>
  <figcaption class="exhibit-caption">The path names the project; the globals above the stack, and its own, fill in the rest.</figcaption>
</figure>

The full list of settings is short. The tool checks each one's type. A wrong
type stops it with an error, and an unknown `atlantis_*` name, usually a
typo, prints a warning.

| Global | Type | Effect |
| --- | --- | --- |
| `atlantis_skip` | bool | leave the stack out |
| `atlantis_workflow` | string | project `workflow` |
| `atlantis_autoplan` | bool | autoplan on or off |
| `atlantis_terraform_version` | string | project `terraform_version` |
| `atlantis_when_modified` | list | replaces the default patterns |
| `atlantis_extra_deps` | list | added to the default patterns |
| `atlantis_apply_requirements` | list | project `apply_requirements` |

## Defaults for the whole repository

Settings meant for every project go in `.terramate-atlantis.yaml` at the
repository root. The demo's file is two lines:

```yaml title=".terramate-atlantis.yaml"
output: atlantis.yaml
apply_requirements: [mergeable]
```

Each key in the file matches a command-line flag. A flag given on the command
line wins over the file, and an unknown key is an error.

With this file, every development project gets `mergeable`. The production
projects keep their account's two requirements, because a stack's own global
always wins. When a setting is declared in several places, the first one in
this order is used:

<figure class="concept-diagram" data-concept-diagram>
  <div class="diagram-exhibit" data-exhibit role="img"
       aria-label="Order for workflow and apply requirements: the stack's atlantis global, then a mapping from stack tags, then the config file, then the Atlantis server's own settings">
    <div class="diagram-exhibit-label">FIRST ONE THAT SETS IT WINS</div>
    <div>
      <span>stack global</span><i aria-hidden="true">→</i>
      <span>tag mapping</span><i aria-hidden="true">→</i>
      <span>config file</span><i aria-hidden="true">→</i>
      <span>Atlantis server</span>
    </div>
  </div>
  <figcaption class="exhibit-caption">The tag mapping is optional and unused here; anything left unset falls back to the server.</figcaption>
</figure>

## Generating the file inside Atlantis

The tool can run on a laptop, and its output can be committed. But then
`atlantis.yaml` is one more generated file that someone has to remember to
regenerate. That is the problem this post started with. It is better to let
Atlantis generate the file itself.

Atlantis supports
[pre-workflow hooks](https://www.runatlantis.io/docs/pre-workflow-hooks#dynamic-repo-config-generation):
commands it runs in its own copy of the pull request, after cloning it and
before reading `atlantis.yaml`. Generating the repository config is one of
the uses the Atlantis docs describe. Run the tool there, and the file always
matches the branch being planned, including any stack added in that same pull
request:

<figure class="concept-diagram" data-concept-diagram>
  <div class="diagram-exhibit" data-exhibit role="img"
       aria-label="Pull request path: Atlantis clones the pull request, the pre-workflow hook writes atlantis.yaml, Atlantis plans each matching project and comments the plans">
    <div class="diagram-exhibit-label">EVERY PULL REQUEST</div>
    <div>
      <span>clone</span><i aria-hidden="true">→</i>
      <span>hook writes atlantis.yaml</span><i aria-hidden="true">→</i>
      <span>autoplan</span><i aria-hidden="true">→</i>
      <span>plan comment</span>
    </div>
  </div>
  <figcaption class="exhibit-caption">A stack added in the pull request is already in the file.</figcaption>
</figure>

Hooks are set on the server, not in the repository. They go in `repos.yaml`,
the Atlantis server's own config file, which no pull request can change:

```yaml title="atlantis/repos.yaml"
repos:
  - id: /.*/
    pre_workflow_hooks:
      - run: terramate-atlantis-config generate --output atlantis.yaml
        description: terramate-atlantis-config
    allowed_overrides:
      - workflow
      - apply_requirements

workflows:
  production:
    plan:
      steps:
        - init
        - run: terraform validate -no-color
        - plan
```

It does three things:

- `pre_workflow_hooks` runs the tool before every plan.
- `allowed_overrides` lets the generated `atlantis.yaml` pick a workflow and
  set apply requirements. Atlantis does not let a repository change either
  one unless the server allows it.
- `workflows` defines `production`: the default plan, with a
  `terraform validate` step before it.

The tool must be installed in the Atlantis image, next to Terraform. The
demo's
[`Dockerfile`](https://github.com/shmileee/terramate-atlantis-demo/blob/main/atlantis/Dockerfile)
downloads both. Two server settings are worth copying as well:

- `ATLANTIS_FAIL_ON_PRE_WORKFLOW_HOOK_ERROR=true` makes a failed hook fail the
  pull request. Without it, Atlantis quietly carries on without a project
  list.
- `ATLANTIS_CHECKOUT_STRATEGY=merge` is required for the `undiverged`
  requirement to work.

On the demo, the hook took about ten milliseconds. Each example below is a
pull request, and its description says what to look for:

| Pull request | What Atlantis does |
| --- | --- |
| [Add a new stack](https://github.com/shmileee/terramate-atlantis-demo/pull/1) | plans it right away, though nobody edited `atlantis.yaml` |
| [Change a stack in each account](https://github.com/shmileee/terramate-atlantis-demo/pull/2) | plans both; only the production one runs the `production` workflow |
| [Change the skipped and manual stacks](https://github.com/shmileee/terramate-atlantis-demo/pull/3) | ignores `skipped`; plans `manual` only on `atlantis plan -p` |

## Checking it in CI

Atlantis only reports a problem once it plans. A plain CI job catches two
mistakes earlier:

- committed generated code that is out of date;
- an `atlantis.yaml` that Atlantis would reject, such as one with two
  projects of the same name.

The demo's
[CI workflow](https://github.com/shmileee/terramate-atlantis-demo/blob/main/.github/workflows/ci.yaml)
checks both, using the tool's own GitHub Action:

```yaml title=".github/workflows/ci.yaml"
      - name: Committed generated files are up to date
        run: terramate generate --detailed-exit-code

      - uses: devops-roast/terramate-atlantis-config@v1
        with:
          output: atlantis.yaml

      - name: atlantis.yaml is valid
        run: terramate-atlantis-config validate atlantis.yaml
```

## Limitations

The tool reads the repository with Terramate's Go packages, which are not a
public API. A Terramate release that changes how globals work can need a new
release of the tool.

Atlantis only notices changes to files inside a stack's directory, because
the default `when_modified` patterns are relative to it. A global lives
outside. Change one in `account.tm.hcl`, and no stack directory has changed.

This demo gets away with it because Terramate's generated code is committed.
The global change makes Terramate rewrite a generated `.tf` file in every
stack of that account, and those files match `*.tf`. A file outside the stack
that Terramate does not rewrite, such as a module the stack calls, has to be
added by hand with `atlantis_extra_deps`.

## What's next?

Committing generated code keeps Atlantis planning the right stacks. But it
also turns one global change into a diff in every stack below it.
[Planning Terramate stacks in Atlantis without generated code](/blog/posts/planning-terramate-stacks-in-atlantis-without-generated-code/)
takes the generated Terraform out of git as well, and shows how the tool
keeps Atlantis planning exactly the stacks a change affects.
