# Performance Playbook

Use this as an implementation reference after confirming that the pattern applies to the installed Next.js version, router, output mode, and deployment. There is no universally optimal setting for every application.

## 1. Rendering architecture

### App Router

- Pages and layouts are Server Components by default. Keep data access, secrets, and static presentation on the server when possible.
- Introduce `'use client'` at the smallest interactive boundary. Do not put it in a shared layout merely because one descendant needs state.
- Pass serializable, minimal props to Client Components. For complex composition, pass server-rendered UI as children/slots rather than promoting an entire subtree to the client.
- Keep server-only modules and secrets out of client import graphs. Use the project's supported server-only guard where appropriate.
- Use Suspense/loading UI around genuinely slow or request-time sections. Place boundaries near the slow work so independent content can render earlier. Reserve fallback dimensions to avoid CLS.
- Do not use Suspense as a substitute for fixing an avoidable slow request.

### Pages Router

- Keep public, stable pages static with `getStaticProps` / `getStaticPaths` where suitable; use ISR when content can refresh on a schedule or on demand and the deployment supports it.
- Use `getServerSideProps` only when the page genuinely needs request-time data. Account for its server work, cache policy, and regional latency.
- Use API Routes for HTTP endpoints where needed. Keep browser-only work out of server execution.
- Do not add App Router-only APIs or assume Server Component behavior in `pages/`.

### Hybrid projects and both routers

- Evaluate each route according to the router that owns it. Do not assume that rendering, caching, streaming, or navigation behavior is identical across both routers.
- Keep state local; split contexts/providers by purpose and update frequency.
- Derive cheap values during render. Use memoization for expensive derivations or measured rerender hotspots.
- Use stable IDs as list keys. Random keys force remounts; array indexes are unsafe for reorderable or mutable lists.
- Virtualize only large collections where DOM/layout cost is measurable; otherwise use pagination or bounded lists.
- Avoid state updates in Effects when the value can be derived directly. Effects are for external synchronization and must clean up subscriptions, timers, and listeners.

## 2. Routing, navigation, prefetching, and streaming

- Prefer `next/link` for internal navigation and preserve Next.js automatic prefetching unless measurement shows a reason to change it.
- Understand the installed version's `Link` prefetch behavior. In current App Router docs, static routes can be fully prefetched; dynamic routes are skipped or partially prefetched down to a `loading.tsx` boundary by default.
- Do not force `prefetch={true}` across a large menu/table of possible destinations. It can create network and server work for routes the user never opens.
- Do not disable prefetch globally just to reduce requests. Check whether it is actually a source of bandwidth, CPU, or server load on the affected journey.
- Use route-level `loading.tsx` or nested Suspense boundaries for dynamic sections when immediate feedback and partial navigation are useful. Keep fallback geometry stable and meaningful.
- For dynamic routes, consider whether `generateStaticParams` can pre-render popular/known paths, but only when the data/freshness/deployment model supports it.
- Streaming improves how soon independent content can appear; it does not make the underlying slow database/API call finish sooner. Fix the source latency separately.
- Ensure route transitions remain interruptible and usable; avoid blocking all navigation behind one unrelated slow panel.
- Check initial navigation and client-side navigation separately. Use the production build because prefetching behavior may differ in development.

## 3. React rendering, state, and memoization

- First reduce unnecessary state scope, component breadth, and repeated work.
- If React Compiler is enabled and correctly configured for the installed version, rely on its automatic memoization for ordinary cases; do not layer manual memoization everywhere.
- If the compiler is not enabled, use `memo`, `useMemo`, and `useCallback` only for measured expensive rerenders, costly calculations, or referential stability required by a consumer.
- Avoid defining component types inside frequently rerendered components when that causes remounts; do not change component identity without checking state semantics.
- Avoid broad contexts carrying high-frequency values. Split providers or subscribe to narrow slices when measurements show large rerender fan-out.
- Keep list keys stable and derived from persistent record identity.
- Avoid expensive work during render. Move expensive pure calculations behind measurement-driven memoization or to a suitable worker/server path.
- Do not use memoization to hide a poor algorithm or an unnecessarily large rendered list.
- Do not use Effects to mirror props/state without a real synchronization need. Always clean up external subscriptions and browser resources.

## 4. Data fetching, Server Actions, APIs, and waterfalls

### Select the right server/client mechanism

