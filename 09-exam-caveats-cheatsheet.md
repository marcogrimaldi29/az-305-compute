---
layout: default
title: "09 — Exam Caveats & Cheatsheet"
nav_order: 10
description: "Last-minute review — exam traps, decision trees, and must-memorise numbers for AZ-305: Designing Microsoft Azure Infrastructure Solutions."
permalink: /09-exam-caveats-cheatsheet/
mermaid: true
---

# 🎯 Exam Caveats & Quick-Reference Cheatsheet
{: .no_toc }

**Last-minute review — exam traps, decision trees, and must-memorise numbers**
{: .fs-5 .fw-300 }

[← Back to Home](/az-305-compute/){: .back-to-home }

---

## Table of Contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## ⚠️ The Most Dangerous Exam Traps

### Trap 1 — Single VM SLA requires Premium SSD
> ❌ "A single VM always gets 99.9% SLA"
> ✅ The 99.9% SLA for a single VM only applies with a **Premium SSD OS disk** and **Premium SSD, Premium SSD v2, or Ultra** data disks

With Standard SSD disks a single VM gets **99.5%**, and with Standard HDD only **95%**. This is a very frequent distractor.

---

### Trap 2 — Availability Set ≠ 99.99%
> ❌ "Use an Availability Set for the highest VM SLA"
> ✅ Availability Set only achieves **99.95%** — protecting against rack-level failures in one datacentre

For **99.99%**, VMs must be spread across **Availability Zones** (separate physical buildings). If the scenario specifies 99.99%, the answer is Availability Zones, not Availability Set.

---

### Trap 3 — App Service auto-scale requires Standard or above
> ❌ "Enable auto-scale on a Basic App Service Plan"
> ✅ Auto-scale is only available from **Standard tier and above**

Basic supports manual scale to a maximum of 3 instances only. If the scenario says "auto-scale based on CPU", the App Service Plan must be Standard or higher.

---

### Trap 4 — App Service VNet Integration is outbound only
> ❌ "Use VNet Integration to prevent the app from being accessed publicly"
> ✅ VNet Integration controls **outbound** traffic — the app can reach VNet resources, but it is still publicly accessible on its App Service hostname

To prevent inbound public access, use a **Private Endpoint** on the app (or deploy into ASEv3).

---

### Trap 5 — Functions Consumption has NO VNet Integration
> ❌ "Use a Consumption plan Function to call a SQL Managed Instance in a private VNet"
> ✅ The legacy Consumption plan **does not support VNet Integration**

For a Function to reach private VNet resources, use the **Flex Consumption** plan (still serverless), the **Premium plan**, or a **Dedicated (App Service) plan**. Don't mix up the two: **Flex Consumption does support VNet Integration**.

---

### Trap 6 — Functions Consumption has a 10-minute execution timeout
> ❌ "Use a Consumption plan Function for a 30-minute data processing job"
> ✅ The legacy Consumption plan maximum execution timeout is **10 minutes**

For long-running operations use **Durable Functions** (which can span days) or the **Flex Consumption, Premium, or Dedicated plan** (no maximum enforced). HTTP-triggered functions must still respond within **230 seconds** on every plan.

---

### Trap 7 — Functions Premium always has at least 1 running instance
> ❌ "Use the Premium plan to get the lowest possible cost with zero traffic"
> ✅ The Premium plan maintains a **minimum of 1 always-ready instance** — you are billed for it even with zero executions

For truly zero-cost idle, use **Flex Consumption** (with no always-ready instances) or the **Consumption plan** (scale to zero). Premium eliminates cold start but never truly idles.

---

### Trap 8 — ISE is retired; the answer is Logic Apps Standard
> ❌ "Use Integration Service Environment (ISE) for VNet-isolated Logic Apps"
> ✅ ISE was **retired in August 2024**. The replacement is **Logic Apps Standard**

