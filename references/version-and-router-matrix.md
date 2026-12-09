# Version and Router Compatibility Matrix

**Purpose:** prevent agents from using the wrong Next.js, React, or Tailwind API for the application being changed. The installed project is the source of truth. This document is a dated compatibility snapshot, not a promise that the newest documented behavior applies to older versions.

**Documentation snapshot:** 9 December 2026. The official Next.js documentation selector reported v16.5.1 when checked. Re-check the docs for the exact installed minor version before changing configuration or using a version-sensitive API.

## 1. Discover the versions and the actual app

In a monorepo, identify the package/workspace that owns the Next.js app. Do not assume the repository root is the app root.

Inspect:

- the relevant `package.json` and lockfile;
- installed `next`, `react`, `react-dom`, and Tailwind versions;
- package manager and Node engine/version;
- `app/`, `src/app/`, `pages/`, and `src/pages/`;
- `next.config.*`, PostCSS/Tailwind config, CSS entry points, and TS config;
- `output`, runtime, bundler flags, Cache Components, Proxy/middleware, and image config;
- deployment platform/adapter and whether a Node.js server exists at request time.

Record the profile. If a project is hybrid, evaluate App Router and Pages Router routes separately.

## 2. Router compatibility

| Topic | App Router | Pages Router |
|---|---|---|
| Component model | Server Components by default; Client Components at interactive/browser API boundaries | Traditional React page tree; no App Router Server Component model |
| Static generation | Prerendering and version-specific caching/revalidation | `getStaticProps` / `getStaticPaths`; ISR where supported and appropriate |
| Request-time page data | Server Components and request APIs, according to version and config | `getServerSideProps` where request-specific SSR is required |
| API endpoints | Route Handlers in `app/**/route.*` | API Routes in `pages/api/**` |
| Streaming | Suspense and `loading.*` route boundaries, subject to runtime/platform support | Check the installed version and Pages Router-specific docs; do not copy App Router patterns blindly |
| Client data | Use when data depends on browser APIs, live polling, or client interactions | Same principle; follow existing client-data library and cache strategy |
| Special files | `layout`, `page`, `loading`, `error`, `route`, `proxy`, etc. | `_app`, `_document`, page files, API routes, etc. |

Do not migrate routers as an incidental optimization. A hybrid project can use both routers; the behavior is route-specific.

## 3. Next.js 16 behavior to verify

The points below are specific to the Next.js 16 generation and must not be copied into older projects without checking their versioned docs.

### Turbopack is the default bundler

- Starting with Next.js 16, Turbopack is the default for `next dev` and `next build`.
- A custom `webpack` configuration can cause a default `next build` to fail rather than be silently ignored.
- If the project still needs Webpack, use the documented `--webpack` option in its scripts while planning a deliberate migration. Do not delete a plugin's webpack customization without understanding why it exists.
- Do not change the bundler solely to chase performance. Confirm compatibility and compare actual builds.

### Middleware is renamed to Proxy

- In Next.js 16, the `middleware` filename/function convention is deprecated in favor of `proxy`.
- The Next.js 16 Proxy runtime is Node.js and cannot be configured as Edge. Do not assume old Edge middleware behavior applies to Proxy.
- If an existing `middleware` implementation depends on the Edge runtime, do not rename it blindly: the Next.js 16 upgrade guide says to keep using Middleware when Edge behavior is still required. Treat any migration as a separate, version-aware decision.
- Do not rename or rewrite an existing middleware file as part of an unrelated feature or performance change. Treat it as a separate migration after checking the exact version.
- Prefer `redirects` in `next.config.*` for simple static redirects. Use Proxy for request-aware routing logic that genuinely needs it.
- Keep Proxy fast and narrow. Avoid database queries, slow upstream calls, full session lookups, and expensive authorization workflows there.
- Proxy checks are not the sole security boundary. Enforce authorization in the protected data access, Route Handler, or Server Action as well.

### Cache Components and Partial Prefetching

- `cacheComponents` is opt-in in Next.js 16 and changes how prerendering/runtime data work. It enables Cache Components features such as `'use cache'`, `cacheLife`, and `cacheTag`.
- In the current v16.5.1 documentation, enable `cacheComponents: true` together with `partialPrefetching: true`. The docs say to set `partialPrefetching` explicitly; leaving it unset logs a warning. Do not infer this configuration from older Next.js 16 launch posts.
- Cache Components requires the Node.js runtime and does not support the route-segment `runtime` config. Remove neither a runtime setting nor a feature without checking the existing deployment and route requirements.
- Cache Components replaces/changes the role of older route-segment caching controls such as `dynamic`, `revalidate`, and `fetchCache`; follow the current migration guide instead of mixing the models casually.
- **Static export does not support Cache Components or Partial Prefetching.** For `output: 'export'`, the current static-export guide says to disable both `cacheComponents` and `partialPrefetching`.
- Do not turn this feature on just because the project needs caching. Establish the compatibility profile, data freshness rules, runtime and deployment support, route behavior, and migration test plan first.

