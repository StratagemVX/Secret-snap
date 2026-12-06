# SecretSnap (`Secret-snap`)

A React + TypeScript + Vite web application built with Tailwind CSS and shadcn/ui.

> **Status:** Active public frontend application (`npm run build` verified passing).

---

## Table of Contents

- [Overview](#overview)
- [Routes & Stack](#routes--stack)
- [Project Structure](#project-structure)
- [Setup & Run](#setup--run)
- [Verification](#verification)
- [Attribution](#attribution)

---

## Overview

`Secret-snap` is a single-page React + TypeScript application (`/` -> `src/pages/Index.tsx`, `*` -> `src/pages/NotFound.tsx`) styled with Tailwind CSS and Radix/shadcn UI components.

---

## Routes & Stack

| Route | Component | Purpose |
|---|---|---|
| `/` | `src/pages/Index.tsx` | Primary SecretSnap interface |
| `*` | `src/pages/NotFound.tsx` | 404 fallback page |

- **Frontend:** React, TypeScript, Vite, Tailwind CSS, shadcn/ui

---

## Project Structure

```text
Secret-snap/
├── public/
├── src/
│   ├── components/
│   ├── hooks/
│   ├── pages/
│   │   ├── Index.tsx
│   │   └── NotFound.tsx
│   ├── App.tsx
│   └── main.tsx
├── package.json
└── README.md
```

---

## Setup & Run

```bash
npm ci
npm run dev
```

Other scripts:
```bash
npm run build
npm run lint
npm run preview
```

---

## Verification

Verified on Node `v22.14.0`:
- `npm ci` — **Passed**
- `npm run build` — **Passed** (`dist/` built in `7.75s`)
- `npm run lint` — **Pre-existing failure** (`4` errors, `8` warnings, including `@typescript-eslint/no-require-imports` in `tailwind.config.ts`)

---

## Attribution

- **Author:** Chethan Kumar B S (`StratagemVX`)
- **GitHub:** [https://github.com/StratagemVX](https://github.com/StratagemVX)
