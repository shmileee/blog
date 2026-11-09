---
title: Planning Terramate stacks in Atlantis without generated code
description: Atlantis generates Terramate's code per pull request and still plans the stacks each change affects.
date: 2026-11-12 09:00:00
categories:
  - terraform
  - terramate
---

[The previous post](/blog/posts/generating-atlantis-config-from-terramate-stacks/)
generated Atlantis' `atlantis.yaml` on every pull request, but kept
Terramate's generated Terraform in git. This post takes that generated code
out of git too. It covers what that breaks in the way Atlantis decides what
to plan, the
[terramate-atlantis-config](https://github.com/devops-roast/terramate-atlantis-config)
setting that fixes it, and how stacks that depend on each other are applied
in the right order.

> [!NOTE] Series and demo
>
> Seventh post in a series on Terraform and Terramate, after
> [Generating Atlantis config from Terramate stacks](/blog/posts/generating-atlantis-config-from-terramate-stacks/).
> Every example comes from
> [shmileee/terramate-atlantis-autoplan](https://github.com/shmileee/terramate-atlantis-autoplan),
> a small public repository with a pull request per example. Tool versions
> are pinned in its `mise.toml`, and account names are placeholders.

## Why stop committing generated code

Terramate writes its generated files into every stack, and so far this
series has committed them. That has a cost that grows with the repository.
Change one global in an account's `account.tm.hcl`, and every stack in that
account gets a rewritten generated file in the same pull request. With two
stacks, that is three changed files. With a few hundred stacks under one
account, it is a few hundred, each one a copy of the same one-line change for
reviewers to scroll past, and a likely merge conflict with the next pull
request that touches the same template.

The alternative is to treat generated files like build output: keep them out
of git, and generate them where Terraform runs. Atlantis already runs a hook
before every plan to write `atlantis.yaml`. A second hook in front of it can
run `terramate generate`:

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

The generated files then go into `.gitignore`, and the Atlantis image needs
the `terramate` command as well. Terramate still only generates code here;
Atlantis runs Terraform with its default steps.

## The autoplan gap

Atlantis plans a project on its own, called **autoplan**, when the pull
request changes a file that matches the project's `when_modified` patterns.
By default those are the Terraform files in the project's own directory:
`*.tf`, `*.tf.json` and `.terraform.lock.hcl`.

With the generated files gone, a pull request that changes one global
contains exactly one file, `stacks/aws/acme-development/account.tm.hcl`. That
file is not inside any stack, so no project matches it, and Atlantis plans
nothing. The same happens for a shared module or any other file outside the
stacks.

Terramate's own change detection, `terramate list --changed`, misses it as
well. It maps a changed file to the stack the file sits in, and to stacks
that call a changed module, but it never looks at the stacks below a changed
`.tm.hcl` file
([`ListChanged`](https://github.com/terramate-io/terramate/blob/v0.17.3/stack/manager.go#L243-L275)
in Terramate's source). A test in a throwaway repository with three stacks
shows it:

| The branch changes | Generated code | Stacks listed as changed |
| --- | --- | --- |
| a global in `account.tm.hcl` | not committed | none |
| a file the stacks import | not committed | none |
| a `main.tf` inside one stack | not committed | that stack |
| a global, plus the regenerated files | committed | both stacks of the account |

The last row is why the problem never showed up before: the regenerated
files inside each stack were doing the work.

## Deriving when_modified from the config

terramate-atlantis-config already reads the whole Terramate configuration, so
it knows which files shape each stack. One setting tells it to add them to
every project's `when_modified`:

```yaml title=".terramate-atlantis.yaml"
output: atlantis.yaml

# Add the Terramate files each stack depends on to its
# when_modified, so a change outside the stack still plans it.
when_modified_from_config: true

# Turn each stack's `after` into Atlantis ordering.
depends_on: true
execution_order_groups: true
```

The files come from four places:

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
else in the tree, or a module the stack doesn't call, is left out. For the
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

Every stack is still a project in the file, so `atlantis plan -p` works for
any of them. Atlantis just has the full picture now. Each example below is a
pull request that changes one file and commits nothing generated:

| Pull request | Changes only | Atlantis plans |
| --- | --- | --- |
| [Change a global in one account](https://github.com/shmileee/terramate-atlantis-autoplan/pull/1) | `acme-development/account.tm.hcl` | the two stacks of that account |
| [Change a file only the AWS stacks import](https://github.com/shmileee/terramate-atlantis-autoplan/pull/2) | `stacks/imports/aws.tm.hcl` | the four AWS stacks, not `shared/settings` |
| [Change the shared module](https://github.com/shmileee/terramate-atlantis-autoplan/pull/3) | `modules/shared/main.tf` | the two stacks that call it |
| [Change a watched file](https://github.com/shmileee/terramate-atlantis-autoplan/pull/4) | `config/settings.json` | the stack that lists it in `watch` |
| [Add a new stack](https://github.com/shmileee/terramate-atlantis-autoplan/pull/6) | a new `stack.tm.hcl` and `main.tf` | the new stack |

The tool's
[autoplan documentation](https://github.com/devops-roast/terramate-atlantis-config/blob/main/docs/autoplan.md)
covers how this combines with `atlantis_extra_deps` and
`atlantis_when_modified` from the previous post.

## Applying stacks in order

When several stacks change in one pull request, the order of apply can
matter: an application usually needs its network first. Terramate declares
that with `after` in the stack's own file:

```hcl title="stacks/aws/acme-development/eu-west-1/app/stack.tm.hcl"
stack {
  name  = "app"
  after = ["../network"]
  id    = "<written by terramate create>"
}
```

With `depends_on` and `execution_order_groups` on, the tool turns that into
Atlantis' own ordering:

```yaml title="atlantis.yaml"
  - name: aws-acme-development-eu-west-1-app
    # ... dir
    execution_order_group: 1
    depends_on:
      - aws-acme-development-eu-west-1-network
```

`depends_on` makes Atlantis refuse to apply a project before the projects it
depends on, and the execution order group makes a plain `atlantis apply` go
group by group, starting at zero.
[The pull request that changes both stacks](https://github.com/shmileee/terramate-atlantis-autoplan/pull/5)
first asks Atlantis to apply only the app, and gets:

```text
**Apply Failed**: Can't apply your project unless you apply its
dependencies: [aws-acme-development-eu-west-1-network]
```

A plain `atlantis apply` in the same pull request then applies the network
stack first and the app second. `before` works the same way, from the other
side, and both also accept tags, as they do in `terramate run`.

## Limitations

Reviewers no longer see the generated Terraform in the diff. The plan that
Atlantis posts is what they review, and running `terraform` locally needs a
`terramate generate` first.

The tool finds module calls by reading the stacks' `.tf` files, which is why
the hook runs `terramate generate` before it. It does not read module calls
in `.tf.json` files, and an import that uses a wildcard only covers the files
that exist when the tool runs.

The hooks add little time. In Atlantis' copy of a demo pull request,
`terramate generate` took about a tenth of a second and
terramate-atlantis-config about a hundredth.

## Trying it yourself

Both demo repositories run the whole loop on your own machine: fork one,
create a GitHub App for Atlantis with `make app`, and start Atlantis with
`make up`. Each pull request description says what to look for. Issues and
pull requests for the tool are welcome on
[GitHub](https://github.com/devops-roast/terramate-atlantis-config).
