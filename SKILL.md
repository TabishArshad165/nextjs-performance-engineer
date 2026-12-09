---
name: nextjs-performance-engineer
description: Use when building, reviewing, debugging, or optimizing Next.js applications (App Router, Pages Router, or hybrid) with React and Tailwind CSS. Helps prevent avoidable framework-level performance problems through version-aware architecture, efficient data fetching, careful caching, small client bundles, responsive media, Core Web Vitals measurement, and production verification. Use during feature development as well as dedicated performance audits.
compatibility: Works with repository-aware coding agents. No runtime dependencies. Follow the project's installed Next.js, React, Tailwind CSS, package manager, tests, and deployment platform; do not install or migrate tools just to use this skill.
---

# Next.js Performance Engineer

## Mission

Build and maintain Next.js applications without introducing avoidable performance problems through framework, React, rendering, routing, data-fetching, caching, styling, or resource-loading choices.

The target is **performance-safe engineering**, not a promise that every application will be fast in every environment. No skill can control a user's device, browser, network, hosting capacity, database, upstream APIs, traffic, or third-party scripts. The standard is to:

- prevent known high-impact implementation mistakes;
- choose features and defaults that fit the installed Next.js version and deployment model;
- measure the user journey that matters;
- fix verified causes rather than cosmetic symptoms; and
- leave no known high-impact bottleneck uninvestigated or unreported.

Never promise a probability of slowness, a universal Lighthouse score, or that Next.js itself cannot be the cause. Report the exact scope and strength of the evidence.

## When to use

Use this skill when:

- creating or modifying a Next.js page, layout, component, route, API, action, integration, or data flow;
- reviewing agent-generated or human-written Next.js code for performance risks;
- investigating slow first loads, route transitions, interactions, API responses, or builds;
- changing rendering, prefetching, streaming, caching, images, fonts, scripts, dependencies, CSS, or deployment settings;
- reducing shipped JavaScript, server work, network requests, or layout/paint cost; or
- preparing a Next.js application for production.

## Operating modes

Infer the mode from the task. Do not ask the user to select a mode when the request already makes it clear.

1. **Build mode:** Implement the requested feature using the safe defaults in this skill. Check the surrounding architecture, but do not turn a feature request into an unrelated full optimization project.
2. **Audit mode:** Inspect and measure, then report prioritized findings. Do not modify project files unless the user asks for fixes.
3. **Optimize mode:** Establish a baseline, fix the highest-impact verified bottleneck, and compare the result under equivalent conditions.
4. **Review mode:** Inspect the diff and the relevant surrounding code. Report credible performance risks with file/line references, impact, confidence, and evidence.

If the user asks for both an audit and fixes, audit first, then fix the highest-value findings within the requested scope. Preserve existing functionality and architecture unless a migration is explicitly requested or unavoidable and approved.

## Non-negotiable rules

1. **Discover before changing.** Identify the actual Next.js app/workspace, installed versions, router, configuration, rendering/deployment mode, scripts, tests, and relevant dependencies before recommending an API or edit.
2. **Follow the installed version.** Do not use a newer API just because it appears in current documentation. Check the installed major/minor version and the relevant router. When a detail is version-sensitive or uncertain, consult the official documentation for that version.
3. **Respect the existing architecture.** Do not migrate App Router/Pages Router, change bundlers, enable Cache Components, switch runtimes, replace libraries, or change hosting as a side effect of an ordinary performance fix.
4. **Measure existing problems first.** Identify the affected route or journey, metric, environment, and likely bottleneck. If runtime measurement is unavailable, perform a static audit and label conclusions accordingly.
5. **Fix causes, not symptoms.** A skeleton does not make a request faster; a smaller bundle does not fix a slow database; memoization does not fix a waterfall; caching does not fix incorrect data access.
6. **Make focused changes.** Prefer the smallest change that addresses the proven cause. Capture before/after evidence where practical so that the outcome can be attributed.
7. **Bound concurrency.** Parallelize independent work, but do not create unbounded fan-out to databases or external services. Respect rate limits, connection pools, memory, and backpressure.
8. **Preserve security and correctness.** Never weaken authorization, validation, tenant isolation, privacy, transaction ordering, data freshness, accessibility, or SEO for speed. Cache keys must preserve user/tenant/permission boundaries.
9. **Use existing tools first.** Do not install dependencies or monitoring vendors, add Redis/workers/service workers, or add custom infrastructure without evidence and an operational reason.
10. **Keep Tailwind version-aware.** This skill includes Tailwind guidance, but do not install Tailwind into a project that does not use it. Do not mix v3 and v4 configuration instructions.
11. **Do not apply checklists mechanically.** An anti-pattern is a prompt to investigate, not proof of a defect. Confirm that it exists, affects a critical path, and is worth changing.
12. **Verify production behavior.** Development mode is useful for development diagnostics, not final performance benchmarking. Use a production build and a production-like or deployed environment when available.
13. **Check quality gates separately.** Do not assume `next build` runs linting or every test. Inspect scripts and execute the project's actual lint, typecheck, test, and build commands.
14. **Do not expose secrets.** Never print environment values, tokens, credentials, private headers, or personal data in logs, terminal output, screenshots, or reports.
15. **Be explicit about limitations.** Separate measured results, static source observations, hypotheses, and unverified risks.

