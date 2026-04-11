# Architect Kustomize Setup

This repository contains the Kustomize manifests for installing [Architect](https://architect.io) on Kubernetes.

Official documentation is available at [loopholelabs.io/docs](https://loopholelabs.io/docs).

If you want to install Architect with Helm instead of Kustomize,
check out the [official installation docs](https://loopholelabs.io/docs/installation).

## Quickstart

1. Create a cluster in Architect and generate a machine token. See the [official docs](https://loopholelabs.io/docs).
2. Create a local `kustomization.yaml`:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: architect-system
resources:
  - github.com/sagikazarmark/kustomize-architect//overlays/default
configMapGenerator:
  - behavior: merge
    name: architect-config
    literals:
      - clusterName=REPLACE_ME
      - kubernetesDistro=REPLACE_ME
secretGenerator:
  - name: architect-secrets
    literals:
      - machineToken=REPLACE_ME
```

3. Replace `machineToken` and `clusterName`, then set `kubernetesDistro` for your cluster.
4. Apply the CRDs:

```sh
kustomize build github.com/sagikazarmark/kustomize-architect//base/crds | kubectl apply -f -
```

5. Apply the runtime resources:

```sh
kustomize build . | kubectl apply -f -
```

## Layout

- `base/crds`: cluster-scoped CRDs managed separately from the runtime install
- `base/app`: always-on runtime resources
- `base/config`: shared non-sensitive runtime defaults
- `components/architectd-installer`: optional architectd installer extension
- `components/architect-router`: optional router component
- `components/default-node-selectors`: default scheduling policy using workload role labels
- `components/version`: shared image version pinning for releases
- `overlays/base`: runtime base overlay with shared defaults
- `overlays/default`: runtime install with `architectd-installer` and default node selectors
- `overlays/live-migration-buffering`: runtime install with the optional router enabled
- `kustomization.yaml`: repository-local entrypoint used for development in this repo

When consuming this repository, import one of the overlays into your own local `kustomization.yaml`.

The overlays under `overlays/` are the supported remote import targets.

## Install

Apply the CRDs first:

```sh
kustomize build github.com/sagikazarmark/kustomize-architect//base/crds | kubectl apply -f -
```

Create or edit a local `kustomization.yaml` before applying.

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

`base/config` creates `architect-config`, and your local `kustomization.yaml` overrides it with `behavior: merge`, so only cluster-specific values need to be set there.

Release image versions and version-coupled image-string defaults are centralized in `components/version/kustomization.yaml` and applied by the imported overlay.

The shared version component also adds `app.kubernetes.io/version` and `app.kubernetes.io/part-of=architect` labels.

Apply the runtime overlay:

```sh
kustomize build . | kubectl apply -f -
```

The default overlay stack restores the default node selectors through `components/default-node-selectors`.

- `architectd` on `architect.loopholelabs.io/node=true`
- `architect-admission-controller` on `architect.loopholelabs.io/critical-node=true`
- `architect-control-plane` on `architect.loopholelabs.io/critical-node=true`

To include live migration buffering, update your local `kustomization.yaml` to point at `github.com/sagikazarmark/kustomize-architect//overlays/live-migration-buffering` instead of `github.com/sagikazarmark/kustomize-architect//overlays/default`, then apply:

```sh
kustomize build . | kubectl apply -f -
```

That overlay additionally places `architect-router` on `architect.loopholelabs.io/node=true`.

Scheduling is driven by the workload role label `app.kubernetes.io/role`:

- `control-plane` workloads get `architect.loopholelabs.io/critical-node=true`
- `node` workloads get `architect.loopholelabs.io/node=true`

## Required Customization Values

Set these in your local `kustomization.yaml` before applying:

- `clusterName`
- `kubernetesDistro`
- `machineToken`

The rest of the configuration is generated with defaults.

## Notes

- `overlays/default` enables `components/architectd-installer` and `components/default-node-selectors`.
- `overlays/live-migration-buffering` builds on `overlays/default` and adds `components/architect-router`.
