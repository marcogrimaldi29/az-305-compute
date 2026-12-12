---
layout: default
title: "04 — Azure Container Instances"
nav_order: 5
description: "Deep dive into Azure Container Instances for AZ-305: Designing Microsoft Azure Infrastructure Solutions — features, SKUs, integration patterns, and exam scenarios."
permalink: /04-container-instances/
mermaid: true
---

# 📦 Azure Container Instances
{: .no_toc }

**Serverless containers — fastest way to run a container in Azure, no orchestration needed**
{: .fs-5 .fw-300 }

[← Back to Home](/az-305-compute/){: .back-to-home }

---

## Table of Contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Product Overview

Azure Container Instances (ACI) is the **simplest and fastest way to run containers in Azure** — no VMs, no orchestrators, no cluster management. You define a container image, CPU and memory, and ACI runs it in seconds, billing per second of use.

ACI is designed for **short-lived, isolated, or burst workloads** where you need container flexibility without the overhead of Kubernetes or VMSS. It is also used as the **burst layer for AKS virtual nodes**.

```mermaid
flowchart LR
    subgraph ACI["Azure Container Instance"]
        CG["Container Group\n(shared network + lifecycle)"]
        C1["Container 1\n(main app)"]
        C2["Container 2\n(sidecar / init)"]
        CG --> C1
        CG --> C2
    end
    REG["Azure Container Registry\nor Docker Hub"] -->|pull image| ACI
    ACI -->|outbound| VNet["VNet (via subnet delegation)"]
    USER["Client"] -->|public IP / FQDN| ACI
```

Diagram: a container instance runs a container group with a main app container and a sidecar. It pulls its image from Azure Container Registry or Docker Hub, serves clients on a public IP or FQDN, and reaches a VNet through subnet delegation.
{: .diagram-caption}

---

## Core Concepts

### Container Groups
A **container group** is the top-level ACI resource — a collection of containers scheduled on the same host that share a network (IP address, ports) and storage (volume mounts). This is analogous to a Kubernetes Pod.

| Property | Detail |
|----------|--------|
| Shared lifecycle | All containers in a group start and stop together |
| Shared network | One IP address; containers communicate on localhost |
| Multi-container | Supported — run a sidecar or init container alongside the main app |
| OS | Windows or Linux (not mixed in the same group) |

### Restart Policies

| Policy | Behaviour | Use Case |
|--------|-----------|----------|
| **Always** | Restart on any exit | Long-running services |
| **OnFailure** | Restart only on non-zero exit code | Batch jobs that may fail |
| **Never** | Never restart | One-off tasks, CI steps |

> ⚠️ **Exam Caveat — Restart Policy for Batch Jobs:** For a batch job that must run to completion and then stop, use **`OnFailure`** — the container restarts if it crashes but terminates normally on success. `Never` is for single-run tasks where even crashes should not retry.

---

## Limits & Quotas

| Resource | Limit |
|----------|-------|
| Max vCPUs per standard container group | **31 vCPU** ("big containers"; above 4 vCPU may need a quota increase or another region) |
| Max memory per standard container group | **240 GB** |
| Confidential container group | 31 vCPU / 180 GB |
| Spot container group (preview) | 4 vCPU / 16 GB |
| Max containers per group | 60 |
| Max volumes per group | 20 |
| GPU support | ❌ — ACI GPU containers were **retired on 14 July 2025** |
| CPU architecture | x64 (AMD64) images only, no ARM64 |

> ⚠️ **Exam Caveat:** ACI no longer has a 4 vCPU / 16 GB ceiling — a standard container group can reach **31 vCPU and 240 GB**. But ACI has **no GPUs** and **no autoscaling**. For GPU containers, use **Container Apps serverless GPUs** or an **AKS GPU node pool**. For workloads that must scale automatically, use Container Apps or AKS.

---

## Networking

