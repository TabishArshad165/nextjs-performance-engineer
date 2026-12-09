# Next.js Performance Engineer — Skill for AI Coding Agents

**A practical Next.js performance optimization skill for AI agents, coding assistants, and vibe coders.** It helps agents build and maintain faster React applications by applying version-aware Next.js best practices, sensible Tailwind CSS guidance, efficient data fetching, safe caching, smaller client bundles, and evidence-based production verification.

Use it while building features—not only after an application becomes slow.

> **What it can do:** reduce preventable performance problems caused by Next.js/React implementation choices. It cannot guarantee speed independently of hosting, databases, APIs, networks, user devices, and third-party services.

## Why use this skill?

AI-generated code can work correctly and still create avoidable performance problems: unnecessary Client Components, data-fetching waterfalls, repeated server-to-self HTTP calls, oversized initial JavaScript, unsafe caching, wasteful prefetching, delayed LCP images, unbounded requests, and expensive browser work.

Next.js Performance Engineer gives coding agents a repeatable engineering process to discover the real project setup, choose compatible implementation patterns, and verify the result without blindly changing architecture or installing more infrastructure.

### What it covers

- **Next.js architecture:** App Router, Pages Router, and hybrid projects.
- **Rendering and navigation:** Server/Client Components, route prefetching, Suspense, streaming, and loading boundaries.
- **Data performance:** server-side reads, Route Handlers, Server Actions, query waterfalls, N+1 requests, batching, and bounded concurrency.
- **Caching safety:** freshness, invalidation, tenant/user isolation, Cache Components, and deployment compatibility.
- **Frontend performance:** JavaScript bundle size, React rendering, hydration, interaction latency, images, fonts, media, and third-party scripts.
- **Tailwind CSS:** version-aware Tailwind v3/v4 source detection, PostCSS integration, generated CSS, DOM, and rendering cost.
- **Backend and deployment:** database queries, Node.js event loop, serverless behavior, CDN/cache strategy, and streaming.
- **Measurement:** Core Web Vitals, production builds, browser traces, field data, and release gates.

## Quick start

### 1. Install the complete skill folder

Keep `SKILL.md` and the `references/` directory together. The skill has no npm package or runtime dependency.

**Claude Code — project-local installation**

Copy this folder into:

```text
.claude/skills/nextjs-performance-engineer/
```

**Codex and compatible agents using the `.agents` convention**

Copy this folder into:

```text
.agents/skills/nextjs-performance-engineer/
```

**Personal/global installation**

Use the global skills directory documented by your coding agent. Do not assume every agent uses the same directory convention.

### 2. Invoke it in your coding agent

Examples:

```text
Use the Next.js Performance Engineer skill while implementing this feature.
Keep the existing architecture and behavior. Check performance-sensitive choices
and verify the production build where relevant.
```

```text
Use the skill to audit the /dashboard route. Do not modify files.
Identify the largest verified performance risks and distinguish measured
findings from static-analysis observations.
```

```text
Use the skill to investigate why /products loads slowly.
Establish a baseline, identify the real bottleneck, fix the highest-impact cause,
and compare before/after results under equivalent conditions.
```

```text
Review this pull request for Next.js performance regressions.
Focus on rendering boundaries, data fetching, caching isolation, route navigation,
client JavaScript, images, scripts, and production behavior.
```

### 3. Let the skill inspect the project first

The agent should identify the actual Next.js workspace, installed versions, router, Tailwind version (if present), bundler, output mode, runtime, deployment platform, scripts, and relevant monitoring before recommending version-sensitive changes.

It should not install Tailwind, migrate routers, enable experimental features, or replace dependencies just because the skill is installed.

## How it works

The skill supports four modes:

| Mode | What the agent does |
|---|---|
| Build | Uses performance-safe defaults while implementing the requested feature |
| Audit | Inspects and measures without changing files unless asked |
| Optimize | Establishes a baseline, fixes verified bottlenecks, and remeasures |
| Review | Checks a diff for credible performance risks and reports evidence |

It uses a risk-based verification approach so that agents do not run expensive full audits after every small code change, while critical performance changes receive appropriate production testing.

## Files in this repository

