---
layout: default
title: "03 — Azure Kubernetes Service"
nav_order: 4
description: "Deep dive into Azure Kubernetes Service for AZ-305: Designing Microsoft Azure Infrastructure Solutions — features, SKUs, integration patterns, and exam scenarios."
permalink: /03-aks/
mermaid: true
---

# 🐳 Azure Kubernetes Service (AKS)
{: .no_toc }

**Fully managed Kubernetes — microservices orchestration with full control**
{: .fs-5 .fw-300 }

[← Back to Home](/az-305-compute/){: .back-to-home }

---

## Table of Contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Product Overview

Azure Kubernetes Service (AKS) is a **managed Kubernetes service** that offloads cluster control-plane management (API server, etcd, scheduler) to Azure — you only manage and pay for the **worker nodes**. AKS is the right choice when you need **full Kubernetes flexibility**: custom controllers, advanced networking, stateful workloads, GPU scheduling, or fine-grained resource control at scale.

```mermaid
flowchart TD
    subgraph AKS["AKS Cluster"]
        CP["Control Plane\n(Azure-managed, free)"]
        subgraph NP["Node Pools"]
            SYS["System Node Pool\n(kube-system, DNS, metrics)"]
            USR["User Node Pool(s)\n(application workloads)"]
            SPT["Spot Node Pool\n(optional, interruptible)"]
        end
        CP --> NP
    end
    subgraph Net["Networking"]
        OVL["Azure CNI Overlay\n(recommended default)"]
        PSN["Azure CNI Pod Subnet\n(pod IPs from VNet)"]
        KBN["Kubenet\n(legacy, retires 31 Mar 2028)"]
    end
    subgraph Add["Add-ons & Integrations"]
        MON["Azure Monitor\n(Container Insights)"]
        KV["Key Vault\n(CSI driver)"]
        ACR["Azure Container Registry"]
        KEDA["KEDA\n(event-driven scaling)"]
        DAPR["Dapr\n(sidecar mesh)"]
    end
    AKS --> Net
    AKS --> Add
```

Diagram: an AKS cluster's Azure-managed control plane runs system, user and Spot node pools. The cluster's networking is Azure CNI Overlay, Azure CNI Pod Subnet or the retiring kubenet, and it integrates with Azure Monitor, Key Vault, Container Registry, KEDA and Dapr.
{: .diagram-caption}

---

## Node Pools

| Pool Type | Purpose | Notes |
|-----------|---------|-------|
| **System** | Runs Kubernetes system pods (DNS, metrics-server) | Every cluster needs at least one; taint prevents app pods |
| **User** | Runs application workloads | One or more; different VM sizes per pool |
| **Spot** | Uses Azure Spot VMs — up to 90% cheaper | Evictable; use for fault-tolerant batch workloads |
| **Virtual nodes** | Burst to Azure Container Instances | Instant scale-out without provisioning nodes; Linux pods only. **Virtual Nodes v2** (preview, cluster extension) is replacing the original add-on |

> ⚠️ **Exam Caveat — System vs User Node Pool:** You cannot delete the system node pool while the cluster exists. For compliance or isolation, application workloads should use a **dedicated User node pool** with taints/tolerations to prevent system pods from co-locating.

---