| Mode | Description |
|------|-------------|
| **Public IP** | Default; container group gets a public IP and optional FQDN |
| **VNet integration** | Deploy into a dedicated subnet (delegated to `Microsoft.ContainerInstance/containerGroups`); gets a private IP |
| **No public IP** | VNet-only deployment for fully private access |

> ⚠️ **Exam Caveat — ACI VNet Restrictions:** A container group deployed into a VNet subnet gets a **private IP only** — no public IP or DNS label. For outbound connectivity, a **NAT gateway** on the subnet is the only supported configuration; it also gives the group a static outbound IP. ACI doesn't support private endpoints: VNet deployment is how you make it private.

---

## Storage — Persistent Volumes

ACI containers are ephemeral by default. For persistence, mount an **Azure Files** share:

| Volume Type | Detail |
|-------------|--------|
| **Azure Files** | SMB share; the **only persistent** volume — data survives container restarts |
| **Empty dir** | Ephemeral; shared between containers in the same group |
| **Secret** | Mounts secret values as files |
| **gitRepo** | Clones a Git repo at container start |

Volume mounts are Linux-only. Azure Disk (block storage) isn't a supported ACI volume type.

---

## Availability & Scale

| Feature | Detail |
|---------|--------|
| **Availability zones** | A container group is **zonal**: pin it to one zone. For zone resilience, run 2+ container groups in different zones |
| **NGroups** | Keep a set number of identical container groups running, with rolling upgrades, multiple zones, and load-balancer ingress |
| **Standby pools** | Pre-created container groups for fast start (not zone-resilient) |
| **Scaling** | No autoscaling — create more container groups through the API or NGroups |

> ⚠️ **Exam Caveat — ACI is not zone-redundant by default:** A single container group lives in one zone (or no specific zone). To survive a zone failure, deploy container groups in several zones or use **NGroups** across zones, and route traffic to them yourself, for example with Application Gateway.

---

## Security

| Feature | Detail |
|---------|--------|
| **Managed Identity** | System or user-assigned; access Key Vault, Storage, and other Entra-protected services |
| **Confidential containers** | Hardware-based TEE for sensitive data workloads |
| **Private image registry** | Pull from ACR using a **user-assigned** managed identity (system-assigned isn't supported for image pull) or registry credentials |
| **Secret environment variables** | Variables marked as secret are not shown in portal/CLI |

---

## Pricing

ACI is billed per second of execution:

| Resource | Billing |
|----------|---------|
| vCPU | Per vCPU-second |
| Memory | Per GB-second |
| Windows containers | Higher rate than Linux |
| Spot containers (preview) | Up to ~70% cheaper; can be preempted; no availability zones |

> ⚠️ **Exam Caveat — ACI Cost vs AKS:** ACI is cheapest for **infrequent, short-lived containers**. For containers that run continuously (hours per day), AKS or App Service is more cost-effective — ACI's per-second billing adds up for long-running workloads.

---

## Common Exam Scenarios

| Scenario | Answer |
|----------|--------|
| Run a one-off scheduled batch container job | **ACI** with `OnFailure` restart policy |
| Burst AKS capacity immediately without new nodes | **AKS Virtual Nodes** (backed by ACI) |
| Simple container with no orchestration, no long running | **ACI** |
| Container needs >31 vCPU or >240 GB RAM | **AKS or VMSS** (not ACI) |
| Container needs a GPU | **Container Apps serverless GPUs** or **AKS GPU node pool** (ACI GPUs retired) |
| Interruptible container job at the lowest price | **ACI Spot containers** (preview) |
| Keep N container groups running across zones with rolling upgrades | **ACI NGroups** |
| Container must be on a private VNet only | **ACI with VNet subnet delegation** |
| Run sidecar alongside main container, shared network | **ACI Container Group** (multi-container) |
| Persistent storage across container restarts | **ACI + Azure Files volume mount** |
| Cheapest compute for a 5-minute nightly container job | **ACI** (pay-per-second, ~5 min billing) |