- **App Router reads:** prefer Server Components calling shared server-only service/data-access functions when server rendering is suitable.
- **Reusable server logic:** put database/API access and business rules in shared service modules so a Server Component, Route Handler, and Server Action can reuse them without making an HTTP request back into the same application.
- **Route Handlers / Pages API Routes:** use when an HTTP contract is needed by a browser client, mobile client, external integration, webhook, or other service.
- **Server Actions:** use primarily for mutations initiated from the UI. Do not use them as the default read-data API; Next.js documents that Server Actions are queued, so using them for fetching can introduce sequential execution.
- **Client fetching:** use when data depends on browser-only APIs, frequent polling, live updates, or an established client-side cache. Deduplicate and cancel obsolete requests where the library/API supports it.

### Avoid waterfalls safely

- Start independent requests before awaiting them. Use `Promise.all` when every result is required; use `Promise.allSettled` when partial results can be used safely.
- Keep dependent requests sequential. Do not parallelize work that requires a prior result or transaction ordering.
- Bound fan-out. Do not launch hundreds of database or upstream requests in one `Promise.all`. Prefer batch queries, pagination, chunking, a concurrency limiter already present in the project, or a purpose-built aggregation service.
- Respect upstream rate limits, database connection-pool capacity, retry behavior, and memory pressure.
- Fetch data in the component/service that owns it. Identical `fetch` calls may be memoized within a render in some App Router contexts; this is not the same as a persistent cache and must be checked for the installed version.
- A Server Component should normally call a shared server-side function/database client, not issue HTTP to its own Route Handler. This avoids an unnecessary network hop and deployment dependency.
- Return only data the UI needs. Paginate/limit large collections and avoid fields that are never displayed or used.
- Use joins, batch queries, DataLoader-style batching, or purpose-built aggregation to address measured N+1 and request-chattiness problems.
- Avoid fetching the same data independently in parent/child components unless deduplication and ownership are understood.
- Handle cancellation, timeouts, stale responses, and errors so a slow/failed request does not leave the interface stuck.

## 5. Caching and data correctness

Before adding or changing a cache, write down:

1. What exact data is cached?
2. Is it public, tenant-scoped, user-scoped, or permission-scoped?
3. How stale can it safely be?
4. What event invalidates it?
5. What keys/tags distinguish variants and authorization scopes?
6. Is invalidation consistent across instances and regions?
7. What happens on errors, misses, stale data, and cache outages?
8. Does checking the cache cost more than the work it avoids?

Rules:

- Never put user-specific or permission-specific output in a shared cache unless the cache key and authorization isolation are demonstrably correct.
- Prefer cached/prerendered public content when freshness requirements allow it.
- Keep prices, inventory, permissions, account balances, and transactional state as fresh as product correctness requires.
- Use targeted invalidation where supported; ensure mutation paths invalidate all affected keys/tags.
- Application-level caches need bounds, TTL, eviction, and a memory plan.
- Measure hit/miss rate, origin/query load, latency, and invalidation behavior. A cache that is rarely hit or expensive to check may worsen latency.
- For multi-instance deployments, confirm whether cache storage, tag invalidation, sessions, and locks are shared/coordinated.
- Avoid cache stampedes with platform-appropriate request coalescing or bounded stale-while-revalidate patterns, without serving unsafe data.

### Next.js Cache Components

- In Next.js 16+, `cacheComponents` is an opt-in rendering/caching model; `'use cache'`, `cacheLife`, and `cacheTag` depend on it.
- In the current Next.js 16.5.1 docs, `cacheComponents: true` must be paired with `partialPrefetching: true`. The current docs also specify Node.js runtime and no route-segment `runtime` config. Verify the docs for the installed version before using these exact settings.
- Cache Components are not supported with `output: 'export'`; the current static-export docs say to disable both `cacheComponents` and `partialPrefetching` for static export.
- Do not enable Cache Components only to "make caching work." It affects prerendering/runtime behavior and migration of route-segment options. Test representative routes and deployment adapters.
- Keep request-specific values such as cookies/headers outside shared cached scopes. Pass only deliberate and safe cache-key inputs into cached functions.

## 6. Images, fonts, and media

