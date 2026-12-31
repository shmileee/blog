---
title: Building an interactive TUI for Terramate stacks
description: A terminal UI that answers the question “Where does this stack run?” in a Terramate monorepo with hundreds of stacks.
date: 2026-09-25 09:00:00
categories:
  - terraform
  - terramate
---

After the migration, the repository knew exactly where every stack ran, and I
no longer did. The same stack name now lives in several accounts and regions,
five directory levels down. Finding all of them is a search rather than a
directory listing. So I built a small terminal tool that lists every stack,
shows where each one runs, and puts me in its directory.

> [!NOTE] Series and versions
>
> Fifth post in a series on Terraform and Terramate, after
> [Migrating Terraform stacks to Terramate with an agent](/blog/posts/migrating-terraform-stacks-to-terramate-with-an-agent/).
> The tool is an in-house Go program, shown here against a scratch repository
> with Terramate 0.17.3 and Terraform 1.15.8. Account names are placeholders.

## What the deep tree costs

[The first post](/blog/posts/structuring-a-terraform-monorepo-with-terramate/)
made the path carry the facts: a stack lives at
`stacks/aws/<account>/<region>/<stack>`, and its directory tells it which
account, region, and environment it belongs to.
[The migration](/blog/posts/migrating-terraform-stacks-to-terramate-with-an-agent/)
moved every legacy `app/<stack>/<env>/` directory into that layout. It’s easy
for a tool to navigate, but it takes more work for a person.

<figure class="concept-diagram" data-concept-diagram>
  <div class="diagram-exhibit" data-exhibit role="img"
       aria-label="Before: app slash foundation slash development, three path segments, one directory per environment. After: stacks slash aws slash acme-production slash us-east-1 slash foundation, five path segments, one directory per deployment">
    <div class="diagram-exhibit-label">BEFORE · ONE DIRECTORY PER ENVIRONMENT</div>
    <div>
      <span>app</span><i aria-hidden="true">/</i>
      <span>foundation</span><i aria-hidden="true">/</i>
      <span>development</span>
    </div>
    <div class="diagram-exhibit-label diagram-exhibit-label-secondary">AFTER · ONE DIRECTORY PER DEPLOYMENT</div>
    <div>
      <span>stacks</span><i aria-hidden="true">/</i>
      <span>aws</span><i aria-hidden="true">/</i>
      <span>acme-production</span><i aria-hidden="true">/</i>
      <span>us-east-1</span><i aria-hidden="true">/</i>
      <span>foundation</span>
    </div>
  </div>
  <figcaption class="exhibit-caption">Three segments become five: the environment folds into the account name, the region appears, and the stack name becomes the leaf.</figcaption>
</figure>

With a dozen stacks, the extra work is negligible. The repository I built
this for has roughly five hundred stack directories and about two hundred
distinct stack names. The most common name appears in around twenty places.
At that scale, `ls app/` can no longer answer “Where does `foundation` run?”
You need to run `find` over the tree or keep the whole layout in your head. I
wanted to turn the tree inside out, with one row per stack name and every
place it runs listed underneath.

