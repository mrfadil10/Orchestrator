<div align="center">

# ☸️ Inception of Things

**Automated Kubernetes cluster provisioning, containerized microservices, and declarative GitOps delivery with K3s, k3d, Vagrant, ArgoCD, and GitLab CI/CD.**

[![Kubernetes](https://img.shields.io/badge/K3s_%2F_k3d-326CE5?style=for-the-badge&logo=kubernetes&logoColor=white)](https://k3s.io/)
[![Docker](https://img.shields.io/badge/Docker-2496ED?style=for-the-badge&logo=docker&logoColor=white)](https://www.docker.com/)
[![Vagrant](https://img.shields.io/badge/Vagrant-1868F2?style=for-the-badge&logo=vagrant&logoColor=white)](https://www.vagrantup.com/)
[![ArgoCD](https://img.shields.io/badge/ArgoCD-GitOps-EF7B4D?style=for-the-badge&logo=argo&logoColor=white)](https://argo-cd.readthedocs.io/)
[![GitLab CI](https://img.shields.io/badge/GitLab_CI%2FCD-FC6D26?style=for-the-badge&logo=gitlab&logoColor=white)](https://docs.gitlab.com/ee/ci/)

[Overview](#overview) • [Features](#key-features) • [Architecture](#architecture) • [Challenges](#engineering-challenges) • [Quick Start](#quick-start)

</div>

---

## Preview

> **Tip:** Add screenshots of your ArgoCD sync topology, `kubectl get nodes` output, or GitLab pipeline status under `docs/`.
>
> ```md
> ![ArgoCD Application Topology](docs/argocd-sync.png)
> ```

| Multi-Node K3s & Ingress | ArgoCD GitOps Reconciliation |
| :---: | :---: |
| *Reproducible Vagrant VM cluster with Ingress routing* | *Zero-touch declarative sync from Git manifests* |

---

## Overview

**Inception of Things** is an end-to-end DevOps and Kubernetes infrastructure project bridging local virtualization, lightweight cluster provisioning, and automated GitOps continuous delivery. Built from the ground up, it automates cluster bootstrapping and reconciles application rollouts whenever source manifests change in Git.

---

## Key Features

- **Multi-Node K3s on Vagrant** — Reproducibly provisions isolated server and worker Linux VMs with dedicated private networking.
- **Lightweight Local Kubernetes (`k3d`)** — Fast local containerized cluster workflows for deploying and routing multi-service workloads.
- **Declarative GitOps with ArgoCD** — Continuous reconciliation loop watching Git repository state to sync cluster workloads automatically.
- **Automated GitLab CI/CD Pipelines** — Validates container builds, updates deployment manifests, and triggers zero-touch rollouts.
- **Ingress & Namespace Isolation** — Clean Kubernetes namespace separation and host-based Ingress routing across services.

---

## Architecture

| Layer | Technology | Responsibility |
| :--- | :--- | :--- |
| **Virtualization** | Vagrant & Linux VMs | Reproducible multi-VM server/agent topology with dedicated private networking. |
| **Orchestration** | K3s & k3d | Lightweight Kubernetes control plane, worker nodes, namespaces, and Ingress routing. |
| **GitOps Engine** | ArgoCD | Declarative sync loop reconciling cluster workloads automatically against Git manifests. |
| **CI Automation** | GitLab CI/CD & Docker | Automated container builds, manifest updates, and zero-touch deployment rollouts. |

```mermaid
flowchart LR
    Dev["Git Push / Commit"] --> GitLab["GitLab Repository & CI/CD"]
    GitLab -->|Build & Update Manifests| Repo["GitOps Manifests"]
    Repo <-->|Watch & Reconcile| Argo["ArgoCD Controller"]
    Argo -->|Sync Workloads| K8s["K3s / k3d Cluster\n(Namespaces & Ingress)"]
    K8s --- VMs["Vagrant Multi-VM Nodes"]
```

---

## Engineering Challenges

### 1. Deterministic Networking Across Local VMs & Containers
- **Challenge:** Maintaining reliable cluster networking, node registration, and Ingress routing across local VMs and containerized environments.
- **Solution:** Configured explicit Vagrant private-network interfaces, K3s server/agent join tokens, and clean Ingress host rules.

### 2. Eliminating Manual `kubectl apply` Workflows
- **Challenge:** Removing manual deployment steps and configuration drift during application updates.
- **Solution:** Connected GitLab repositories directly to ArgoCD application controllers so every Git push automatically reconciles cluster state.

---

## Quick Start

### Prerequisites

- [Docker](https://docs.docker.com/get-docker/)
- [Vagrant](https://developer.hashicorp.com/vagrant/downloads) & a hypervisor (e.g., VirtualBox / libvirt)
- [k3d](https://k3d.io/) & [kubectl](https://kubernetes.io/docs/tasks/tools/)

### Setup

```bash
# 1. Clone the repository
git clone https://github.com/mrfadil10/Orchestrator.git
cd Orchestrator

# 2. Explore the project parts (adjust directory names to match your repo layout)
ls -la
```

- **Vagrant + K3s setup:** Run `vagrant up` inside the corresponding part directory to provision the server and worker nodes.
- **k3d + ArgoCD setup:** Run the bootstrap script or `k3d cluster create` command inside the corresponding directory, then inspect workloads with `kubectl get all -A`.

> **Note:** Adjust the directory names and bootstrap script commands above to match the exact `p1/`, `p2/`, `p3/`, or `bonus/` layout in your repository.

---

## Author

**Mohammed Fadil** — DevOps / Infrastructure Engineer

[![GitHub](https://img.shields.io/badge/GitHub-mrfadil10-181717?style=flat-square&logo=github)](https://github.com/mrfadil10)
[![LinkedIn](https://img.shields.io/badge/LinkedIn-Mohammed_Fadil-0A66C2?style=flat-square&logo=linkedin)](https://www.linkedin.com/in/mohammed-fadil-38616618b/)
[![Email](https://img.shields.io/badge/Email-mohamedfadel2077@gmail.com-EA4335?style=flat-square&logo=gmail&logoColor=white)](mailto:mohamedfadel2077@gmail.com)