Any scenario requiring private networking for Logic Apps (VNet Integration, private endpoints, on-premises without a gateway) now maps to Logic Apps Standard.

---

### Trap 9 — Logic Apps Consumption cannot reach private VNet resources natively
> ❌ "Use Logic Apps Consumption with VNet Integration to call a private API"
> ✅ Consumption plan has **no VNet Integration** — only the **Standard plan** supports it

For private connectivity from Logic Apps without a Data Gateway, the answer is always **Logic Apps Standard**.

---

### Trap 10 — Container Apps ≠ AKS when full Kubernetes is needed
> ❌ "Use Container Apps for a microservice that needs a Custom Resource Definition (CRD)"
> ✅ Container Apps abstracts Kubernetes — you **cannot use custom CRDs, custom controllers, or kubectl** directly

For full Kubernetes API access (CRDs, custom operators, StatefulSets with PVCs), the answer is **AKS**.

---

### Trap 11 — Container Apps UDR requires a workload profiles environment
> ❌ "Container Apps needs the Dedicated plan to route all egress through Azure Firewall"
> ✅ User-Defined Routes (UDR), NAT Gateway egress, and private endpoints are supported in a **workload profiles environment** — for apps on the serverless **Consumption** profile as well as on Dedicated profiles

Only the legacy **Consumption-only** environment lacks UDR. Workload profiles is the default environment type for new environments.

---

### Trap 12 — ACI has no GPUs and no autoscaling
> ❌ "Use ACI to run a GPU inference container that scales with demand"
> ✅ ACI GPU containers were **retired on 14 July 2025**, and ACI never autoscales

For serverless GPU containers that scale to zero, use **Container Apps serverless GPUs**; for full control, an **AKS GPU node pool**. Note that the old 4 vCPU / 16 GB ceiling is gone: an ACI container group can now reach **31 vCPU and 240 GB**.

---

### Trap 13 — Only flat Azure CNI makes pods directly routable from on-premises
> ❌ "Use AKS with kubenet or Azure CNI Overlay so on-premises systems can call pods directly"
> ✅ Kubenet and CNI Overlay put pods on a private address space — on-premises can't route to pod IPs, and only **pod-initiated** connections work

For pod-level accessibility from on-premises or peered VNets, use **Azure CNI Pod Subnet**. Kubenet **retires on 31 March 2028**; migrate existing clusters to Azure CNI Overlay.

---

### Trap 14 — Durable Functions persist state for you — no custom database
> ❌ "I need to build and manage my own database for Durable Functions state"
> ✅ Durable Functions persist orchestration and entity state through a **storage provider**: the managed **Durable Task Scheduler** (recommended), or a bring-your-own backend — **Azure Storage** (built in, no setup), **MSSQL**, or **Netherite**

The orchestration history, instance state, and timers are all persisted transparently. Netherite support ends on **31 March 2028**, and Netherite isn't supported on the Flex Consumption plan. **MSSQL** works on Flex Consumption, but only with a SQL-authentication connection string — managed identity to Azure SQL Database isn't supported there.

---

### Trap 15 — Logic Apps vs Power Automate for enterprise scenarios
> ❌ "Use Power Automate for a B2B EDI trading partner integration"
> ✅ Power Automate is for business users and does not support B2B/EDI. Use **Logic Apps** with an **Integration Account**

Power Automate shares some connectors with Logic Apps but lacks EDI (X12, EDIFACT, AS2), XML transforms, and Integration Account support.

---

### Trap 16 — Functions deployment slots depend on the hosting plan
> ❌ "Use deployment slots on a Flex Consumption Function App for staged releases"
> ✅ **Flex Consumption has no deployment slots** — it uses rolling updates instead

The legacy **Consumption** plan supports **2 slots** (production + one staging), **Premium 3**, and **Dedicated** up to 20 depending on the App Service tier. For several staging slots, use **Premium** or **Dedicated**.

---

