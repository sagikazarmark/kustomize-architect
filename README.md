# Architect Kustomize Setup

This repository contains a Kustomize-native rendering of the Helm chart in `chart/architect-chart/`.

## Layout

- `base/crds`: cluster-scoped CRDs managed separately from the runtime install
- `base/app`: always-on runtime resources
- `base/config`: shared non-sensitive runtime defaults
- `components/architectd-installer`: optional architectd installer extension
- `components/architect-router`: optional router component
- `components/default-node-selectors`: default scheduling policy using workload role labels
- `components/version`: shared image version pinning for releases
- `overlays/base`: runtime base overlay with shared defaults and pinned versions
- `overlays/default`: runtime install with `architectd-installer`, default node selectors, and pinned versions for optional workloads
- `overlays/live-migration-buffering`: runtime install with the optional router enabled
- `kustomization.yaml`: main install entrypoint that adds required generators

Use `kustomization.yaml` at the repo root for the default install.

Use `overlays/live-migration-buffering` for the router-enabled install.

`overlays/base` and `overlays/default` are layering steps in the composition and do not add the required generators themselves.

## Install

Apply the CRDs first:

```sh
kubectl apply -k base/crds
```

Edit `kustomization.yaml` at the repo root before applying.

Required values in the overlay customization:

- `configMapGenerator`: `clusterName`
- `configMapGenerator`: `kubernetesDistro`
- `secretGenerator`: `machineToken`

Default fallbacks provided by lower-level generators:

- `apiUrl=https://api.architect.io`
- `routerAddr=/ip4/0.0.0.0/tcp/8080`
- `routerIngressIface=eth0`
- `routerGeneric=false`
- `routerPassthroughPorts=`
- `healthCheckProxyImage`
- `shimRuncImage`
- `shimRunscImage`

`base/config` creates `architect-config`, and the repo-root kustomization overrides it with `behavior: merge`, so only cluster-specific values need to be set there.

Release image versions and version-coupled image-string defaults are centralized in `components/version/kustomization.yaml`.

The shared version component also adds `app.kubernetes.io/version` and `app.kubernetes.io/part-of=architect` labels.

Apply the runtime overlay:

```sh
kubectl apply -k .
```

The default overlay stack restores the chart's default node selectors through `components/default-node-selectors`.

- `architectd` on `architect.loopholelabs.io/node=true`
- `architect-admission-controller` on `architect.loopholelabs.io/critical-node=true`
- `architect-control-plane` on `architect.loopholelabs.io/critical-node=true`

To include live migration buffering, use:

```sh
kubectl apply -k overlays/live-migration-buffering
```

Edit `overlays/live-migration-buffering/kustomization.yaml` before applying that variant. It has the same required generator values as the repo root.

That overlay additionally places `architect-router` on `architect.loopholelabs.io/node=true`.

Scheduling is driven by the workload role label `app.kubernetes.io/role`:

- `control-plane` workloads get `architect.loopholelabs.io/critical-node=true`
- `node` workloads get `architect.loopholelabs.io/node=true`

## Required Customization Values

Set these in `kustomization.yaml` before applying the default install, or in `overlays/live-migration-buffering/kustomization.yaml` before applying the router-enabled install:

- `clusterName`
- `kubernetesDistro`
- `machineToken`

The rest of the configuration is generated with defaults.

## Notes

- `overlays/default` enables `components/architectd-installer` and `components/default-node-selectors`.
- `overlays/live-migration-buffering` builds on `overlays/default` and adds `components/architect-router`.
- The upstream Helm chart defines a `ClusterRoleBinding` named `architect:admission-controller` but does not define a matching `ClusterRole`. That inconsistency is preserved here so the manifests remain chart-faithful.
