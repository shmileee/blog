---
title: Setting up pull-through cache repositories in AWS ECR
description: How to share an ECR pull-through cache for Docker Hub, Quay, and the Kubernetes registry across AWS accounts, including two easy-to-miss permissions.
date: 2024-12-12 08:00:00
categories:
  - aws
  - terraform
  - ecr
---

A pull-through cache lets ECR act as a proxy for a public registry. On
the first pull, ECR fetches the image from upstream and stores it. ECR
serves subsequent pulls from the cache. I set one up in a shared-services
account for three reasons. It lets us choose which upstream registries to
approve. Cached images stay available when an upstream registry goes down.
And clusters that reschedule pods all day stop hitting Docker Hub’s rate
limits. Here’s the Terraform configuration I use, including two permissions
that are easy to miss.

> [!NOTE] Versions and placeholders
>
> These examples use version 5.x of the Terraform AWS provider,
> `terraform-aws-modules/ecr` 2.3, and `terraform-aws-modules/secrets-manager`
> 1.x as of December 2024. The account ID `111111111111`, the region
> `eu-west-1`, and the credentials are placeholders. The list of registries ECR can cache has grown since then. The
> [current list](https://docs.aws.amazon.com/AmazonECR/latest/userguide/pull-through-cache.html)
> is in the AWS documentation.

## How a pull goes through the cache

A pull-through cache rule maps a prefix in your registry to one upstream
registry. A client pulls from your registry under that prefix. On the first
request, ECR fetches the image from upstream and creates a repository for it.
ECR serves all subsequent pulls. The first path segment after the registry
is the rule’s prefix.

| Upstream | Image reference to pull |
| --- | --- |
| `registry-1.docker.io` | `<registry>/docker-hub/library/python:3.12` |
| `public.ecr.aws` | `<registry>/public-ecr/ubuntu/ubuntu:edge` |
| `quay.io` | `<registry>/quay/coreos/etcd:v3.5.16` |
| `registry.k8s.io` | `<registry>/registry-k8s-io/pause:3.10` |

In these examples, `<registry>` stands for `111111111111.dkr.ecr.eu-west-1.amazonaws.com`.
Creating a repository on the first pull has two implications. The identity
pulling the image needs permission to create repositories in the shared
account. And the repository ECR creates needs a policy that lets the other
accounts read it. Both permissions are easy to overlook.

## Docker Hub credentials

Of the four upstreams above, only Docker Hub requires authentication. ECR reads
the credentials from a Secrets Manager secret whose name must start with
`ecr-pullthroughcache/`. A secret named anything else is rejected when the
rule is created. The secret holds a Docker Hub username and an access token:

```hcl title="secrets.tf"
module "dockerhub_secret" {
  source  = "terraform-aws-modules/secrets-manager/aws"
  version = "~> 1.0"

  name_prefix = "ecr-pullthroughcache/dockerhub-credentials"
  description = "Docker Hub credentials for the ECR pull through cache"

  secret_string = jsonencode({
    username    = "example-username"
    accessToken = "example-token"
  })
}
```

## The upstream registries

The rules form a map with one entry per upstream. Only the Docker Hub
entry needs credentials.

```hcl title="locals.tf"
locals {
  upstream_repositories = {
    docker-hub = {
      upstream_registry_url = "registry-1.docker.io"
      credential_arn        = module.dockerhub_secret.secret_arn
    }
    public-ecr = {
      upstream_registry_url = "public.ecr.aws"
    }
    quay = {
      upstream_registry_url = "quay.io"
    }
    registry-k8s-io = {
      upstream_registry_url = "registry.k8s.io"
    }
  }
}
```

## Granting read access across the organization

The repositories don’t exist when you write the policy. Attach the
policy to a repository creation template, and ECR applies it to every
repository it creates under the prefix. This lets any principal in the AWS
organization read from the cache and create the repository it needs on the
first pull.

```hcl title="policy.tf"
data "aws_organizations_organization" "current" {}

locals {
  repository_policy_statements = {
    AllowReadFromOrganization = {
      effect = "Allow"
      actions = [
        "ecr:CreateRepository",
        "ecr:BatchCheckLayerAvailability",
        "ecr:BatchGetImage",
        "ecr:BatchImportUpstreamImage",
        "ecr:DescribeImages",
        "ecr:GetAuthorizationToken",
        "ecr:GetDownloadUrlForLayer",
      ]
      principals = [{ type = "AWS", identifiers = ["*"] }]
      conditions = [{
        test     = "StringEquals"
        variable = "aws:PrincipalOrgID"
        values   = [data.aws_organizations_organization.current.id]
      }]
    }
  }
}
```

One module call creates a rule and a repository creation template for
each entry in the map.

```hcl title="main.tf"
module "ecr_pull_through_caches" {
  source  = "terraform-aws-modules/ecr/aws//modules/repository-template"
  version = "~> 2.3.0"

  for_each = local.upstream_repositories

  description                    = each.value.upstream_registry_url
  prefix                         = each.key
  create_pull_through_cache_rule = true
  upstream_registry_url          = each.value.upstream_registry_url
  credential_arn                 = try(each.value.credential_arn, null)
  image_tag_mutability           = "MUTABLE"
  repository_policy_statements   = local.repository_policy_statements
}
```

Tags in the cache have to stay mutable. Upstream, `python:3.12` points to
a new digest with every patch release. ECR can follow those changes only
if it can update the tag.

## What the nodes need

An EKS node pulling through the cache needs the usual read actions plus
`ecr:CreateRepository` and `ecr:BatchImportUpstreamImage`. The first pull of
any image creates its repository and imports the image on the node’s behalf.
Without permission to create repositories, the pull fails with a
repository-not-found error that says nothing about permissions. AWS explains
why in this [containers roadmap issue](https://github.com/aws/containers-roadmap/issues/2053).
Attach the policy to the node role.

```hcl title="nodes.tf"
data "aws_iam_policy_document" "ecr_pull_through" {
  statement {
    effect = "Allow"
    actions = [
      "ecr:BatchGetImage",
      "ecr:BatchImportUpstreamImage",
      "ecr:CreateRepository",
      "ecr:GetAuthorizationToken",
      "ecr:GetDownloadUrlForLayer",
    ]
    resources = ["*"]
  }
}

resource "aws_iam_policy" "ecr_pull_through" {
  name   = "ecr-pull-through-access"
  policy = data.aws_iam_policy_document.ecr_pull_through.json
}

resource "aws_iam_role_policy_attachment" "ecr_pull_through" {
  role       = "<eks-node-role-name>"
  policy_arn = aws_iam_policy.ecr_pull_through.arn
}
```

## The first pull

Run `docker login` against the shared registry from any account in the
organization. The first pull under a configured prefix fetches the image
from upstream and creates the repository.

```text
docker pull 111111111111.dkr.ecr.eu-west-1.amazonaws.com/docker-hub/library/python:3.12
# 3.12: Pulling from docker-hub/library/python
# ...
# Status: Downloaded newer image for 111111111111.dkr.ecr.eu-west-1.amazonaws.com/docker-hub/library/python:3.12

aws ecr describe-repositories --repository-names docker-hub/library/python \
  --query 'repositories[].repositoryName' --output text
# docker-hub/library/python
```

The second pull of the same tag, from any account, is served from that
repository.

## Limitations

ECR supports a fixed list of upstream registries. The examples above cover
Docker Hub, ECR Public, Quay, and the Kubernetes registry. ECR has since
added support for the GitHub, GitLab, and Azure container registries. Like
Docker Hub, they require credentials. ECR can’t proxy an unlisted registry.

ECR checks a cached tag against upstream at most once every 24 hours, so a
moving tag such as `latest` can lag a day behind. The first pull of each
image still takes as long as the upstream fetch.

The shared account stores everything the organization pulls and pays for
that storage. Set a lifecycle policy in the creation template to manage
how long each repository keeps its images.

The read policy covers the whole organization. To restrict access to
specific accounts, list them in the template and update the list each time
you add an account.

## What’s next?

Manifests still name `docker.io`, `quay.io`, and `registry.k8s.io`, and editing
every one of them across clusters is the slow part.
[Rewriting Docker image registries with Kyverno](/blog/posts/rewriting-docker-image-registries-with-kyverno/)
points pods at the cache without touching the manifests.
