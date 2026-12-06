# SecretSnap (`Secret-snap`)

**React + TypeScript + Vite web application built with Tailwind CSS and shadcn/ui.**

> **Status:** Public repository (`Secret-snap`). `npm run build` and Playwright captures verified.

---

[View screenshots](#14-user-guide--screenshots) · [Run locally](#20-installation-development--deployment) · [Try the walkthrough](#23-evaluator-walkthrough--5-minute-demo-script)

## Table of Contents

1. [Executive Summary](#1-executive-summary)
2. [Problem Statement & Motivation](#2-problem-statement--motivation)
3. [Proposed Solution & Objectives](#3-proposed-solution--objectives)
4. [Innovation & Product Differentiators](#4-innovation--product-differentiators)
5. [Scope & Functional / Nonfunctional Requirements](#5-scope--functional--nonfunctional-requirements)
6. [Requirements Traceability Matrix](#6-requirements-traceability-matrix)
7. [Complete Feature List & Routes](#7-complete-feature-list--routes)
8. [Technology Stack & Selection Rationale](#8-technology-stack--selection-rationale)
9. [System Architecture & Trust Boundaries](#9-system-architecture--trust-boundaries)
10. [Diagrams](#10-diagrams)
11. [Folder Structure & Module Descriptions](#11-folder-structure--module-descriptions)
12. [Core Algorithms & Formulas](#12-core-algorithms--formulas)
13. [Worked Examples & User Flow](#13-worked-examples--user-flow)
14. [User Guide & Screenshots](#14-user-guide--screenshots)
15. [Network, Runtime & Offline Behavior](#15-network-runtime--offline-behavior)
16. [API Reference & Data Model](#16-api-reference--data-model)
17. [Authentication, Authorization & Secret Management](#17-authentication-authorization--secret-management)
18. [Threat Model & Security Evidence](#18-threat-model--security-evidence)
19. [Privacy, Retention & Error Handling](#19-privacy-retention--error-handling)
20. [Installation, Development & Deployment](#20-installation-development--deployment)
21. [Testing & Measured Performance Results](#21-testing--measured-performance-results)
22. [Baseline Comparison](#22-baseline-comparison)
23. [Evaluator Walkthrough & 5-Minute Demo Script](#23-evaluator-walkthrough--5-minute-demo-script)
24. [Evaluation Summary & Viva Notes](#24-evaluation-summary--viva-notes)
25. [Scalability & Future Use Cases](#25-scalability--future-use-cases)
26. [Limitations, Residual Risks & Troubleshooting](#26-limitations-residual-risks--troubleshooting)
27. [Contributing, License & Attribution](#27-contributing-license--attribution)

---

## 1. Executive Summary

SecretSnap lets a reader follow one sample message from composition to an encrypted representation and on to the receiver.

## 2. Problem Statement & Motivation

Provides a focused, accessible web interface for `Secret-snap` without requiring complex setup.

## 3. Proposed Solution & Objectives

Delivers a responsive, browser-ready interface verified at both desktop (`1440px`) and mobile (`390px`) viewports.

## 4. Innovation & Product Differentiators

Self-contained, reproducible web experience verified with headless Chromium/Edge rendering.

## 5. Scope & Functional / Nonfunctional Requirements

- **Functional:** Implemented routes: `/` (`Index.tsx`), `*` (`NotFound.tsx`).
- **Nonfunctional:** Verified desktop (`1440px`) and mobile (`390px`) rendering with `0` uncaught page exceptions.

## 6. Requirements Traceability Matrix

| Req ID | Requirement | Implementing File(s) | Verification |
|---|---|---|---|
| `REQ-01` | Production bundle build | `src/App.tsx`, `package.json` | `npm run build` pass |
| `REQ-02` | Desktop & mobile rendering | `src/pages/*` | Playwright `1440px` & `390px` (`0` overflow) |

## 7. Complete Feature List & Routes

`/` (`Index.tsx`), `*` (`NotFound.tsx`).

## 8. Technology Stack & Selection Rationale

React, TypeScript, Vite, Tailwind CSS, shadcn/ui.

## 9. System Architecture & Trust Boundaries

Client-side browser application; all rendering executes locally in the user browser.

## 10. Diagrams

```mermaid
flowchart LR
  User[Browser] --> App[Secret-snap React + Vite]
  App --> UI[Tailwind + shadcn/ui]
```

## 11. Folder Structure & Module Descriptions

```text
Secret-snap/
├── docs/screenshots/
│   ├── overview-desktop.png
│   └── overview-mobile-390.png
├── public/
├── src/
├── package.json
└── README.md
```

## 12. Core Algorithms & Formulas

Not applicable — static/UI presentation project without numerical optimization or ML inference.

## 13. Worked Examples & User Flow

Use a sample message to explore the sender, encrypted-message, and receiver panels in order. Compare the original text with the intermediate representation and the text shown to the receiver.

## 14. User Guide & Screenshots

Follow the [worked example](#13-worked-examples--user-flow) after [local setup](#20-installation-development--deployment). The captures below show the starting view at desktop and phone widths.

### Desktop View (`1440×900`)
![Secret-snap Desktop Overview](docs/screenshots/overview-desktop.png)
*Desktop (`1440×900`) capture of `Secret-snap`.*

### Mobile View (`390×844`)
![Secret-snap Mobile Overview](docs/screenshots/overview-mobile-390.png)
*Mobile (`390×844`) layout verified with `0` horizontal overflow.*

## 15. Network, Runtime & Offline Behavior

Static assets run locally in the browser once served; no Service Worker offline sync is implemented.

## 16. API Reference & Data Model

Not applicable — client-side/static web project with no custom HTTP API or database.

## 17. Authentication, Authorization & Secret Management

Not applicable — unauthenticated frontend/static site with no user accounts or secrets.

## 18. Threat Model & Security Evidence

Client-side/static scope with no server-side secret storage; no external penetration test or SAST scanner was run.

## 19. Privacy, Retention & Error Handling

No personal data is persisted to an external server by default.

## 20. Installation, Development & Deployment

```bash
npm ci
npm run dev
# Production:
npm run build
npm run preview
```

## 21. Testing & Measured Performance Results

`npm ci` pass; `npm run lint` pass (`0` errors, `8` warnings); `npm run build` pass (`9.15s`); Playwright `1440px` & `390px` pass (`0` overflow).

## 22. Baseline Comparison

Replaces ad-hoc unverified files with a reproducible local launch path and verified desktop/mobile UI captures.

## 23. Evaluator Walkthrough & 5-Minute Demo Script

1. Run `npm ci && npm run dev`.
2. Open the local Vite URL.
3. Verify primary routes at desktop and `390px` mobile widths.

## 24. Evaluation Summary & Viva Notes

Not applicable — no standalone viva rubric is bundled in `Secret-snap`.

## 25. Scalability & Future Use Cases

Can be hosted directly on any static CDN (GitHub Pages, Vercel, Netlify) from the built bundle or root HTML.

## 26. Limitations, Residual Risks & Troubleshooting

None (`0` lint errors, `8` warnings).

## 27. Contributing, License & Attribution

- **Author:** Chethan Kumar B S (`StratagemVX`)
- **GitHub:** [https://github.com/StratagemVX](https://github.com/StratagemVX)
