---
title: Moving Kyverno policies to CEL
description: How I moved our Docker Hub and Argo CD policies to CEL and why Kyverno started generating 300,000 events an hour.
date: 2026-12-30 09:00:00
categories:
  - kubernetes
  - kyverno
---

Kyverno is the policy engine for our Kubernetes clusters.
[Version 1.20](https://github.com/kyverno/kyverno/releases/tag/v1.20.0)
no longer runs `ClusterPolicy` rules. Migrating while we were still on 1.19 let us
test the old and new policies side by side.

The manifests are still YAML. The checks and patches now use
[CEL](https://cel.dev/), the Common Expression Language
[Kubernetes uses for admission policies](https://kubernetes.io/docs/reference/using-api/cel/).

Two of our policies show what changed and what the tests missed.

- The [Docker Hub rule](#rewriting-docker-hub-image-addresses) became a
  `MutatingPolicy`. It rewrites image addresses so pods pull from
  our cache in Amazon ECR.
- The [Argo CD rule](#checking-argo-cd-applicationsets) became a
  `ValidatingPolicy`. It flags ApplicationSets missing the setting
  that keeps workloads running when a generated Application is deleted.

In a local replay of about 2,700 workloads, both versions of the
Docker Hub policy returned the same image address for each container.
After the rollout, our development cluster started recording about
300,000 `PolicyViolation` events an hour across all our registry
policies and the Argo CD check.

> [!NOTE] Versions and placeholders
>
> The command output comes from [kind](https://kind.sigs.k8s.io/)
> clusters running upstream Kyverno 1.19.2 and 1.20.0. The AWS
> account ID `111111111111` is a placeholder.

## Rewriting Docker Hub image addresses

In 2024, I [wrote a Kyverno policy](/blog/posts/rewriting-docker-image-registries-with-kyverno/)
so a team could put `image: nginx` in a pod manifest and have the
node pull this image instead.

```text
111111111111.dkr.ecr.eu-west-1.amazonaws.com/docker-hub/library/nginx:latest
```

That address points to our [pull-through cache in Amazon ECR](/blog/posts/setting-up-pull-through-cache-repositories-in-aws-ecr/).
On the first pull, ECR fetches nginx from Docker Hub and keeps a copy.
When we replace a few nodes at once, they can all pull that copy
without running into Docker Hub's rate limit.

Kyverno's admission webhook changes the address before the API
server stores the pod. The manifest in Git still says `image: nginx`.
In the new [`MutatingPolicy`](https://kyverno.io/docs/policy-types/mutating-policy/),
a CEL expression picks the images to change and builds their new
addresses.

### Three ways to spell nginx

`nginx`, `docker.io/nginx`, and `docker.io/library/nginx` all name the
same image. Docker Hub lets you leave out `library/` for official
images. [ECR requires it](https://docs.aws.amazon.com/AmazonECR/latest/userguide/pull-through-cache-working-pulling.html).
Add it to every image, though, and `acme/api` ends up under
`library/acme/api`.

The old policy used a regular expression to add `library/` to names
without a slash, then called `image_normalize` to fill in the registry
and tag. That works for `nginx` and `docker.io/library/nginx`.
`docker.io/nginx` has a slash but still needs `library/`.

In CEL, Kyverno's [image library](https://kyverno.io/docs/policy-types/cel-libraries/#image-library)
fills in `library/` for official images. All three spellings give
the same answers.

```text
image('docker.io/nginx').registry()     // index.docker.io
image('docker.io/nginx').repository()   // library/nginx
image('docker.io/nginx').tag()          // latest
```

Even with `docker.io` written out in full, `registry()` returns
`index.docker.io`. Keeping the old comparison with `docker.io`
would have skipped every Docker Hub image.

### Two containers, one change

Take a pod that runs nginx from Docker Hub and a monitoring agent
from Quay. Each registry has its own policy, so the Docker Hub
policy should leave the agent alone.

The old rule applied a `patchStrategicMerge` to each match in a
`foreach` loop. The new one builds a single patch for the pod,
starting with this filter.

```text
object.spec.containers
  .filter(c, isImage(c.image) &&
    image(c.image).registry() == 'index.docker.io')
```

`object` is the incoming pod, and `c` represents each container in turn.
`isImage` skips names Kyverno can't parse. Without it, one bad
image reference can stop the rewrite for the whole pod.

Only nginx makes it through the filter. In the
[full policy](#the-complete-docker-hub-policy), `map` takes each
match and builds an entry with just the container's name and its new
image address, keeping the tag or digest. Kyverno merges the patch
by name with `ApplyConfiguration`, so there's no need to copy the
container's ports, environment variables, or volume mounts.

### What one pod caught that the replay missed

Adding four more containers to that pod covers all three spellings
of nginx, an explicit `index.docker.io` address, and an image from
`acme`.

```yaml title="pod.yaml"
apiVersion: v1
kind: Pod
metadata:
  name: multi-registry-example
  namespace: demo
spec:
  containers:
    - name: exporter
      image: quay.io/prometheus/node-exporter:v1.9.1
    - name: nginx
      image: nginx
    - name: docker-io-nginx
      image: docker.io/nginx
    - name: docker-io-library-nginx
      image: docker.io/library/nginx
    - name: index-docker-io-nginx
      image: index.docker.io/library/nginx:1.29
    - name: acme-api
      image: docker.io/acme/api:1.4
```

Our chart includes unlabeled namespaces. To opt out, you label
a namespace `pull-through-enabled=false`. The example below is
opt-in, so you can try the rewrite in just one namespace.

On Kyverno 1.19, I labeled `demo` and ran `kubectl create` twice,
once with each policy. `--dry-run=server` returns the pod as it
would look after admission without saving it.

```bash
kubectl label namespace demo pull-through-enabled=true
kubectl create --dry-run=server -f pod.yaml \
  -o jsonpath='{range .spec.containers[*]}{.name}{"\t"}{.image}{"\n"}{end}'
```

The table matches containers by name and lists them in manifest order.
`<cache>` stands for the ECR hostname followed by `/docker-hub`.

| Image in the pod | Old `ClusterPolicy` | New `MutatingPolicy` |
| --- | --- | --- |
| `quay.io/prometheus/node-exporter:v1.9.1` | Unchanged | Unchanged |
| `nginx` | `<cache>/library/nginx:latest` | `<cache>/library/nginx:latest` |
| `docker.io/nginx` | `<cache>/nginx:latest` | `<cache>/library/nginx:latest` |
| `docker.io/library/nginx` | `<cache>/library/nginx:latest` | `<cache>/library/nginx:latest` |
| `index.docker.io/library/nginx:1.29` | Unchanged | `<cache>/library/nginx:1.29` |
| `docker.io/acme/api:1.4` | `<cache>/acme/api:1.4` | `<cache>/acme/api:1.4` |

The old policy left `library/` out of the path for `docker.io/nginx`
and let `index.docker.io/library/nginx:1.29` bypass the cache
altogether. Neither spelling appeared in the local replay.

Listing the containers in manifest order hides one other difference.
The `exporter` container from Quay came first in the manifest and
_fifth_ in the old policy's output. All four containers whose images
Kyverno rewrote had moved ahead of it. With the new policy, it stayed
first.

Container order matters for Deployments. Although the policy only lists
`pods`, Kyverno [generates rules for pod controllers](https://kyverno.io/docs/policy-types/mutating-policy/#autogen),
so the rewrite also runs on the pod templates in Deployments,
ReplicaSets, and CronJobs. If the old policy reordered a Deployment's
containers, the next apply can put them back in manifest order.
That change to the pod template is enough to trigger a rollout
even if every image stays the same.

### A pod with nothing to rewrite

That still left the 300,000 events an hour to explain. Why was
the Docker Hub policy complaining about pods that pulled all
their images from Quay?

Kyverno periodically checks the resources already in the cluster
against the policies that apply to them. Each of these
_background scans_ can report the same violation again. With
`--dry-run=server`, there was no pod left to scan.

Keep just the `exporter` container in `pod.yaml`. The namespace
still has the label, but the only image comes from Quay. There's
nothing for the Docker Hub policy to rewrite.

To reproduce the warning, apply the [policy below](#the-complete-docker-hub-policy)
without the `evaluation` block so background scans stay on. Run
`kubectl create -f pod.yaml` without `--dry-run=server` and wait
for the next scan. On my kind cluster, I saw the warning on both
pods and their controllers.

```text
$ kubectl get events -n demo --field-selector reason=PolicyViolation \
    -o custom-columns=KIND:.involvedObject.kind,MESSAGE:.message
KIND         MESSAGE
Pod          policy patch-docker-io-image-registry/ fail: mutation is not applied
Pod          policy patch-docker-io-image-registry/ fail: mutation is not applied
Pod          policy patch-docker-io-image-registry/ fail: mutation is not applied
ReplicaSet   policy patch-docker-io-image-registry/ fail: mutation is not applied
# ... five more for the other pods, ReplicaSets and Deployments ...
```

The replay compared image names. Kyverno's scanner compares the
_whole pod_.
In both [1.19.2](https://github.com/kyverno/kyverno/blob/v1.19.2/pkg/controllers/report/utils/scanner.go#L263-L273)
and [1.20.0](https://github.com/kyverno/kyverno/blob/v1.20.0/pkg/controllers/report/utils/scanner.go#L204-L214),
the scanner applies the policy to a copy in memory. If the copy
differs from the stored pod, Kyverno reports `mutation is not applied`.

In both versions, the patched copy of the pod that ran only the exporter had
one extra key under `spec`.

```diff
+ "initContainers": null
```

An init container pulling straight from Docker Hub can hit the
rate limit before nginx even starts, so the policy rewrites those
images too. On a pod like this one, with no init containers,
[Kubernetes leaves the field out](https://github.com/kubernetes/api/blob/v0.37.1/core/v1/types.go#L4380-L4385).
The expression `object.spec.?initContainers.orValue([])` gives the
filter an empty list in that case. The patch still included the
empty result. The scanner held it as a `nil` slice in Go, which
shows up as `null` in JSON.

That was enough for the comparison to fail. With scans still on,
[leaving the field out of the patch](#keeping-background-scans-on)
made the same pod pass in both versions. The exporter's image
stayed the same throughout.

Each failure [produced two events](https://github.com/kyverno/kyverno/blob/v1.20.0/pkg/controllers/report/utils/events.go#L60-L66),
one on the workload and one on the policy. The scans left the running
workloads alone. Changing them requires
`spec.evaluation.mutateExisting.enabled`, which defaults to `false`.

The old policy had `background: false` because the rewrite only
needed to run at admission. During the migration, I missed the new
setting, `spec.evaluation.background.enabled`. It defaults to
`true`, so I turned it off.

```yaml
spec:
  evaluation:
    background:
      enabled: false
```

## Checking Argo CD ApplicationSets

Turning off background scans stopped the Docker Hub events.
Argo CD still triggered a `PolicyViolation` every time it updated
an Application's status, even to say the service was healthy again.
Since the policy ran in `Audit` mode, Kyverno's admission webhook
let the update through.

Suppose you deploy a service to ten clusters. One Argo CD
[ApplicationSet](/blog/posts/demystifying-argocd-applicationsets-pt1/)
holds the list and generates an Application for each cluster. A bad merge
that empties the list can delete all ten Applications along with the
workloads they manage.

To [keep the workloads running](https://argo-cd.readthedocs.io/en/stable/operator-manual/applicationset/Application-Deletion/),
you set `spec.syncPolicy.preserveResourcesOnDeletion` to `true` on
the ApplicationSet. The old `ClusterPolicy` used a YAML pattern to
require that setting. In the new `ValidatingPolicy`, the same
check fits in one CEL expression.

```text
object.spec.?syncPolicy.?preserveResourcesOnDeletion.orValue(false) == true
```

If either `syncPolicy` or `preserveResourcesOnDeletion` is missing,
the check fails. The new policy ran it on the ApplicationSet and
all ten Applications. Only the ApplicationSet has the field.

The old policy ran in `Audit` mode too. Why had it never reported
a violation on an Application?

The list of `kinds` in the old policy included `argoproj.io/Application`.
That looks like `group/kind`, but [Kyverno reads it](https://github.com/kyverno/kyverno/blob/v1.19.2/pkg/utils/kube/kind.go#L19-L40)
the same way it reads `Pod/status`. It was looking for a kind called
`argoproj.io` with a subresource called `Application`. The other
entry, `argoproj.io/ApplicationSet`, had the same problem, so
Kyverno hadn't been checking the ApplicationSets either.

When I tried the old policy locally, Kyverno's webhook warned that
it couldn't find the resource and let Kubernetes save the policy.
You can [install a policy before the CRD it refers to](https://github.com/kyverno/kyverno/pull/12722),
and my typo looked just like a missing CRD.

On Kyverno 1.19.2, I replayed the same Application status update
twice. The old rule didn't match. With just the API version added,
it reported the violation.

```diff
  kinds:
-   - argoproj.io/Application
+   - argoproj.io/v1alpha1/Application
```

The `ValidatingPolicy` lists the API group, version, and resources
separately, so both kinds finally matched. Restricting
the list to `applicationsets` stopped the events on Applications.

### Reporting on existing ApplicationSets

An ApplicationSet can go six months without anyone editing it.
Background scans can flag a missing `preserveResourcesOnDeletion`
before someone empties the list. Leaving them on for this policy
turned up a separate problem.

> Policy is not ready for reporting, missing permissions: get
> argoproj.io/v1alpha1, Resource=applicationsets

Kyverno's reports controller needed permission to read ApplicationSets.
The label on this ClusterRole tells Kubernetes to add its rules to
the reports controller's role.

```yaml title="reports-rbac.yaml"
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: kyverno:reports-controller:argocd
  labels:
    rbac.kyverno.io/aggregate-to-reports-controller: "true"
rules:
  - apiGroups: [argoproj.io]
    resources: [applicationsets]
    verbs: [get, list, watch]
```

Kyverno rechecks permissions when the policy changes. If the policy
is already installed, add an annotation to it after applying the
ClusterRole to trigger the check.

## The complete Docker Hub policy

For reference, here's the opt-in policy from the `demo` example.
It rewrites images in both container lists at admission and leaves
background scans off.

```yaml title="patch-docker-io.yaml"
apiVersion: policies.kyverno.io/v1
kind: MutatingPolicy
metadata:
  name: patch-docker-io-image-registry
spec:
  matchConstraints:
    namespaceSelector:
      matchLabels:
        pull-through-enabled: "true"
    resourceRules:
      - apiGroups: [""]
        apiVersions: [v1]
        operations: [CREATE, UPDATE]
        resources: [pods]
  evaluation:
    background:
      enabled: false
  mutations:
    - patchType: ApplyConfiguration
      applyConfiguration:
        expression: >-
          Object{
            spec: Object.spec{
              containers: object.spec.containers
                .filter(c, isImage(c.image) &&
                  image(c.image).registry() == 'index.docker.io')
                .map(c, Object.spec.containers{
                  name: c.name,
                  image: '111111111111.dkr.ecr.eu-west-1.amazonaws.com'
                    + '/docker-hub/' + image(c.image).repository()
                    + (image(c.image).digest() != ''
                      ? '@' + image(c.image).digest()
                      : ':' + image(c.image).tag())
                }),
              initContainers: object.spec.?initContainers.orValue([])
                .filter(c, isImage(c.image) &&
                  image(c.image).registry() == 'index.docker.io')
                .map(c, Object.spec.initContainers{
                  name: c.name,
                  image: '111111111111.dkr.ecr.eu-west-1.amazonaws.com'
                    + '/docker-hub/' + image(c.image).repository()
                    + (image(c.image).digest() != ''
                      ? '@' + image(c.image).digest()
                      : ':' + image(c.image).tag())
                })
            }
          }
```

The expression reads from `object` and uses `Object` with a capital
`O` to build a patch in the shape of a pod. The `?` in
`object.spec.?initContainers` makes the lookup optional. Without
it, evaluating the expression on the test pod would fail with
`no such key: initContainers`.

> [!WARNING] Debug containers
>
> The old policy also rewrote images for ephemeral containers.
> `kubectl debug` adds them through `pods/ephemeralcontainers`,
> which this policy doesn't match.
>
> On 1.19.2, adding that subresource here [disables rule generation
> for pod controllers](https://github.com/kyverno/kyverno/blob/v1.19.2/pkg/cel/autogen/support.go#L25-L41),
> so I'd use a separate policy for those updates. On [1.20](https://github.com/kyverno/kyverno/blob/v1.20.0/pkg/cel/autogen/support.go#L39-L52),
> you can list it alongside `pods` in the same rule. Either way,
> rewrite only the images of newly added ephemeral containers.

### Keeping background scans on

If you want Kyverno to flag pods that still point at Docker Hub,
remove the `evaluation` block above and make `initContainers`
optional in the patch too. Only the first and last lines of the
expression for that field change.

```diff
- initContainers: object.spec.?initContainers.orValue([])
+ ?initContainers: object.spec.?initContainers.optMap(items, items
    .filter(c, isImage(c.image) &&
      image(c.image).registry() == 'index.docker.io')
    .map(c, Object.spec.initContainers{
      ...
-   })
+   }))
```

`optMap` runs the filter and mapping steps only when the list is present.
Otherwise, the leading `?` leaves the field out of the patch. Both
scanners still flagged a pod with an init container pulling
`busybox:1.37` straight from Docker Hub.

## Before upgrading to 1.20

While you're on 1.19, run this on each cluster to see what's left
to migrate. By default, the [1.20 Helm chart](https://github.com/kyverno/kyverno/blob/v1.20.0/charts/kyverno/README.md#legacy-policy-resources-gate)
blocks the upgrade if it finds any of these legacy resources.

```bash
kubectl get cpol,pol,ccleanpol,cleanpol,polex -A
```

Once you're on 1.20, [the webhook](https://github.com/kyverno/kyverno/blob/v1.20.0/pkg/deprecations/block.go#L92-L118)
rejects new legacy policies and almost every update to an existing
one, even if you only change a label or send the same manifest again.

A `ClusterPolicy` that both changes a resource and checks it becomes
two policies in the [new API](https://kyverno.io/docs/guides/migration-to-cel/).

| Legacy rule or kind in `kyverno.io` | Replacement in `policies.kyverno.io` |
| --- | --- |
| `validate` | `ValidatingPolicy` |
| `mutate` | `MutatingPolicy` |
| `generate` | `GeneratingPolicy` |
| `verifyImages` | `ImageValidatingPolicy` |
| `ClusterCleanupPolicy` | `DeletingPolicy` |
| `CleanupPolicy` | `NamespacedDeletingPolicy` |
| `PolicyException` | `PolicyException` |

For rules in a namespaced `Policy`, use the corresponding
[namespaced kind](https://kyverno.io/docs/policy-types/overview/),
such as `NamespacedMutatingPolicy`.

The replay of 2,700 workloads was useful for comparing image
addresses. For these two policies, it's worth checking what
Kyverno reports as well.

For Docker Hub, try the [version with `optMap` and background scans on](#keeping-background-scans-on).
The pod in `demo` with just the exporter from Quay and no init
containers should pass the next scan.

For Argo CD, deliberately omit `preserveResourcesOnDeletion` from a test
ApplicationSet. Kyverno should report a violation on the ApplicationSet and
none on the ten Applications it generates.
