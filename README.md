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
namespace: architect
resources:
  - github.com/sagikazarmark/kustomize-architect//overlays/default
configMapGenerator:
  - behavior: merge
    name: architect-config
    literals:
      - clusterName=REPLACE_ME_CLUSTER_NAME
      - kubernetesDistro=generic
secretGenerator:
  - name: architect-secrets
    literals:
      - machineToken=REPLACE_ME_MACHINE_TOKEN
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

The provided overlays create the default `architect` namespace automatically.

## Advanced Customization

Architect control plane components often make sense to run on the Kubernetes control plane nodes themselves, especially on clusters installed with `kubeadm`.

If your control plane nodes are tainted with `node-role.kubernetes.io/control-plane:NoSchedule`, you can add a toleration in your `kustomization.yaml`:

```yaml
apiVersion: kustomize.config.k8s.io/v1beta1
kind: Kustomization
namespace: architect
resources:
  - github.com/sagikazarmark/kustomize-architect//overlays/default
configMapGenerator:
  - behavior: merge
    name: architect-config
    literals:
      - clusterName=REPLACE_ME_CLUSTER_NAME
      - kubernetesDistro=generic
secretGenerator:
  - name: architect-secrets
    literals:
      - machineToken=REPLACE_ME_MACHINE_TOKEN
patches:
  - target:
      group: apps
      version: v1
      kind: Deployment
      labelSelector: app.kubernetes.io/role=control-plane
    patch: |-
      apiVersion: apps/v1
      kind: Deployment
      metadata:
        name: control-plane-toleration
      spec:
        template:
          spec:
            tolerations:
              - key: node-role.kubernetes.io/control-plane
                operator: Exists
                effect: NoSchedule
```

This applies the toleration to the Architect control plane deployments without changing the node daemonsets.

## S3 Checkpoint Storage

The daemon can upload/download persistent checkpoints to/from S3
(used by `PersistentCheckpoint` resources with `storage: s3`).

To enable it, add the S3 configuration to the secret in your `kustomization.yaml`:

```yaml
secretGenerator:
  - name: architect-secrets
    literals:
      - machineToken=REPLACE_ME_MACHINE_TOKEN
      - s3Endpoint=REPLACE_ME
      - s3Region=REPLACE_ME
      - s3AccessKeyID=REPLACE_ME
      - s3SecretAccessKey=REPLACE_ME
      - s3Bucket=REPLACE_ME
```

All S3 keys are optional: the daemon runs without them, but S3 checkpoint storage will be unavailable.
