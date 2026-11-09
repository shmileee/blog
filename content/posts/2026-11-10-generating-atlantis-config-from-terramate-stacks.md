---
title: Generating Atlantis config from Terramate stacks
description: Atlantis gets its project list from the same stacks and globals Terramate already evaluates.
date: 2026-11-10 09:00:00
categories:
  - terraform
  - terramate
---

[terramate-atlantis-config](https://github.com/devops-roast/terramate-atlantis-config)
is a small Go program that writes the `atlantis.yaml` file
[Atlantis](https://www.runatlantis.io/) needs, from the stacks of a
[Terramate](https://terramate.io/docs/cli/) repository. This post covers why
the two tools need something in between, how per-stack Atlantis settings fit
into the values the repository already inherits, and how to generate the file
inside Atlantis on every pull request, so that nobody writes or commits it.

> [!NOTE] Series and demo
>
> Sixth post in a series on Terraform and Terramate, after
> [Building an interactive TUI for Terramate stacks](/blog/posts/building-an-interactive-tui-for-terramate-stacks/).
> Every example comes from
> [shmileee/terramate-atlantis-demo](https://github.com/shmileee/terramate-atlantis-demo),
> a small public repository with a pull request per example. Tool versions
> are pinned in its `mise.toml`, and account names are placeholders.

## Two tools, two jobs

So far this series has used Terramate for one thing: generating code. It
writes the repetitive Terraform of every root module, called a **stack**, from
shared templates and from **globals**, values a directory passes down to every
stack below it. Terramate can do more. `terramate run` runs a command across
stacks in order, and Terramate's paid service,
[Terramate Cloud](https://terramate.io/), runs and tracks stacks from CI, in
the same space as [env0](https://www.env0.com/) and
[Scalr](https://www.scalr.com/).

I have run plain Terraform through Atlantis for many years. Atlantis is a
small server that watches pull requests: it runs
`terraform plan` when one opens, posts the plan as a comment, and runs
`terraform apply` when someone comments `atlantis apply`. Using Terramate as
a second orchestrator inside it gains little, because two tools would then
decide what runs and in which order. Atlantis can even order projects itself,
with `depends_on` and execution order groups, which is the same job
Terramate's `before` and `after` do for stacks.

So the split here is simple: Terramate generates the code, Atlantis runs
Terraform, and a generator connects the two. That generator is
terramate-atlantis-config. It follows
[terragrunt-atlantis-config](https://github.com/transcend-io/terragrunt-atlantis-config),
which does the same for Terragrunt repositories.

## The project list problem

Atlantis works in **projects**: a directory to plan, plus how to plan it.
Without an `atlantis.yaml` file in the repository, it guesses projects from
the directories a pull request changes, and plans each one the same way.
That leaves no place to say that production stacks need a different
**workflow** (the steps Atlantis runs to plan and apply), or extra checks
before apply. Those settings live on projects, and projects live in
`atlantis.yaml`.

Once the file lists projects, the guessing stops. In the default `auto` mode,
[the Atlantis docs](https://www.runatlantis.io/docs/repo-level-atlantis-yaml#autodiscovery-config)
put it plainly: "projects will be discovered only if the repo has no
`projects` configured." From then on, a stack added without an entry gets no
plan, and nothing says so. In the repository behind this series, roughly five
hundred stacks, that file is a second copy of the stack tree, written by hand
in a different format.

Terramate already knows every stack, and the globals already say which
account each one belongs to. The project list should come from them.

## Generating the project list

The tool reads the repository with Terramate's own Go packages, as the stacks
explorer in the previous post did. It loads every stack, works out each
stack's globals, and writes one Atlantis project per stack. Install it with
Homebrew, `go install` or [mise](https://mise.jdx.dev/), then run it from the
repository root:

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

The name is the stack's path without `stacks/aws/`, the part every stack
shares. `autoplan` tells Atlantis to plan the project when the pull request
changes a file that matches `when_modified`; these three patterns are the
default. The `mergeable` requirement comes from a repository-wide default,
shown [below](#defaults-in-one-config-file).

## Atlantis settings as globals

A stack's Atlantis settings come from globals whose names start with
`atlantis_`. The tool checks the type of each one: a wrong type stops it with
an error, and an unknown `atlantis_*` name, usually a typo, prints a warning.

| Global | Type | Effect |
| --- | --- | --- |
| `atlantis_skip` | bool | leave the stack out |
| `atlantis_workflow` | string | project `workflow` |
| `atlantis_autoplan` | bool | autoplan on or off |
| `atlantis_terraform_version` | string | project `terraform_version` |
| `atlantis_when_modified` | list | replaces the default patterns |
| `atlantis_extra_deps` | list | added to the default patterns |
| `atlantis_apply_requirements` | list | project `apply_requirements` |

Because globals pass down the directory tree, a setting declared once for an
account reaches every stack in it. The demo's production account picks a
workflow and stricter apply requirements for all of its stacks:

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

`mergeable` means the pull request has no conflicts; `undiverged` means it is
up to date with `main`. Two stacks in the same account add a setting of their
own. One is left out of Atlantis, the other is planned only when someone asks:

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

`skipped` gets no project. `manual` gets one that combines its own setting
with its account's:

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

## Defaults in one config file

Settings for every project go in `.terramate-atlantis.yaml` at the repository
root. Each command-line flag has a key there, a flag given on the command line
wins over the file, and an unknown key is an error. The demo's file is two
lines:

```yaml title=".terramate-atlantis.yaml"
output: atlantis.yaml
apply_requirements: [mergeable]
```

Every development project gets `mergeable` from the file. The production
projects keep their account's two requirements, because a stack's global
always wins. The full order is short:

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

## Running it inside Atlantis

The generated file does not have to be committed at all. Atlantis can run
commands before it reads `atlantis.yaml`, through a
[pre-workflow hook](https://www.runatlantis.io/docs/pre-workflow-hooks#dynamic-repo-config-generation)
that runs in its fresh copy of the pull request. So the hook writes the file
from the exact branch being planned:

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

The hook goes into the Atlantis server's own config file, `repos.yaml`, next
to the `production` workflow that the production stacks ask for. Workflow and
apply requirements are settings a repository may only set when the server
allows it, so the server lists them in `allowed_overrides`:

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

The tool has to be installed in the Atlantis image, next to Terraform; the
demo's [`Dockerfile`](https://github.com/shmileee/terramate-atlantis-demo/blob/main/atlantis/Dockerfile)
downloads both. Two server settings are worth copying too.
`ATLANTIS_FAIL_ON_PRE_WORKFLOW_HOOK_ERROR=true` makes a failed hook fail the
pull request; without it, Atlantis quietly carries on without a project list.
`ATLANTIS_CHECKOUT_STRATEGY=merge` is what the `undiverged` requirement needs.

On the demo, the hook took about ten milliseconds. Each example is a pull
request, with what to look for written in its description:

| Pull request | What Atlantis does |
| --- | --- |
| [Add a new stack](https://github.com/shmileee/terramate-atlantis-demo/pull/1) | plans it right away, though nobody edited `atlantis.yaml` |
| [Change a stack in each account](https://github.com/shmileee/terramate-atlantis-demo/pull/2) | plans both; only the production one runs the `production` workflow |
| [Change the skipped and manual stacks](https://github.com/shmileee/terramate-atlantis-demo/pull/3) | ignores `skipped`; plans `manual` only on `atlantis plan -p` |

## Checking it in CI

A check that does not depend on Atlantis is still useful. The demo's
[CI workflow](https://github.com/shmileee/terramate-atlantis-demo/blob/main/.github/workflows/ci.yaml)
fails when Terramate's committed files are out of date, then builds
`atlantis.yaml` with the tool's own GitHub Action and validates it:

```yaml title=".github/workflows/ci.yaml"
      - name: Committed generated files are up to date
        run: terramate generate --detailed-exit-code

      - uses: devops-roast/terramate-atlantis-config@v1
        with:
          output: atlantis.yaml

      - name: atlantis.yaml is valid
        run: terramate-atlantis-config validate atlantis.yaml
```

`validate` catches what Atlantis would reject, such as two projects with the
same name.

## Limitations

The tool reads the repository with Terramate's Go packages, which are not a
public API. A Terramate release that changes how globals work can need a new
release of the tool.

The default `when_modified` patterns only see a stack's own files. In this
demo that is enough, because Terramate's generated code is committed: change a
global in `account.tm.hcl`, and Terramate rewrites a generated `.tf` file in
every stack of that account, which matches `*.tf`. A file outside the stack,
such as a module it calls, has to be added by hand with
`atlantis_extra_deps`.

## What's next?

Committing generated code keeps Atlantis planning the right stacks, but it
also turns one global change into a diff in every stack below it.
[Planning Terramate stacks in Atlantis without generated code](/blog/posts/planning-terramate-stacks-in-atlantis-without-generated-code/)
takes the generated Terraform out of git as well, and shows how the tool
keeps Atlantis planning exactly the stacks a change affects.