<figure class="concept-diagram wide" data-concept-diagram>
  <div class="diagram-exhibit" data-exhibit>
    <svg viewBox="0 0 640 208" role="img" aria-label="One stack identity named foundation fans out to three deployments: development in eu-west-1, production in eu-west-1, and production in us-east-1">
      <defs>
        <marker id="mig-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto">
          <path d="M0 0 L10 5 L0 10 z" fill="var(--color-border)" />
        </marker>
      </defs>
      <rect x="8" y="80" width="170" height="48" rx="6" fill="var(--color-accent-surface)" stroke="var(--color-accent-border)" />
      <text x="93" y="100" text-anchor="middle" font-family="var(--font-mono)" font-size="13" fill="var(--color-accent)">foundation</text>
      <text x="93" y="117" text-anchor="middle" font-family="var(--font-mono)" font-size="11" fill="var(--color-text-muted)">1 identity</text>
      <path d="M178 104 C 220 104, 220 32, 262 32" stroke="var(--color-border)" fill="none" marker-end="url(#mig-arrow)" />
      <path d="M178 104 H 262" stroke="var(--color-border)" fill="none" marker-end="url(#mig-arrow)" />
      <path d="M178 104 C 220 104, 220 176, 262 176" stroke="var(--color-border)" fill="none" marker-end="url(#mig-arrow)" />
      <rect x="264" y="8" width="368" height="48" rx="6" fill="var(--color-surface)" stroke="var(--color-border)" />
      <text x="280" y="28" font-family="var(--font-mono)" font-size="12" fill="var(--color-text)">development</text>
      <text x="280" y="45" font-family="var(--font-mono)" font-size="11" fill="var(--color-text-muted)">acme-development · eu-west-1</text>
      <rect x="264" y="80" width="368" height="48" rx="6" fill="var(--color-surface)" stroke="var(--color-border)" />
      <text x="280" y="100" font-family="var(--font-mono)" font-size="12" fill="var(--color-text)">production</text>
      <text x="280" y="117" font-family="var(--font-mono)" font-size="11" fill="var(--color-text-muted)">acme-production · eu-west-1</text>
      <rect x="264" y="152" width="368" height="48" rx="6" fill="var(--color-surface)" stroke="var(--color-border)" />
      <text x="280" y="172" font-family="var(--font-mono)" font-size="12" fill="var(--color-text)">production</text>
      <text x="280" y="189" font-family="var(--font-mono)" font-size="11" fill="var(--color-text-muted)">acme-production · us-east-1</text>
    </svg>
  </div>
  <figcaption class="exhibit-caption">The stack name appears on the left and its deployments on the right, grouped by environment.</figcaption>
</figure>

## Building the inventory

I built a small Go program for this and called it
`terramate-stacks-explorer`. In noninteractive mode, it prints a table with
one row per stack and columns for the account, region, and environment. In
interactive mode, it displays the same list in a terminal UI with filters, a
detail pane, and a way to jump into a stack’s directory. I’ll start with how
the tool builds the list.

Walking the directories is the easy part. The path alone can’t reliably tell
you the account, region, and environment. These are globals declared in
`account.tm.hcl` and `region.tm.hcl`. Stacks inherit them and can override
any of them. Only Terramate’s own evaluator, the same one it uses for code
generation, can tell you the final values for a given stack.

Terramate is written in Go, and the `terramate` command is built from packages
a Go program can import. Running `terramate list` and parsing its output would
give the paths but not the values. So the tool imports three of those
packages, `config`, `stack`, and `globals`, and asks them directly. Three calls
do the work:

```go title="main.go"
// The repository, from the directory that holds terramate.tm.hcl.
root, err := config.LoadRoot(rootdir, false)

// Every stack Terramate can see, the set `terramate list` prints.
entries, err := stack.List(root, root.Tree())

// One stack's globals, fully evaluated: inherited and overridden.
for _, e := range entries {
    g := globals.ForStack(root, e.Stack)
    fmt.Println(e.Stack.Dir,
        str(g.Globals, "account_name"),
        str(g.Globals, "region_name"),
        str(g.Globals, "environment"))
}
```

The tool resolves values exactly as Terramate does during code generation. A
stack whose `environment` global says `production` reports `production` even
if its path suggests otherwise. Each global comes back as a typed value, so
`str` converts it to text and prints `-` for a missing key. Add a header and
align the columns, and that’s the entire noninteractive inventory in under a
hundred lines.

```text
STACK                                         ACCOUNT           REGION     ENV
/stacks/aws/acme-development/eu-west-1/acm    acme-development  eu-west-1  development
/stacks/aws/acme-production/eu-west-1/dns     acme-production   eu-west-1  production
/stacks/saas/github                           -                 -          operations
/stacks/teams/team-payments                   acme-operations   eu-west-1  operations
/stacks/teams/team-platform                   acme-operations   eu-west-1  operations
```

