# 🌿 Compare the Branches

Not sure where to start? Use [`begineer`](https://github.com/atkaridarshan04/cloudnative-devops-blueprint/tree/begineer) if this is new to you, and `main` if you want to study one tool at a time.

| | [`begineer`](https://github.com/atkaridarshan04/cloudnative-devops-blueprint/tree/begineer) | [`main`](https://github.com/atkaridarshan04/cloudnative-devops-blueprint/tree/main) | [`domain-and-tls`](https://github.com/atkaridarshan04/cloudnative-devops-blueprint/tree/domain-and-tls) | [`prod`](https://github.com/atkaridarshan04/cloudnative-devops-blueprint/tree/prod) |
|---|---|---|---|---|
| **Good for** | Learning the basic flow | Studying one tool at a time | HTTPS and single sign-on | Running everything together |
| **Cluster** | `kind` | `kind`, or AWS EKS | `kind` | AWS EKS, or `kind` |
| **Way in** | Ingress | Ingress or Gateway API | Gateway API | Gateway API |

## Build and release

| | `begineer` | `main` | `domain-and-tls` | `prod` |
|---|---|---|---|---|
| **Build images** | Jenkins | Jenkins, GitHub Actions | — | — |
| **Configuration** | Helm, Kustomize | Helm, Kustomize | Helm | Kustomize |
| **GitOps** | Argo CD | Argo CD | Argo CD | Argo CD |
| **Promotion** | — | Kargo | — | Kargo |
| **Canary releases** | — | Argo Rollouts | Argo Rollouts | Argo Rollouts |
| **Terraform** | — | Optional | — | Yes |

`domain-and-tls` and `prod` do not build images. They use ones that are already in a registry.

## Security

| | `begineer` | `main` | `domain-and-tls` | `prod` |
|---|---|---|---|---|
| **Secrets** | Vault, External Secrets | Vault, External Secrets | — | Vault, External Secrets |
| **Policies** | — | Kyverno, Pod Security Admission | — | Kyverno, Pod Security Admission |
| **Network rules** | — | NetworkPolicies | — | NetworkPolicies |
| **Service mesh** | — | Istio | — | Istio |
| **Signed images** | — | cosign | — | — |
| **Domain and HTTPS** | — | — | cert-manager | cert-manager |
| **Single sign-on** | — | — | GitHub login | GitHub login |

## Running it

| | `begineer` | `main` | `domain-and-tls` | `prod` |
|---|---|---|---|---|
| **Metrics** | Prometheus, Grafana | Prometheus, Grafana | Prometheus, Grafana | Prometheus, Grafana, Kiali |
| **Logs** | — | Fluent Bit, Loki | — | — |
| **Load and failure tests** | — | Locust, Chaos Mesh | — | — |
| **Backups** | — | — | — | Velero |

[← Back to the README](../README.md)
