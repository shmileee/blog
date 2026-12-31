---
title: Access AWS from CI/CD with OIDC federation
description: "Use Terraform to let GitHub Actions and CircleCI assume an IAM role with a short-lived token and set trust conditions to control who gets access."
date: 2024-12-28 15:00:00
categories:
  - aws
  - terraform
  - cicd
---

A pipeline that deploys to AWS needs credentials. The usual answer used to be
an IAM user’s access key stored in the CI system’s secrets. The key never
expires. Anyone with access to the secrets can copy it, and rotating it is a
project in itself. With OpenID Connect, the CI system signs a token that
identifies the repository running the job. AWS checks the signature and
hands out credentials that expire in an hour. I’ll show the Terraform
configuration for GitHub Actions and CircleCI and the trust policy conditions
that decide who gets in.

> [!NOTE] Versions and placeholders
>
> These examples use the Terraform AWS provider 5.x,
> `aws-actions/configure-aws-credentials@v4`, and the `circleci/aws-cli@5.1.2`
> orb as of December 2024. The account ID `111111111111`, `example-bucket`,
> `<my-org/my-repo>`, and the CircleCI organization ID
> `123e4567-e89b-12d3-a456-426614174000` are placeholders.

## How the trust works

Three parties are involved. The CI provider issues a signed JSON Web Token for
every job. The token carries an issuer (`iss`), an audience (`aud`), and a
subject (`sub`) that identifies what’s running. AWS has one *OIDC identity
provider* per issuer and fetches the issuer’s public keys. An IAM role’s
trust policy names that provider and sets conditions on the claims. A job
whose token meets those conditions can call `sts:AssumeRoleWithWebIdentity`
to get credentials for the role. They’re valid for an hour by default.
There’s no long-lived access key to store. The trust policy conditions
determine who can assume the role.

Here are the claims a GitHub Actions job presents.

| Claim | Value |
| --- | --- |
| `iss` | `https://token.actions.githubusercontent.com` |
| `aud` | `sts.amazonaws.com` |
| `sub` | `repo:<org>/<repo>:ref:refs/heads/main` |

A CircleCI job presents a different set of values.

| Claim | Value |
| --- | --- |
| `iss` | `https://oidc.circleci.com/org/<org-id>` |
| `aud` | `<org-id>` |
| `sub` | `org/<org-id>/project/<project-id>/user/<user-id>` |

GitHub’s subject carries the repository and the ref, so the trust policy below
checks `sub`. CircleCI’s issuer is already scoped to one organization, so the
simplest policy checks `aud`. A per-project policy adds a `sub` condition.

## What the role may do

Both roles below need read access to the same bucket, so I write the policy
once and attach it twice.

```hcl title="permissions.tf"
data "aws_iam_policy_document" "s3_read" {
  statement {
    effect    = "Allow"
    actions   = ["s3:GetObject", "s3:ListBucket"]
    resources = ["arn:aws:s3:::example-bucket", "arn:aws:s3:::example-bucket/*"]
  }
}

resource "aws_iam_policy" "s3_read" {
  name   = "s3-read-example-bucket"
  policy = data.aws_iam_policy_document.s3_read.json
}
```

## GitHub Actions

