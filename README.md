# 🥽 AZ-305: Compute Services — Deep Dive

### Study Notes Repository — 2026 Edition

[![GitHub Pages Live](https://img.shields.io/badge/GitHub%20Pages-Live-brightgreen?logo=github)](https://marcogrimaldi29.com/az-305-compute/)
[![marcogrimaldi29.com](https://img.shields.io/badge/Blog-marcogrimaldi29.com-blue?logo=rss)](https://marcogrimaldi29.com)
[![AZ-305 Main Notes](https://img.shields.io/badge/AZ--305-Main%20Notes-blue?logo=microsoftazure)](https://marcogrimaldi29.com/az-305-study-notes/)

> - 🎯 **Purpose:** Deep-dive study notes covering the full Azure Compute spectrum for the **AZ-305: Designing Microsoft Azure Infrastructure Solutions** exam — with extra depth on serverless: Container Apps, Functions, and Logic Apps.
> - 📅 **Version:** 2026 — aligned with the [AZ-305 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-305), *skills measured as of April 17, 2026*
> - ✍ **Author:** [Marco Grimaldi](https://www.linkedin.com/in/marco-grimaldi29/)
> - 🌐 **Published:** [🥽 AZ-305: Compute Services — Deep Dive](https://marcogrimaldi29.com/az-305-compute/)
> - 🔗 **Companion repos:** [📘 AZ-305 Study Notes](https://marcogrimaldi29.com/az-305-study-notes/) · [🥽 AZ-305: Azure Messaging Services — Deep Dive](https://marcogrimaldi29.com/az-305-messaging/) · [🥽 AZ-305: Data & Analytics Services — Deep Dive](https://marcogrimaldi29.com/az-305-data-analytics/) · [🥽 AZ-305: Migration, HA & BCDR — Deep Dive](https://marcogrimaldi29.com/az-305-bcdr/) · [📘 AZ-104 Study Notes](https://marcogrimaldi29.com/az-104-study-notes/)

---

## 📋 Services Covered

| Service | Category | Key Use Case |
|---------|----------|--------------|
| 🖥 **Azure VMs & VMSS** | IaaS | Full OS control, lift-and-shift, custom software |
| 🌐 **Azure App Service** | PaaS | Managed web apps, APIs, mobile back-ends |
| 🐳 **Azure Kubernetes Service** | Container orchestration | Microservices at scale, full Kubernetes control |
| 📦 **Azure Container Instances** | Serverless containers | Short-lived, simple containers without orchestration |
| ☁ **Azure Container Apps** | Serverless containers | Event-driven microservices, Dapr, KEDA auto-scaling |
| ⚡ **Azure Functions** | Serverless compute | Event-driven, short-lived, trigger-based execution |
| 🔗 **Azure Logic Apps** | Serverless workflow | No-code/low-code integration workflows and B2B |
| 🧮 **Azure Batch** | Batch & HPC | Large-scale parallel and HPC jobs on managed VM pools |

---

## 🗂️ Repository Structure

```
az-305-compute/
├── .github/                         ← Community files, accessibility statement, issue template, deploy workflow
├── README.md                        ← 📍 You are here
├── index.md                         ← Site home page
├── 01-virtual-machines.md           ← Azure VMs & VMSS deep dive
├── 02-app-service.md                ← Azure App Service deep dive
├── 03-aks.md                        ← Azure Kubernetes Service deep dive
├── 04-container-instances.md        ← Azure Container Instances deep dive
├── 05-container-apps.md             ← Azure Container Apps deep dive ★
├── 06-azure-functions.md            ← Azure Functions deep dive ★
├── 07-logic-apps.md                 ← Azure Logic Apps deep dive ★
├── 08-feature-comparison.md         ← Side-by-side comparisons, decision tables & batch processing
└── 09-exam-caveats-cheatsheet.md    ← Exam traps, decision tree, quick-fire facts
```

★ = extra depth on serverless

---

## ✅ Key Study Tips for Compute Questions

- 🎯 Know the **IaaS → PaaS → Serverless spectrum** and where each service sits
- 🔄 Know how **Functions Flex Consumption, Consumption, Premium and Dedicated** differ on cold start and VNet support
- 💰 Understand **Container Apps vs AKS** — Container Apps is the default answer for event-driven microservices; AKS only when full Kubernetes control is needed
- 📐 Know **Logic Apps Consumption vs Standard** — Standard is the answer for VNet connectivity, replacing the Integration Service Environment (ISE), retired in August 2024
- ⚡ Understand **App Service Plan tiers** — deployment slots, VNet integration, and custom domains are tier-gated
- 🔐 Know which compute services support **VNet injection vs Private Endpoints vs neither**
- 🧮 Know when **Azure Batch** is the answer — large-scale parallel and HPC jobs with the least management overhead; Azure CycleCloud when an existing HPC scheduler must be kept
- 📊 Memorise the **SLA values**:
  - Single VM: 99.9% with Premium SSD, 99.5% with Standard SSD, 95% with Standard HDD
  - Two or more VMs: 99.95% in an Availability Set, 99.99% across Availability Zones
  - App Service: 99.95% from the Basic tier up, 99.99% on a zone-redundant plan
  - AKS Standard or Premium tier: 99.9%, or 99.95% with Availability Zones

---

## 🌐 Published Website

This deep dive is hosted on **GitHub Pages** and published as a searchable website:

👉 **[🥽 AZ-305: Compute Services — Deep Dive](https://marcogrimaldi29.com/az-305-compute/)**

The site includes full-text search, Mermaid diagram rendering, and mobile-friendly navigation, and it aims for WCAG 2.2 AA, as the [accessibility statement](.github/ACCESSIBILITY.md) explains.

These notes are a structured, exam-focused summary of the key compute concepts and services, based on the skills measured in the official [Microsoft AZ-305 study guide](https://learn.microsoft.com/en-us/credentials/certifications/resources/study-guides/az-305).

I also maintain study notes for other Microsoft and Azure certifications, all listed on one landing page:

👉 **[🛬 Landing Page: Study Notes](https://marcogrimaldi29.com/study-notes/)**

---

## ✍ About the Author

These notes are maintained by **[Marco Grimaldi](https://www.linkedin.com/in/marco-grimaldi29/)** — Cloud Consultant, Language Trainer & Lifelong Learner.

📍 **Find more content at [🏠 marcogrimaldi29.com](https://marcogrimaldi29.com)**

> The website is based on my own study notes and experience, and I update it continuously. If you have any feedback or suggestions, feel free to [reach out](https://marcogrimaldi29.com/contact/)! To report a mistake, see [🐞 Spotted a Mistake?](#-spotted-a-mistake) below.

---

## 📈 Analytics

This site uses **[Umami](https://umami.is/)** for privacy-friendly analytics.

---

## 🐞 Spotted a Mistake?

Azure changes fast, so if something here is wrong or out of date, please [report an issue](https://github.com/marcogrimaldi29/az-305-compute/issues). The [contributing guide](.github/CONTRIBUTING.md) explains what makes a report quick to fix and what's out of scope.

---

## 💚 Support

If these notes helped you prepare for AZ-305, there are a couple of ways to show it: ⭐ star this repo on GitHub so other candidates can find it, or 🤝 connect with me on LinkedIn.

<p>
  <a href="https://github.com/marcogrimaldi29/az-305-compute"><img src="https://img.shields.io/badge/Star_on_GitHub-181717?style=for-the-badge&logo=github&logoColor=white" alt="Star on GitHub" /></a>
  <a href="https://www.linkedin.com/in/marco-grimaldi29/"><img src="https://img.shields.io/badge/Connect_on_LinkedIn-0A66C2?style=for-the-badge&logo=data:image/svg%2Bxml;base64,PHN2ZyB4bWxucz0iaHR0cDovL3d3dy53My5vcmcvMjAwMC9zdmciIHZpZXdCb3g9IjAgMCAyNCAyNCI%2BPHBhdGggZmlsbD0id2hpdGUiIGQ9Ik0yMC40NDcgMjAuNDUyaC0zLjU1NHYtNS41NjljMC0xLjMyOC0uMDI3LTMuMDM3LTEuODUyLTMuMDM3LTEuODUzIDAtMi4xMzYgMS40NDUtMi4xMzYgMi45Mzl2NS42NjdIOS4zNTFWOWgzLjQxNHYxLjU2MWguMDQ2Yy40NzctLjkgMS42MzctMS44NSAzLjM3LTEuODUgMy42MDEgMCA0LjI2NyAyLjM3IDQuMjY3IDUuNDU1djYuMjg2ek01LjMzNyA3LjQzM2EyLjA2MiAyLjA2MiAwIDAgMS0yLjA2My0yLjA2NSAyLjA2NCAyLjA2NCAwIDEgMSAyLjA2MyAyLjA2NXptMS43ODIgMTMuMDE5SDMuNTU1VjloMy41NjR2MTEuNDUyek0yMi4yMjUgMEgxLjc3MUMuNzkyIDAgMCAuNzc0IDAgMS43Mjl2MjAuNTQyQzAgMjMuMjI3Ljc5MiAyNCAxLjc3MSAyNGgyMC40NTFDMjMuMiAyNCAyNCAyMy4yMjcgMjQgMjIuMjcxVjEuNzI5QzI0IC43NzQgMjMuMiAwIDIyLjIyNSAweiIvPjwvc3ZnPg%3D%3D" alt="Connect on LinkedIn" /></a>
</p>

---

## © Credits & Acknowledgements

The **[Just the Docs](https://github.com/just-the-docs/just-the-docs)** theme is used for a clean, documentation-style layout. Licensed under [MIT](https://opensource.org/license/MIT).

Created with the help of AI. Models used: several versions of **[Claude Sonnet](https://www.anthropic.com/claude/sonnet)** and **[Claude Opus](https://www.anthropic.com/claude/opus)**. The content has been reviewed and edited by the author for accuracy and clarity, but may contain errors. Always verify against the latest [Microsoft documentation](https://learn.microsoft.com/en-us/azure/).

> *Not affiliated with or endorsed by Microsoft.*