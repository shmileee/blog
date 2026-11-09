---
title: Planning Terramate stacks in Atlantis without generated code
description: Keeping Terramate's generated code out of git, while Atlantis still plans every stack a change affects.
date: 2026-11-12 09:00:00
categories:
  - terraform
  - terramate
---

[The previous post](/blog/posts/generating-atlantis-config-from-terramate-stacks/)
had Atlantis write its own `atlantis.yaml` on every pull request, from the
Terramate stacks. One kind of generated file was still committed: the
Terraform that Terramate writes into each stack. This post takes that out of
git too. Doing so quietly breaks how Atlantis decides what to plan, and the
fix is one setting in
[terramate-atlantis-config](https://github.com/devops-roast/terramate-atlantis-config).
The last part covers stacks that depend on each other, and how to make
Atlantis apply them in the right order.

> [!NOTE] Series and demo
>
> Seventh post in a series on Terraform and Terramate, after
> [Generating Atlantis config from Terramate stacks](/blog/posts/generating-atlantis-config-from-terramate-stacks/).
> Every example comes from
> [shmileee/terramate-atlantis-autoplan](https://github.com/shmileee/terramate-atlantis-autoplan),
> a small public repository with a pull request per example. Tool versions
> are pinned in its `mise.toml`, and account names are placeholders.

## Why stop committing generated code

Terramate turns templates and globals into ordinary Terraform files, written
into each stack's directory with names like `_terramate_generated_aws.tf`.
So far this series has committed those files. That is simple, but the cost
grows with the repository.

Change one global in an account's `account.tm.hcl`, and Terramate rewrites a
generated file in every stack of that account. All of those files land in the
same pull request. With two stacks, that is three changed files. With a few
hundred stacks under one account, it is a few hundred: each one a copy of the
same one-line change for reviewers to scroll past, and each one a likely merge
conflict with the next pull request that touches the same template.

The usual answer to this is to treat generated files like build output. Keep
them out of git, and generate them where they are used, which here means
wherever Terraform runs.

## Generating the code inside Atlantis

Atlantis is where Terraform runs, and it already runs a pre-workflow hook on
every pull request to write `atlantis.yaml`. A second hook, placed before the
first, can run `terramate generate`. Hooks run in order, in Atlantis' own copy
of the pull request:

<figure class="concept-diagram" data-concept-diagram>
  <div class="diagram-exhibit" data-exhibit role="img"
       aria-label="Pull request path: Atlantis clones the pull request, terramate generate writes the Terraform files, terramate-atlantis-config writes atlantis.yaml, Atlantis plans each matching project">
    <div class="diagram-exhibit-label">EVERY PULL REQUEST</div>
    <div>
      <span>clone</span><i aria-hidden="true">→</i>
      <span>terramate generate</span><i aria-hidden="true">→</i>
      <span>terramate-atlantis-config</span><i aria-hidden="true">→</i>
      <span>autoplan</span>
    </div>
  </div>
  <figcaption class="exhibit-caption">Both kinds of generated file only ever exist in Atlantis' copy of the pull request.</figcaption>
</figure>

```yaml title="atlantis/repos.yaml"
repos:
  - id: /.*/
    pre_workflow_hooks:
      - run: terramate generate
        description: terramate generate
      - run: terramate-atlantis-config generate --output atlantis.yaml
        description: terramate-atlantis-config
```

The generated files go into `.gitignore`, and the Atlantis image needs the
`terramate` command as well. Nothing else about the split changes: Terramate
still only generates code, and Atlantis runs Terraform with its default
steps.

At this point, a pull request that edits a stack's `main.tf` plans exactly as
before. A pull request that changes a global does not.

## Atlantis stops noticing global changes

Recall how Atlantis decides on its own what to plan. Each project has a list
of `when_modified` patterns, and Atlantis plans the project when the pull
request changes a file that matches one of them. The patterns are relative to
the project's directory, and the defaults are the Terraform files in it:
`*.tf`, `*.tf.json` and `.terraform.lock.hcl`. In other words, Atlantis only
reacts to changes inside a stack.

With generated code committed, that was enough, almost by accident. A change
to a global made Terramate rewrite a generated `.tf` file inside every
affected stack, and those files matched `*.tf`. Atlantis never saw the global
itself. It saw the files the global changed.

With generated code out of git, the same pull request contains exactly one
file, `stacks/aws/acme-development/account.tm.hcl`. That file sits above the
stacks, not inside any of them, so no project matches it and Atlantis plans
nothing. Nothing fails either, so the pull request can merge with a change
that was never planned or applied. The same happens to every other file
outside the stack directories: a file the stacks import, a shared module, a
settings file a stack reads.

## Terramate's change detection misses it too

Terramate has its own answer to "which stacks did this branch change?":
`terramate list --changed`. It would be natural to ask it, and hand the
answer to Atlantis. It has the same gap. It maps a changed file to the stack
the file sits in, and to stacks that call a changed module, but it never
looks at the stacks below a changed `.tm.hcl` file
([`ListChanged`](https://github.com/terramate-io/terramate/blob/v0.17.3/stack/manager.go#L243-L275)
in Terramate's source). A test in a throwaway repository with three stacks
shows it:

| The branch changes | Generated code | Stacks listed as changed |
| --- | --- | --- |
| a global in `account.tm.hcl` | not committed | none |
| a file the stacks import | not committed | none |
| a `main.tf` inside one stack | not committed | that stack |
| a global, plus the regenerated files | committed | both stacks of the account |

Only the last row finds the stacks, and only thanks to the committed files:
the same accident that kept Atlantis working.

## Telling Atlantis which files shape a stack

The fix is to add, to each project's `when_modified`, the files outside the
stack that can change it. Writing those lists by hand would bring back the
problem from the previous post: a second copy of the repository's structure,
kept in sync by people. But terramate-atlantis-config already reads the whole
Terramate configuration, so it knows which files feed each stack. One setting
tells it to add them:

```yaml title=".terramate-atlantis.yaml"
output: atlantis.yaml

# Add the Terramate files each stack depends on to its
# when_modified, so a change outside the stack still plans it.
when_modified_from_config: true

# Turn each stack's `after` into Atlantis ordering.
depends_on: true
execution_order_groups: true
```

The last two settings are about apply order, covered in
[the next section](#applying-stacks-in-order). With
`when_modified_from_config` on, the tool collects files from four places, each
for a different reason:

- **Terramate files in the stack's directory and every directory above it.**
  Globals pass down the tree, so a `.tm.hcl` file in any parent directory can
  change what the stack gets.
- **Files the stack imports.** A Terramate `import` block pulls configuration
  in from another file, wherever that file lives. In the demo, every AWS stack
  imports `stacks/imports/aws.tm.hcl`.
- **Files the stack watches.** A stack's `watch` attribute is how Terramate
  lets you say "this stack depends on this file" for files Terramate does not
  read itself, such as a JSON settings file.
- **Local modules the stack calls.** Terraform reads them from disk, so a
  change to the module changes the stack's plan.

<figure class="concept-diagram wide" data-concept-diagram>
  <div class="diagram-exhibit" data-exhibit>
    <svg viewBox="0 0 640 232" role="img" aria-label="Four sources feed a project's when_modified list: the Terramate files of the stack's directory and every parent directory, the files its configuration imports, the files listed in the stack's watch attribute, and the local modules its Terraform calls. They are added next to the default patterns.">
      <defs>
        <marker id="wmc-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto">
          <path d="M0 0 L10 5 L0 10 z" fill="var(--color-border)" />
        </marker>
      </defs>
      <rect x="8" y="8" width="316" height="48" rx="6" fill="var(--color-surface)" stroke="var(--color-border)" />
      <text x="20" y="28" font-family="var(--font-mono)" font-size="12" fill="var(--color-text)">Terramate files, stack and parents</text>
      <text x="20" y="45" font-family="var(--font-mono)" font-size="11" fill="var(--color-text-muted)">*.tm.hcl, ../*.tm.hcl, ...</text>
      <rect x="8" y="64" width="316" height="48" rx="6" fill="var(--color-surface)" stroke="var(--color-border)" />
      <text x="20" y="84" font-family="var(--font-mono)" font-size="12" fill="var(--color-text)">files the stack imports</text>
      <text x="20" y="101" font-family="var(--font-mono)" font-size="11" fill="var(--color-text-muted)">../../../../imports/aws.tm.hcl</text>
      <rect x="8" y="120" width="316" height="48" rx="6" fill="var(--color-surface)" stroke="var(--color-border)" />
      <text x="20" y="140" font-family="var(--font-mono)" font-size="12" fill="var(--color-text)">files the stack watches</text>
      <text x="20" y="157" font-family="var(--font-mono)" font-size="11" fill="var(--color-text-muted)">../../../config/settings.json</text>
      <rect x="8" y="176" width="316" height="48" rx="6" fill="var(--color-surface)" stroke="var(--color-border)" />
      <text x="20" y="196" font-family="var(--font-mono)" font-size="12" fill="var(--color-text)">local modules the stack calls</text>
      <text x="20" y="213" font-family="var(--font-mono)" font-size="11" fill="var(--color-text-muted)">../../../../../modules/shared/**</text>
      <path d="M324 32 C 362 32, 362 104, 400 104" stroke="var(--color-border)" fill="none" marker-end="url(#wmc-arrow)" />
      <path d="M324 88 C 362 88, 362 110, 400 110" stroke="var(--color-border)" fill="none" marker-end="url(#wmc-arrow)" />
      <path d="M324 144 C 362 144, 362 122, 400 122" stroke="var(--color-border)" fill="none" marker-end="url(#wmc-arrow)" />
      <path d="M324 200 C 362 200, 362 128, 400 128" stroke="var(--color-border)" fill="none" marker-end="url(#wmc-arrow)" />
      <rect x="402" y="64" width="230" height="104" rx="6" fill="var(--color-accent-surface)" stroke="var(--color-accent-border)" />
      <text x="418" y="92" font-family="var(--font-mono)" font-size="12" fill="var(--color-accent)">when_modified</text>
      <text x="418" y="116" font-family="var(--font-mono)" font-size="11" fill="var(--color-text-muted)">*.tf, *.tf.json,</text>
      <text x="418" y="134" font-family="var(--font-mono)" font-size="11" fill="var(--color-text-muted)">.terraform.lock.hcl,</text>
      <text x="418" y="152" font-family="var(--font-mono)" font-size="11" fill="var(--color-text-muted)">+ these four</text>
    </svg>
  </div>
  <figcaption class="exhibit-caption">The defaults cover the stack's own Terraform; the rest covers what Terramate feeds it from elsewhere.</figcaption>
</figure>

Only files that really apply to the stack are added. A file imported somewhere
else in the tree, or a module the stack does not call, is left out, so a
change plans the affected stacks and no others. Here is the result for the
development `app` stack, which calls the shared module:

```yaml title="atlantis.yaml"
  - name: aws-acme-development-eu-west-1-app
    dir: stacks/aws/acme-development/eu-west-1/app
    # ... execution_order_group, depends_on
    autoplan:
      enabled: true
      when_modified:
        - '*.tf'
        - '*.tf.json'
        - .terraform.lock.hcl
        - '*.tm.hcl'
        - '*.tm'
        # ... ../*.tm.hcl and ../*.tm, up to the repository root
        - ../../../../imports/aws.tm.hcl
        - ../../../../imports/common.tm.hcl
        - ../../../../../modules/shared/**
```

The paths are relative to the stack's directory, as Atlantis expects. The
name now starts with `aws-` because this demo also has a stack under
`stacks/shared/`, so the prefix that every stack shares is only `stacks/`.

Every stack is still a project in the file, so `atlantis plan -p` works for
any of them, as before. Each example below is a pull request that changes one
file and commits nothing generated:

| Pull request | Changes only | Atlantis plans |
| --- | --- | --- |
| [Change a global in one account](https://github.com/shmileee/terramate-atlantis-autoplan/pull/1) | `acme-development/account.tm.hcl` | the two stacks of that account |
| [Change a file only the AWS stacks import](https://github.com/shmileee/terramate-atlantis-autoplan/pull/2) | `stacks/imports/aws.tm.hcl` | the four AWS stacks, not `shared/settings` |
| [Change the shared module](https://github.com/shmileee/terramate-atlantis-autoplan/pull/3) | `modules/shared/main.tf` | the two stacks that call it |
| [Change a watched file](https://github.com/shmileee/terramate-atlantis-autoplan/pull/4) | `config/settings.json` | the stack that lists it in `watch` |
| [Add a new stack](https://github.com/shmileee/terramate-atlantis-autoplan/pull/6) | a new `stack.tm.hcl` and `main.tf` | the new stack |

The tool's
[autoplan documentation](https://github.com/devops-roast/terramate-atlantis-config/blob/main/docs/autoplan.md)
covers how this combines with the `atlantis_extra_deps` and
`atlantis_when_modified` globals from the previous post.

## Applying stacks in order

Now that one global change can plan several stacks at once, the order they
apply in starts to matter. An application stack usually needs its network to
exist first. If one pull request changes both, and the app is applied before
the network, the apply can fail.

Terramate already has a way to say this. A stack lists the stacks it must
come after, in its own file:

```hcl title="stacks/aws/acme-development/eu-west-1/app/stack.tm.hcl"
stack {
  name  = "app"
  after = ["../network"]
  id    = "<written by terramate create>"
}
```

Terramate uses `after` to order `terramate run`, but Atlantis never reads it.
Atlantis has its own two settings for the same idea. `depends_on` makes it
refuse to apply a project before the projects it depends on.
`execution_order_group` gives each project a number, and a plain
`atlantis apply` applies the projects group by group, starting at zero. With
`depends_on` and `execution_order_groups` turned on in the config file above,
the tool fills both in from `after`:

```yaml title="atlantis.yaml"
  - name: aws-acme-development-eu-west-1-app
    # ... dir
    execution_order_group: 1
    depends_on:
      - aws-acme-development-eu-west-1-network
```

[The pull request that changes both stacks](https://github.com/shmileee/terramate-atlantis-autoplan/pull/5)
shows both settings at work. Asking Atlantis to apply only the app first
gets:

```text
**Apply Failed**: Can't apply your project unless you apply its
dependencies: [aws-acme-development-eu-west-1-network]
```

A plain `atlantis apply` in the same pull request then applies the network
stack first and the app second. Terramate's `before`, the same relation
written from the other side, is translated too, and both accept tags as well
as paths, as they do in `terramate run`.

## Limitations

Reviewers no longer see the generated Terraform in the diff. What they review
instead is the plan Atlantis posts. Running `terraform` on a laptop also
needs a `terramate generate` first.

The tool finds module calls by reading each stack's `.tf` files. That is why
the `terramate generate` hook has to run before it. It does not read module
calls in `.tf.json` files, and an import that uses a wildcard only covers the
files that exist when the tool runs.

The hooks add little time. In Atlantis' copy of a demo pull request,
`terramate generate` took about a tenth of a second, and
terramate-atlantis-config about a hundredth.

## Trying it yourself

Both demo repositories run the whole loop on your own machine. Fork one,
create a GitHub App for Atlantis with `make app`, and start Atlantis with
`make up`. Each pull request description says what to look for. Issues and
pull requests for the tool are welcome on
[GitHub](https://github.com/devops-roast/terramate-atlantis-config).
