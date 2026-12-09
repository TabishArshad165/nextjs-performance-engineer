# Measurement and Release Gates

Use the least expensive verification that responsibly covers the change. Do not run a full benchmark suite after every text or low-risk component change, but do not claim a performance improvement without comparable evidence.

## 1. Core Web Vitals targets

Use Google's current "good" thresholds as field user-experience targets, evaluated at the 75th percentile and segmented by mobile and desktop:

| Metric | Good |
|---|---:|
| Largest Contentful Paint (LCP) | ≤ 2.5 seconds |
| Interaction to Next Paint (INP) | ≤ 200 milliseconds |
| Cumulative Layout Shift (CLS) | ≤ 0.1 |

These are field metrics. A local Lighthouse score is a lab diagnostic; it does not establish that real users meet these thresholds. Segment by route or template where sample size allows. Do not over-interpret small or noisy samples.

## 2. Three verification levels

### Level 1 — Normal feature change

Use for low/normal-risk work that does not change a critical rendering/data path.

- Run the focused tests for the changed behavior.
- Run the applicable formatter/linter and typecheck scripts when available.
- Build when the change affects framework configuration, imports, routing, server/client boundaries, or deployment output.
- Inspect for obviously unnecessary client boundaries, extra requests, large imports, or unbounded work introduced by the feature.
- Do not claim that a page's measured performance improved unless it was benchmarked.

### Level 2 — Performance-sensitive change

Use when changing data fetching, route rendering, cache strategy, images/fonts, scripts, bundling, expensive interactions, or a known hot path.

- Capture a baseline for the affected route/journey when possible.
- Run focused tests, lint/typecheck, and the production build.
- Test the production server or production-like deployment.
- Inspect browser network waterfalls, initial client JS, image/font/script requests, console and hydration warnings.
- Use an appropriate trace, bundle analyzer, query log, or server timing measurement for the suspected bottleneck.
- Compare before/after under equivalent test conditions.

### Level 3 — Dedicated performance audit or critical path

Use for explicit performance audits, production regressions, major rendering/cache changes, or critical purchase/authentication/user journeys.

- Use field RUM/Core Web Vitals where available.
- Benchmark representative routes on mobile and desktop, including a constrained mobile profile when relevant.
- Repeat lab tests and compare medians or stable trace patterns.
- Inspect client/server bundle graphs, main-thread traces, layout/paint, TTFB, API/database timing, cache hit/miss/invalidation, and third-party impact as relevant.
- Test initial load, client navigation, and the key user interaction.
- Test cold/warm cache and realistic data volume where they affect the route.
- Save traces, screenshots, bundle reports, and environment details for future comparison.

These levels are guidance, not a rigid bureaucracy. Choose based on risk and available tools. State when a step could not be performed.

## 3. Lab test protocol

For a meaningful comparison:

1. Build the exact commit with the repository's package manager and installed toolchain.
2. Run the production server or a production-equivalent deployment, not `next dev`.
3. Test the same route, journey, browser, viewport, CPU/network profile, region, data shape, and cache state before/after.
4. Repeat noisy runs enough to understand variance; compare medians or consistent trace patterns, not one lucky run.
5. Test cold and warm caches when caching affects the path.
6. Test mobile and desktop; include constrained mobile CPU/network conditions when mobile users matter.
7. Test initial navigation, client-side navigation, and the key interaction.
8. Inspect browser network waterfall, main-thread trace, layout/paint, console, hydration warnings, failed requests, and server logs.

Use Lighthouse/PageSpeed Insights, Chrome DevTools Performance/Memory panels, WebPageTest, Playwright, or existing browser tests as available. Do not install another tool automatically when the environment already has an equivalent. A Lighthouse score is a diagnostic, not a substitute for trace-level investigation.

## 4. Server and data measurements

For dynamic pages and APIs, record where possible:

- TTFB and server render/handler time;
- route/API latency (p50 and p95; p99 where traffic/criticality justifies it);
- database query duration and query count;
- connection-pool wait time and saturation;
- upstream service latency, timeout, retry, and error rates;
- cache hit/miss rate, stale serve behavior, and invalidation;
- CPU, memory/RSS, heap, garbage collection, and event-loop delay;
- cold-start frequency and duration where serverless is used; and
- request/response payload sizes and streaming behavior.

Do not blame the frontend when the time is spent waiting on a database, serverless cold start, or upstream service. Do not blame infrastructure when the browser spends the time parsing and executing a large bundle.

## 5. Bundle and resource measurements

- Measure compressed transfer size and actual initial-route client JavaScript, not only package/repository size.
- Analyze route-specific import graphs and shared chunks. Separate client and server module graphs.
- Record large images, font files, CSS, and third-party requests.
- Verify that dynamic chunks defer optional code and do not introduce extra waterfalls.
- Establish route-specific budgets from product needs and measured baselines. Avoid arbitrary universal KB limits.
- On supported Next.js 16.1+ Turbopack builds, the current documented analyzer is `next experimental-analyze` (experimental). For Webpack, use the matching `@next/bundle-analyzer` guide. Verify availability in the installed version.

## 6. Field data and instrumentation

- Prefer existing RUM and observability. Do not add a vendor without a reason, privacy review, consent requirements, and ownership plan.
- In Next.js, consider `useReportWebVitals` for Web Vitals reporting and `instrumentation.ts` / supported instrumentation facilities for server monitoring. Verify router/runtime/version support.
- Attribute metrics to route/template, device class, browser, release, and relevant user journey, while avoiding personal or sensitive data collection.
- Keep a release marker so regressions can be tied to a deployment.
- Ensure sampling, retention, consent, and privacy rules are documented. Do not send secrets, tokens, full query strings, or raw user data as metric labels.

## 7. CI and release gates

Use stable, reproducible checks:

- Build, typecheck, lint, and relevant functional tests must pass.
- In Next.js 16, do not assume `next build` runs lint; run the repository's lint command separately.
- Important route journeys must work under production build/output.
- Establish route-level performance budgets from measured baselines and product requirements.
- Require review or fail a gate for meaningful regressions outside normal variance, especially LCP, INP, CLS, initial JS, API p95, and error rate.
- Avoid brittle CI gates based on a single noisy Lighthouse run. Use tolerances, dedicated runners, repeated runs, or field data where available.
- Preserve traces, screenshots, bundle reports, and environment data for comparison.
- Do not make performance checks block unrelated development when the test environment is not stable; mark the result and follow up with a representative run.

## 8. Definition of done

A performance change is complete only when:

- the root cause was identified or clearly marked as a hypothesis;
- the implementation addresses that cause without compromising correctness, security, privacy, accessibility, or SEO;
- relevant tests and production build/output checks pass;
- a comparable test demonstrates improvement or no material regression at the appropriate verification level;
- field-performance claims are supported by field data, not only lab scores;
- remaining uncertainty and environmental dependencies are stated; and
- the report does not overclaim.

If the agent cannot run the application, it must say **runtime performance was not verified**. Static review is valuable but cannot certify speed.

## 9. Required final report format

For a focused audit or optimization, use this structure:

1. **Scope:** app package, router, Next.js version, routes/journey, environment.
2. **Findings:** prioritized by impact and confidence, with file/line evidence.
3. **Changes:** files changed and the reason for each change; say "no changes" for audit-only work.
4. **Verification:** exact commands, browser tests, build status, and measurements.
5. **Limitations:** untested environments, field data gaps, hosting/database/API dependencies.
6. **Status:** label each important conclusion as `measured`, `static-analysis only`, `hypothesis`, or `not verified`.

Include before/after numbers only when the method and conditions are comparable. If measurements are unavailable, report observations without inventing numbers.
