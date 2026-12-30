# 🚀 CloudNative DevOps Blueprint

[![Docker](https://img.shields.io/badge/Docker-2496ED?logo=docker&logoColor=white)](https://www.docker.com/)
[![Kubernetes](https://img.shields.io/badge/Kubernetes-326CE5?logo=kubernetes&logoColor=white)](https://kubernetes.io/)
[![Helm](https://img.shields.io/badge/Helm-0F1689?logo=helm&logoColor=white)](https://helm.sh/)
[![Terraform](https://img.shields.io/badge/Terraform-7B42BC?logo=terraform&logoColor=white)](https://www.terraform.io/)
[![AWS EKS](https://img.shields.io/badge/AWS%20EKS-FF9900?logo=amazon-eks&logoColor=white)](https://aws.amazon.com/eks/)
[![Jenkins](https://img.shields.io/badge/Jenkins-D24939?logo=jenkins&logoColor=white)](https://www.jenkins.io/)
[![ArgoCD](https://img.shields.io/badge/ArgoCD-EF7B4D?logo=argo&logoColor=white)](https://argoproj.github.io/cd/)
[![Istio](https://img.shields.io/badge/Istio-466BB0?logo=istio&logoColor=white)](https://istio.io/)
[![HashiCorp Vault](https://img.shields.io/badge/HashiCorp%20Vault-FFEC13?logo=vault&logoColor=black)](https://www.vaultproject.io/)
[![Grafana](https://img.shields.io/badge/Grafana-F46800?logo=grafana&logoColor=white)](https://grafana.com/)
[![License: MIT](https://img.shields.io/badge/License-MIT-yellow.svg)](https://opensource.org/licenses/MIT)

A small MERN book store app, and everything needed to build it, ship it and run it on Kubernetes. Each tool has its own guide that you can follow alone, on a local `kind` cluster or on AWS EKS.

## 🌟 How it fits together

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="./docs/assets/diagrams/deployment-flow-dark.svg">
  <img src="./docs/assets/diagrams/deployment-flow-light.svg" alt="Two ways to build. Jenkins scans the code, pushes images to Docker Hub and commits the new tag to Git. GitHub Actions scans, signs and pushes images to GHCR. Kargo watches GHCR for new versions and opens a pull request that a person merges. Argo CD watches Git and syncs the cluster, Kyverno checks each request, and Argo Rollouts replaces the pods step by step. Istio encrypts calls from the backend to mongodb. External Secrets copies the database password from Vault. Metrics go to Prometheus and logs to Loki, and Grafana shows both." width="100%">
</picture>

Most guides run one tool on its own cluster. The picture shows how the pieces fit when you put them together; no single guide builds all of it at once. There are two ways to build because they teach different things: Jenkins is the classic pipeline, and GitHub Actions adds [signed images](./docs/concepts/SupplyChainSecurity.md).

## 🌿 Pick a branch

Each branch works on its own and has its own README.

| If you want to… | Go to |
|---|---|
| Learn the basic flow first | [`begineer`](https://github.com/atkaridarshan04/cloudnative-devops-blueprint/tree/begineer) |
| See every tool, with one guide each | `main` (you are here) |
| Add your own domain, HTTPS and GitHub login | [`domain-and-tls`](https://github.com/atkaridarshan04/cloudnative-devops-blueprint/tree/domain-and-tls) |
| Run it all together on AWS | [`prod`](https://github.com/atkaridarshan04/cloudnative-devops-blueprint/tree/prod) |

[Compare the branches in detail →](./docs/Branches.md)

## 📚 Guides

New here? Start with [Docker](./docs/Docker.md), then [Kubernetes](./docs/Kubernetes.md), then pick what interests you.

### Build and deploy

| What you do | Guide | Why it works this way |
|---|---|---|
| Run the app in containers | [Docker](./docs/Docker.md) | — |
| Deploy it to a cluster | [Kubernetes](./docs/Kubernetes.md) | [Ingress vs Gateway API](./docs/concepts/IngressVsGatewayAPI.md) |
| Package it for each environment | [Helm](./docs/Helm.md), [Kustomize](./docs/Kustomize.md) | [Helm vs Kustomize](./docs/concepts/HelmVsKustomize.md) |
| Create the AWS cluster | [Terraform](./docs/Terraform.md) | — |
| Build, scan and push images | [Jenkins](./docs/Jenkins.md) | — |
| Sign images and list what is in them | [GitHub Actions](./docs/GitHubActions.md) | [Supply chain security](./docs/concepts/SupplyChainSecurity.md) |

### Release

| What you do | Guide | Why it works this way |
|---|---|---|
| Let the cluster follow Git | [Argo CD](./docs/ArgoCD.md) | [GitOps](./docs/concepts/GitOps.md) |
| Move a version from dev to prod | [Kargo](./docs/Kargo.md) | [Kargo](./docs/concepts/Kargo.md) |
| Release in small steps | [Argo Rollouts](./docs/ArgoRollouts.md) | [Progressive delivery](./docs/concepts/ProgressiveDelivery.md) |

### Secure

| What you do | Guide | Why it works this way |
|---|---|---|
| Keep passwords out of Git | [External Secrets](./docs/ExternalSecrets.md) | [Secrets management](./docs/concepts/SecretsManagement.md) |
| Refuse unsafe configuration | [Kyverno](./docs/Kyverno.md) | [Policy as code](./docs/concepts/PolicyAsCode.md) |
| Encrypt traffic between pods | [Istio](./docs/Istio.md) | [Service mesh](./docs/concepts/ServiceMesh.md) |
| Block traffic you do not need | [Network policies](./docs/concepts/NetworkPolicies.md) | same page |
| Limit what a pod can do | [Kubernetes](./docs/Kubernetes.md) | [Hardening](./docs/concepts/PodSecurityHardening.md), [Admission](./docs/concepts/PodSecurityAdmission.md) |

### Watch and test

| What you do | Guide |
|---|---|
| See metrics and get alerts | [Monitoring](./docs/Monitoring.md) |
| Know what to do when an alert fires | [Alert runbooks](./docs/AlertRunbooks.md) |
| Search the logs | [Logging](./docs/Logging.md) |
| Load test and scale | [Stress test](./docs/StressTest.md) |
| Break things on purpose | [Chaos engineering](./docs/ChaosEngineering.md), [why do it](./docs/concepts/ChaosEngineering.md) |

## 🏷️ App versions

The app comes in three versions, `1.0.0` (blue), `2.0.0` (red) and `3.0.0` (purple), so you can see a release happen on the page. [Screenshots and build steps](./src/README.md)

## 📄 License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

---

<div align="center">

**⭐ Star this repository if you find it helpful!**

<!-- *Built with ❤️ for the DevOps community* -->

</div>
