---
layout: default
title: "01 — Azure Virtual Machines & VMSS"
nav_order: 2
description: "Deep dive into Azure Virtual Machines & VMSS for AZ-305: Designing Microsoft Azure Infrastructure Solutions — features, SKUs, integration patterns, and exam scenarios."
permalink: /01-virtual-machines/
mermaid: true
---

# 🖥 Azure Virtual Machines & VMSS
{: .no_toc }

**IaaS foundation — full OS control, maximum compatibility, lift-and-shift workloads**
{: .fs-5 .fw-300 }

[← Back to Home](/az-305-compute/){: .back-to-home }

---

## Table of Contents
{: .no_toc .text-delta }

1. TOC
{:toc}

---

## Product Overview

Azure Virtual Machines (VMs) are the **IaaS compute foundation** of Azure — giving you full control over the operating system, installed software, and runtime environment. VMs are the right choice when PaaS or serverless options are not suitable due to compatibility requirements, legacy software, OS-level access needs, or licensing constraints.

**VM Scale Sets (VMSS)** extend VMs with automatic scaling, uniform or flexible orchestration, and rolling upgrades — enabling large-scale, elastic workloads on top of VMs.

```mermaid
flowchart LR
    subgraph HA["High Availability Configurations"]
        AZ["Availability Zones\n(3 physical datacentres)\nSLA: 99.99%"]
        AS["Availability Set\n(fault + update domains)\nSLA: 99.95%"]
        SGL["Single VM\n(Premium SSD)\nSLA: 99.9%"]
    end
    subgraph Scale["Scale Patterns"]
        VMSS_U["VMSS Uniform\n(identical VMs, auto-scale)"]
        VMSS_F["VMSS Flexible\n(mix VM sizes, zone spread)"]
    end
```

Diagram: VM high-availability options and their SLAs (Availability Zones 99.99%, an Availability Set 99.95%, a single VM on Premium SSD 99.9%), next to the two VM Scale Sets orchestration modes, Uniform and Flexible.
{: .diagram-caption}

---

## VM Series & Sizes

Azure VM sizes are grouped into families optimised for different workloads:

| Series | Family | Optimised For |
|--------|--------|--------------|
| **B** | Burstable | Dev/test, light workloads with CPU credits |
| **D / Ds** | General Purpose | Balanced CPU/memory; most common workload type |
| **E / Es** | Memory Optimised | In-memory databases, large caches (high RAM:CPU ratio) |
| **F / Fs** | Compute Optimised | High CPU:memory ratio; batch processing, web front-ends |
| **N** (NC/NV/ND) | GPU | Machine learning training, rendering, visualisation |
| **M** | Memory Extreme | SAP HANA, very large in-memory databases |
| **L / Ls** | Storage Optimised | High disk throughput and I/O; NoSQL, data warehousing |
| **H** | HPC | MPI workloads, molecular dynamics, financial simulation |

> ⚠️ **Exam Caveat — Series Selection:** The exam tests whether you can match a workload to the right VM family. Key anchors: **E-series = memory-heavy** (SAP, SQL in-memory), **F-series = CPU-heavy** (batch, gaming), **N-series = GPU** (AI/ML training), **B-series = burstable dev/test**.

---