Each AWS account needs one identity provider for GitHub. The thumbprint here comes from [GitHub’s documentation](https://docs.github.com/en/actions/security-for-github-actions/security-hardening-your-deployments/configuring-openid-connect-in-amazon-web-services). Since mid-2023, AWS has used its own trusted root certificates to verify GitHub’s tokens, as [GitHub’s changelog](https://github.blog/changelog/2023-06-27-github-actions-update-on-oidc-integration-with-aws) explains. You no longer need to rotate this thumbprint.

```hcl title="github.tf"
resource "aws_iam_openid_connect_provider" "github" {
  url             = "https://token.actions.githubusercontent.com"
  client_id_list  = ["sts.amazonaws.com"]
  thumbprint_list = ["6938fd4d98bab03faadb97b34396831e3780aea1"]
}
```

The trust policy allows jobs from a single repository on any ref.

```hcl title="github.tf"
data "aws_iam_policy_document" "github_assume" {
  statement {
    effect  = "Allow"
    actions = ["sts:AssumeRoleWithWebIdentity"]

    principals {
      type        = "Federated"
      identifiers = [aws_iam_openid_connect_provider.github.arn]
    }

    condition {
      test     = "StringEquals"
      variable = "token.actions.githubusercontent.com:aud"
      values   = ["sts.amazonaws.com"]
    }

    condition {
      test     = "StringLike"
      variable = "token.actions.githubusercontent.com:sub"
      values   = ["repo:<my-org/my-repo>:*"]
    }
  }
}

resource "aws_iam_role" "github_actions" {
  name               = "github-actions-role"
  assume_role_policy = data.aws_iam_policy_document.github_assume.json
}

resource "aws_iam_role_policy_attachment" "github_actions_s3" {
  role       = aws_iam_role.github_actions.name
  policy_arn = aws_iam_policy.s3_read.arn
}
```

The workflow needs `id-token: write` to request a token. The official action
exchanges that token for AWS credentials.

```yaml title=".github/workflows/deploy.yaml"
name: deploy
on:
  push:
    branches: [main]

jobs:
  deploy:
    runs-on: ubuntu-latest
    permissions:
      id-token: write
      contents: read
    steps:
      - uses: aws-actions/configure-aws-credentials@v4
        with:
          role-to-assume: arn:aws:iam::111111111111:role/github-actions-role
          aws-region: us-east-1

      - run: aws sts get-caller-identity
      - run: aws s3 ls s3://example-bucket
```

The first `run` step confirms that the job assumed the role using the session
name the action supplied. No stored access key was involved.

```text
aws sts get-caller-identity
# {
#   "UserId": "AROAEXAMPLEID:GitHubActions",
#   "Account": "111111111111",
#   "Arn": "arn:aws:sts::111111111111:assumed-role/github-actions-role/GitHubActions"
# }
```

## CircleCI

CircleCI issues tokens per organization, so the provider URL and the audience both include the organization ID. You’ll find it under **Organization Settings** → **Overview** in the [CircleCI UI](https://app.circleci.com). Follow [AWS’s instructions](https://docs.aws.amazon.com/IAM/latest/UserGuide/id_roles_providers_create_oidc_verify-thumbprint.html) to get the thumbprint from the issuer’s certificate chain. Enter it as forty hexadecimal characters.

```hcl title="circleci.tf"
locals {
  circleci_org_id = "123e4567-e89b-12d3-a456-426614174000"
}

resource "aws_iam_openid_connect_provider" "circleci" {
  url             = "https://oidc.circleci.com/org/${local.circleci_org_id}"
  client_id_list  = [local.circleci_org_id]
  thumbprint_list = ["9e99a48a9960b14926bb7f3b02e22da2b0ab7280"]
}
```

The trust policy allows every project in the organization. To restrict
access to one project, add a second condition using `StringLike` on `sub`
with the pattern `org/<org-id>/project/<project-id>/user/*`.

```hcl title="circleci.tf"
data "aws_iam_policy_document" "circleci_assume" {
  statement {
    effect  = "Allow"
    actions = ["sts:AssumeRoleWithWebIdentity"]

    principals {
      type        = "Federated"
      identifiers = [aws_iam_openid_connect_provider.circleci.arn]
    }

    condition {
      test     = "StringEquals"
      variable = "oidc.circleci.com/org/${local.circleci_org_id}:aud"
      values   = [local.circleci_org_id]
    }
  }
}

resource "aws_iam_role" "circleci" {
  name               = "circleci-role"
  assume_role_policy = data.aws_iam_policy_document.circleci_assume.json
}

resource "aws_iam_role_policy_attachment" "circleci_s3" {
  role       = aws_iam_role.circleci.name
  policy_arn = aws_iam_policy.s3_read.arn
}
```

The `aws-cli` orb handles the token exchange.

```yaml title=".circleci/config.yml"
version: 2.1

orbs:
  aws-cli: circleci/aws-cli@5.1.2

jobs:
  deploy:
    executor: aws-cli/default
    steps:
      - aws-cli/setup:
          role_arn: arn:aws:iam::111111111111:role/circleci-role
          region: us-east-1
      - run: aws sts get-caller-identity
      - run: aws s3 ls s3://example-bucket
```

The same `get-caller-identity` step prints `assumed-role/circleci-role/…` as part
of the role ARN.
Once again, there’s no access key anywhere in the configuration.

## Limitations

An AWS account holds one identity provider per issuer URL. A second
`aws_iam_openid_connect_provider` for GitHub in the same account fails with
`EntityAlreadyExists`. So in a repository with many Terraform stacks, define
the provider in one shared stack and have the roles reference its ARN.

`repo:<my-org/my-repo>:*` allows every branch, tag, and pull request in the
repository. A deployment role’s trust policy should match either a specific ref
(`repo:my-org/my-repo:ref:refs/heads/main`) or a specific environment
(`repo:my-org/my-repo:environment:production`). The two never match at the
same time. A job that references a GitHub environment gets the `environment:`
form of `sub` and no longer matches a `ref:` condition. That’s the usual
reason a workflow suddenly loses access to a role it used to assume.

The CircleCI `aud` condition allows every project in the organization. It
can’t distinguish a production pipeline from one running in a fork. To
restrict access to one project, include its ID in the `sub` condition.

Credentials last an hour unless the action or orb requests a longer session,
up to the role’s maximum session duration. If a job takes longer than an
hour, extend the session. Retrying the job won’t help.

If the runner has no OIDC issuer, as with an on-premises agent that has no
identity of its own, the static key remains the only option. Everything above
is an argument for giving that runner an identity instead.
