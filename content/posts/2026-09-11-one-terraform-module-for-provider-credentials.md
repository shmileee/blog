---
title: One Terraform module for provider credentials
description: Each stack names the credentials it needs, and a single data-only Terraform module looks up the corresponding secrets.
date: 2026-09-11 09:00:00
categories:
  - terraform
  - terramate
---

I have watched the same thing happen in several codebases. A provider needs a
token, so someone reads it from the secrets store using a data source and a
call to `jsondecode` next to the `provider` block. The next stack that needs
the same provider copies both. With a handful of stacks, that’s fine. With
dozens, maintaining those copies becomes a problem. Whenever you rename a
secret, rotate a key, or add a provider, you have to search through root
modules.

I put the lookup in a data-only Terraform module. Each stack names the
credentials it needs. Only the module needs to know where those secrets
live and how to read them, whether they’re in [AWS Secrets
Manager](https://docs.aws.amazon.com/secretsmanager/latest/userguide/intro.html),
Google Secret Manager, or Vault. Here’s how I built it.

> [!NOTE] Standalone
>
> You can call this plain Terraform module from any root module. I validated
> it with Terraform 1.15.8 in a scratch repository. The secret names are
> placeholders. In the
> [Terramate series](/blog/posts/structuring-a-terraform-monorepo-with-terramate/),
> I generate the call to this module, but the module itself has no Terramate
> dependency.

## What the copies look like

The [FireHydrant provider](https://registry.terraform.io/providers/firehydrant/firehydrant/latest/docs) needs an API key before it can do anything. Take a typical pre-Terramate setup with one root module per environment and the key stored in AWS Secrets Manager. Reading it takes an [`aws_secretsmanager_secret_version`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/data-sources/secretsmanager_secret_version) data source, a call to `jsondecode`, and a key lookup, all next to the provider block that uses the key.

```hcl title="app/oncall/production/providers.tf"
data "aws_secretsmanager_secret_version" "firehydrant" {
  secret_id = "infrastructure/firehydrant"
}

provider "firehydrant" {
  api_key = jsondecode(data.aws_secretsmanager_secret_version.firehydrant.secret_string)["api_key"]
}
```

Every stack that uses FireHydrant has its own copy of this code, and the
copies soon drift apart. One still uses the old name of a renamed secret and
fails on the next plan. Another reads a secret that still exists but holds a
credential that was replaced elsewhere. A third reads the right secret and
then asks for a key it doesn’t contain. Terraform reports
`This object does not have an attribute named` followed by a key name that
looks correct.

Two things make this worse than ordinary duplication. Secret names carry no
type information, so Terraform’s type checker can’t catch a typo in a name.
And the provider needs the credential at plan time, before any resource
exists. There’s no chance to fix it later in the run. I want to keep those
names in one place that every stack can use.

## A module that provisions nothing

The module has no `resource` blocks. It contains a registry of names, a filter, a data source, and one output. HashiCorp’s module composition guide calls this a [data-only module](https://developer.hashicorp.com/terraform/language/modules/develop/composition#data-only-modules). It creates nothing and hides the details of looking up an existing resource. Callers only need to know which name to ask for. The usual examples look up a network or a machine image. Here the module looks up a credential. It can only read data, so I can call it from any stack without changing the secret.

The module takes two inputs. One lists the names to fetch. The other lets
callers add entries to the registry.

```hcl title="modules/providers-credentials/main.tf"
variable "terraform_providers" {
  description = "Logical names to read; empty reads every known name."
  type        = list(string)
  default     = []
}

variable "custom_paths" {
  description = "Name-to-path entries merged over the built-in registry."
  type        = map(string)
  default     = {}
}
```

I define the registry as a local value so callers don’t have to supply
the paths themselves. The module merges `custom_paths` into the registry
and keeps only the requested entries.

```hcl
locals {
  secret_paths = {
    github      = "infrastructure/github-app"
    firehydrant = "infrastructure/firehydrant"
    slack       = "infrastructure/slack"
    postgresql  = "infrastructure/postgres/default"
  }

  merged_secret_paths = merge(local.secret_paths, var.custom_paths)

  requested_secrets = (
    length(var.terraform_providers) == 0
    ? local.merged_secret_paths
    : {
      for k, v in local.merged_secret_paths :
      k => v if contains(var.terraform_providers, k)
    }
  )
}
```

If both define the same name, `custom_paths` takes precedence. That lets
each instance use a different secret under the same logical name. A stack
that manages one Postgres cluster passes
`custom_paths = { postgresql = "infrastructure/postgres/cluster-a" }`
and still reads the secret as `postgresql`.

All that’s left is to read the secrets and return the result.

```hcl
data "aws_secretsmanager_secret_version" "providers" {
  for_each = local.requested_secrets

  secret_id = each.value
}

output "secrets" {
  description = "Secret data keyed by logical name."
  value       = {
    for k, v in data.aws_secretsmanager_secret_version.providers :
    k => jsondecode(v.secret_string)
  }
}
```

Each secret is a JSON document, so the module returns one map per requested
name. The module doesn’t hardcode any keys, so adding a field to a secret
requires no changes here. A consumer reads
`module.providers_credentials.secrets.firehydrant.api_key` directly.

## Validating the request

It’s worth catching an unknown name early. A
[`validation`](https://developer.hashicorp.com/terraform/language/block/variable)
block inside `variable "terraform_providers"` does that. Its condition
references `local.merged_secret_paths`. Terraform has allowed variable
validation rules to reference other parts of the module since version 1.9.

```hcl
validation {
  condition = alltrue([
    for name in var.terraform_providers :
    contains(keys(local.merged_secret_paths), name)
  ])
  error_message = "Unknown names. Known: ${join(", ", keys(local.merged_secret_paths))}."
}
```

Terraform 1.15.8 checks that rule when it generates the plan. A typo slips
past `terraform validate`, so the `validate` step succeeds, but the plan
fails with a list of valid names.

```text
terraform plan
# Error: Invalid value for variable
#
#   on providers.tf line 3, in module "providers_credentials":
#    3:   terraform_providers = ["github", "datadog"]
#
# Unknown names. Known: firehydrant, github, postgresql, slack.
```

For most callers, that message is the module’s documentation. That’s why
it lists the names in the registry along with the error.

## Swapping the store

Only the data source is specific to Secrets Manager. To read the same
credentials from
[Google Secret Manager](https://registry.terraform.io/providers/hashicorp/google/latest/docs/data-sources/secret_manager_secret_version),
change the provider requirement, the data source, one of its attributes,
and one argument in the output.

```hcl
data "google_secret_manager_secret_version" "providers" {
  for_each = local.requested_secrets

  secret = each.value
}

output "secrets" {
  description = "Secret data keyed by logical name."
  value       = {
    for k, v in data.google_secret_manager_secret_version.providers :
    k => jsondecode(v.secret_data)
  }
}
```

The registry now holds the secret names used by the new store. Callers
still request a name and read a key from the result, so their code stays
the same. The module returns a map per name regardless of how the store
encodes its secrets. If the store already returns structured data, you
can skip `jsondecode` altogether.

## Consuming it from a stack

In a plain Terraform stack, the module block replaces the data source,
and the provider reads its API key from the output.

```hcl title="app/oncall/production/providers.tf"
module "providers_credentials" {
  source              = "../../../modules/providers-credentials"
  terraform_providers = ["firehydrant"]
}

provider "firehydrant" {
  api_key = module.providers_credentials.secrets.firehydrant.api_key
}
```

The stack no longer contains the secret’s name in the store. If you rename the secret, you only need to change one line in the registry. The stack still has two handwritten blocks, one for the module and one for the provider. In a repository with a few hundred stacks, I’d automate those next. Terramate can generate both blocks from the providers a stack declares. [Generating Terraform providers with Terramate](/blog/posts/generating-terraform-providers-with-terramate/) shows how.

Secrets often live in a different account from the resources a stack manages.
In that case, the caller explicitly passes the provider that reads the secrets.
The argument `providers = { aws = aws.shared-services }` names an aliased AWS
provider the stack already declares. The module makes no assumptions about
which account holds the secrets.

## Limitations

Terraform stores secret values read through a `data` block in plain text
in the state file. That’s also true of the data source this module replaces.
The extra risk of centralizing lookups is that it’s easy to pull more secrets
into a stack than its state should hold.

Terraform reads secret values at plan time and saves them in the plan.
If you rotate a credential, generate a fresh plan before applying it.

Terraform 1.10 added a way around both problems. Terraform reads an [`ephemeral` block](https://developer.hashicorp.com/terraform/language/block/ephemeral) during both plan and apply without writing its value to either the plan or the state. The AWS provider offers an ephemeral version of [`aws_secretsmanager_secret_version`](https://registry.terraform.io/providers/hashicorp/aws/latest/docs/ephemeral-resources/secretsmanager_secret_version). To switch the module over, use `ephemeral` in place of `data` and set `ephemeral = true` on the output. There’s one condition. Every consumer of the output has to be a provider configuration, a write-only argument, or another ephemeral value. Provider credentials fit that requirement, so this is the change I’d try first.

The identity running a stack needs read access to every secret the stack
requests. By default, the module reads the entire registry, so omitting
`terraform_providers` requests all the secrets. Pass the list.

The registry is a local value in one module, so adding a name means
editing a shared file. That’s the point of the pattern. It also means that
many plans depend on this module. In the production repository this example
comes from, more than half the stacks call it. Keep that in mind when
changing it.

## Where this goes next

Each stack still needs a module block, and its list of credential names depends on which providers the stack declares. In the [Terramate series](/blog/posts/structuring-a-terraform-monorepo-with-terramate/), a generator builds that list and writes the module block, the provider blocks, and their version constraints. I walk through the code in [Generating Terraform providers with Terramate](/blog/posts/generating-terraform-providers-with-terramate/).
