---
title: Making semantic-release work in a busy monorepo
description: How a retry hid a missing GitHub release and what we changed to run semantic-release in parallel on a busy branch.
date: 2026-12-30 09:00:00
categories:
  - cicd
  - devex
---

Three times in as many weeks, we tried to release two packages from one
of our monorepos. Each time, we got two green CI jobs, two Git tags, and
one GitHub release. The other package was missing its changelog entry too.

The first attempt to publish that package had failed just after pushing
the tag. Our script tried again, and that's what turned the job green.
[semantic-release](https://github.com/semantic-release/semantic-release)
decides what to publish by reading the commits since the last release
tag. On the second attempt, it found its own tag, saw that no commits had
been made since then, and exited successfully.

Upgrading semantic-release fixed the race between the two jobs. We
still needed a way to tell when it was safe to retry, especially on a
branch that gets as many as 14 pushes a minute.

I'll assume you're familiar with
[Conventional Commits](https://www.conventionalcommits.org/) and the
[basics of semantic-release](https://semantic-release.gitbook.io/semantic-release).

> [!NOTE] Where the numbers come from
>
> The figures come from two production monorepos I work on. I've rounded
> some of them and simplified the scripts, using placeholder names. I
> asked Claude, an AI coding agent, to tally the results from our CI logs
> and run the examples against local bare Git repositories with
> semantic-release
> [20.1.1](https://github.com/semantic-release/semantic-release/tree/31d9bfe00a490d9c57ee5a309de635a4f5c28993)
> and
> [25.0.9](https://github.com/semantic-release/semantic-release/tree/8d905a56e80030c141a71a32c0c4cb870e90470a).

## Two releases, one notes ref

Take a repository with two packages, `modules/db` and `modules/queue`.
By _package_, I mean any directory we version independently, whether it
holds a Terraform module, a Helm chart, or a library. A push that changes
both packages starts two CI jobs, each running semantic-release in its
own package directory.

The two `.releaserc.json` files differ only in `tagFormat`. That gives
each package its own _tag series_, so `db` can go from `db-v1.0.0` to
`db-v1.1.0` while `queue` stays at `queue-v1.0.0`.

```json title="modules/db/.releaserc.json"
{
  "branches": ["main"],
  "tagFormat": "db-v${version}",
  "plugins": [
    ["@semantic-release/commit-analyzer", {
      "preset": "conventionalcommits"
    }],
    ["@semantic-release/release-notes-generator", {
      "preset": "conventionalcommits"
    }],
    ["@semantic-release/changelog", {
      "changelogFile": "CHANGELOG.md"
    }],
    "@semantic-release/github"
  ]
}
```

semantic-release records each version's release channel in a
[Git note](https://git-scm.com/docs/git-notes). Notes let you attach
text to a Git object without changing it. They live under `refs/notes/`,
and you push them separately from branches and tags.

Until version 23, both jobs wrote their notes to the same ref,
`refs/notes/semantic-release`. Both could push their tags successfully
and then race to update that ref. semantic-release
[pushes the tag, then the note](https://github.com/semantic-release/semantic-release/blob/31d9bfe00a490d9c57ee5a309de635a4f5c28993/index.js#L205-L215)
before asking the GitHub plugin to publish. If Git rejects the note,
the tag is already on the remote.

<figure class="concept-diagram" data-concept-diagram>
  <div class="diagram-exhibit" data-exhibit role="img"
       aria-label="The queue job pushes its tag, then its note, then publishes. The db job pushes its tag, but its note is rejected, so it never publishes.">
    <div class="diagram-exhibit-label">QUEUE JOB · ARRIVES FIRST</div>
    <div>
      <span>tag</span><i aria-hidden="true">→</i>
      <span>note</span><i aria-hidden="true">→</i>
      <span>publish</span>
    </div>
    <div class="diagram-exhibit-label diagram-exhibit-label-secondary">DB JOB · STOPS HERE</div>
    <div>
      <span>tag</span><i aria-hidden="true">→</i>
      <span>note rejected</span>
    </div>
  </div>
  <figcaption class="exhibit-caption">The second job stops after pushing its tag but before publishing the release.</figcaption>
</figure>

To reproduce the race, I cloned the repository twice and replaced the
GitHub plugin with one that writes to a local file. Then I started
semantic-release 20.1.1 in both clones at once.

```bash
(cd clone-db/modules/db && semantic-release --no-ci) &
(cd clone-queue/modules/queue && semantic-release --no-ci) &
wait
```

I ran this five times. Each time, one of the two jobs failed. Here's the
first error, with the path shortened, the lines wrapped, and the timestamps
and stack trace omitted.

```text
✘  An error occurred while running semantic-release: Error:
   Command failed with exit code 1:
   git push file:///tmp/race/remote.git refs/notes/semantic-release
remote: error: cannot lock ref 'refs/notes/semantic-release':
   reference already exists
 ! [remote rejected] refs/notes/semantic-release ->
   refs/notes/semantic-release (reference already exists)
```

As of semantic-release
[23.0.0](https://github.com/semantic-release/semantic-release/releases/tag/v23.0.0),
each tag gets its own notes ref. The two jobs now push to
`refs/notes/semantic-release-db-v1.0.0` and
`refs/notes/semantic-release-queue-v1.0.0`. When I repeated the test on
25.0.9, both jobs published in all five rounds.

## How a failed release went green

In production, our script gave semantic-release up to three attempts
in case of a transient failure. The loop looked much like this one.

```bash
for try in 1 2 3; do
  git restore --staged --worktree .
  git pull --quiet --rebase origin main
  semantic-release && exit 0
done
exit 1
```

Suppose `db` loses the race. On the second attempt, semantic-release
finds `db-v1.0.0` pointing at the very commit it's about to release.

```text
ℹ  Found git tag db-v1.0.0 associated with version 1.0.0 on branch main
ℹ  Found 0 commits since last release
ℹ  Analysis of 0 commits complete: no release
ℹ  There are no relevant changes, so no new version is released.
```

The count was right. The "last release" was the one we were still
trying to publish.

semantic-release exits with status `0`, and the loop ends. If Git already
tracks `CHANGELOG.md`, the `git restore` at the top of the loop has also
discarded the entry the first attempt wrote.

Would upgrading have made the loop safe? I tried it on 25.0.9 and made
the remote reject the first _tag_ push. The job still went green. Git
had created the tag locally before pushing it, and semantic-release
found it on the second attempt. This time, even the tag was missing from
the remote.

If the tag exists only in the checkout, we can delete it and try again.
Once it's public, someone needs to check which parts of the release are
missing.

**After a failure, retry only if you can confirm that no new tag
reached the remote.**

## A branch that never stands still

Sometimes we _wanted_ a second attempt and never got one.
Before analyzing the commits, semantic-release checks whether the local
branch is up to date. If someone had pushed to `main` since our last
`git pull`, the run ended here.

```text
ℹ  The local branch main is behind the remote one, therefore a new
   version won't be published.
```

The exit status was `0`, so our loop stopped. To tell a skipped release
from a run with nothing to publish, we started checking the log for
that message with `grep`.

In the busier of our two repositories, `main` gets about 3,100 pushes a
week, with peaks of 14 in a minute. Of the 47 release jobs we sampled,
32 were already behind on their first attempt. Four ran out of retries
and failed.

On the first attempt, 45 to 85 seconds went by between `git pull` and
the branch check. On subsequent attempts, it took about 5 seconds.

The difference was the Git history. `actions/checkout`
[fetches a single commit by default](https://github.com/actions/checkout#readme),
so the first time semantic-release ran, it had to fetch the rest. We
moved that work ahead of the first `git pull` by asking for the full
history up front.

```yaml
- uses: actions/checkout@v7
  with:
    fetch-depth: 0
```

The download takes just as long, but `git pull` now picks up any changes
that landed while we were fetching the history. Even on the first
attempt, `main` only has to stay put for a few seconds.

A burst of pushes can still leave us behind on several attempts in a row. We
now wait 10 seconds before the second attempt, 20 before the third, and so
on, up to six attempts in all.

## One queue per tag series

Suppose a second change to `db` lands while the first release is still
running. Both jobs might pick `db-v1.1.0` as the next version. And if
one job fails and finds a new `db` tag on the remote, how can it tell
which job pushed it?

We use a GitHub Actions
[concurrency group](https://docs.github.com/en/actions/how-tos/write-workflows/choose-when-workflows-run/control-workflow-concurrency)
for each package name. That lets `db` and `queue` run in parallel while
two releases of `db` take turns.

We had 13 pairs of directories where a Helm chart and its values shared
a package name. Grouping by directory would have let both jobs push to
the same tag series at once.

```yaml
release:
  strategy:
    fail-fast: false
    matrix: ${{ fromJson(needs.changes.outputs.matrix) }}
  concurrency:
    group: "release-${{ matrix.package }}"
    queue: max
```

By default, if one job in a matrix fails, GitHub Actions cancels the
others. Cancel `queue` just after it pushes its tag, and we're back where
we started. That's why the example also sets `fail-fast: false`.

> [!WARNING] A waiting release can be canceled
>
> By default, a concurrency group has room for just _one_ waiting job.
> A newer job takes its place, even with `cancel-in-progress: false`.
> If both jobs are for the same directory, the newer one picks up the
> skipped commits. If one job is for the chart and the other is for its
> values, the newer job misses the skipped commits.
>
> We lost 16 waiting jobs this way in about five weeks. I'd use
> `queue: max`, which GitHub documents as allowing up to 100 jobs to wait
> in each group. We haven't used that setting in production yet.

## Checking the remote before retrying

With only one `db` job running at a time, we know that any new `db` tag
on `origin` came from that job.

Our wrapper lists the package's tags on `origin` before the first
attempt. If semantic-release fails or reports that the branch is behind,
we fetch the list again. We retry only if the second list contains no
new tags.

For `db`, `series` is `db-v[0-9]*`. Requiring a digit after the `v` keeps
us from picking up tags for a package called `db-vault`.

```bash title="scripts/release.sh"
remote_tags() {
  git ls-remote --tags --refs origin "refs/tags/${series}" |
    sed 's|.*refs/tags/||' | sort
}

release() {
  local before after new log
  before=$(remote_tags) || return 1
  log=$(mktemp)

  for delay in 0 10 20 30 40 50; do
    sleep "${delay}"
    git restore --staged --worktree .
    git clean -fdq -- CHANGELOG.md
    git pull --quiet --rebase origin "${branch}"

    if semantic-release 2>&1 | tee "${log}" &&
      ! grep -q "The local branch ${branch} is behind" "${log}"; then
      return 0
    fi

    after=$(remote_tags) || return 3
    new=$(comm -13 <(echo "${before}") <(echo "${after}"))
    if [[ -n "${new}" ]]; then
      echo "${new} is published, but a later step failed" >&2
      return 2
    fi

    git tag --list "${series}" | sort |
      comm -23 - <(echo "${after}") | xargs -r git tag -d
  done
  return 1
}
```

Our first version compared local tags. A fresh CI checkout often had
none, so when semantic-release fetched the tags, every version we'd
ever released looked like one the job had just published.

The last pipeline cleans up after a failed tag push. It uses `git tag -d`
to delete _every_ tag in the series that exists only locally, so run this
in a disposable CI checkout.

| Code | What happened | Next step |
| --- | --- | --- |
| `0` | The run succeeded, or there was nothing to release. | Check for a changelog to push. |
| `1` | The initial lookup failed, or we ran out of attempts without seeing a new remote tag. | Safe to rerun the job. |
| `2` | A new tag reached the remote, and a later step failed. | Try to push the changelog, then fail the job. |
| `3` | We couldn't read the remote tags after a failure. | Stop and check whether the tag got through. |

## Landing the changelog

Suppose `db` and `queue` both pass the branch check. They each have a
`CHANGELOG.md` to commit, and as soon as one job pushes its commit to
`main`, the other is behind again.

The [`@semantic-release/git`](https://github.com/semantic-release/git)
plugin commits and pushes the changelog _before_ semantic-release creates
the tag. If Git rejects the push, the release stops there. We let
semantic-release write the changelog, then commit and push it in a
separate step. That way, we can retry the push on its own.

```bash title="scripts/release.sh"
push_changelog() {
  local tag
  tag=$(git tag --points-at HEAD --list "${series}")
  [[ -n "${tag}" ]] || return 0

  git add -- CHANGELOG.md || return 1
  git diff --cached --quiet && return 0
  git commit --quiet \
    -m "chore(release): ${tag} [skip ci]" || return 1

  for _ in {1..10}; do
    git push --quiet origin "HEAD:${branch}" && return 0
    sleep $((RANDOM % 5 + 1))
    git pull --quiet --rebase origin "${branch}" || return 1
  done
  return 1
}
```

If `queue` pushes first, `db` can rebase its commit on top of it. The two
jobs edit different files, so their changelog entries don't conflict.
The random delay staggers the retries when several jobs lose the race at
once.

In CI, we saw the error "Committer identity unknown" only when
another job had pushed first. A rebase rewrites the commit, so Git needs
the same committer name and email address it needs for `git commit`.
We set both once for the whole script.

```bash title="scripts/release.sh"
#!/usr/bin/env bash
set -euo pipefail

package=$1
series="${package}-v[0-9]*"
branch=main
cd "modules/${package}"

export GIT_AUTHOR_NAME=release-bot
export GIT_AUTHOR_EMAIL=bot@example.com
export GIT_COMMITTER_NAME=release-bot
export GIT_COMMITTER_EMAIL=bot@example.com

# ... remote_tags, release and push_changelog from above ...

status=0
release || status=$?
if [[ ${status} -eq 0 || ${status} -eq 2 ]]; then
  push_changelog || status=2
fi
exit "${status}"
```

Even when `release` returns `2`, we try to push the changelog. The tag is
public, so its changelog entry should be too. The job still fails with
status `2`. We use the same exit status if the changelog push itself fails.

## Counting only the package's commits

Giving `db` its own tags tells semantic-release how far back to look.
It still sees every commit since the last `db` tag, including changes to
`queue`. So the next time the `db` job runs, a fix to `queue` alone can
be enough to bump the version of `db`.

In a small repository, I'd start with
[semantic-release-monorepo](https://github.com/pmowrer/semantic-release-monorepo),
last released in February 2024. It filters commits by directory, running
[one `git diff-tree` per commit](https://github.com/pmowrer/semantic-release-monorepo/blob/a734b063bc4f325f6f70a8fbf0634d9bb02b9df5/src/git-utils.js#L21-L25).
That adds up when a package goes a long time between releases.

With `git rev-list`, we can ask Git for all the commits that touched a
directory in one go. We use that list to filter the commits we pass to
the commit analyzer and the release notes generator.

A dry run across all 99 packages used to take **about an hour and
23 minutes**. With the new filter, it took **just over three minutes**.

Before switching, we compared the two filters across 17,733 commits
and 119 directories. They picked exactly the same commits in every
directory. This simplified plugin uses the same filter we run in
production.

```js title="scripts/package-commits.mjs"
import { execFileSync } from "node:child_process";
import * as analyzer from "@semantic-release/commit-analyzer";
import * as notes from "@semantic-release/release-notes-generator";

const args = [
  "rev-list", "--no-merges", "--full-history", "HEAD", "--", ".",
];

function onlyPackage(context) {
  const { cwd, commits } = context;
  const options = { cwd, encoding: "utf8", maxBuffer: 2 ** 28 };
  const out = execFileSync("git", args, options);
  const hashes = new Set(out.split("\n"));
  return {
    ...context,
    commits: commits.filter(({ hash }) => hashes.has(hash)),
  };
}

export const analyzeCommits = (config, context) =>
  analyzer.analyzeCommits(config, onlyPackage(context));
export const generateNotes = (config, context) =>
  notes.generateNotes(config, onlyPackage(context));
```

We run semantic-release from the package directory, so the `.` at the
end of `args` means `modules/db` for the `db` job. `--full-history` keeps
commits from merged branches that Git might otherwise leave out.

Put the file where Node can resolve both plugin imports. Installing the
plugins at the root of the repository works for the layout above. A global
install alone won't do. In `.releaserc.json`, replace the two plugin
entries with a single entry for this file, keeping the same `preset`.

## What the runs show

I ran each setup four times against a local bare repository. In each
round, all the jobs started together with no Git identity configured
beforehand. The results were the same in all four rounds.

| Setup | Jobs per round | Published per round |
| --- | --- | --- |
| 20.1.1, simple loop | Both passed | 1 of 2 releases |
| 20.1.1, wrapper | 1 passed, 1 failed | 1 of 2 releases and both changelogs |
| 25.0.9, wrapper | All 4 passed | All 4 releases and changelogs |

On 20.1.1, the wrapper still lost one release per round, but it got both
changelogs onto `main` and told us which release had failed. On 25.0.9,
all 16 releases and their changelogs made it through.

I ran one more round on 25.0.9 with another process pushing to `main`
roughly once a second for half a minute. All four jobs fell behind on
their first two attempts. Once the pushes stopped, each job published on its
third attempt.

From late November through the end of December, we ran 879 release jobs
across the two production repositories. **All 762 tags those jobs created
had matching GitHub releases.** In the busier repository, 80% of jobs now
succeed on the first attempt, up from about a third. Ten jobs needed at
least four attempts and would have failed under the old limit of three.

CI reported three failures. Two jobs tried to create a tag that already
existed. The third hit a network timeout pushing its changelog. That
version's entry is still missing.

## How release-please avoids the problem

Google's [release-please](https://github.com/googleapis/release-please)
reads the same Conventional Commits. By default, it collects version
bumps and changelog entries for all packages in one pull request, the
_release PR_. Merging it puts both changelogs on `main` and starts one
job that publishes the packages in turn.

| Question | semantic-release | release-please |
| --- | --- | --- |
| When does a release happen? | On each push that warrants one | When the release PR is merged |
| How are the tag and GitHub release created? | A Git push followed by an API call | [One API call](https://github.com/googleapis/release-please/blob/709df69c70609f7125b44a868e6a0298f512f054/src/github-api.ts#L700-L716) by default |
| How does the next run know where to pick up? | It looks for the last tag | It checks the label on the release PR |

If the job publishes `queue` and then fails, the merged PR keeps its
`autorelease: pending` label until
[every release in it exists](https://github.com/googleapis/release-please/blob/709df69c70609f7125b44a868e6a0298f512f054/src/manifest.ts#L1287-L1349).
The next run skips `queue` and tries to publish `db`. While `db` is
still pending, release-please
[won't open a new PR](https://github.com/googleapis/release-please/blob/709df69c70609f7125b44a868e6a0298f512f054/src/manifest.ts#L956-L964),
so the next fix to `queue` has to wait too.

On a busy branch, I'd check `commit-search-depth`. The
[default of 500 commits](https://github.com/googleapis/release-please/blob/709df69c70609f7125b44a868e6a0298f512f054/docs/manifest-releaser.md)
covers about 22 hours in our busier repository, sometimes as little as 6
hours.
Older changes can drop out of the version calculation and changelog
with only a warning in the log. Raising the limit costs more API calls.

If releases can wait for review, I'd look at release-please first. I've
read its source and documentation, but I haven't run it at this scale.

## Limitations

When the wrapper exits with status `2`, check the GitHub release and the
changelog entry for that tag and add whatever's missing by hand. Rerunning
the job can give you a green check while leaving the release exactly as
you found it. And if the runner dies between pushing the tag and publishing
the release, the wrapper never gets a chance to report the failure.

The branch check depends on the exact wording of a log message. If
semantic-release changes "The local branch main is behind", the wrapper
will treat a skipped release as a success again. Check that string on
every upgrade. Version 26 is out, and I haven't tested it yet.

Two packages released from the same commit can leave two notes on that
commit, one for each tag. In that case, semantic-release
[fails to parse them](https://github.com/semantic-release/semantic-release/issues/4073)
and falls back to the default channel. In my tests, I released everything
from `main` to the default channel, so the fallback made no difference.
If you use prerelease branches or other channels, read that issue first.

Finally, retries only help if `main` occasionally stays put for the few
seconds between `git pull` and the branch check. If even those gaps
disappear, I'd look at batching releases with
[release-please](#how-release-please-avoids-the-problem) before adding a
seventh attempt.
