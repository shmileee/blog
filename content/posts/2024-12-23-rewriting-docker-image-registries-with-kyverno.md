---
title: Rewriting Docker image registries with Kyverno
description: Roll out a single Kyverno mutation policy one namespace at a time to route image pulls through the ECR pull-through cache without editing any manifests.
date: 2024-12-23 12:28:00
categories:
  - kubernetes
  - kyverno
  - argocd
---

[The previous
post](/blog/posts/setting-up-pull-through-cache-repositories-in-aws-ecr/) put
a pull-through cache in front of Docker Hub, Quay, and the Kubernetes registry.
Getting clusters to use it means changing every image reference in every
manifest. For example, `docker.io/library/nginx` becomes
`<registry>/docker-hub/library/nginx`. The manifests span namespaces
and clusters owned by teams with other things to do. A Kyverno policy can
rewrite those references at admission time. Pods start using the cache right
away, and the teams can update their manifests at their own pace.

> [!NOTE] Versions and placeholders
>
> I tested the December 2024 Kyverno `ClusterPolicy` syntax (`foreach` with
> `patchStrategicMerge`) in the
> [Kyverno playground](https://playground.kyverno.io). `<registry>` stands
> for `111111111111.dkr.ecr.eu-west-1.amazonaws.com`. The account ID and
> region are placeholders. The finished policy is
> [open in the playground](https://tinyurl.com/kyverno-playground).

## What Kyverno does here

[Kyverno](https://kyverno.io) is a policy engine that runs as an admission webhook. A `ClusterPolicy` with a `mutate` rule changes a resource between the time the API server receives it and the time it’s stored. The rule here runs when a pod is created. For each container that uses an image from one of the upstream registries, it rewrites the image reference using the cache prefix for that registry. Kyverno’s own [example](https://kyverno.io/policies/other/replace-image-registry-with-harbor/replace-image-registry-with-harbor) replaces one fixed registry with another. Most of the extra work in the version below is filling in the parts of an image name that Docker Hub lets you omit.

## The policy

Here’s the rule for one registry.

```yaml title="patch-docker-io.yaml"
apiVersion: kyverno.io/v1
kind: ClusterPolicy
metadata:
  name: patch-docker-io-image-registry
spec:
  # admission only: pods that already exist are left alone
  background: false
  rules:
    - name: patch-image-registry-pod
      match:
        resources:
          kinds: [Pod]
      mutate:
        foreach:
          # `|| []`: a pod with only initContainers has no .spec.containers
          - list: "request.object.spec.containers || []"
            preconditions:
              all:
                # kyverno parses the image, so `python:3.12` is docker.io
                - key: '{{ images.containers."{{element.name}}".registry }}'
                  operator: Equals
                  value: docker.io
            context:
              - name: registry
                variable:
                  value: "111111111111.dkr.ecr.eu-west-1.amazonaws.com"
              - name: prefix
                variable:
                  value: "docker-hub"
              # the capture group is what lands after the prefix
              - name: upstream
                variable:
                  value: "^docker\\.io/(.*)$"
              # `python:3.12` means `library/python:3.12` on docker hub
              - name: withLibrary
                variable:
                  value: >-
                    {{ regex_replace_all('^([^/]+)$',
                    '{{ element.image }}', 'library/$1') }}
              # adds the registry and `:latest` where they were omitted
              - name: normalized
                variable:
                  value: "{{ image_normalize(withLibrary) }}"
              - name: finalImage
                variable:
                  value: >-
                    {{ regex_replace_all('{{ upstream }}', normalized,
                    '{{ registry }}/{{ prefix }}/$1') }}
            patchStrategicMerge:
              spec:
                containers:
                  - name: "{{ element.name }}"
                    image: "{{ finalImage }}"
```

The rule has to fill in two kinds of missing information. An image name
without a slash, such as `python:3.12`, belongs to Docker Hub’s `library/`
namespace. The cache’s repository path has to include that namespace.
That is what `withLibrary` is for. Image references can also omit the
registry, the tag, or both. In `docker.io/…:latest`, both defaults are
explicit. [`image_normalize`](https://kyverno.io/docs/policy-types/cluster-policy/jmespath/#image_normalize)
fills in any missing defaults so the rewritten reference is complete and
the repository ECR creates has an unambiguous name.

## Testing it in the playground

In the [playground](https://playground.kyverno.io), paste the policy on the
left and a resource on the right to see the result. A pod with five
containers covers the cases I want to test.

```yaml title="pod.yaml"
apiVersion: v1
kind: Pod
metadata:
  name: multi-registry-example
spec:
  containers:
    - name: nginx
      image: nginx
    - name: library-nginx
      image: library/nginx
    - name: docker-io-library-nginx
      image: docker.io/library/nginx
    - name: acme-api
      image: docker.io/acme/api:1.4
    - name: ubuntu
      image: public.ecr.aws/ubuntu/ubuntu:edge
```

The four Docker Hub images now have fully qualified names that point to
the cache. The rule leaves the ECR Public image unchanged.

| Image in the manifest | After the policy |
| --- | --- |
| `nginx` | `<registry>/docker-hub/library/nginx:latest` |
| `library/nginx` | `<registry>/docker-hub/library/nginx:latest` |
| `docker.io/library/nginx` | `<registry>/docker-hub/library/nginx:latest` |
| `docker.io/acme/api:1.4` | `<registry>/docker-hub/acme/api:1.4` |

## Init and ephemeral containers

A pod has three container lists. A policy that patches only `containers`
leaves `initContainers` and `ephemeralContainers` pulling from upstream.
Give each list its own `foreach` entry with the same preconditions, context,
and patch, targeting the corresponding field.

```yaml
      mutate:
        foreach:
          - list: "request.object.spec.containers || []"
            # ... preconditions, context and patch as above ...
          - list: "request.object.spec.initContainers || []"
            # ... the same, patching spec.initContainers ...
          - list: "request.object.spec.ephemeralContainers || []"
            # ... the same, patching spec.ephemeralContainers ...
```

## One chart, many registries

Three lists and four registries mean twelve copies of the same block. When I tried to handle every registry in one rule, I ran into conflicts. I put the repeated logic in a Helm chart that renders one `ClusterPolicy` per registry. You can find it in [shmileee/helm-charts, `kyverno-patch-registries`](https://github.com/shmileee/helm-charts/tree/main/charts/kyverno-patch-registries). The chart’s values list the same four upstream registries I configured for the cache.

```yaml title="values.yaml"
common:
  ecrRegistryFullname: "111111111111.dkr.ecr.eu-west-1.amazonaws.com"

registriesToOverwrite:
  docker.io:
    upstreamUrlRegexp: '^docker\\.io/(.*)$'
    ecrPrefixName: "docker-hub"
  public.ecr.aws:
    upstreamUrlRegexp: '^public\\.ecr\\.aws/(.*)$'
    ecrPrefixName: "public-ecr"
  quay.io:
    upstreamUrlRegexp: '^quay\\.io/(.*)$'
    ecrPrefixName: "quay"
  registry.k8s.io:
    upstreamUrlRegexp: '^registry\\.k8s\\.io/(.*)$'
    ecrPrefixName: "registry-k8s-io"
```

## Rolling out by namespace

If a regular expression is wrong or the nodes can’t pull from ECR yet,
every new pod in the cluster can fail to start. So the policies apply only
to labeled namespaces. The chart adds a selector to each rule’s `match` field.

```yaml
      match:
        any:
          - resources:
              kinds: [Pod]
              namespaceSelector:
                matchLabels:
                  pull-through-enabled: "true"
```

The first command enables the policy for one namespace. The second enables it for all of them.

```bash
kubectl label namespace <namespace> pull-through-enabled=true --overwrite
kubectl label namespaces --all pull-through-enabled=true --overwrite
```

## Drift in Argo CD

A mutated pod no longer matches the manifest in Git, so Argo CD marks the `Application` as out of sync. The plan is to update the manifests, but there’s no longer a deadline. In the meantime, you can tell Argo CD to [ignore differences](https://argo-cd.readthedocs.io/en/stable/user-guide/diffing/#application-level-configuration) in `.spec.containers[].image` for the affected applications. That also hides manual changes to an image, so I’d use it only as a temporary fix. I covered the `ApplicationSet` objects that generate those applications in two earlier posts, [part one](/blog/posts/demystifying-argocd-applicationsets-pt1/) and [part two](/blog/posts/demystifying-argocd-applicationsets-pt2/).

## Limitations

`background: false` means the policy affects only new pods. Running pods keep
their upstream images until something recreates them, so the switch to the
cache is complete only after every deployment in a namespace has rolled out once.

The API server calls Kyverno’s mutating webhook each time a pod is created.
With `failurePolicy: Fail`, a Kyverno outage stops scheduling. With `Ignore`,
pods created during the outage silently pull images from upstream using the
original references.

The regular expressions have to match the cache’s prefixes exactly. A mismatch
breaks image pulls for every new pod in a labeled namespace. That’s why I
start with just one namespace. The nodes still need the permissions from
the previous post, or the first pull of each image fails.

Kyverno has since added CEL-based policy kinds alongside `ClusterPolicy`. The
syntax above still works, but a new policy written today would look different.
