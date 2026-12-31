---
title: Generating Terraform for teams from one JSON file
description: "Teams describe their Slack channel, GitHub teams, and on-call rotation in a single JSON file. Terramate generates the Terraform configuration."
date: 2026-09-18 09:00:00
categories:
  - terraform
  - terramate
---

Adding a team takes a directory, a JSON file, and a pull request. The file
describes the team’s Slack channel, GitHub teams, and on-call rotation. A
generator writes the Terraform so nobody has to copy it from the team next
door.

> [!NOTE] Series and versions
>
> Third post in a series on Terraform and Terramate, after
> [Generating Terraform providers with Terramate](/blog/posts/generating-terraform-providers-with-terramate/).
> Terramate 0.17.3, Terraform 1.15.8, and
> [check-jsonschema](https://github.com/python-jsonschema/check-jsonschema) 0.38.
> Team names are placeholders.

## Why a team is infrastructure

A team exists in more places than the org chart. It has a GitHub team with
repository permissions, a Slack channel, and an on-call schedule with an
escalation policy. Each lives in a different system with its own admin
console. If you set everything up by hand, the result is only as consistent
as the person doing the clicking.

Declaring teams as code gives them what infrastructure already has. One
declaration produces the same footprint in every system. Every change is a
reviewed pull request. A channel renamed by hand shows up as drift in the next
plan. Removing a team is the reverse of creating one. A team needs to specify
only which GitHub teams and Slack channel it uses and which hours its
rotation covers. Everything else is policy, written once for all teams and
applied through Terramate’s [code
generation](https://terramate.io/docs/cli/code-generation/).

## The team descriptor

In [the layout from the first
post](/blog/posts/structuring-a-terraform-monorepo-with-terramate/), a stack
is a directory under `stacks/` marked by a `stack.tm.hcl` file, and it
inherits globals from the directories above it. Teams get a subtree of their
own, `stacks/teams/<team>`, beside the account and region tree rather than
inside it, because a team does not belong to one AWS account:

```text
stacks/teams/
├── teams.tm.hcl              parses team.json, holds the generators
├── team.schema.json          what a descriptor may contain
├── team-platform/            one stack per team
│   ├── stack.tm.hcl          the marker, from terramate create
│   └── team.json             the descriptor, hand written
├── team-payments/
├── team-search/
├── team-mobile/
└── team-data/
```

The directory name is the team’s identity, and the descriptor is the only file
a person writes:

```json title="stacks/teams/team-platform/team.json"
{
  "team_name_readable": "Platform",
  "github": {
    "teams": [
      { "type": "default" },
      { "type": "frontend", "description": "Frontend engineers" }
    ]
  },
  "slack": {
    "channel": "team-platform",
    "topic": "Platform team, public"
  },
  "oncall": {
    "schedules": [
      {
        "timezone": "Europe/Warsaw",
        "daily_start_time": "09:00:00",
        "daily_end_time": "17:00:00"
      }
    ]
  }
}
```

Nothing here names a Terraform module, a provider, or a resource. The keys
identify platforms, and the values supply the two or three facts each
platform needs. All the defaults live in the generator.

A [JSON Schema](https://json-schema.org/) check runs in a pre-commit hook and
in continuous integration. I’ve omitted the three platform definitions, which
take up most of the file. The key detail is that `additionalProperties` is
set to false at every level, so a misspelled key triggers an error.

```json title="stacks/teams/team.schema.json"
{
  "$schema": "https://json-schema.org/draft-07/schema#",
  "type": "object",
  "additionalProperties": false,
  "required": ["team_name_readable"],
  "properties": {
    "team_name_readable": { "type": "string" },
    "github": { "$ref": "#/definitions/github" },
    "slack": { "$ref": "#/definitions/slack" },
    "oncall": { "$ref": "#/definitions/oncall" }
  }
}
```

Misspell `type` inside `github.teams` and the check fails:

```text
check-jsonschema --schemafile stacks/teams/team.schema.json \
  stacks/teams/*/team.json
# Schema validation errors were encountered.
#   stacks/teams/team-platform/team.json::$.github.teams[1]:
#     'type' is a required property
```

## Parsing it with Terramate

A single `teams.tm.hcl` file at the root of `stacks/teams` applies to every
team directory below it. Two globals do the parsing.

```hcl title="stacks/teams/teams.tm.hcl"
globals {
  team_name   = terramate.stack.path.basename
  team_config = tm_jsondecode(tm_file("team.json"))
}
```

Globals are evaluated per stack, so this one file yields a different
`team_config` in every team directory, read from that directory’s own
descriptor. The directory name doubles as the team’s name, which is why the
descriptor never repeats it.

## One generated file per platform

Each platform gets its own `generate_hcl` block in the same file. The block
runs only if the descriptor mentions that platform. As in the provider
generator, Terramate runs Terraform functions prefixed with `tm_` at
generation time.

```hcl title="stacks/teams/teams.tm.hcl"
generate_hcl "100_terramate_generated_github_teams.tf" {
  condition = tm_can(global.team_config.github)

  lets {
    github_teams = {
      for team in tm_try(global.team_config.github.teams, []) :
      "github_team_${team.type}" => {
        # path from the stack back up to the repository root
        source = "${terramate.stack.path.to_root}/modules/github-team"

        team_name        = global.team_name
        team_type        = team.type
        team_description = tm_try(team.description, "Managed with Terraform")
      }
    }
  }

  content {
    tm_dynamic "module" {
      for_each   = let.github_teams
      iterator   = team
      labels     = [team.key]
      attributes = team.value
    }
  }
}
```

A block whose condition is false produces no file, so a team’s generated files
mirror its descriptor’s top-level keys:

<figure class="concept-diagram wide" data-concept-diagram>
  <div class="diagram-exhibit" data-exhibit>
    <svg viewBox="0 0 640 240" role="img" aria-label="A team.json descriptor enters teams.tm.hcl, which holds three generate_hcl blocks, one each for github, slack, and oncall. Each block runs only if the descriptor names its platform. The possible output files are 100_terramate_generated_github_teams.tf with one module per GitHub team, 101_terramate_generated_slack.tf with one Slack module, and 102_terramate_generated_oncall.tf with one module per schedule.">
      <defs>
        <marker id="team-arrow" viewBox="0 0 10 10" refX="9" refY="5" markerWidth="6" markerHeight="6" orient="auto">
          <path d="M0 0 L10 5 L0 10 z" fill="var(--color-border)" />
        </marker>
      </defs>
      <rect x="8" y="120" width="128" height="56" rx="6" fill="var(--color-accent-surface)" stroke="var(--color-accent-border)" />
      <text x="20" y="142" font-family="var(--font-mono)" font-size="12" fill="var(--color-accent)">team.json</text>
      <text x="20" y="160" font-family="var(--font-mono)" font-size="11" fill="var(--color-text-muted)">the descriptor</text>
      <path d="M136 148 H 158" stroke="var(--color-border)" fill="none" marker-end="url(#team-arrow)" />
      <rect x="160" y="8" width="136" height="224" rx="6" fill="var(--color-surface)" stroke="var(--color-border)" />
      <text x="228" y="30" text-anchor="middle" font-family="var(--font-mono)" font-size="12" fill="var(--color-text)">teams.tm.hcl</text>
      <text x="228" y="46" text-anchor="middle" font-family="var(--font-mono)" font-size="11" fill="var(--color-text-muted)">generate_hcl × 3</text>
      <rect x="174" y="72" width="108" height="28" rx="4" fill="var(--color-accent-surface)" stroke="var(--color-accent-border)" />
      <text x="228" y="91" text-anchor="middle" font-family="var(--font-mono)" font-size="12" fill="var(--color-accent)">if github</text>
      <rect x="174" y="132" width="108" height="28" rx="4" fill="var(--color-accent-surface)" stroke="var(--color-accent-border)" />
      <text x="228" y="151" text-anchor="middle" font-family="var(--font-mono)" font-size="12" fill="var(--color-accent)">if slack</text>
      <rect x="174" y="192" width="108" height="28" rx="4" fill="var(--color-accent-surface)" stroke="var(--color-accent-border)" />
      <text x="228" y="211" text-anchor="middle" font-family="var(--font-mono)" font-size="12" fill="var(--color-accent)">if oncall</text>
      <path d="M282 86 H 318" stroke="var(--color-border)" fill="none" marker-end="url(#team-arrow)" />
      <path d="M282 146 H 318" stroke="var(--color-border)" fill="none" marker-end="url(#team-arrow)" />
      <path d="M282 206 H 318" stroke="var(--color-border)" fill="none" marker-end="url(#team-arrow)" />
      <rect x="320" y="64" width="312" height="44" rx="6" fill="var(--color-surface)" stroke="var(--color-border)" />
      <text x="332" y="83" font-family="var(--font-mono)" font-size="12" fill="var(--color-text)">100_terramate_generated_github_teams.tf</text>
      <text x="332" y="99" font-family="var(--font-mono)" font-size="11" fill="var(--color-text-muted)">one module per GitHub team</text>
      <rect x="320" y="124" width="312" height="44" rx="6" fill="var(--color-surface)" stroke="var(--color-border)" />
      <text x="332" y="143" font-family="var(--font-mono)" font-size="12" fill="var(--color-text)">101_terramate_generated_slack.tf</text>
      <text x="332" y="159" font-family="var(--font-mono)" font-size="11" fill="var(--color-text-muted)">one Slack module</text>
      <rect x="320" y="184" width="312" height="44" rx="6" fill="var(--color-surface)" stroke="var(--color-border)" />
      <text x="332" y="203" font-family="var(--font-mono)" font-size="12" fill="var(--color-text)">102_terramate_generated_oncall.tf</text>
      <text x="332" y="219" font-family="var(--font-mono)" font-size="11" fill="var(--color-text-muted)">one module per schedule</text>
    </svg>
  </div>
  <figcaption class="exhibit-caption">The generator writes one Terraform file for each platform the descriptor names.</figcaption>
</figure>

`team-platform` declares three platforms, so it gets three platform files.
`team-payments` hasn’t declared any yet, so it gets only the two files every
stack inherits from the shared imports.

```text
terramate generate
# - /stacks/teams/team-payments
#     [+] 000_terramate_generated_terraform.tf
#     [+] 001_terramate_generated_providers.tf
#
# - /stacks/teams/team-platform
#     [+] 000_terramate_generated_terraform.tf
#     [+] 001_terramate_generated_providers.tf
#     [+] 100_terramate_generated_github_teams.tf
#     [+] 101_terramate_generated_slack.tf
#     [+] 102_terramate_generated_oncall.tf
#
# ... team-search, team-mobile, team-data ...
```

Files `000` and `001` come from the shared imports in
[part one](/blog/posts/structuring-a-terraform-monorepo-with-terramate/) and
[part two](/blog/posts/generating-terraform-providers-with-terramate/). The
`100` file is the team’s own: one module call per entry in the descriptor’s
`github.teams` array, keyed by type:

```hcl title="stacks/teams/team-platform/100_terramate_generated_github_teams.tf"
// TERRAMATE: GENERATED AUTOMATICALLY DO NOT EDIT

module "github_team_default" {
  source           = "../../../modules/github-team"
  team_description = "Managed with Terraform"
  team_name        = "team-platform"
  team_type        = "default"
}
module "github_team_frontend" {
  source           = "../../../modules/github-team"
  team_description = "Frontend engineers"
  team_name        = "team-platform"
  team_type        = "frontend"
}
```

## Onboarding and teardown

Adding a team takes four steps. Only one requires a decision.

```bash
mkdir stacks/teams/team-search
# write stacks/teams/team-search/team.json
terramate create stacks/teams/team-search
git add stacks/teams/team-search && git commit
```

`terramate create` writes the `stack.tm.hcl` marker with the stack ID and
runs the generator. The pull request contains the descriptor and every file
derived from it. A reviewer reads the JSON. If the HCL beside it doesn’t
match the policy, the generator has a bug.

In the production repository, a few dozen descriptors add up to about a
thousand lines of JSON. The generator is under three hundred lines long.
Together, they save us from writing and reviewing several thousand lines
of Terraform.

Teardown runs the same machinery backward. The real schema wraps the object
shown earlier in a `oneOf` whose other branch accepts an empty object and
nothing else:

```json title="stacks/teams/team.schema.json"
{
  "$schema": "https://json-schema.org/draft-07/schema#",
  "oneOf": [
    {
      "type": "object",
      "properties": {},
      "additionalProperties": false
    },
    { "$ref": "#/definitions/team" }
  ]
}
```

So a team is torn down by emptying its descriptor, which removes every
conditional file:

```text
echo '{}' > stacks/teams/team-platform/team.json
terramate generate
# - /stacks/teams/team-platform
#     [-] 100_terramate_generated_github_teams.tf
#     [-] 101_terramate_generated_slack.tf
#     [-] 102_terramate_generated_oncall.tf
```

With the module calls gone from the configuration, the next plan shows
exactly which resources Terraform will destroy. Anyone can review that diff
before the apply.

## Limitations

Deleting a key tells Terraform to destroy the corresponding resources. That’s
intentional, but it puts you one keystroke away from removing a channel a
team still uses. The schema and the review are the only guardrails.

The descriptor can express only what the generator already understands.
Supporting a new platform or a field the modules don’t yet accept requires
the platform team to change both `teams.tm.hcl` and a module. Self-service
ends at the schema.

Accepting `{}` makes error messages less helpful. A `oneOf` makes the validator report the
branch it judged closest. For a descriptor with one typo, that is the
empty-object branch, so the message blames every top-level key instead of the
misspelled one. Moving the empty case out of the schema and into the
pre-commit hook fixes that.

JSON has no comments, so the reason behind an unusual value lives in the commit
message. The schema’s `description` fields are the only documentation next to
the file.

A generator change rewrites every team’s files, so a policy change lands as one
commit touching every team directory.

## What’s next?

The next post in the series is about doing this at scale. [Migrating Terraform stacks to Terramate with an agent](/blog/posts/migrating-terraform-stacks-to-terramate-with-an-agent/) shows how to move a few hundred flat Terraform directories into the layout the first three posts describe. It walks through the migration one stack at a time and explains how a strict plan check made it possible to hand the work to an agent.