### Trap 17 — Large-scale parallel batch jobs → Azure Batch, not a DIY VM fleet
> ❌ "Deploy a VM Scale Set and install a job scheduler to render 10,000 frames overnight with minimal management"
> ✅ **Azure Batch** provisions the VM pool, installs the application, schedules and requeues tasks, and scales the pool down — with no scheduler software to manage

If the scenario requires keeping an **existing HPC scheduler** (for example Slurm), the answer is **Azure CycleCloud** instead. To cut cost, add **Spot nodes** to the Batch pool.

---

### Trap 18 — AKS never reaches 99.99%
> ❌ "Enable Availability Zones on an AKS Standard tier cluster to get a 99.99% SLA"
> ✅ The AKS uptime SLA is **99.95% with Availability Zones** and **99.9% without**, on the **Standard or Premium** tier. The Free tier has no SLA

The Premium tier adds long-term support (LTS), not a higher uptime SLA.

---

### Trap 19 — App Service 99.99% comes from zone redundancy, not from the ASE
> ❌ "Deploy an App Service Environment to get a 99.99% SLA"
> ✅ App Service reaches **99.99%** only when the plan is **zone-redundant** — Premium v2–v4 or Isolated v2, with at least **2 instances**

A non-zonal plan is 99.95%, inside an ASE or not. Choose ASEv3 for **network isolation and single tenancy**, not for the SLA.

---

## 📋 Must-Memorise Numbers

### VM SLAs

| Configuration | SLA |
|--------------|-----|
| Single VM (Standard HDD) | **95%** |
| Single VM (Standard SSD) | **99.5%** |
| Single VM (Premium SSD OS disk; Premium SSD / v2 / Ultra data disks) | **99.9%** |
| Availability Set (2+ VMs) | **99.95%** |
| Availability Zones (2+ VMs) | **99.99%** |

### App Service Plan Tier Gates

| Feature | Minimum Tier |
|---------|-------------|
| Custom domain | Shared (D1) |
| Auto-scale | **Standard** |
| Deployment slots | **Standard** (5 slots) |
| VNet Integration | **Basic** |
| Automatic scaling (HTTP-based, no rules) | **Premium v2** |
| Zone redundancy (min 2 instances) | **Premium v2** (v2–v4) or **Isolated v2** |
| Private Endpoint | **Basic** |
| 99.99% SLA | **Zone-redundant** Premium v2–v4 or Isolated v2 plan |

### Functions Hosting Plan Limits

| Property | Flex Consumption | Consumption (legacy) | Premium | Dedicated |
|----------|-----------------|---------------------|---------|-----------|
| Max timeout | Unbounded | **10 min** | Unbounded | Unbounded (Always On) |
| Scale to zero | ✅ | ✅ | ❌ | ❌ |
| VNet Integration | ✅ | ❌ | ✅ | ✅ |
| Min instances | 0 (always-ready optional) | 0 | **1** | Fixed |
| Cold start | Reduced | Yes | No | No |
| Max scale-out | **1,000** per function group | 200 Windows / 100 Linux | 100 Windows / 20–100 Linux | 10–30 (100 on ASE) |
| Deployment slots | ❌ | 2 | 3 | 1–20 |
| OS | Linux only | Windows (Linux retiring 30 Sep 2028) | Windows, Linux | Windows, Linux |

HTTP-triggered functions must respond within **230 seconds** on every plan, whatever the timeout setting.

### Container Limits

| Service | Max vCPU | Max RAM |
|---------|---------|---------|
| ACI (standard container group) | **31 vCPU** | **240 GB** |
| Container Apps (Consumption profile) | **4 vCPU** | **8 GiB** per replica |
| AKS | Node size × replicas | Node size × replicas |

### SLA Summary

