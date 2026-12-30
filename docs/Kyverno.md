# 🛡️ Policy Management with Kyverno

> 📘 See [concepts/PolicyAsCode.md](./concepts/PolicyAsCode.md) for how admission control and policy-as-code work.

This guide demonstrates how to implement Kubernetes policy management using Kyverno, a policy engine designed for Kubernetes that enables security, compliance, and governance through declarative policies.

## Overview

Kyverno provides policy management for Kubernetes clusters through:

- **Admission Control**: Validate, mutate, and generate resources
- **Background Scanning**: Continuous compliance monitoring
- **Policy Violations**: Real-time policy enforcement
- **Security Governance**: Enforce security best practices
- **Resource Management**: Standardize resource configurations

## Cluster Configuration

```yaml
# kind-config.yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
    extraPortMappings:
      - containerPort: 80
        hostPort: 80
        protocol: TCP
```

## 1. Install and Configure Kyverno

### Create Kind Cluster

```bash
kind create cluster --config kind-config.yaml
```

### Install Kyverno using Helm

```bash
helm repo add kyverno https://kyverno.github.io/kyverno/
helm repo update
helm install kyverno kyverno/kyverno -n kyverno --create-namespace --version 3.9.2
```

> The version is pinned on purpose. Chart `3.9.2` installs Kyverno 1.19, the last release that runs
> `ClusterPolicy`, the type every policy in this repo uses. Kyverno 1.20 rejects them until they are
> [migrated to the new policy types](https://kyverno.io/docs/guides/migration-to-cel/).

### Verify Installation

```bash
kubectl get pods -n kyverno
```


## 2. Policy Enforcement in Action

### Apply Policies Manifests

```bash
kubectl apply -f kyverno/policies/

# Verify Applied Policies
kubectl get clusterpolicy
```

<div align="center">
<img src="./assets/kyverno/kyverno-clusterpolicy.png" alt="Kyverno Cluster Policies" width="100%">
</div>

### Image Tag Validation

When attempting to deploy with `latest` tag:

<div align="center">
<img src="./assets/kyverno/kyverno-image-latest.png" alt="Deployment with Latest Tag" width="100%">
</div>

The policy blocks the deployment:

<div align="center">
<img src="./assets/kyverno/kyverno-image-error.png" alt="Kyverno Image Tag Error" width="100%">
</div>

### Label Validation

When deploying without required labels:

<div align="center">
<img src="./assets/kyverno/kyverno-label.png" alt="Deployment without Labels" width="100%">
</div>

The policy enforcement blocks the deployment:

<div align="center">
<img src="./assets/kyverno/kyverno-label-error.png" alt="Kyverno Label Error" width="100%">
</div>

### Image Signature Verification (Supply Chain Signing)

Beyond tag/label validation, Kyverno can also enforce that only *signed* images are admitted —
see [`kyverno/policies/verify-ghcr-image-signatures.yaml`](../kyverno/policies/verify-ghcr-image-signatures.yaml),
which uses `verifyImages` to require a valid keyless Sigstore signature (cosign) before admitting
any GHCR image into `mern-devops`. Full walkthrough — the signing pipeline that produces those
signatures, and testing the signed/unsigned cases against this policy — in
[GitHubActions.md](./GitHubActions.md), concept background in
[concepts/SupplyChainSecurity.md](./concepts/SupplyChainSecurity.md).

## Policy Testing

```bash
# Test policy with dry-run
kubectl apply --dry-run=server -f deployment.yaml

# Check policy violations in background
kubectl describe policyreport -n <namespace>
```

![k8s-dry-run](./assets/kubernetes/k8s-dry-run.png)
