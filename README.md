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