## SLA
{: #sla }

| Configuration | SLA |
|--------------|-----|
| Single VM, Standard HDD disks | **95%** |
| Single VM, Standard SSD disks | **99.5%** |
| Single VM, Premium SSD OS disk + Premium SSD / Premium SSD v2 / Ultra data disks | **99.9%** |
| Two or more VMs in an Availability Set (or VMSS Flexible spread across fault domains) | **99.95%** |
| Two or more VMs across Availability Zones | **99.99%** |

> ⚠️ **Exam Caveats:**
> - **Single VM SLA depends on the disk type:** A single VM only qualifies for **99.9%** when the OS disk is **Premium SSD** and every data disk is **Premium SSD, Premium SSD v2, or Ultra Disk**. With Standard SSD the SLA drops to **99.5%**, and with Standard HDD to **95%**. Standard HDD OS disks retire on **8 September 2028**.
> - **99.99% Requires Availability Zones:** Availability Sets only reach **99.95%** — they protect against rack-level failures within one datacentre. Availability Zones span separate physical buildings and achieve **99.99%**. If the scenario requires the highest SLA, the answer is Availability Zones, not Availability Set.

---

## Availability Sets vs Availability Zones

| Property | Availability Set | Availability Zones |
|----------|-----------------|-------------------|
| Protection scope | Rack / power / network (single DC) | Separate physical datacentres |
| SLA | **99.95%** | **99.99%** |
| Fault domains | Up to 3 | 3 zones (1 per zone) |
| Update domains | Up to 20 | N/A (rolling per zone) |
| Zone-redundant storage | ❌ | ✅ recommended |
| Ultra Disk support | ❌ | ✅ |
| Max VMs | 200 | Up to 1,000 with VMSS Flexible |
| Cost | No extra charge | No extra charge |
| Modern alternative | **VMSS Flexible** (spreads VMs across fault domains, same 99.95%) | **VMSS Flexible** spanning zones |

> ⚠️ **Exam Caveat — Availability Sets are the legacy option:** Availability sets are still supported, but Microsoft now recommends **VMSS with Flexible orchestration** for new deployments. It spreads VMs across fault domains like an availability set, and can also span Availability Zones, autoscale, and scale to 1,000 VMs. You can't combine an availability set with Availability Zones for the same VMs.

---

## Disk Types

| Disk Type | Use Case | Max IOPS | Max Throughput |
|-----------|----------|----------|---------------|
| **Ultra Disk** | Mission-critical, very high IOPS (data disks only) | 400,000 | 10,000 MB/s |
| **Premium SSD v2** | Production DBs, lower cost than Ultra (data disks only) | 80,000 | 2,000 MB/s |
| **Premium SSD** | Production workloads | 20,000 | 900 MB/s |
| **Standard SSD** | Web servers, light production | 6,000 | 750 MB/s |
| **Standard HDD** | Dev/test, backups, infrequent access | 2,000 | 500 MB/s |

> ⚠️ **Exam Caveat:** Only **Premium SSD, Premium SSD v2, or Ultra Disk** qualify a single VM for the **99.9% SLA**; Standard SSD gives 99.5% and Standard HDD 95%. Ultra Disk and Premium SSD v2 can't be OS disks, so the OS disk must be **Premium SSD**. Ultra Disk doesn't support availability sets.

---

## VM Scale Sets (VMSS)

VMSS manages a group of identical (Uniform) or varied (Flexible) load-balanced VMs, supporting auto-scaling and rolling upgrades.

### Orchestration Modes

| Mode | Description | Use Case |
|------|-------------|----------|
| **Flexible** (recommended) | Mix of VM sizes, Spot and on-demand VMs together; full VM API; spreads VMs across fault domains or zones; up to 1,000 VMs | Default choice; quorum and stateful workloads, replacing availability sets |
| **Uniform** | All VMs identical, built from one profile; managed as a fleet | Large stateless fleets of identical VMs |

The orchestration mode is set when you create the scale set and can't be changed later.

### Auto-scaling

VMSS auto-scaling is driven by **Azure Monitor metrics** or **schedule**:

| Scale Trigger | Example |
|--------------|---------|
| CPU percentage | Scale out when CPU > 75% for 5 min |
| Memory pressure | Scale out when available memory < 2 GB |
| Queue depth | Scale out when Storage Queue messages > 1,000 |
| Custom metric | Application-defined metric via App Insights |
| Schedule | Scale out at 08:00, scale in at 20:00 weekdays |
| **Predictive autoscale** | Machine-learning forecast of CPU load from at least 7 days of history; scales out up to 1 hour **before** a cyclical peak (scale-out only, VMSS only) |

> ⚠️ **Exam Caveat — Scale-in Policy:** VMSS scale-in removes VMs according to a configurable policy (Default, NewestVM, OldestVM). The default policy balances across Availability Zones and fault domains first, then removes the VM with the highest instance ID. To keep specific instances during scale-in, use **instance protection**.

> ⚠️ **Exam Caveat — Predictive Autoscale:** If a scenario describes a **recurring daily or weekly CPU pattern** and asks to have capacity ready *before* the peak, the answer is **predictive autoscale** on a VMSS. It works only for VMSS and only on the Percentage CPU metric; keep standard metric rules for scale-in and unexpected spikes.

---

## Reserved Instances & Cost Optimisation

| Option | Discount vs Pay-as-you-go | Commitment |
|--------|--------------------------|------------|
| **Pay-as-you-go** | Baseline | None |
| **Reserved VM Instances** | Up to **72%** (3-year) | 1 or 3 years, specific VM size and region |
| **Azure savings plan for compute** | Up to **65%** | 1 or 3 years, fixed hourly spend across VMs, App Service, Functions Premium, ACI, Container Apps, Dedicated Host |
| **Azure Spot VMs** | Up to ~90% | Evictable anytime |
| **Azure Hybrid Benefit** | Up to ~40% extra (up to 82% combined with reservations) | Existing Windows/SQL licence |
| **Dev/Test pricing** | Significant discount | Visual Studio subscription required |

> ⚠️ **Exam Caveat — Reservation vs Savings Plan:** Choose a **reservation** for a stable workload on a known VM size and region (bigger discount). Choose a **savings plan for compute** when the workload changes size, region, or service over time. Neither guarantees capacity: to guarantee VMs can be deployed, use an **on-demand capacity reservation**.

> ⚠️ **Exam Caveat — Spot VMs:** Spot VMs are the cheapest option but can be **evicted with 30 seconds' notice** when Azure needs the capacity back. They are only suitable for **fault-tolerant, interruptible workloads** such as batch processing, rendering, or dev/test — never for production databases or services requiring SLA guarantees.

---

## Networking

| Feature | Detail |
|---------|--------|
| **NIC** | Each VM has one or more NICs; attached to a VNet subnet |
| **Public IP** | Optional; SKU must match load balancer (Standard recommended) |
| **Network Security Group (NSG)** | Applied at NIC or subnet level to control inbound/outbound traffic |
| **Accelerated Networking** | SR-IOV bypasses the host virtual switch: lower latency and jitter, higher throughput, less CPU use, on supported VM sizes |
| **Private IP** | Static or dynamic from the subnet address space |
| **Load Balancer** | Standard LB (zone-redundant) or Application Gateway for HTTP/S |

---

## Azure Dedicated Hosts

For compliance or licensing requirements that mandate **single-tenant physical servers**:

| Feature | Detail |
|---------|--------|
| **Isolation** | Your VMs run on a dedicated physical host — no other customers' VMs |
| **Maintenance control** | You choose when Azure applies maintenance (within a 35-day window) |
| **Azure Hybrid Benefit** | Combine Dedicated Host with on-premises licences |
| **Pricing** | Per host (regardless of how many VMs run on it) |

---

## Common Exam Scenarios

| Scenario | Answer |
|----------|--------|
| Highest SLA for two VMs | **Availability Zones** (99.99%) |
| 99.9% SLA for a single VM | **Premium SSD** OS disk; Premium SSD, Premium SSD v2, or Ultra data disks |
| Fault-tolerance within a single datacentre | **VMSS Flexible** across fault domains, or an **Availability Set** (99.95%) |
| Large-scale web tier with auto-scale | **VMSS** (Flexible is the recommended mode) |
| Capacity ready before a recurring daily peak | **VMSS predictive autoscale** |
| Commit to compute spend that moves between VM sizes and services | **Azure savings plan for compute** |
| Cheapest compute for interruptible batch jobs | **Spot VMs** |
| Reduce Windows Server VM cost with existing licences | **Azure Hybrid Benefit** |
| Compliance requires physical isolation | **Azure Dedicated Hosts** |
| SAP HANA workload needing extreme memory | **M-series VMs** |
| GPU required for ML model training | **N-series VMs** |
| Scale out VMs on a CPU metric threshold | **VMSS auto-scale** via Azure Monitor |