| Service | SLA Range |
|---------|-----------|
| Single VM (Premium SSD) | 99.9% |
| App Service (Basic–Isolated, non-zonal) | 99.95% |
| App Service zone-redundant (Premium v2–v4, Isolated v2) | **99.99%** |
| AKS (Standard/Premium, no AZ) | 99.9% |
| AKS (Standard/Premium + AZ) | **99.95%** |
| ACI | 99.9% |
| Container Apps | 99.95% |
| Azure Functions (all plans) | 99.95% |
| Logic Apps Consumption | 99.9% |
| Logic Apps Standard | 99.95% |

---

## ⚡ Decision Tree — Choosing the Right Compute Service

```mermaid
flowchart TD
    Start(["Start: What is\nthe primary need?"])

    Start --> A{"Need full OS access\nor legacy software?"}
    A -->|Yes| VM["🖥️ VMs / VMSS"]

    A -->|No| HPC{"Large-scale parallel\nor HPC batch jobs?"}
    HPC -->|Yes| BATCH["🧮 Azure Batch"]
    HPC -->|No| B{"Containerised\nworkload?"}
    B -->|No| C{"Event-driven code\nor workflow?"}

    B -->|Yes| D{"Need full Kubernetes\ncontrol / CRDs?"}
    D -->|Yes| AKS["🐳 AKS"]
    D -->|No| E{"Scale to zero,\nevent-driven scale?"}
    E -->|Yes| ACA["☁️ Container Apps"]
    E -->|No| F{"Short-lived one-off\ntask, no orchestration?"}
    F -->|Yes| ACI["📦 ACI"]
    F -->|No| ASP_C["🌐 App Service\n(custom container)"]

    C -->|Code, event-driven| G{"Long-running\nor VNet required?"}
    G -->|No| FNCON["⚡ Functions\nFlex Consumption"]
    G -->|VNet but short| FNPREM["⚡ Functions\nFlex Consumption\nor Premium"]
    G -->|Long-running| DUR["⚡ Durable\nFunctions"]

    C -->|No-code workflow / B2B| H{"Private VNet\nconnectivity needed?"}
    H -->|Yes| LAST["🔗 Logic Apps\nStandard"]
    H -->|No| LACON["🔗 Logic Apps\nConsumption"]

    C -->|Web app / API, PaaS| ASP["🌐 App Service"]
```

Diagram: a decision tree that picks a compute service from the workload's needs. Full OS access leads to VMs, large-scale parallel jobs to Azure Batch, containers to AKS, Container Apps, Container Instances or App Service, event-driven code to Functions, no-code workflows to Logic Apps, and web apps or APIs to App Service.
{: .diagram-caption}

---

## 🃏 Flash Card — One-Line Definitions

| Service | One-Line Definition |
|---------|-------------------|
| **VMs / VMSS** | IaaS — full OS control, lift-and-shift, scale sets for elastic VM fleets |
| **App Service** | PaaS web hosting — managed runtime, deployment slots, VNet Integration on Basic+ |
| **AKS** | Managed Kubernetes — full K8s API, custom CRDs; Free tier has no SLA, Standard/Premium up to 99.95%; AKS Automatic for least ops |
| **ACI** | Serverless containers — instant, ephemeral, no autoscale or GPU, up to 31 vCPU, per-second billing |
| **Container Apps** | Serverless container platform — KEDA scaling, Dapr, revisions, scale to zero, serverless GPUs |
| **Functions** | Serverless code — trigger-based; Flex Consumption = scale to zero + VNet; legacy Consumption = scale to zero + 10-min limit, no VNet; Premium = pre-warmed, no cold start |
| **Logic Apps** | Serverless workflow — 1,400+ connectors, B2B/EDI; Standard = VNet + multiple workflows |
| **Azure Batch** | Managed job scheduler on VM pools — large-scale parallel and HPC jobs; pay only for the VMs used |

---

## 🔑 Feature Lock-In Summary

