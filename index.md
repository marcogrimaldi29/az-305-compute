---
layout: home
title: AZ-305 Compute Services Deep Dive
nav_order: 1
description: "Study notes for AZ-305: Designing Microsoft Azure Infrastructure Solutions — deep dive into Azure Compute services (VMs, App Service, AKS, Container Instances, Container Apps, Functions, Logic Apps) with feature comparisons, exam tips, and decision trees."
permalink: /
mermaid: true
---

# 🥽 AZ-305: Compute Services — Deep Dive
{: .no_toc }

**Study Notes & Exam Prep — 2026 Edition**
{: .fs-5 .fw-300 }

[![marcogrimaldi29.com](https://img.shields.io/badge/Blog-marcogrimaldi29.com-blue?logo=rss)](https://marcogrimaldi29.com)
[![AZ-305 Study Notes](https://img.shields.io/badge/AZ--305-Study%20Notes-blue?logo=microsoftazure)](https://marcogrimaldi29.com/az-305-study-notes/)

[Start Studying →](/az-305-compute/01-virtual-machines/){: .btn .home-btn .home-btn-primary .fs-5 .mb-4 .mb-md-0 .mr-2 }
[View on GitHub](https://github.com/marcogrimaldi29/az-305-compute){: .btn .home-btn .fs-5 .mb-4 .mb-md-0 }

> - 🎯 **Purpose:** Deep-dive study notes covering the full Azure Compute spectrum for the **AZ-305: Designing Microsoft Azure Infrastructure Solutions** exam — with extra depth on serverless: Container Apps, Functions, and Logic Apps.
> - 📅 **Version:** 2026
> - ✍️ **Author:** [Marco Grimaldi](https://www.linkedin.com/in/marco-grimaldi29/)
> - 🌐 **Published:** [🥽 AZ-305: Compute Services — Deep Dive](https://marcogrimaldi29.com/az-305-compute/)
> - 🔗 **Companion repos:** [📘 AZ-305 Study Notes](https://marcogrimaldi29.com/az-305-study-notes/) · [🥽 AZ-305: Azure Messaging Services — Deep Dive](https://marcogrimaldi29.com/az-305-messaging/) · [🥽 AZ-305: Data & Analytics Services — Deep Dive](https://marcogrimaldi29.com/az-305-data-analytics/) · [🥽 AZ-305: Migration, HA & BCDR — Deep Dive](https://marcogrimaldi29.com/az-305-bcdr/) · [📘 AZ-104 Study Notes](https://marcogrimaldi29.com/az-104-study-notes/) 

---

## 🗺 What's in This Repository?

| File | Coverage | Open |
|------|----------|------|
| [🖥 01 — Azure Virtual Machines & VMSS](01-virtual-machines.md) | VM sizes, tiers, Availability Sets/Zones, VMSS, SLAs, cost patterns | [Read →](01-virtual-machines.md){: .btn .home-btn aria-label="Read 01 — Azure Virtual Machines & VMSS" } |
| [🌐 02 — Azure App Service](02-app-service.md) | Plans, tiers, deployment slots, scaling, networking, hybrid connections | [Read →](02-app-service.md){: .btn .home-btn aria-label="Read 02 — Azure App Service" } |
| [🐳 03 — Azure Kubernetes Service](03-aks.md) | Node pools, networking modes, RBAC, scaling, upgrades, SLA tiers, AKS Automatic | [Read →](03-aks.md){: .btn .home-btn aria-label="Read 03 — Azure Kubernetes Service" } |
| [📦 04 — Azure Container Instances](04-container-instances.md) | Use cases, restart policies, networking, container groups, limits, zones and NGroups | [Read →](04-container-instances.md){: .btn .home-btn aria-label="Read 04 — Azure Container Instances" } |
| [☁ 05 — Azure Container Apps](05-container-apps.md) | Serverless focus — environments, workload profiles, revisions, KEDA scaling, Dapr, serverless GPUs | [Read →](05-container-apps.md){: .btn .home-btn aria-label="Read 05 — Azure Container Apps" } |
| [⚡ 06 — Azure Functions](06-azure-functions.md) | Serverless focus — hosting plans, triggers, bindings, Durable Functions, cold start | [Read →](06-azure-functions.md){: .btn .home-btn aria-label="Read 06 — Azure Functions" } |
| [🔗 07 — Azure Logic Apps](07-logic-apps.md) | Serverless focus — Consumption vs Standard, connectors, ISE, B2B, error handling | [Read →](07-logic-apps.md){: .btn .home-btn aria-label="Read 07 — Azure Logic Apps" } |
| [📊 08 — Feature Comparison](08-feature-comparison.md) | IaaS→serverless spectrum, side-by-side tables, decision matrices, batch processing | [Read →](08-feature-comparison.md){: .btn .home-btn aria-label="Read 08 — Feature Comparison" } |
| [🎯 09 — Exam Caveats & Cheatsheet](09-exam-caveats-cheatsheet.md) | Decision trees, exam traps, quick-fire numbers, final checklist | [Read →](09-exam-caveats-cheatsheet.md){: .btn .home-btn aria-label="Read 09 — Exam Caveats & Cheatsheet" } |

---

## 🔑 Why Compute Matters for AZ-305

Compute sits in the **largest exam domain**, *Design infrastructure solutions* (**30–35%**), which also covers application architecture, migrations, and networking. Compute HA and backup appear again under *Design business continuity solutions* (15–20%). The exam tests:

- **IaaS vs PaaS vs Serverless trade-offs** — the most frequent scenario type
- **When containers are right** and which container service to choose (ACI vs AKS vs Container Apps)
- **Azure Functions hosting plan selection** — Flex Consumption vs Consumption vs Premium vs Dedicated and their cold-start, VNet, and scaling implications
- **Batch processing** — when Azure Batch beats a self-managed VM fleet, and when a serverless job is enough
- **Logic Apps Consumption vs Standard** — when ISE was replaced by Standard, and what that means for VNet connectivity
- **App Service tier feature gates** — which features require Standard, Premium, or Isolated

> ⚠️ The exam rarely asks what a service does in isolation — it presents a scenario with **constraints** (cost, VNet isolation, latency, scale, compliance) and asks which compute option is the **best fit**. This repo is built around exactly those trade-offs.

---

## 🧭 Study Guide Alignment

These notes follow the [AZ-305 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-305), **skills measured as of April 17, 2026**. That update changed only the audience profile; the compute skills are unchanged. Under *Design infrastructure solutions → Design compute solutions*:

| Skill measured | Where it's covered |
|----------------|-------------------|
| Specify components of a compute solution based on workload requirements | [08 — Comparison § Specifying Components](08-feature-comparison.md#specify-components), plus sizing sections in every service page |
| Recommend a virtual machine-based solution | [01 — VMs & VMSS](01-virtual-machines.md) |
| Recommend a container-based solution | [03 — AKS](03-aks.md), [04 — ACI](04-container-instances.md), [05 — Container Apps](05-container-apps.md), [08 — Comparison § Containers](08-feature-comparison.md#container-compute) |
| Recommend a serverless-based solution | [05 — Container Apps](05-container-apps.md), [06 — Functions](06-azure-functions.md), [07 — Logic Apps](07-logic-apps.md) |
| Recommend a compute solution for batch processing | [08 — Comparison § Batch Processing](08-feature-comparison.md#batch-processing) |

*Recommend a high availability solution for compute* and *Recommend a backup and recovery solution for compute* sit in the business continuity domain. The SLA and zone-redundancy material here supports them; the [🥽 Migration, HA & BCDR deep dive](https://marcogrimaldi29.com/az-305-bcdr/) covers them in full.

---

## ⚡ Quick Navigation

| I need to know… | Go to |
|-----------------|-------|
| VM SLA with/without Availability Zones | [01 — VMs § SLA](01-virtual-machines.md#sla) |
| App Service tier feature gates | [02 — App Service § Plans & Tiers](02-app-service.md#plans-and-tiers) |
| AKS networking modes compared | [03 — AKS § Networking](03-aks.md#networking) |
| ACI vs Container Apps vs AKS | [08 — Comparison § Containers](08-feature-comparison.md#container-compute) |
| Functions Flex Consumption vs Consumption vs Premium vs Dedicated | [06 — Functions § Hosting Plans](06-azure-functions.md#hosting-plans) |
| Batch processing — Azure Batch vs alternatives | [08 — Comparison § Batch Processing](08-feature-comparison.md#batch-processing) |
| Logic Apps Consumption vs Standard | [07 — Logic Apps § Hosting Models](07-logic-apps.md#hosting-models) |
| Container Apps KEDA scaling rules | [05 — Container Apps § Scaling](05-container-apps.md#scaling) |
| All exam traps in one place | [09 — Exam Caveats](09-exam-caveats-cheatsheet.md) |

---

## 📈 Analytics

This site uses **[Umami](https://umami.is/)** for privacy-friendly analytics.

---

## © Credits & Acknowledgements

The **[Just the Docs](https://github.com/just-the-docs/just-the-docs)** theme is used for a clean, documentation-style layout. Licensed under [MIT](https://opensource.org/license/MIT).

Created with the help of AI. Models used: several versions of **[Claude Sonnet](https://www.anthropic.com/claude/sonnet)** and **[Claude Opus](https://www.anthropic.com/claude/opus)**. The content has been reviewed and edited by the author for accuracy and clarity, but may contain errors. Always verify against the latest [Microsoft documentation](https://learn.microsoft.com/en-us/azure/).

> *Not affiliated with or endorsed by Microsoft.*