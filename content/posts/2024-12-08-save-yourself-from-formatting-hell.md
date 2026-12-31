---
title: Save yourself from formatting hell
description: Some pre-commit hooks fix files, while others only report problems. Here’s why the first commit can fail and what to do next.
date: 2024-12-08 12:00:00
categories:
  - pre-commit
  - devex
---

Markdown accumulates small inconsistencies like trailing spaces, extra blank
lines, and headings with no blank line underneath. They surface in diffs and
distract reviewers from the actual changes. The [pre-commit
framework](https://pre-commit.com/) runs formatters and linters on the staged
files before every commit, so those inconsistencies never reach review.
The setup takes ten lines. What happens on the first commit is worth a post.

> [!NOTE] Versions
>
> `pre-commit-hooks` v4.6.0 and `markdownlint-cli` v0.42.0, as pinned below.
> The transcripts are from a scratch repository with one Markdown file in it.

## The configuration

One file at the repository root names the hooks and pins their versions:

```yaml title=".pre-commit-config.yaml"
repos:
  - repo: https://github.com/pre-commit/pre-commit-hooks
    rev: v4.6.0
    hooks:
      - id: trailing-whitespace
      - id: end-of-file-fixer

  - repo: https://github.com/igorshubovych/markdownlint-cli
    rev: v0.42.0
    hooks:
      - id: markdownlint
```

Install the framework with `pip install pre-commit` or your package manager.
Then run `pre-commit install` in your clone. It writes `.git/hooks/pre-commit`
so the hooks run on `git commit`.

## Two kinds of hook

A hook is a program that receives the names of the staged files and can block
the commit by returning a nonzero exit code. The two hooks from
`pre-commit-hooks` are *fixers*. When they rewrite a file, they return a
nonzero exit code. The commit stops, and the fix is already in the working
tree. As configured above, `markdownlint` is a *checker*. It reports problems
and leaves the file alone. The difference shows up on the first run. Take
a file with four problems. Three spaces follow the word “space” at the end of
a line. There are also two blank lines in a row, a heading with no blank line
under it, and no newline at the end of the file. The trailing spaces and
missing newline are invisible in the listing.

```markdown title="docs/README.md"
# Notes

Some text with trailing space


## Heading without a blank line after
Next line
```

To try out the new configuration, run `pre-commit run --all-files`. It runs
every hook on all matching files.

```text
pre-commit run --all-files
# trim trailing whitespace.......................................Failed
# - hook id: trailing-whitespace
# - exit code: 1
# - files were modified by this hook
#
# Fixing docs/README.md
#
# fix end of files...............................................Failed
# - hook id: end-of-file-fixer
# - exit code: 1
# - files were modified by this hook
#
# Fixing docs/README.md
#
# markdownlint...................................................Failed
# - hook id: markdownlint
# - exit code: 1
#
# docs/README.md:5 MD012/no-multiple-blanks Multiple consecutive blank lines [Expected: 1; Actual: 2]
# docs/README.md:6 MD022/blanks-around-headings Headings should be surrounded by blank lines [Expected: 1; Actual: 0; Below] [Context: "## Heading without a blank line after"]
```

All three hooks failed for two different reasons. The fixers failed *because
they changed the file*. Now `git status` shows `AM docs/README.md`. The staged
copy still has the whitespace, and the working copy does not. To satisfy the
fixers, stage the file again and rerun the hooks. The checker failed because
the file still has two problems it won’t fix. Run it again and you’ll see
the same two errors.

```text
git add docs/README.md
pre-commit run --all-files
# trim trailing whitespace.......................................Passed
# fix end of files...............................................Passed
# markdownlint...................................................Failed
# - hook id: markdownlint
# - exit code: 1
#
# docs/README.md:5 MD012/no-multiple-blanks Multiple consecutive blank lines [Expected: 1; Actual: 2]
# docs/README.md:6 MD022/blanks-around-headings Headings should be surrounded by blank lines [Expected: 1; Actual: 0; Below] [Context: "## Heading without a blank line after"]
```

With one extra argument, markdownlint can fix both problems itself.

```yaml title=".pre-commit-config.yaml"
      - id: markdownlint
        args: [--fix]
```

```text
pre-commit run --all-files
# trim trailing whitespace.......................................Passed
# fix end of files...............................................Passed
# markdownlint...................................................Failed
# - hook id: markdownlint
# - files were modified by this hook

git add docs/README.md
pre-commit run --all-files
# trim trailing whitespace.......................................Passed
# fix end of files...............................................Passed
# markdownlint...................................................Passed
```

So the first commit fails on purpose if any fixer changes a file. Stage the
fixes, and the next commit goes through. Which hooks should fix things for you?
I let formatters make changes because nobody wants to apply a formatter’s
rules by hand. If a rule requires a judgment call, the hook should flag the
problem and let the author decide.

## Start with two hooks

The two fixers above are a good starting point. Few people disagree about
trailing spaces or missing newlines. A linter with a hundred rules on day
one produces a hundred-line report on the first commit and gets disabled
by lunchtime. Add a rule when a review comment shows the need for it.

## Limitations

The hooks run only in clones where you’ve run `pre-commit install`, and
`git commit --no-verify` skips them. Running `pre-commit run --all-files` in
continuous integration makes the checks mandatory. That job should cache
`~/.cache/pre-commit` between runs.

The `rev` pins go stale. `pre-commit autoupdate` moves them to the latest
tags. Renovate can open the pull request.

The first `--all-files` run on an existing repository rewrites every file
that needs a fix. I put those changes in a separate formatting commit so
other contributors can rebase their branches over it in one go.