## Networking
{: #networking }

| Mode | How Pods Get IPs | Pros | Cons |
|------|-----------------|------|------|
| **Azure CNI Overlay** (recommended) | Pods on a private overlay CIDR; only nodes use VNet IPs | Conserves VNet IPs, up to 5,000 nodes, simple setup, Linux and Windows | Pods aren't directly reachable from outside the cluster (pod-initiated traffic only) |
| **Azure CNI Pod Subnet** (recommended) | Each pod gets a real VNet IP from a separate pod subnet (dynamic allocation) | Direct pod access both ways from VNet, peered VNets, and on-prem | Needs VNet IP space planning |
| **Azure CNI Node Subnet** (legacy) | Pods get VNet IPs from the node subnet, reserved per node up front | Direct pod access both ways | Inefficient IP use; limited scale |
| **Kubenet** (legacy) | NAT from node IP; pods on a separate address space | Small IP footprint | **Retires 31 March 2028**; max 400 nodes, Linux only, needs route tables/UDRs; migrate to CNI Overlay |
| **Azure CNI Powered by Cilium** | eBPF data plane on top of Overlay or Pod Subnet | High performance, built-in network policy, observability | Data plane choice, not an IP mode |

> ⚠️ **Exam Caveat — Which networking mode?** If the scenario mentions **pods must be directly reachable from on-premises** or from other VNet resources **without NAT**, the answer is **Azure CNI Pod Subnet** (pods get real VNet IPs). Azure CNI Overlay and kubenet only allow **pod-initiated** connections to on-prem. If the scenario stresses **conserving VNet IP addresses**, the answer is **Azure CNI Overlay** — kubenet is retiring and is no longer the right answer for new clusters.

### Network Policy

| Engine | Notes |
|--------|-------|
| **Cilium** | eBPF-based; built into Azure CNI Powered by Cilium — the recommended option |
| **Calico** | Open-source; works with the Azure iptables data plane and with kubenet |
| **Azure Network Policy Manager (NPM)** | Legacy: support ended on Windows nodes on 30 Sep 2026 and ends on Linux nodes on 30 Sep 2028 |

---

## RBAC & Security

| Feature | Detail |
|---------|--------|
| **Kubernetes RBAC** | Role/ClusterRole + RoleBinding/ClusterRoleBinding inside the cluster |
| **Azure RBAC for Kubernetes** | Entra ID groups/users mapped to Kubernetes RBAC — no kubeconfig credential management |
| **Workload Identity** | Pods authenticate to Azure services via Entra ID managed identity (replaces Pod Identity) |
| **Key Vault CSI Driver** | Mount secrets from Azure Key Vault directly into pod file systems |
| **Microsoft Defender for Containers** | Runtime threat detection, image scanning, Kubernetes audit log analysis |
| **Private cluster** | AKS API server exposed only on a private IP within the VNet |

> ⚠️ **Exam Caveat — Azure RBAC vs Kubernetes RBAC:** With **Azure RBAC for Kubernetes**, you manage access through Entra ID and Azure role assignments — no need to distribute kubeconfig files or manage local Kubernetes accounts. This is the preferred model for enterprise environments.

---

## Scaling

| Mechanism | Description |
|-----------|-------------|
| **Horizontal Pod Autoscaler (HPA)** | Scales pod replicas based on CPU, memory, or custom metrics |
| **Vertical Pod Autoscaler (VPA)** | Adjusts pod CPU/memory requests and limits automatically |
| **Cluster Autoscaler** | Adds or removes **nodes** when pods cannot be scheduled (scale-out) or nodes are underutilised (scale-in) |
| **KEDA** | Event-driven scaling of pods based on external event sources (queues, Event Hubs, HTTP) |
| **Virtual Nodes (ACI burst)** | Instantly burst workloads to ACI without provisioning new nodes |

> ⚠️ **Exam Caveat — Cluster Autoscaler vs HPA:** HPA scales **pods**; Cluster Autoscaler scales **nodes**. They complement each other: HPA adds pods → if no capacity, Cluster Autoscaler adds nodes. Both should be enabled together for elastic production workloads.

---

## Upgrades

AKS supports **Kubernetes version upgrades** for both the control plane and node pools:

| Upgrade Type | Detail |
|-------------|--------|
| **Control plane** | Upgraded first; from Kubernetes 1.28 the control plane can be up to **3 minor versions** ahead of node pools |
| **Node pool** | Upgraded separately after control plane; can be staged |
| **Node surge** | Extra nodes provisioned during upgrade to maintain capacity (configurable %) |
| **Cluster auto-upgrade channels** | `none`, `patch`, `stable`, `rapid` (`node-image` is legacy) — Kubernetes version cadence |
| **Node OS auto-upgrade channels** | `NodeImage`, `SecurityPatch`, `Unmanaged`, `None` — node OS image and security patches |
| **Planned maintenance** | Maintenance windows control when automatic upgrades run |
| **Long-term support (LTS)** | **Premium tier** only — about 2 years of support for selected Kubernetes versions |

> ⚠️ **Exam Caveat — Version Support:** AKS supports the **latest 3 minor Kubernetes versions** (N, N-1, N-2), each for about a year. A cluster on an unsupported version **can still be upgraded** back into support. From **1 June 2027**, AKS runs a **platform-initiated upgrade** on any cluster that stays on an unsupported version for more than 60 days after end of life; this upgrade ignores maintenance windows and can override Pod Disruption Budgets. If a scenario needs a Kubernetes version supported for longer than a year, the answer is the **Premium tier with LTS**.

---

## SLA

AKS has three pricing tiers for cluster management. The SLA covers the Kubernetes API server (control plane):

| Configuration | SLA |
|--------------|-----|
| **Free** tier | No financially backed SLA (dev/test; up to 1,000 nodes) |
| **Standard** or **Premium** tier, no Availability Zones | **99.9%** |
| **Standard** or **Premium** tier + **Availability Zones** | **99.95%** |

The **Premium** tier adds **long-term support (LTS)** on top of the Standard tier. Standard and Premium support up to 5,000 nodes.

> ⚠️ **Exam Caveat:** The AKS uptime SLA requires the **Standard or Premium tier** (not Free). The highest AKS SLA is **99.95%**, with Availability Zones — not 99.99%. Free tier clusters have no uptime guarantee and suit only dev/test.

---

## AKS Automatic

**AKS Automatic** is a preconfigured, production-ready AKS cluster mode, and Microsoft's recommended default for most production workloads. You keep the full Kubernetes API, but Azure manages nodes and applies best practices for you:

| Area | AKS Automatic | AKS Standard (cluster mode) |
|------|--------------|-----------------------------|
| Pricing tier | Standard tier, uptime SLA plus a **pod readiness SLA** | Free by default; Standard or Premium optional |
| Node management | Managed system node pool; **node auto-provisioning** picks VM sizes for you | You create and size node pools |
| Networking | Azure CNI Overlay powered by Cilium | You choose |
| Upgrades | Automatic cluster and node OS upgrades, deprecated-API checks | You choose channels and schedules |

> ⚠️ **Exam Caveat — AKS Automatic vs Container Apps:** If a scenario needs the **Kubernetes API** (CRDs, operators, Helm charts) but asks for the **least operational overhead**, choose **AKS Automatic**. If the Kubernetes API isn't needed, **Container Apps** has even less to manage.

---

## Monitoring

| Tool | Coverage |
|------|---------|
| **Container Insights** (Azure Monitor) | Node/pod CPU, memory, logs, live data |
| **Prometheus + Grafana** | Open-source metrics; Azure Managed Prometheus available |
| **Azure Monitor Alerts** | Alert on pod restarts, node CPU, OOM events |
| **Kubernetes Events** | Cluster-level event stream for scheduling, scaling, errors |

---

## Common Exam Scenarios

| Scenario | Answer |
|----------|--------|
| Full Kubernetes control, custom controllers | **AKS** |
| Kubernetes API needed, least operational overhead | **AKS Automatic** |
| Pods must be directly routable from on-premises | **AKS + Azure CNI Pod Subnet** |
| Large cluster, VNet IP addresses are scarce | **AKS + Azure CNI Overlay** |
| Existing kubenet cluster | Migrate to **Azure CNI Overlay** before 31 March 2028 |
| Manage cluster access via Entra ID groups | **Azure RBAC for Kubernetes** |
| Auto-scale pods on Event Hub message count | **KEDA** on AKS |
| Burst to immediate capacity without new nodes | **Virtual Nodes** (ACI integration) |
| Highest AKS SLA | Standard or Premium tier + **Availability Zones** (99.95%) |
| Stay on one Kubernetes version for up to 2 years | **Premium tier** with **LTS** |
| Protect API server from public internet | **Private AKS cluster** |
| Mount Key Vault secrets into pod filesystem | **Key Vault CSI Driver** |
| Automated patch version upgrades | **Cluster auto-upgrade channel: patch** |
| Automated node OS security patching | **Node OS auto-upgrade channel: SecurityPatch** (or NodeImage) |
| Cost-optimise interruptible batch node pool | **Spot node pool** |