### Static export (`output: 'export'`)

A static export has no Next.js server at request time. All server-rendered output must be generated during build.

The current static-export guide identifies the following as unsupported because they require a runtime server or dynamic request behavior:

- request-dependent Route Handlers;
- cookies, headers, rewrites, redirects, and Proxy;
- ISR and Draft Mode;
- Server Actions;
- dynamic routes that cannot be fully generated with `generateStaticParams` (App Router);
- default `next/image` optimization without a custom loader; and
- Cache Components and Partial Prefetching.

This is not a list of everything a static export cannot do. Some features remain available in build-time form: for example, compatible GET Route Handlers can emit static output, and `next/image` can use a custom image loader. Verify the exact static-export guide before declaring a feature incompatible.

Do not recommend adding server-only features to a static export unless the deployment architecture is being changed deliberately. A separate backend API can provide runtime behavior, but that is an architectural decision, not a drop-in Next.js feature.

### Server Actions / Server Functions

- Server Actions are intended primarily for mutations initiated by the client.
- Next.js documents that Server Actions are queued; using them as a general-purpose data-fetching mechanism introduces sequential execution.
- For App Router reads, prefer Server Components calling shared server-side services/data-access functions where appropriate. Use Route Handlers when an HTTP endpoint is needed by a browser, external client, or integration.
- Keep authorization, validation, and tenant/user scoping inside the protected operation. Do not rely only on UI visibility or Proxy checks.
- Verify the installed version's semantics before applying these rules to older Next.js releases.

### Image component

- In Next.js 16, `Image.priority` is deprecated in favor of `preload`.
- Identify the actual LCP image at each important viewport before selecting a loading strategy.
- `preload` is for a known critical image when early discovery from the document head is useful. The current docs advise against combining it with `loading` or `fetchPriority`; in many situations `loading="eager"` or `fetchPriority="high"` is sufficient.
- Do not preload multiple alternative hero images or assume an image is LCP just because it appears near the top of the source tree.
- Keep the default lazy behavior for suitable below-the-fold images. Check remote patterns, image loader, `sizes`, quality, and output/deployment compatibility.

### React Compiler

- Next.js 16 provides stable support through `reactCompiler: true`, but the option is not enabled by default in Next.js.
- Enabling it requires the matching compiler plugin and can increase development/build compilation time.
- Do not enable it or remove existing manual memoization automatically. Assess compatibility, lint/compiler diagnostics, build cost, behavior, and measured interactions first.
- React Compiler guidance is version-sensitive; consult the React installation and Next.js config docs for the exact React/build toolchain.

### Bundle analysis

