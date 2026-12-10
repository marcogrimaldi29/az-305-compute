# Security Policy

The AZ-305 Compute Services Deep Dive is a static site built with Jekyll and the Just the Docs theme, and published to GitHub Pages by a GitHub Actions workflow. It has no accounts and no sign-in, and nothing you type is sent anywhere: search runs entirely in your browser, against an index downloaded from the site itself. The site has a single dark theme and no settings to remember, so it sets no cookies and stores nothing on your device, not even a theme or sidebar preference. The only data it sends is cookieless page-view analytics, through [Umami](https://umami.is/). Diagrams are drawn with Mermaid, loaded from the jsDelivr CDN, and the home page shows badge images from shields.io. The attack surface is small, but security reports are still welcome, and I'd rather hear about a problem privately before it's public.

---

## 🛡️ Supported Versions

There are no releases. Only what's live is maintained.

| Version | Supported |
| --- | --- |
| The live site at [marcogrimaldi29.com/az-305-compute](https://marcogrimaldi29.com/az-305-compute/) and the `main` branch | ✅ |
| Older commits, forks and copies hosted elsewhere | ❌ |

## 📮 Reporting a Vulnerability

**Please don't open a public issue or comment.** Instead, report it privately through GitHub: open the repo's **Security** tab and choose **Report a vulnerability**, or go straight to the [private report form](https://github.com/marcogrimaldi29/az-305-compute/security/advisories/new). Only you and I can see the report, and we can discuss and fix the problem there before anything is made public.

It helps to include:

- The affected URL or file in this repo
- What the problem is and what someone could do with it
- The steps to reproduce it, or a short proof of concept

Please don't include real secrets, credentials or anyone else's personal data in the report, and don't test against anything that isn't yours.

If you can't use GitHub, send me a private message on [LinkedIn](https://www.linkedin.com/in/marco-grimaldi29/) instead, starting it with **"Security: AZ-305 Compute Deep Dive"** so it's easy to spot.

## 🎯 Scope

**In scope:**

- The published site, including its pages, scripts and assets
- This repository's source, including the Jekyll configuration, includes and styles, and its GitHub Actions workflow
- A dependency version used here that has a known vulnerability, such as the theme, a Ruby gem, the Mermaid version or a GitHub Action

**Out of scope:**

- **Azure Virtual Machines, App Service, AKS, Container Instances, Container Apps, Functions, Logic Apps or any other Microsoft product.** Report these to the [Microsoft Security Response Center](https://msrc.microsoft.com/create-report).
- **Kubernetes, Dapr, KEDA or another open-source project the notes describe.** Report it through that project's own security process, such as [Kubernetes security and disclosure](https://kubernetes.io/docs/reference/issues-security/security/).
- **A vulnerability in Jekyll, Just the Docs, Mermaid, Lunr or another dependency itself.** Report it to that project. If this repo uses an affected version, let me know as well.
- **HTTP response headers set by GitHub Pages.** The repo can't change them.
- **Automated scanner output** with no demonstrated impact on this site.
- **An insecure recommendation in the notes**, such as a design that leaves an AKS API server or a function app open to the internet when the scenario calls for private access, or that uses keys or connection strings where a managed identity would do. That's a content issue, so it's welcome as a public issue — see the [contributing guide](https://github.com/marcogrimaldi29/az-305-compute/blob/main/.github/CONTRIBUTING.md).

## ⏱️ What to Expect

I maintain this repo on my own, so responses are best effort. I'll confirm I've received your report, keep you posted in the private report while I look into it, and let you know when it's fixed. If you'd like to be credited, say so and I'll credit you in the security advisory or the fix.

Dependabot alerts and Dependabot security updates are turned on for all my repositories, and both are on for this one. They watch the Ruby gems in the Gemfile and the GitHub Actions in the workflow, so a known vulnerability there is usually flagged and patched without a report. The Just the Docs theme is pulled in as a remote theme and Mermaid comes from a CDN, not through a package manifest, so Dependabot doesn't see them. I update those by hand, and a heads-up about a known vulnerability in either is welcome.