| If the exam says… | The answer is… |
|------------------|---------------|
| Highest VM SLA | VMs across **Availability Zones** (99.99%) |
| Single VM + 99.9% SLA | **Premium SSD** OS disk; Premium SSD / v2 / Ultra data disks |
| 99.99% SLA for App Service | **Zone-redundant** plan (Premium v2–v4 or Isolated v2, 2+ instances) |
| Auto-scale on App Service | **Standard plan or above** |
| App calls private VNet resource | App Service **VNet Integration** (Basic+) or Functions **Flex Consumption / Premium** |
| App is NOT publicly accessible | App Service / Functions **Private Endpoint** |
| Full Kubernetes API access | **AKS** |
| Kubernetes API with the least operational overhead | **AKS Automatic** |
| AKS pods reachable directly from on-premises | **Azure CNI Pod Subnet** |
| Containers, scale to zero, KEDA | **Azure Container Apps** |
| Containers, no orchestration, short-lived | **ACI** |
| Functions + VNet Integration | **Flex Consumption** (serverless) or **Premium** — not legacy Consumption |
| Functions + no cold start | **Premium plan** (Always Ready instances) |
| Serverless Functions, scale to zero, private VNet access | **Flex Consumption** |
| Functions + execution > 10 min | **Durable Functions** or **Flex Consumption / Premium / Dedicated** plan |
| Stateful long-running workflow in code | **Durable Functions** |
| No-code workflow with 1,400+ connectors | **Logic Apps** |
| Logic Apps + VNet / private connectivity | **Logic Apps Standard** (not Consumption) |
| ISE replacement | **Logic Apps Standard** |
| B2B EDI (X12, AS2, EDIFACT) | **Logic Apps** + **Integration Account** |
| Canary / blue-green on serverless containers | **Container Apps revision traffic split** |
| All egress from containers through a firewall | **Container Apps workload profiles environment** + UDR |
| Serverless GPU containers, scale to zero | **Container Apps serverless GPUs** |
| Batch job on cheapest serverless container | **ACI** (or Container Apps Consumption) |
| Spot VMs for batch workers | **VMSS Spot** / **AKS Spot node pool**, or **Spot nodes** in an Azure Batch pool |
| Large-scale parallel / HPC batch jobs, managed scheduling | **Azure Batch** |
| HPC batch with an existing scheduler (Slurm) to keep | **Azure CycleCloud** |
| Physical single-tenant isolation | **Azure Dedicated Hosts** |

---

## ✅ Final Exam Checklist

Before sitting the exam, verify you can answer these without hesitation:

- [ ] What disk type does a single VM need for a 99.9% SLA, and what do Standard SSD and Standard HDD give?
- [ ] What SLA does an Availability Set provide, and how does it differ from Availability Zones?
- [ ] What App Service Plan tier is needed for auto-scale?
- [ ] What is the difference between VNet Integration and Private Endpoint on App Service?
- [ ] What is ASEv3 and when is it the right answer?
- [ ] What are the Functions hosting plans (Flex Consumption, Consumption, Premium, Dedicated) and their key differences?
- [ ] Why can't a Consumption plan Function call a private SQL Managed Instance, and which serverless plan can?
- [ ] What is the execution timeout on a Consumption plan Function?
- [ ] What are Durable Functions and which patterns exist?
- [ ] What replaced ISE for Logic Apps VNet connectivity?
- [ ] What is the difference between Logic Apps Consumption and Standard?
- [ ] When should you choose Container Apps over AKS?
- [ ] What are Container Apps Revisions used for?
- [ ] What is KEDA and what triggers does Container Apps support?
- [ ] What is the maximum vCPU limit for an ACI container group?
- [ ] What AKS networking mode gives pods real VNet IP addresses, and which one conserves IPs?
- [ ] What is the highest AKS SLA, and which pricing tier does it need?
- [ ] What gives App Service a 99.99% SLA?
- [ ] When is Azure Batch the right answer, and when is Azure CycleCloud?
