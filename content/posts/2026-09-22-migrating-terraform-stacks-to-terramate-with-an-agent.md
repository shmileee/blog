---
title: Migrating Terraform stacks to Terramate with an agent
description: I moved one stack at a time, copied its state, and checked for an empty plan. The routine was predictable enough to hand off to an agent.
date: 2026-09-22 09:00:00
categories:
  - terraform
  - terramate
---

The layout in this series is the destination. To get an existing repository
there, I move one stack at a time. I move the code, copy the state object,
and use a plan to prove that nothing changed. Every step is mechanical, and
the proof is one line of output. That’s why I can hand the procedure to an
agent, as I’ll show in the last section.

> [!NOTE] Series and versions
>
> Fourth post in a series on Terraform and Terramate, after
> [Generating Terraform for teams from one JSON file](/blog/posts/generating-terraform-for-teams-from-one-json-file/).
> Terramate 0.17.3 and Terraform 1.15.8. The procedure comes from a private
> monorepo where most of the legacy stacks have moved this way. Buckets, keys,
> and account names are placeholders.

## Why one stack at a time

In the legacy layout, each `app/<stack>/<env>/` directory has its own backend
block and a state key based on its path. That key ties the directory to the
resources it manages. Converting the whole tree at once would have every
stack planning against a key that doesn’t exist yet. The only way back would
be one large revert. Moving one stack at a time means I can abandon a failed
migration by closing a single pull request.

Not every stack is equally safe to move first:

| Class | Signals | Action |
| --- | --- | --- |
| Go | single AWS context, no remote-state coupling, rarely changes | migrate now |
| Review | several provider aliases, module sources pinned to Git refs, provider major version incompatible with the generated constraint | migrate with care |
| Hold | reads or shares state via `terraform_remote_state`, owns shared networking or DNS, contains inline secrets in `*.tf` | migrate later, as a group |

Migrate a `terraform_remote_state` producer and its consumers together, or
move the producer first. Otherwise, the consumer keeps reading a snapshot
that’s no longer updated.

## Move the code, copy the state

<figure class="concept-diagram" data-concept-diagram>
  <div class="diagram-exhibit" data-exhibit role="img"
       aria-label="Migration path: scaffold the stack, move the code, copy the state object, then open a pull request for the plan gate">
    <div class="diagram-exhibit-label">PER-STACK MIGRATION</div>
    <div>
      <span>create stack</span><i aria-hidden="true">→</i>
      <span>move code</span><i aria-hidden="true">→</i>
      <span>copy state</span><i aria-hidden="true">→</i>
      <span>plan gate</span>
    </div>
  </div>
  <figcaption class="exhibit-caption">Copy the state before opening the pull request. CI runs the plan as soon as the pull request opens.</figcaption>
</figure>

Scaffolding comes first, so that the new backend key exists on paper before
anything is copied into it:

```bash
terramate create stacks/aws/<account-folder>/<region>/<stack-name>
git mv app/<stack-name>/<env>/main.tf \
  stacks/aws/<account-folder>/<region>/<stack-name>/main.tf
```

The moved `main.tf` loses its `provider` and backend blocks because the
generators now write them. Each relative module source gains the `../`
segments the deeper path requires. The module calls and any stack-local
resources stay in place.

The state copy is a plain S3 object copy between the old key and the generated
one, guarded on both sides:

```bash
# 1. the legacy object exists
aws s3api head-object --profile <profile> \
  --bucket <legacy-bucket> --key <legacy-key>

# 2. the new key is still empty (if not, back it up first)
aws s3api head-object --profile <profile> \
  --bucket <new-bucket> --key <new-key>

# 3. copy, never move
aws s3api copy-object --profile <profile> --bucket <new-bucket> \
  --copy-source <legacy-bucket>/<legacy-key> --key <new-key>
```

Copying rather than moving keeps the migration reversible. Revert the pull
request and the legacy directory goes back to planning against its untouched
key, with the copy left behind as an orphan. Comparing `ETag` and
`ContentLength` on both objects is a cheap check that the copy is complete.

## The plan gate

