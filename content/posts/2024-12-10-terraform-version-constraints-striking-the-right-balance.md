---
title: "Terraform provider constraints: modules, stacks, and the lock file"
description: Modules declare the minimum provider version they were tested with, stacks pin the major version, and the lock file records what actually runs.
date: 2024-12-10 09:00:00
categories:
  - terraform
---

Two constraints and one file decide which provider version a Terraform run
uses. A reusable module declares the oldest version it was tested with. The
root module, or stack, pins the major version. Then `.terraform.lock.hcl`
records the exact version that Terraform picked within those constraints,
so tomorrow’s plan uses the same version as today’s. The two constraints
set the policy. The lock file makes it safe to follow. That’s the part most
explanations of `~>` leave out.

> [!NOTE] Versions
>
> These examples use Terraform 1.9 as of December 2024. The behavior described
> here hasn’t changed in later versions. The provider versions are examples.

## Modules: the minimum that works

A module does not choose the version. The root module that calls it does. A
module states only the oldest version it has been tested against, so that any
root module on a newer version can call it:

```hcl title="modules/acm-certificate/versions.tf"
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = ">= 5.0"
    }
  }
}
```

A stricter constraint like `~> 5.0` prevents every root module that uses this
module from upgrading to the next major version until someone changes the
constraint. In a repository with many modules, that’s the upgrade nobody can
schedule.

## Stacks: the major version

The root module pins the major version with the `~>` operator. `~> 5` means
`>= 5, < 6`: any `5.x`, never `6.0`, which is where breaking changes are
allowed:

```hcl title="stacks/aws/acme-production/eu-west-1/acm/versions.tf"
terraform {
  required_providers {
    aws = {
      source  = "hashicorp/aws"
      version = "~> 5"
    }
    kubernetes = {
      source  = "hashicorp/kubernetes"
      version = "~> 2"
    }
  }
}
```

Terraform combines every constraint that applies to a provider. The stack’s
`~> 5` and the module’s `>= 5.0` combine to `>= 5.0, < 6`. Renovate and
Dependabot read the same operator and propose updates within that range. When
`6.0` comes out, the proposed upgrade shows up in a pull request to change
the constraint. That keeps it from surprising you in a plan.

## The lock file decides what runs

A constraint is a range, and a range is not a version. `terraform init`
picks the newest release inside the range *once* and writes it, with its
checksums, to `.terraform.lock.hcl`:

```hcl title=".terraform.lock.hcl"
provider "registry.terraform.io/hashicorp/aws" {
  version     = "5.82.2"
  constraints = ">= 5.0, ~> 5"
  hashes = [
    "h1:...",
    # ...
  ]
}
```

Every later `init` uses `5.82.2` until something changes the lock file. With
`~> 5`, Terraform still uses the 5.x release recorded in the lock file
even if a newer 5.x release is available. To move to the latest compatible
5.x release, run `terraform init -upgrade`. You don’t need to edit any HCL.
Commit the lock file.
Otherwise, two machines running `init` a week apart can pick different
versions and produce different plans even though the code hasn’t changed.
With the lock file in Git, a provider update is a visible change to one file,
and Renovate can make that change on its own.

## Providers that break in minor versions

Some providers, especially community-maintained ones, ship breaking changes
in minor or patch releases. For those, use a tighter constraint like `~> 5.2.1`
(`>= 5.2.1, < 5.3`) or pin the exact version with `= 5.2.1`. The lock file
already keeps the installed version stable. The tighter constraint also
prevents `-upgrade` from going beyond the range you’ve tested.

## Limitations

The constraints can rule out every version. If a module raises its minimum
to `>= 6.0` while the stack still pins `~> 5`, `init` fails with an error
that names both constraints. Update the stack’s constraint first, then
update the lock file and rerun the plan.

Pinning the major version still leaves room for changes in behavior.
Providers deprecate arguments and change defaults within a major version,
and `~> 5` lets those changes in on the next `-upgrade`. With the lock
file, you choose when that happens.

The lock file records hashes for each platform. If you create it on macOS
and use it in Linux CI, run `terraform providers lock -platform=linux_amd64`
once. Otherwise, `init` in CI reports a checksum it cannot verify.

## What’s next?

In a monorepo with many stacks, the same constraint appears in every
`versions.tf`. It’s easy for those copies to drift apart.
[Generating Terraform providers with Terramate](/blog/posts/generating-terraform-providers-with-terramate/)
shows how to declare the constraint once and generate each stack’s copy.