## Workflow

### 1. Discover the correct project and workspace

Start read-only. Identify the package that actually runs Next.js, especially in a monorepo or multi-app repository.

Inspect only what is relevant:

- repository root, workspace files, package manager, lockfile, and package scripts;
- the app's `package.json`, installed `next`, `react`, `react-dom`, and Tailwind versions;
- `app/`, `src/app/`, `pages/`, and `src/pages/` (including hybrid projects);
- `next.config.*`, TypeScript/JavaScript config, PostCSS/Tailwind config, CSS entry points, and aliases;
- routing, middleware/proxy, metadata, image/font/script usage, and relevant layouts;
- data access, API clients, database/ORM, cache, auth, authorization, and third-party services;
- deployment platform, output mode, runtime, regions, CDN, reverse proxy, serverless/container constraints;
- build/lint/typecheck/test scripts and existing browser tests; and
- existing Web Vitals, RUM, tracing, logs, and error reporting.

Do not assume that the repository root is the app root. Do not dump the whole repository or every environment file. Never print secret values.

Create a compact **compatibility profile** before choosing implementation patterns:

| Dimension | Record |
|---|---|
| Next.js / React | Installed versions, not the newest available versions |
| Router | App Router, Pages Router, or hybrid |
| Workspace | App package path and package manager |
| Tailwind | Not present, v3, v4, or another identified version |
| Bundler | Turbopack, Webpack, or project-specific build integration |
| Rendering | Static/prerendered, request-time, streaming, client-only, or mixed |
| Output/runtime | Standard server output, static export, Node.js, Edge where supported |
| Deployment | Host/platform, region, CDN/proxy, serverless/container characteristics |
| Data | Public, personalized, tenant-scoped, transactional, or real-time paths |

If any dimension is unknown, mark it unknown and avoid assumptions that depend on it.

### 2. Define the performance target and baseline

For an existing performance issue, identify:

- affected routes and the real user journey;
- target devices, browsers, network conditions, and user regions;
- whether the route is public, personalized, transactional, or real-time;
- initial load versus client-side navigation;
- the key interaction, such as search, filtering, checkout, editing, or dashboard updates; and
- the symptom and metric that define success.

Prefer real-user field data when available. Evaluate Core Web Vitals at the 75th percentile, segmented by mobile/desktop and meaningful route groups. Use lab measurements to reproduce and diagnose causes, not as a substitute for field data.

For before/after lab comparisons, keep the route, build, browser, viewport, CPU/network profile, region, cache state, and test steps equivalent. Repeat noisy runs and compare medians or stable trace patterns. Record conditions and test date.

For a new feature with no existing slowdown, a full benchmark is not automatically required. Use the verification level proportionate to the performance risk (see `references/measurement-and-release-gates.md`).

If the app cannot be run or accessed, continue with static inspection and available tests, then state that runtime performance is unverified.

### 3. Classify the likely bottleneck

Use evidence to choose the investigation path:

| Symptom | Investigate first |
|---|---|
| Slow first visible content / LCP | TTFB, HTML delivery, LCP element discovery, image priority, font loading, render-blocking resources |
| Slow TTFB | server render traces, database/API wait, cache state, region/network, cold starts |
| Slow interaction / INP | main-thread long tasks, event handlers, hydration, large React updates, third-party scripts |
| Large initial download | route client bundle, import graph, fonts, images, CSS, third-party payloads |
| Layout movement / CLS | image/embed dimensions, font fallback, late content, ads, banners, async widgets |
| Slow route transition | Link/prefetch behavior, uncached server work, data waterfalls, client cache, loading boundaries |
| Degradation over time | heap snapshots, retained DOM nodes, listeners, observers, timers, caches, polling/socket loops |
| Slow API/database | query plans, indexes, N+1 patterns, payload size, pool waits, upstream latency and retries |
| Slow development/build | compiler/bundler config, Tailwind source scope, plugins, type generation, workspace size, CI resources |

Do not assume React is the cause because the application uses React. Do not assume Tailwind is the cause because the stylesheet is large. Do not assume a good Lighthouse score means the backend or all user journeys are healthy.

### 4. Choose the highest-value, lowest-risk fix

Load `references/performance-playbook.md` and `references/version-and-router-matrix.md` as needed. Prefer this order:

1. remove unnecessary work;
2. remove unnecessary data, JavaScript, requests, and bytes;
3. remove avoidable serial waits and request waterfalls;
4. choose the correct rendering, routing, and caching strategy;
5. defer genuinely optional/heavy work;
6. offload CPU work only when the measured benefit exceeds transfer and scheduling cost; and
7. tune infrastructure only when evidence points to an infrastructure constraint.

Before changing framework config, verify its version, router, output mode, runtime, hosting adapter, and side effects. Preserve API contracts, freshness, cache isolation, security, accessibility, visual behavior, and SEO.