- Current Next.js docs identify the built-in Turbopack bundle analyzer as available from Next.js 16.1 and experimental.
- The current documented command is `next experimental-analyze` (run through the project's package manager, for example `pnpm next experimental-analyze`). Do not substitute an undocumented `next analyze` command.
- For Webpack, follow the current `@next/bundle-analyzer` instructions for the installed version.
- Analyze the client and server graphs separately, and inspect route-specific output. Package size on npm is not the same as shipped initial-route JavaScript.

### Script worker strategy

- The `next/script` `worker` strategy remains experimental in the current docs and is not supported by the App Router.
- Current documentation limits it to Pages Router and requires the `nextScriptWorkers` flag.
- Never apply it as a blanket fix. Verify vendor compatibility, consent requirements, browser behavior, and the exact installed version.

### Next.js 16 baseline tooling

- Next.js 16 requires Node.js 20.9 or newer according to its upgrade guide. Do not upgrade Node blindly; check the target hosting platform and lockfile/runtime constraints.
- `next build` no longer runs lint automatically in Next.js 16. Ensure lint/typecheck/test commands are run explicitly from the project's scripts.

## 4. React memoization and compiler status

| Project condition | Default approach |
|---|---|
| React Compiler enabled and verified | Prefer compiler-managed memoization; add manual memoization only for a justified correctness/control/performance case |
| Compiler not enabled | Keep code simple; use `memo`, `useMemo`, and `useCallback` for measured expensive work or required referential stability |
| Compiler status unknown | Inspect config, build output, and installed plugin; do not assume it is active |

Do not remove existing memoization merely to simplify code; behavior and compiler output may change. Test before removing it.

## 5. Tailwind CSS v3 vs v4

Tailwind is a first-class part of this skill, but Tailwind is not required for the skill to be used. If the project does not use Tailwind, do not install it. If it does, detect the installed version and follow only that version's configuration model.

| Area | Tailwind v3 | Tailwind v4 |
|---|---|---|
| Source scanning | `content` globs in `tailwind.config.*` | Automatic source detection; `source()` / `@source` controls when needed |
| CSS entry | Common `@tailwind base;`, `@tailwind components;`, `@tailwind utilities;` directives | Common `@import "tailwindcss";` entry |
| Dynamic class names | Full utility strings need to be detectable or safelisted using v3 mechanisms | Full utility tokens need to be statically detectable or explicitly registered; the scanner does not evaluate runtime string construction |
| Next.js integration | Follow the project's v3 PostCSS setup | Current Next.js framework guide uses `@tailwindcss/postcss` with PostCSS |

Additional rules:

- Do not add Tailwind v4 `@source` directives to a v3 project.
- Avoid dynamically composing partial class names such as `bg-${color}-500`; use complete statically detectable class strings or the appropriate version's safelist/source mechanism.
- Do not confuse build-time utility scanning with runtime React rendering. The number of class tokens in source is not itself a runtime performance metric.
- Inspect the generated CSS and browser style/layout traces before removing utilities or rewriting styles.
- Do not migrate Tailwind major versions as an incidental performance fix.

## 6. Version-sensitive source of truth

Use official docs matching the installed version. If current docs differ from this snapshot, trust the installed-version docs and update the relevant guidance rather than repeating stale claims.

### Next.js

- [Version 16 upgrade guide](https://nextjs.org/docs/app/guides/upgrading/version-16)
- [Production checklist](https://nextjs.org/docs/app/guides/production-checklist)
- [App Router: linking and navigating](https://nextjs.org/docs/app/getting-started/linking-and-navigating)
- [Prefetching](https://nextjs.org/docs/app/guides/prefetching)
- [Server and Client Components](https://nextjs.org/docs/app/getting-started/server-and-client-components)
- [Fetching data](https://nextjs.org/docs/app/getting-started/fetching-data)
- [Backend for Frontend / Server Actions](https://nextjs.org/docs/app/guides/backend-for-frontend)
- [Cache Components config](https://nextjs.org/docs/app/api-reference/config/next-config-js/cacheComponents)
- [`use cache`](https://nextjs.org/docs/app/api-reference/directives/use-cache)
- [Migrating to Cache Components](https://nextjs.org/docs/app/guides/migrating-to-cache-components)
- [Static exports](https://nextjs.org/docs/app/guides/static-exports)
- [Proxy](https://nextjs.org/docs/app/getting-started/proxy)
- [Image component](https://nextjs.org/docs/app/api-reference/components/image)
- [Script component](https://nextjs.org/docs/app/api-reference/components/script)
- [Bundle analysis](https://nextjs.org/docs/app/guides/package-bundling)
- [React Compiler configuration](https://nextjs.org/docs/app/api-reference/config/next-config-js/reactCompiler)
- [Self-hosting](https://nextjs.org/docs/app/guides/self-hosting)
- [Instrumentation](https://nextjs.org/docs/app/guides/instrumentation)

### React and Tailwind CSS

- [React Compiler introduction](https://react.dev/learn/react-compiler/introduction)
- [React Compiler installation](https://react.dev/learn/react-compiler/installation)
- [React `memo`](https://react.dev/reference/react/memo)
- [Tailwind CSS: Next.js installation](https://tailwindcss.com/docs/installation/framework-guides/nextjs)
- [Tailwind CSS: detecting classes in source files](https://tailwindcss.com/docs/detecting-classes-in-source-files)
- [Tailwind CSS: PostCSS installation](https://tailwindcss.com/docs/installation/using-postcss)

### Measurement

- [Google Core Web Vitals](https://developers.google.com/search/docs/appearance/core-web-vitals)
- [Optimize LCP](https://web.dev/articles/optimize-lcp/)
- [Optimize long tasks](https://web.dev/articles/optimize-long-tasks/)
- [Node.js: Don't block the Event Loop](https://nodejs.org/en/learn/asynchronous-work/dont-block-the-event-loop)