- Identify the actual LCP element on each important viewport. If it is an image, ensure it is discoverable early, has appropriate responsive sizing, and is not lazy-loaded.
- In Next.js 16, `Image.priority` is deprecated in favor of `preload`. Use the installed version's image documentation. The current docs advise against combining `preload` with `loading` or `fetchPriority`; often eager loading or high fetch priority is sufficient.
- Do not preload multiple alternative hero images, every logo, or all fonts. Unnecessary preloads compete with critical resources.
- Provide accurate width/height or a stable aspect-ratio box for images, video, maps, and embeds to prevent layout shift.
- Use responsive variants and an appropriate format (AVIF/WebP where supported by the image pipeline). Choose quality based on visual need and transfer cost.
- Lazy-load suitable below-the-fold images and optional media; do not eagerly load an entire gallery.
- For static export, remember that the default Next.js image optimizer requires a server. Use a supported custom loader or a compatible external image service when appropriate.
- Use a lightweight poster/facade for video, maps, social embeds, and chat widgets; instantiate the heavy widget on user intent or when it becomes necessary.
- Prefer `next/font` or local WOFF2 fonts where suitable. Limit families, weights, and subsets. Preload only fonts needed for first-view text; choose a fallback strategy that limits invisible text and layout shift.
- Check image CDN transformations, remote allowlists, signed URLs, and cache-control policies. Never weaken private asset access to increase cacheability.

## 7. JavaScript, code splitting, and dependencies

- Inspect the production client bundle before removing/replacing packages. Repository or npm package size does not equal shipped route JavaScript.
- Import required exports where the package supports effective tree-shaking; verify emitted output rather than assuming import syntax is enough.
- Keep route-specific dependencies out of root layouts and common navigation unless required on all routes.
- Lazy-load genuinely optional/heavy features (editors, charts, maps, advanced tables, rich text, modals) at the feature boundary or on user intent.
- Do not split everything into tiny chunks. Preserve coherent feature bundles and inspect whether chunking adds extra network round trips.
- Remove unused dependencies and duplicate versions only when compatibility and functionality are understood.
- Keep dynamic import paths statically analyzable where possible.
- Load only the active locale/translation namespace and icons used by the route.
- Avoid importing a large icon barrel or a large utility package into a shared layout without inspecting actual tree-shaking.
- Use a Web Worker only for substantial CPU-bound work after profiling. Account for serialization, startup, memory, and worker-pool management. Never spawn an unbounded worker per request.

## 8. Main-thread, interaction, and memory performance

- Keep event handlers small. Avoid large sorting/parsing, synchronous storage, and repeated DOM reads/writes inside input, click, scroll, or resize handlers.
- Debounce remote search requests where appropriate while keeping typing feedback immediate. Cancel obsolete requests with `AbortController` and prevent stale results overwriting newer ones.
- Use `requestAnimationFrame` for visual updates tied to frames, not as a generic replacement for throttling or long-task decomposition.
- Use `IntersectionObserver` for visibility/lazy activation instead of expensive scroll polling when appropriate.
- Mark wheel/touch listeners passive only when they never call `preventDefault`.
- Batch DOM reads before writes to prevent layout thrashing.
- Stop observers, timers, subscriptions, animation loops, polling, and WebSocket subscriptions when their owner is no longer active.
- Batch high-frequency real-time updates before rendering; do not repaint an entire dashboard for every event.
- Keep client-side caches and retained data bounded. Avoid storing large duplicate object graphs in long-lived providers.
- Use Web Workers/OffscreenCanvas only where supported and where the computation/graphics cost outweighs transfer and setup costs.

## 9. CSS, Tailwind, DOM, and animation

- Tailwind primarily generates utility CSS at build time. A large number of class tokens in source is not proof of slow runtime rendering.
- Detect Tailwind major version first. Tailwind v3 uses `content` globs; Tailwind v4 uses automatic source detection plus `source()` / `@source` controls where needed.
- With v4, ensure the scan base covers the real app/workspace sources and does not unnecessarily scan generated output, `node_modules`, or huge unrelated folders.
- Keep complete utility class names statically discoverable. Runtime string construction such as `bg-${tone}-500` may not produce the expected CSS. Use complete class maps or the version-appropriate safelist/source mechanism.
- For Tailwind v4 + Next.js, follow the current Next.js/PostCSS integration (`@tailwindcss/postcss`) when PostCSS is used. Do not apply the Vite plugin to a Next.js PostCSS setup.
- Do not mix Tailwind v3 directives/configuration with v4 CSS-first configuration. Do not migrate versions as an incidental optimization.
- Inspect emitted CSS size and browser style/layout/paint traces before removing classes or replacing Tailwind.
- Remove unused global CSS and duplicate styles only when they are actually shipped.
- Reduce unnecessary wrappers and DOM nodes while preserving semantics and accessibility.
- Prefer transform/opacity for ordinary animations when visually appropriate. Avoid continuously animating layout properties when that causes repeated layout.
- Simplify large blur/backdrop/filter/shadow effects only when paint/compositing traces show a cost.
- Avoid global `will-change`; it can consume memory and create unnecessary compositor layers.
- Consider `content-visibility: auto` only for suitable independent offscreen sections; reserve intrinsic size and verify accessibility, focus, anchor navigation, and layout behavior.
- Avoid selector micro-optimization unless profiling shows style recalculation is a bottleneck.