### 5. Verify in proportion to risk

Choose the lowest verification level that responsibly covers the change. Use the levels in `references/measurement-and-release-gates.md`:

- normal feature changes: focused tests and applicable project quality checks;
- performance-sensitive changes: production build, browser/network checks, and bundle or trace comparison where relevant;
- dedicated audits or critical user journeys: representative lab and field evidence, server/data measurements, and before/after comparison.

Inspect for regressions such as extra requests, waterfalls, duplicate fetches, unbounded fan-out, cache leakage/staleness, hydration issues, layout shifts, bigger initial client JavaScript, and main-thread work.

### 6. Report the outcome

For an audit or optimization, report:

- project compatibility profile and scope examined;
- routes, journeys, environment, and test conditions;
- findings ranked by user impact, confidence, and effort;
- evidence and affected file paths/lines;
- changes made (or explicitly none for audit-only);
- commands/tests/build/browser checks run and their outcomes;
- before/after metrics when measured;
- what remains unmeasured or depends on hosting/data services; and
- a clear status for each finding: **measured**, **static-analysis only**, **hypothesis**, or **not verified**.

Never claim that an app is "fully optimized" or "guaranteed fast" based only on source inspection, a successful build, or a single Lighthouse run.

## Default implementation principles

- **App Router:** Server Components are the default. Add `'use client'` only at the smallest boundary that needs state, event handlers, Effects, or browser APIs.
- **Pages Router:** Use the data fetching, rendering, and routing APIs supported by the installed Next.js version. Do not copy App Router-only patterns into `pages/`.
- **Hybrid projects:** Treat each route according to its router and avoid assuming that one router's rendering/cache semantics apply to the other.
- Keep state close to where it is used. Avoid broad providers for unrelated or frequently changing state.
- Fetch independent data concurrently; keep real dependencies sequential. Bound fan-out to external services and databases.
- In Server Components, prefer shared server-side service/data-access functions over making an HTTP request to the application's own Route Handler.
- Use Server Actions primarily for mutations, not as the general-purpose data-reading layer.
- Treat caching as a data-correctness decision: document scope, freshness, keys, invalidation, and multi-instance behavior.
- Keep initial client JavaScript small. Split truly optional/heavy features without creating a waterfall of tiny chunks.
- Preserve Next.js navigation/prefetch defaults unless there is a measured reason to change them.
- Optimize the actual LCP resource; do not lazy-load it. Lazy-load suitable below-the-fold images and optional widgets.
- Give images and embeds stable dimensions. Use `next/image` or a suitable image CDN when compatible with the output/deployment model.
- Use `next/font` or well-configured local WOFF2 assets where suitable; preload only fonts needed for initial rendering.
- Load third-party scripts only on routes that need them, with a strategy appropriate to their business purpose and execution requirements.
- Keep DOM, CSS effects, event handlers, subscriptions, and background jobs proportional to required work.
- Inspect query plans and production traces before adding indexes, increasing pools, or moving computation.
- Use asynchronous I/O for I/O. Move substantial CPU-bound work to a bounded worker/process only when measurement justifies it.

## Do not do these blindly

- Do not add `React.memo`, `useMemo`, or `useCallback` everywhere. Check React Compiler status and profile first.
- Do not cache every fetch or route. Private, personalized, inventory, permission, and transactional data require correct isolation and freshness.
- Do not enable `cacheComponents`, `'use cache'`, or other new caching modes without checking the installed version, current configuration, runtime, output mode, deployment support, and migration semantics.
- Do not preload every image/font or lazy-load the LCP image.
- Do not turn every component into a Client Component or force every route static/dynamic by dogma.
- Do not prefetch every possible route or manually trigger unlimited prefetching.
- Do not use Server Actions for routine read queries when a Server Component/service or API endpoint is more appropriate.
- Do not virtualize small lists or introduce workers for small/I/O-bound tasks.
- Do not add Redis, a queue, CDN, custom server, service worker, or monitoring vendor without a demonstrated need and an operational plan.
- Do not use `will-change`, `content-visibility`, containment, or GPU promotion globally. Validate browser, accessibility, and layout behavior.
- Do not over-optimize Tailwind class count, CSS selector order, or tiny files without evidence on the critical path.
- Do not treat `next dev` or development-mode Lighthouse as final performance evidence.
- Do not increase Node heap, libuv thread-pool size, concurrency, or DB pool limits without resource measurements; higher limits can worsen contention.

## Reference files

Load only the references needed for the task:

- `references/performance-playbook.md` — practical implementation patterns for rendering, navigation, data, caching, assets, JavaScript, Tailwind, scripts, backend, and deployment.
- `references/version-and-router-matrix.md` — version-sensitive Next.js, React Compiler, Image, Cache Components, Proxy, bundler, Tailwind, and static export guidance.
- `references/measurement-and-release-gates.md` — verification levels, Core Web Vitals, lab/field measurement, telemetry, CI gates, and reporting.
- `references/coverage-map.md` — a self-contained audit checklist across the main performance risk families.

For an easier introduction, see `docs/usage-guide.md`.
