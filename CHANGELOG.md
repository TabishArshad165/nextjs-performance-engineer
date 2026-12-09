# Changelog

## 2.0.0 — 2026-12-09

### Added

- Project compatibility profile for Next.js/React/Tailwind versions, router, monorepo workspace, bundler, output mode, runtime, and deployment.
- Dedicated navigation, Link prefetching, dynamic-route loading boundaries, and streaming guidance.
- Server Actions versus read-data architecture guidance.
- Bounded concurrency and fan-out requirements for parallel requests.
- Explicit Next.js 16 guidance for Proxy, Turbopack, Cache Components + Partial Prefetching, static export, Image preload, bundle analysis, React Compiler, and lint execution.
- Static-export compatibility matrix and deployment-aware image guidance.
- Three risk-based verification levels.
- Self-contained performance coverage checklist.
- Beginner-friendly usage guide and expanded FAQ/discoverability content.

### Changed

- Rewrote the skill workflow to support feature development, audit-only, optimization, and pull-request review.
- Clarified that Tailwind guidance remains first-class but Tailwind must not be installed or upgraded just to use the skill.
- Made monorepo/workspace discovery explicit.
- Strengthened cache isolation, data freshness, authorization, and production verification rules.
- Replaced the unavailable external 200-item inventory reference with a checklist that is included in this repository.
- Corrected bundle-analyzer command guidance to match current Next.js docs.

### Preserved

- Measurement-first engineering.
- App Router and Pages Router support.
- Server Component defaults and narrow Client Component boundaries.
- Avoiding blanket memoization, caching, lazy loading, preloading, workers, Redis, and infrastructure changes.
- Core Web Vitals targets and field-versus-lab distinction.
- Honest reporting of unverified performance.