| File | Purpose |
|---|---|
| `SKILL.md` | Skill metadata, mission, trigger conditions, rules, workflow, and default behavior |
| `references/performance-playbook.md` | Practical patterns for rendering, routing, data, caching, assets, React, Tailwind, scripts, backend, and deployment |
| `references/version-and-router-matrix.md` | Version-sensitive Next.js, React Compiler, Image, Proxy, Cache Components, bundler, static export, and Tailwind guidance |
| `references/measurement-and-release-gates.md` | Verification levels, Core Web Vitals, lab/field measurement, instrumentation, CI, and reporting |
| `references/coverage-map.md` | Self-contained checklist for a systematic performance review |
| `docs/usage-guide.md` | Beginner-friendly setup and workflow guide |
| `docs/repository-metadata.md` | Suggested GitHub description, topics, and publishing metadata |
| `CHANGELOG.md` | Summary of the v2 revision |

## Compatibility

Designed for repository-aware AI coding agents working with Next.js applications that use the App Router, Pages Router, or both. Tailwind CSS v3/v4 guidance is included as a first-class concern. The skill also remains usable in a project that does not currently use Tailwind: it must not add Tailwind as a dependency or migrate styling systems.

It follows the project's installed toolchain and deployment constraints. It does not require Vercel, a specific database, Redis, a particular package manager, or a specific monitoring vendor.

## Frequently asked questions

### Does this guarantee that my Next.js application will never be slow?

No. It reduces avoidable performance issues caused by implementation choices and requires evidence-based checks. Hosting, data services, networks, devices, traffic, browser behavior, and third-party systems also affect speed. A skill cannot guarantee a numerical probability or a specific Core Web Vitals result.

### Does it work with App Router and Pages Router?

Yes. It identifies the router and applies the matching APIs. Hybrid applications are handled route by route. It does not force a router migration.

### Does it require Tailwind CSS?

No. Tailwind v3/v4 guidance is included and retained, but the skill does not install Tailwind into a project that does not use it.

### Does it work with Next.js 13, 14, 15, and 16?

It is designed to be version-aware, not to force a single version. The agent must inspect the installed version and consult its matching documentation before using version-sensitive features. The compatibility reference includes a dated Next.js 16 snapshot.

### Will it enable caching, React Compiler, or experimental flags automatically?

No. These features can change data freshness, rendering, build time, runtime compatibility, and deployment behavior. The agent must establish compatibility and justification first.

### Does it run a full Lighthouse audit after every change?

No. It uses three verification levels. Normal changes receive focused checks; performance-sensitive changes receive production/browser/bundle verification; dedicated audits receive more complete lab and field analysis where available.

### What if the agent cannot run my application?

It can still inspect source code and run available static checks, but it must mark runtime performance as unverified and must not invent measurements.

## SEO, answer-engine, and generative-engine discoverability

This repository describes its purpose directly, uses descriptive headings and terminology, explains the use cases and limitations, and includes concise answers to common questions. These practices make the content easier for developers and search/answer systems to understand; they do not guarantee rankings, indexing, or inclusion in AI-generated answers.

**Relevant topics:** Next.js performance, Next.js optimization, React performance, App Router, Pages Router, Tailwind CSS, Core Web Vitals, LCP, INP, CLS, server components, route prefetching, data fetching, caching, bundle optimization, and AI coding agent skills.

## Official documentation

The source of truth is the official documentation matching the installed project version. The links below informed this revision; the compatibility matrix records version-sensitive details and the date they were checked.

- [Next.js version 16 upgrade guide](https://nextjs.org/docs/app/guides/upgrading/version-16)
- [Next.js production checklist](https://nextjs.org/docs/app/guides/production-checklist)
- [Next.js linking and navigation](https://nextjs.org/docs/app/getting-started/linking-and-navigating)
- [Next.js fetching data](https://nextjs.org/docs/app/getting-started/fetching-data)
- [Next.js Server Actions and backend-for-frontend guide](https://nextjs.org/docs/app/guides/backend-for-frontend)
- [Next.js Cache Components](https://nextjs.org/docs/app/api-reference/config/next-config-js/cacheComponents)
- [Next.js static exports](https://nextjs.org/docs/app/guides/static-exports)
- [Next.js Proxy](https://nextjs.org/docs/app/getting-started/proxy)
- [Next.js Image](https://nextjs.org/docs/app/api-reference/components/image)
- [Next.js bundle analysis](https://nextjs.org/docs/app/guides/package-bundling)
- [React Compiler](https://react.dev/learn/react-compiler/introduction)
- [Tailwind CSS with Next.js](https://tailwindcss.com/docs/installation/framework-guides/nextjs)
- [Google Core Web Vitals](https://developers.google.com/search/docs/appearance/core-web-vitals)
