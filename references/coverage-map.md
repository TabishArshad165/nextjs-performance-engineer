# Performance Coverage Map

Use this as a self-contained audit checklist across the main performance risk families. It replaces references to an external or unavailable numbered inventory. It is a review map, not a list of automatic defects. Investigate what applies to the project's architecture, routes, audience, and workload.

| Risk family | Audit questions |
|---|---|
| Project and framework compatibility | Is the correct monorepo app identified? Are Next.js, React, and Tailwind versions known? Is the router hybrid? Are runtime, output mode, bundler, hosting adapter, and config flags compatible? |
| React rendering and component design | Is state scoped narrowly? Are expensive rerenders proven? Are Effects, keys, subscriptions, component identities, and cleanup correct? Is React Compiler enabled and verified? |
| Routing, navigation, and streaming | Are internal links using the expected Next.js navigation path? Is prefetching appropriate? Are dynamic routes missing useful `loading`/Suspense boundaries? Is a single slow section blocking the whole route? |
| JavaScript dependencies and execution | What is in the initial route bundle? Are imports duplicated? Are large parsing, sync storage, regex, algorithms, or long tasks measurable? Are workers justified and bounded? |
| Data fetching and APIs | Are there avoidable waterfalls, self-HTTP calls, Server Actions used for reads, N+1 patterns, unbounded fan-out, large payloads, missing pagination, or duplicate requests? |
| Caching and data isolation | Is cache scope public/tenant/user/permission scoped? Are freshness, keys, invalidation, multi-instance consistency, and cache failure behavior defined? Can one user's data be served to another? |
| Images, fonts, and media | What is the actual LCP element? Are image dimensions, `sizes`, format, loading and fetch priority correct? Are fonts limited and prioritized sensibly? Are optional media deferred? Does static export support the image pipeline? |
| CSS, Tailwind, and DOM rendering | Is Tailwind v3 or v4? Is source scanning scoped correctly? Is generated CSS unnecessarily large? Are DOM/layout/paint costs measurable? Are filters, shadows, fixed/sticky UI, `will-change`, or containment causing cost? |
| Network, CDN, and cache behavior | Are redirects, origin distance, compression, cache keys, `Vary`, cookies, service workers, connection setup, or region choice causing latency? Is private data excluded from public caching? |
| Third-party scripts and embeds | Which vendors execute on initial load? Are they needed on this route? Do they block, shift layout, add long tasks, or run before consent? Can a facade defer them? |
| Interactions and background synchronization | Are hydration and handlers costly? Are fetches cancelled/deduplicated? Are polling, sockets, analytics, charts, observers, animations, and subscriptions bounded and cleaned up? |
| Backend, database, and runtime | Are query plans, pool waits, locks, event-loop delay, CPU/memory, upstream latency, retries, streaming, and cold starts measured? Are workers/pools/concurrency appropriately bounded? |
| Build and infrastructure | Was the production output tested? Are bundler/plugin config, Tailwind scan scope, workspace size, Node resources, cache topology, concurrency, proxy streaming, and invalidation understood? |
| Quality, accessibility, and SEO | Did the optimization preserve semantics, keyboard behavior, metadata, crawlability, content order, image alt text, consent, and required validation? Did it introduce hydration or console errors? |

## Conditional / low-priority items

Some issues from broad checklists are rarely dominant in isolation. Examples include selector matching cost, the number of small CSS modules, array-index keys in a static immutable list, CSS `@import`, and the mere count of Tailwind utility classes. Do not spend engineering time on these unless profiling, bundle inspection, or a reproducible trace demonstrates an impact.

## Commonly confused pairs

- **Request memoization vs persistent caching:** deduplicating the same request during a render is not the same as reusing data across requests.
- **Streaming vs faster data:** streaming can show independent content earlier; it does not make a slow database/API request complete sooner.
- **Loading UI vs lower latency:** a skeleton improves perceived feedback, not the time needed to retrieve the data.
- **Route prefetching vs eager loading everything:** prefetch likely navigation targets; do not create unlimited background network/server work.
- **Server Components vs static pages:** Server Components can still render dynamically at request time, depending on APIs and configuration.
- **Server Actions vs data APIs:** Server Actions are primarily for mutations and are queued; they are not the default read-data layer.
- **Lazy loading vs LCP priority:** defer optional/offscreen resources, not the actual LCP resource.
- **Parallel fetching vs safe concurrency:** parallelize independent work but bound fan-out and preserve dependencies/transaction order.
- **Memoization vs algorithmic complexity:** memoization can skip repeated work; it cannot make one expensive first computation cheap.
- **Bundle size vs runtime CPU:** a smaller bundle can help startup but does not automatically fix expensive runtime algorithms or server response time.
- **CDN caching vs personalized data:** cache public/shared responses; isolate user-, tenant-, and permission-specific data.
- **Async I/O vs CPU offloading:** asynchronous I/O does not make synchronous CPU work non-blocking; workers have transfer and scheduling costs.
- **Development speed vs production speed:** development-server behavior is not a production benchmark.
- **Framework latency vs system latency:** a slow page can originate in the browser, Next.js rendering, hosting, database, third-party API, network, or combinations of them. Attribute the time before changing code.