The state is copied byte for byte, and the code is moved rather than rewritten.
So the plan on the pull request refreshes every resource in the copied state,
compares it with the moved configuration, and should find nothing to do:

```text
No changes. Your infrastructure matches the configuration.
```

Anything else means stop. In practice, there are two common causes. The
generated provider constraint may resolve to a different major version from
the one in the legacy lock file. Fix the declaration. Never upgrade just to
clear a diff. Alternatively, a global such as the profile or region may
resolve to a different value under the new path. In that case, authentication
may fail, or the plan may propose recreating everything somewhere else. Rarer
causes include a renamed provider alias, a module source off by one `../`,
and path-sensitive functions or expressions such as `file()` or `path.root`
evaluated from a different directory. Each can make a migration look like an
infrastructure change.

The legacy directory is deleted in the same pull request, and it has to be the
whole directory. A pipeline that discovers projects by directory will still
find an empty one and fail to initialize it.

## Handing it to an agent

A runbook whose steps never vary is a script written in prose. This one suits
an agent well. Every input is in the repository, every step is mechanical,
and the plan tells us whether the migration succeeded. No judgment call is
needed. So the runbook became a skill, a Markdown file an
[OpenCode](https://opencode.ai) agent loads on demand. It contains the steps
above and a few nonnegotiable rules.

- **Hold by default.** Migrate only stacks that pass the classification.
  Flag coupled or high-risk stacks for a person to review.
- **Copy state, never move it.** No `terraform state mv`, no deleting the
  legacy object.
- **Never apply locally.** Only `terramate generate`, `terraform fmt`, and read-only
  `aws s3api` calls are allowed.
- **Match provider versions exactly.** Never upgrade to a new major version to clear a diff.
- **An empty plan is the gate.** Anything else stops the run.
- **Confirm before opening a pull request and before every apply.**

Each rule closes off a shortcut that would look reasonable to an agent halfway
through a migration.

[Atlantis](https://www.runatlantis.io/) runs the plan when a pull request
opens and applies changes when someone posts the appropriate comment. That
sets the order of operations. The state copy has to finish before the pull
request opens. The agent opens the pull request, checks the plan against the
gate, and asks for approval. It never applies changes. Approval must come
from an identity other than the one that created the branch. Each stack
directory needs its own apply comment, in order, because a single comment
naming several directories doesn’t work once a pull request includes more
than one project.

```bash
gh pr comment "$PR" \
  --body "atlantis apply -d stacks/aws/<account>/<region>/<stack>"
gh pr checks "$PR" --watch
```

The agent pays off when several migrations run at once. I use one Git
worktree per stack, each with its own branch, pull request, and agent. I keep
the worktrees outside the repository so neither Terramate nor Atlantis scans
them.

```bash
git worktree add ../migrate-<stack> -b migrate/<stack>-to-terramate
```

The paths each migration touches do not overlap, and the shared imports are
never edited. So the runs collide on exactly one file. Every migration edits
`CODEOWNERS` to drop the legacy directory it deleted, and the first one to
merge leaves the others with a conflict there. Rebase and rerun the plan.
It’s mechanical, but it’s worth knowing about before three agents report the
same failure at once.

## Limitations

An empty plan proves that the copied state, the moved code, and what is
deployed agree. It does not prove the legacy directory has stopped being
applied. Freeze it once its object is copied, and delete it in the migration
pull request.

The state copy needs credentials for the destination account, so that step
stays on a workstation. Everything else is a pull request.

The classification is a guide, not a rule. It reads signals, and a stack can
look like a clean candidate and still be the one nobody wants replanned on a
Friday. The gate catches mistakes. The classification only orders the work.

An agent handles the mechanical steps quickly, but its judgment is only as
good as the runbook. That’s why the default is to hold and why confirmation
is mandatory.

## What’s next?

The migrated repository is harder to read. The same stack name now appears in
several accounts and regions, five directory levels down.
[Building an interactive TUI for Terramate stacks](/blog/posts/building-an-interactive-tui-for-terramate-stacks/)
describes the tool I built to get that overview back.
