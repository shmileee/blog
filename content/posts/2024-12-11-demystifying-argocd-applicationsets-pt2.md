---
title: "Pointing an ApplicationSet at Helm and Kustomize: five options"
description: Compare five ways to deploy Helm charts and Kustomize overlays with Argo CD. See which source fields each option requires and how to enable Helm in Kustomize.
date: 2024-12-11 11:00:00
categories:
  - argocd
  - kubernetes
  - gitops
---

The generators from [the first
post](/blog/posts/demystifying-argocd-applicationsets-pt1/) produce
parameters for the template’s `spec.source` field. This is where newcomers
often get stuck. Argo CD supports four ways to render manifests. Each
requires a different combination of fields. I use five `ApplicationSet`
configurations for Helm and Kustomize. Here’s when I choose each one.

> [!NOTE] Series and versions
>
> This is the second of two posts on `ApplicationSet`. The examples use
> Argo CD 2.x and Kustomize 5 as of December 2024. Repositories, chart
> versions, and paths are placeholders. The
> [`Application` specification](https://argo-cd.readthedocs.io/en/latest/user-guide/application-specification)
> lists every field.

## What `source` needs, by kind

| Field | Helm repo | Chart in Git | Kustomize |
| --- | --- | --- | --- |
| `repoURL` | chart repository | Git repository | Git repository |
| `targetRevision` | chart version | branch or tag | branch or tag |
| `path` | — | chart directory | overlay directory |
| `chart` | chart name | — | — |
| `helm.values` | inline values | inline values | — |
| `helm.valueFiles` | — | files beside it | — |
| `kustomize.*` | — | — | images, patches |

Generator variables can appear in any of these. `{{ metadata.labels.env }}`
inside a `valueFiles` entry is how one set serves several environments.

## Option 1: a chart from a Helm repository

Use this for a third-party chart that needs only a handful of overrides.
You don’t control the chart repository, so you can’t put a values file
there. Inline overrides apply to every application the set generates unless
a generator variable supplies different values.

```yaml
spec:
  template:
    spec:
      source:
        repoURL: https://kubernetes-sigs.github.io/metrics-server
        chart: metrics-server
        targetRevision: 3.12.2
        helm:
          values: |
            fullnameOverride: metrics-server
```

## Option 2: a chart in Git

Use this when a chart needs a separate values file for each environment.
Put the values files in a directory in your repository alongside a
`Chart.yaml` that declares the upstream chart as a dependency.

```yaml
spec:
  generators:
    - clusters: {}
  template:
    spec:
      source:
        repoURL: git@github.com:org/repo.git
        targetRevision: main
        path: charts/vault
        helm:
          valueFiles:
            - common-values.yaml
            - "{{ metadata.labels.env }}-values.yaml"
```

```yaml title="charts/vault/Chart.yaml"
apiVersion: v2
name: vault
version: 1.0.0
dependencies:
  - name: vault
    version: 0.28.1
    repository: https://helm.releases.hashicorp.com
```

The dependency is a subchart, so nest every value in those files under
the dependency’s name, `vault:`.

## Option 3: a Kustomize directory

Use this for your own manifests. The `path` field names a directory with a
`kustomization.yaml` file, and Argo CD runs `kustomize build` on it.

```yaml
spec:
  template:
    spec:
      source:
        repoURL: git@github.com:org/repo.git
        targetRevision: main
        path: kustomize/overlays/production
```

## Option 4: a chart inflated by Kustomize

Use this for a third-party chart that needs patches after rendering.
Kustomize’s `helmCharts` field downloads and renders the chart, and
Kustomize applies the rest of the configuration to the result. The
`ApplicationSet` points at the directory exactly as in option 3.

```yaml title="kustomize/grafana/kustomization.yaml"
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
helmCharts:
  - name: grafana
    version: 8.5.1
    repo: https://grafana.github.io/helm-charts
    valuesFile: values.yaml
patches:
  - path: ingress-patch.yaml
```

Argo CD does not inflate charts by default. The repo server runs
`kustomize build` without `--enable-helm`, and a kustomization with
`helmCharts` fails with `must specify --enable-helm` until the option is
added to the build flags in `argocd-cm`:

```yaml title="argocd-cm.yaml"
apiVersion: v1
kind: ConfigMap
metadata:
  name: argocd-cm
  namespace: argocd
data:
  kustomize.buildOptions: --enable-helm
```

For a long time, this field supported only one values file per chart.
Kustomize 5 added `additionalValuesFiles`, so you can combine shared and
environment-specific values without resorting to option 5. You may still
need it if several overlays share the chart definition itself.

## Option 5: `HelmChartInflationGenerator`

> [!WARNING] Deprecated generator
>
> `HelmChartInflationGenerator` is deprecated in favor of `helmCharts`,
> which now accepts the same fields. The generator still has one advantage
> over a `helmCharts` entry. Several overlays can share a single definition
> in a base directory. Each overlay references that definition and merges
> its own `values.yaml` over the base values.

This setup works for a third-party chart with several overlays, each
adding its own values to a shared set. The generator lives in a base
directory, and each overlay supplies a `values.yaml` file.

```yaml title="kustomize/argocd/base/helm-generator.yaml"
apiVersion: builtin
kind: HelmChartInflationGenerator
metadata:
  name: argocd-helm-chart
name: argo-cd
version: 7.7.7
repo: https://argoproj.github.io/argo-helm
releaseName: argo
namespace: argocd
includeCRDs: true
valuesFile: values.yaml
valuesMerge: override
```

```yaml title="kustomize/argocd/overlays/production/kustomization.yaml"
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: argocd
generators:
  - ../../base/helm-generator.yaml
resources:
  - ../../shared
```

Every overlay needs its own `values.yaml` file because Kustomize resolves
`valuesFile` relative to the overlay that runs the generator. Leave the file
empty if the overlay has nothing to add. The `ApplicationSet` points at
the overlay, and `--enable-helm` applies here too.

```yaml
spec:
  template:
    spec:
      source:
        repoURL: git@github.com:org/repo.git
        targetRevision: main
        path: kustomize/argocd/overlays/production
```

## Limitations

Four rendering paths in one field mean four ways to get it wrong. When
something fails, look in the repo server’s logs for the error. To see what
Argo CD will actually apply, run `helm template`,
`kustomize build --enable-helm`, or `argocd app manifests <app>`. I consider
a review of a `source` change incomplete until one of those commands has run.

Options 4 and 5 download the chart on every render. A repo server that
renders many applications from the same chart fetches it repeatedly. If
the chart repository goes down, all those renders fail at once.

The meaning of `targetRevision` depends on the source. It’s a chart version
for a Helm repository and a Git ref otherwise. A generator that supplies
it needs to know which kind of source it’s configuring.

Option 5 will not last. Kustomize keeps the generator for compatibility, and a
future release may drop it. The overlays that share one generator are the ones
to migrate first, each getting a `helmCharts` entry of its own.
