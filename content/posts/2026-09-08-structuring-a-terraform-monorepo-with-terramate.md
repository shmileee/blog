---
title: Structuring a Terraform monorepo with Terramate
description: In this Terramate monorepo, a stack’s directory path determines its account, region, and environment.
date: 2026-09-08 09:00:00
categories:
  - terraform
  - terramate
---

Adding a Terraform stack should take one command and no copied files. The
layout below makes that possible. A stack’s directory tells Terramate which
account, region, and environment the stack belongs to. Terramate generates
everything you’d otherwise copy from a neighboring stack.

> [!NOTE] Series and versions
>
> This is the first post in a series on Terraform and
> [Terramate](https://terramate.io/docs/cli/). I ran the examples with
> Terramate 0.17.3 and Terraform 1.15.8 in a scratch repository. The account
> names and profiles are placeholders.

## The layout problem

A typical multi-account Terraform setup has a directory for each environment.
The `development/`, `staging/`, and `production/` directories each contain a
copy of `backend.tf`, `providers.tf`, and `main.tf`. That works fine for
three environments in one account.

Once you have dozens of accounts, three things go wrong. First, every shared
change means editing N files, so the AWS provider version and backend settings
can drift out of sync across environments. Second, the differences that matter,
usually a handful of variables, get buried in a diff of otherwise identical
files. Third, each copy hardcodes the values that determine where Terraform
will apply changes. Copying and pasting the wrong account ID, AWS profile, or
state bucket can point a stack at production.

A fourth problem is knowing what to run. Running `terraform plan` across a few
hundred root modules is not free, so continuous integration needs to know
which ones a pull request can affect. With copied files, CI has to rely on
whatever `git diff --name-only` happens to return. A change to a shared input
can go unnoticed.

I want the directory structure to tell me what’s specific to each stack
and a tool to generate everything the stacks share.

## What Terramate adds

Terramate is a thin layer over an ordinary Terraform repository. It does not
replace Terraform or wrap its state. The whole layout rests on four ideas.

A **stack** is one root module and its directory, marked by a `stack.tm.hcl`
file. Terramate lists stacks, runs Terraform in them, and works out which of
them a change affects.

**Globals** are values declared in a `.tm.hcl` file for a directory and
everything below it. A value declared at the account level is visible in every
stack in that account. A value declared at the region level is visible in
every stack in that region. A stack inherits its configuration from its
location in the tree.

**Code generation** turns those values into Terraform. A `generate_hcl` block
acts as a template. It reads globals and stack metadata and writes one `.tf`
file to each stack below it. I commit the output alongside the handwritten
code, so `terraform plan` sees an ordinary root module.

**Imports** let you reuse those definitions. You write a generator or a
shared declaration once in a file under `stacks/imports/`. An `import` block
then pulls it into a directory. Changing the backend template or the AWS
provider defaults takes one edit in one file. Every subtree that imports the
file picks up the change the next time you run `terramate generate`.

Here’s how those four ideas fit into a directory tree.

## Three directories that matter

All the Terraform code goes in one of three places, each with a simple rule.

| Directory | Holds | Rule |
| --- | --- | --- |
| `stacks/` | every root module Terramate manages | one stack is one directory containing `stack.tm.hcl` |
| `modules/` | reusable modules the stacks call | referenced by relative path from inside the repository |
| `stacks/imports/` | shared `*.tm.hcl` fragments | the only place a `generate_hcl` block lives |

Modules stay in the same repository, and stacks call them by relative path.
One reason is change detection, which I’ll come back to later.

## Path as identity

Everything below a directory inherits the globals declared there, so a
file’s location determines the scope of its declarations.

```text
stacks/
├── imports/                          shared imports
│   ├── 000_terraform.tm.hcl          the S3 backend
│   ├── 001_providers.tm.hcl          the providers generator
│   └── aws/provider.tm.hcl           the aws provider declaration
├── aws/
│   ├── aws.tm.hcl                    imports the generators
│   └── acme-development/
│       ├── account.tm.hcl            account id, profile, environment
│       ├── eu-west-1/
│       │   ├── region.tm.hcl         region name
│       │   └── acm/                  a stack
│       └── us-east-1/
│           └── region.tm.hcl
└── saas/                             stacks without an AWS account
```

`aws.tm.hcl` imports both generators into the subtree, so each stack below it gets a backend file and a providers file. I’ll show the backend generator here. I cover the other one in [Generating Terraform providers with Terramate](/blog/posts/generating-terraform-providers-with-terramate/).

```hcl title="stacks/aws/aws.tm.hcl"
import {
  source = "/stacks/imports/000_terraform.tm.hcl"
}

import {
  source = "/stacks/imports/001_providers.tm.hcl"
}
```

Two files between the generators and the stack define the values the stack
inherits. The account directory declares the values shared by every stack
in that account.

```hcl title="stacks/aws/acme-development/account.tm.hcl"
globals {
  environment        = "development"
  account_name       = "acme-development"
  account_id         = "111111111111"
  aws_config_profile = "acme-development"
}
```

The region directory sets the region and imports the AWS provider
declaration that depends on it. The providers post shows that declaration.

```hcl title="stacks/aws/acme-development/eu-west-1/region.tm.hcl"
globals {
  region_name = "eu-west-1"
}

import {
  source = "/stacks/imports/aws/provider.tm.hcl"
}
```

The generators read those globals. The backend generator is the smaller of
the two. The bucket belongs to the account, and the key uses the stack ID
that `terramate create` assigns.

```hcl title="stacks/imports/000_terraform.tm.hcl"
generate_hcl "000_terramate_generated_terraform.tf" {
  content {
    terraform {
      backend "s3" {
        bucket       = "tf-state-euw1-${global.account_id}"
        key          = "terraform/stacks/by-id/${terramate.stack.id}/terraform.tfstate"
        region       = "eu-west-1"
        use_lockfile = true
      }
    }
  }
}
```

> [!NOTE] Where state lives is a choice
>
> Many teams keep all Terraform state in one dedicated account and bucket
> and use cross-account IAM roles to access it. That puts access control,
> versioning, and backups in one place. Others keep a state bucket in each
> account, alongside the resources the state describes. This series uses one
> bucket per account, named for the account’s home region and ID. That keeps
> the examples short because they don’t need a cross-account role. To change
> that choice, you only need to edit the generator above.

A stack three levels down declares none of this. To move it to another
region, run `git mv` and regenerate the files.

```bash
git mv stacks/aws/acme-development/eu-west-1/acm \
       stacks/aws/acme-development/us-east-1/acm
terramate generate
# [~] 001_terramate_generated_providers.tf

grep region stacks/aws/acme-development/us-east-1/acm/001*.tf
#   region  = "us-east-1"
```

> [!NOTE] Reading the transcript
>
> Terramate marks a file it rewrote with `[~]`, a file it created with
> `[+]`, and a file it removed with `[-]`.

The provider region follows the new path without any manual edits in the
stack directory. The backend file didn’t change at all. The account determines
the bucket, and the stack determines the key. Neither changed, so the state
object stayed put.

Moving a stack between accounts changes the bucket. Copy the state object to the new bucket under the same key before running the first plan. I cover that copy and the checks that go with it in [Migrating Terraform stacks to Terramate with an agent](/blog/posts/migrating-terraform-stacks-to-terramate-with-an-agent/), later in this series.

## Stack anatomy

A stack directory contains a marker file, generated files, and the
Terraform code you write by hand.

```text
stacks/aws/acme-development/eu-west-1/dns/
├── stack.tm.hcl                          the marker
├── 000_terramate_generated_terraform.tf  backend, from imports
├── 001_terramate_generated_providers.tf  providers, from imports
└── main.tf                               module calls, hand written
```

The marker is a `stack` block with a name, a description, and an identifier.

```hcl title="stacks/aws/acme-development/eu-west-1/dns/stack.tm.hcl"
stack {
  name        = "dns"
  description = "Route 53 zone and records for the public API"
  id          = "a55dd02a-628e-4dc6-89a7-2fb83537a9c2"
}
```

`terramate create` writes the marker, identifier included.

```bash
cd stacks/aws/acme-development/eu-west-1
terramate create dns
# Created stack /stacks/aws/acme-development/eu-west-1/dns

ls -1 dns
# 000_terramate_generated_terraform.tf
# 001_terramate_generated_providers.tf
# stack.tm.hcl
```

`terramate create` also runs code generation, so a new stack already has
backend and provider files generated from the imports above it. I regenerate
these files from the `*.tm.hcl` sources and commit the output without editing
it by hand. That way, `terraform plan` works from a plain checkout. CI runs
`terramate generate --detailed-exit-code` so the check fails if the branch’s
committed output is stale.

> [!IMPORTANT] File numbering
>
> Numeric prefixes keep the files in a predictable order and tell me where
> each one came from. I use the following numbering scheme as a personal
> convention. Terramate doesn’t require it.
>
> - `000` — the backend, from `stacks/imports/`.
> - `001`–`099` — provider configuration and other shared imports, also from
>   `stacks/imports/`.
> - `100` and up — files generated for just one subtree. In a later post,
>   I’ll generate team files from `stacks/teams/`.

The only file I write by hand is `main.tf`. It’s plain Terraform that calls
modules by relative path. The `acm` stack calls just one module. Its path
goes up five levels to the repository root and back down into `modules/`.

```hcl title="stacks/aws/acme-development/eu-west-1/acm/main.tf"
module "certificate" {
  source      = "../../../../../modules/acm-certificate"
  domain_name = "api.example.com"
}
```

In the production repository where this layout was first tested, about
fifteen generator files totaling some two thousand lines produce close to
two thousand Terraform files. That’s tens of thousands of generated lines
across roughly five hundred stacks. Because the code is generated, nobody
reviews it line by line.

## Change detection follows module calls

That relative path is also what lets change detection follow module calls.
Terramate compares the branch with the default branch, parses the `module`
blocks in each stack’s `*.tf` files, and follows local sources. Even if a
commit changes only a module, Terramate marks its callers as changed.

```bash
git switch -c feat/change-validation-method
# edit modules/acm-certificate/main.tf, nothing else

terramate list --changed
# stacks/aws/acme-development/eu-west-1/acm
```

Terramate skips a module reference that resolves outside the project root
and prints a warning. It can’t compare versions of a module pulled from a
registry at all. To keep CI from planning the wrong set of stacks, I keep
the code they depend on inside the repository.

## Limitations

The nesting that makes the path meaningful also makes the tree hard to read. A
stack lives five or six levels down, and the only practical way to see what
exists is `terramate list` or a fuzzy finder over its output.

Change detection looks inside the stack directory. Editing a shared import
marks a stack as changed only if regenerating its files changes the output.
Edit a comment in an import and regenerate the files, and
`terramate list --changed` still returns an empty list. That keeps the pipeline
quiet until a generated file changes.

The layout assumes a stack belongs to one account and one region. A stack that
spans two accounts needs a home directory, which also determines its state
bucket. The tree itself doesn’t enforce this convention.

Finally, the layout shows where to end up. To get there from a flat
repository, migrate one stack at a time and keep the old tree alongside
the new one for as long as it takes.

## What’s next?

The generators are where the layout pays off. [Generating Terraform providers with Terramate](/blog/posts/generating-terraform-providers-with-terramate/) walks through the generator that renders each stack’s provider blocks. For the credentials those blocks reference, see [One Terraform module for provider credentials](/blog/posts/one-terraform-module-for-provider-credentials/). You can use that module even if you don’t use Terramate.