## The terminal UI

The table answers the question once. In practice, I often ask it several
times in a row, narrowing the search as I go. The interactive version opens
with counts of environments, regions, and accounts. The left pane shows one
row per stack name and a count of its deployments. The right pane lists the
selected stack’s deployments by environment, starting with development, then
staging, then production. The header shows the active filters. Fuzzy search
narrows the list as you type. Selecting a deployment opens a shell in its
directory. That turns “Where does this run?” into “Put me there.” I built the
UI with [Bubble Tea](https://github.com/charmbracelet/bubbletea), a Go
toolkit for terminal interfaces, using the same data as the table.

Recorded against a mock repository of 22 deployments:

<figure class="media-figure media-figure-wide wide">
  <div class="media-frame media-frame-dark">
    <video
      src="/blog-static/terramate-stacks-explorer.mp4"
      poster="/blog-static/terramate-stacks-explorer-poster.webp"
      width="1400"
      height="800"
      controls
      playsinline
      preload="metadata"
      aria-label="The terminal lists twelve distinct stacks. Selecting one shows its four deployments grouped by environment. The user then filters the inventory to production and runs a fuzzy search for eks."
    ></video>
  </div>
  <figcaption>12 identities, 22 deployments: browse, filter to one environment, search, then act on the selection.</figcaption>
</figure>

The same views exist without the UI, for scripts and for a quick look. By
stack name:

```text
terramate-stacks-explorer --format table
# STACK        COUNT  ENVIRONMENTS
# acm          4      development, staging, production
# eks-cluster  4      development, staging, production
# foundation   4      development, staging, production
# networking   2      development, production
# ... 8 more ...
# 12 distinct stacks across 22 deployments
```

By deployment, one row per place a stack actually runs, with the same `--env`
and `--region` filters the UI has:

```text
terramate-stacks-explorer --view deployments --env production \
  --format table
# STACK       ACCOUNT          REGION     ENVIRONMENT
# acm         acme-production  eu-west-1  production
# acm         acme-production  us-east-1  production
# foundation  acme-production  eu-west-1  production
# ... 5 more ...
# 8 deployments
```

`--format json` prints every field the loader resolved, including the account
ID, AWS profile, and stack ID. Scripts can consume that data directly without
having to encode the repository’s naming conventions in a `find` command.

The tool is thin because the repository does the work. That holds on three
conditions. It runs from anywhere inside a Terramate project and finds the
root by climbing to `terramate.tm.hcl`. It sees the stacks Terramate itself
sees, `.tmskip` and all. And it expects the four globals the layout in [part
one](/blog/posts/structuring-a-terraform-monorepo-with-terramate/) names:
`account_name`, `region_name`, `environment`, and `aws_config_profile`. Those
are its entire contract with the repository. A stack that omits one is not an
error. It just shows `-`, as the `saas/github` row above does for account and
region.

## Limitations

Importing Terramate’s packages ties the tool to them. They are not a public
API and move between releases, so the tool pins the Terramate version it was
built against and upgrades on purpose, not by accident. Shelling out to
`terramate list` is the slower, more stable alternative for the paths, though
not for the values.

Evaluating globals takes work for each stack. Spreading that work across
goroutines keeps the tool fast enough for a few hundred stacks.

The inventory reports what the globals say, which is what code generation acts
on. Neither knows what is actually deployed. A stack applied this morning and
one last applied six months ago look identical here. The Git history of the
directory is the closest thing to an answer, and it only reports on the code.

## What’s next?

Every post in this series so far assumes the declarations are correct. A
stack names its providers, a descriptor names its platforms, and a global
names its account. A later post covers what happens when one of those
declarations is wrong. It shows how `assert` blocks let a shared generator
check version requirements and stop before Terraform runs.