## 10. Third-party scripts and embeds

- Inventory third-party scripts with owner, purpose, route scope, consent requirements, and user impact.
- Load scripts only on routes that need them. Use `next/script` strategies appropriate to the script: critical `beforeInteractive` only when truly required; `afterInteractive` for scripts needed after hydration; `lazyOnload` for noncritical scripts.
- Do not use the experimental `worker` strategy as a general fix. Current Next.js documentation limits it to Pages Router; verify exact version, flag, and vendor compatibility.
- Prefer lightweight preview/facade UI for maps, video, social embeds, and chat widgets.
- Preserve consent, privacy, security, analytics requirements, and attribution. Performance is not permission to bypass them.

## 11. Backend, database, and runtime

- Measure query duration, query count, lock waits, pool wait time, payload size, and upstream latency.
- Use query plans on representative data before adding/reordering indexes; account for write cost, storage, and cache invalidation.
- Keep transactions short and avoid external network calls while holding locks.
- Use a bounded database pool matched to database capacity and total application instance count.
- Use async I/O for request-time filesystem/network/crypto work. Keep Node.js Event Loop callbacks short.
- Offload substantial CPU-bound tasks to a bounded worker pool/background service only after proving the benefit; do not create a worker/process per request.
- Use streaming for large/progressive responses when users benefit and intermediaries preserve streaming end-to-end.
- Set upstream timeouts and bounded retries with exponential backoff and jitter. Retry only safe/idempotent operations; avoid retry storms.
- Set payload, pagination, and request-size limits. Avoid unbounded JSON parsing/serialization and loading unbounded datasets into memory.

## 12. Hosting, caching, and deployment

- Keep compute close to the primary database for database-heavy dynamic routes; use a CDN for static assets and public cacheable content.
- Configure immutable caching for fingerprinted static assets and appropriate private/revalidation policies for HTML/data. Never set public caching on personalized responses.
- For multiple instances, check whether framework cache, invalidation tags, sessions, rate limits, and locks are shared or coordinated.
- Verify streaming end-to-end through the real proxy/load balancer/CDN; local streaming does not prove deployed streaming.
- Diagnose cold starts, CPU/memory saturation, event-loop delay, pool exhaustion, request concurrency, and noisy-neighbor contention before changing hosting sizes or concurrency.
- Keep startup initialization minimal; defer optional integrations and noncritical work when safe.
- Check platform request duration, file-system persistence, background task, WebSocket, and runtime restrictions before designing around them.
- Do not assume Vercel-specific behavior on another host or self-hosted behavior on Vercel. Consult the target adapter/platform docs.

## Anti-patterns that look like optimizations

- **"Add memo everywhere."** Often redundant with React Compiler or provides no measurable gain.
- **"Cache every response."** Can leak data or return stale prices, stock, permissions, or account balances.
- **"Lazy-load all images."** Delays the LCP image.
- **"Preload all fonts/images."** Critical requests compete with each other.
- **"Make every component a Client Component."** Expands browser JavaScript and hydration.
- **"Make every route static."** Incorrect for personalized/transactional data or unsupported runtime behavior.
- **"Make every route dynamic."** Wastes prerendering for public stable content.
- **"Use Server Actions for every read."** Adds queued mutation transport where a server read/service or HTTP endpoint is more suitable.
- **"Prefetch every link."** Can waste bandwidth, CPU, and server work.
- **"Use Promise.all for everything."** Can overload a database or upstream service with unbounded fan-out.
- **"Add Redis/Workers/service worker."** Adds operations, network hops, invalidation, and failure modes; use only when justified.
- **"Optimize Tailwind class count."** Inspect delivered CSS and browser rendering instead.
- **"Increase every pool/heap/thread count."** Can increase contention or memory pressure.
- **"Add `will-change` to fix jank."** Can increase memory and compositing cost.
- **"A skeleton means the page is faster."** It may improve perceived responsiveness without improving request completion time.
