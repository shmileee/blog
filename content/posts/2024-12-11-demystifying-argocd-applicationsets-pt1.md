---
title: "Argo CD ApplicationSet generators: list, cluster, and matrix"
description: How Argo CD’s list, cluster, and matrix generators supply parameters to an ApplicationSet and how a matrix can pin a revision per environment.
date: 2024-12-11 10:30:00
categories:
  - argocd
  - kubernetes
  - gitops
---

An `ApplicationSet` resource generates multiple Argo CD `Application` objects.
It holds a template for the application and a *generator* that supplies one
set of parameters per application. To deploy ten services across four
clusters, you can write forty `Application` manifests by hand or use one
`ApplicationSet` whose generator yields forty parameter sets. Three
generators handle nearly everything I deploy. Here’s what `list`, `cluster`,
and `matrix` each produce.

> [!NOTE] Series and versions
>
> This is the first of two posts on `ApplicationSet`. The second,
> [Pointing an ApplicationSet at Helm and Kustomize: five options](/blog/posts/demystifying-argocd-applicationsets-pt2/),
> covers the `source` field where those parameters end up. The examples use
> Argo CD 2.x as of December 2024. Cluster names, repositories, and namespaces
> are placeholders.

## The list generator

The parameters are written out by hand, one map per application, and every
key becomes a variable in the template:

```yaml title="platform-tools.yaml"
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: platform-tools
spec:
  generators:
    - list:
        elements:
          - appName: atlantis
            namespace: automation
          - appName: crossplane
            namespace: crossplane-system
  template:
    metadata:
      name: "{{ appName }}"
    spec:
      project: default
      source:
        repoURL: git@github.com:org/repo.git
        targetRevision: main
        path: "charts/{{ appName }}"
        helm:
          valueFiles: ["{{ appName }}-values.yaml"]
      destination:
        server: https://kubernetes.default.svc
        namespace: "{{ namespace }}"
```

The controller creates two `Application` objects from this list and keeps
them in sync with it. Remove an element and the controller deletes its application.

| Application | `helm.valueFiles` | `destination.namespace` |
| --- | --- | --- |
| `atlantis` | `atlantis-values.yaml` | `automation` |
| `crossplane` | `crossplane-values.yaml` | `crossplane-system` |

## The cluster generator

The cluster generator produces one parameter set for each cluster registered
with Argo CD. It reads the secrets labeled
`argocd.argoproj.io/secret-type: cluster`, taking `name` and `server` from
each secret’s fields. It also exposes labels and annotations as
`metadata.labels.*` and `metadata.annotations.*`. A selector narrows the
set. Without one, the generator includes every registered cluster. The
cluster that runs Argo CD itself is named `in-cluster`.

Here, each cluster carries an `env` label that determines which values file
to use.

```yaml title="metrics-server.yaml"
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: metrics-server
spec:
  generators:
    - clusters: {}
  template:
    metadata:
      name: "metrics-server-{{ name }}"
    spec:
      project: default
      source:
        repoURL: git@github.com:org/repo.git
        targetRevision: main
        path: charts/metrics-server
        helm:
          valueFiles: ["{{ metadata.labels.env }}-values.yaml"]
      destination:
        server: "{{ server }}"
        namespace: kube-system
```

Suppose we register two clusters and label `east` with `env: development`
and `west` with `env: production`. Here’s what the generator produces.

| Application | Cluster | `helm.valueFiles` |
| --- | --- | --- |
| `metrics-server-east` | `east` | `development-values.yaml` |
| `metrics-server-west` | `west` | `production-values.yaml` |

## The matrix generator

The matrix generator pairs every parameter set from the first generator
with every set from the second. A common use is to deploy a list of
applications to every cluster.

```yaml title="team-tools.yaml"
spec:
  generators:
    - matrix:
        generators:
          - list:
              elements:
                - appName: external-dns
                - appName: cert-manager
          - clusters: {}
  template:
    metadata:
      name: "{{ appName }}-{{ name }}"
    spec:
      project: default
      source:
        repoURL: git@github.com:org/repo.git
        targetRevision: main
        path: "kustomize/overlays/{{ appName }}"
      destination:
        server: "{{ server }}"
        namespace: "{{ appName }}"
```

Deploying both applications to both clusters gives us four `Application` objects,
`external-dns-east`, `external-dns-west`, `cert-manager-east`, and
`cert-manager-west`.

## A revision per environment

The second generator in a matrix may use the first generator’s parameters,
which turns the product into a join. Here the list carries an environment and
the revision to deploy there. The cluster selector reads the environment from
the list, so each element lands only on its own clusters. Staging can run a
tagged release while development follows `main`:

```yaml title="elasticsearch-exporter.yaml"
apiVersion: argoproj.io/v1alpha1
kind: ApplicationSet
metadata:
  name: elasticsearch-exporter
spec:
  generators:
    - matrix:
        generators:
          - list:
              elements:
                - environment: development
                  revision: main
                - environment: staging
                  revision: elasticsearch-exporter-v1.3.0
          - clusters:
              selector:
                matchLabels:
                  env: "{{ environment }}"
  template:
    metadata:
      name: "elasticsearch-exporter-{{ name }}"
    spec:
      project: default
      source:
        repoURL: git@github.com:org/repo.git
        targetRevision: "{{ revision }}"
        path: "kustomize/elasticsearch-exporter/overlays/{{ name }}"
      destination:
        server: "{{ server }}"
        namespace: monitoring
```

The `revision` values are fields a tool such as
[Renovate](https://mend.io/renovate) can bump in a pull request. In a monorepo
where `CODEOWNERS` routes each `ApplicationSet` to its team, that pull request
goes to the people who own the deployment.

## Limitations

Every generated parameter is a string unless the `ApplicationSet` sets
`goTemplate: true`. Quote numbers and Booleans in list elements. Nested
maps flatten to dotted keys.

An empty generator result can trigger deletions. If someone removes a
cluster secret by mistake or a bad merge empties a list, the controller can
delete every `Application` the set owned. With the default sync policy,
their resources go with them. Both `preserveResourcesOnDeletion` and a
sync policy of `create-only` offer protection, but you have to opt in.

Template names must be unique across everything the set generates. Two
elements that render the same `metadata.name` yield one `Application` and an
error in the controller’s log about the other.

The cluster generator sees only clusters registered with Argo CD. If you add
a cluster to the fleet and forget to register it, no application will tell
you that the generator skipped it.

## What’s next?

Everything above puts variables into `template.spec.source`. That field is where the real choices are: a chart from a Helm repository, a chart in Git, a Kustomize overlay, or Kustomize inflating a chart. [Pointing an ApplicationSet at Helm and Kustomize: five options](/blog/posts/demystifying-argocd-applicationsets-pt2/) takes them one at a time.
