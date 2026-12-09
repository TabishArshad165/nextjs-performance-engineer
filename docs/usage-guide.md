# Usage Guide

This guide explains how to install and use Next.js Performance Engineer with an AI coding agent.

## 1. What the skill is for

Next.js Performance Engineer is a set of instructions and reference documents for an AI coding agent. It is not an npm package, runtime library, or replacement for Next.js.

Use it when you want an agent to:

- build Next.js features without introducing avoidable performance problems;
- audit an existing page or user journey;
- find and fix a measured performance bottleneck; or
- review code for rendering, data fetching, caching, bundle, or browser-performance risks.

It supports App Router, Pages Router, and hybrid projects. Tailwind CSS v3 and v4 are covered, but Tailwind is not installed automatically.

## 2. Install it

Copy the entire `nextjs-performance-engineer` directory into the skills folder supported by your coding agent. Keep the reference files in the same folder as `SKILL.md`.

Common project-local locations include:

```text
.claude/skills/nextjs-performance-engineer/
.agents/skills/nextjs-performance-engineer/
```

The exact discovery rules vary by agent. Follow that agent's official skill installation instructions if it uses a different path.

The final folder should look like this:

```text
nextjs-performance-engineer/
├── SKILL.md
├── README.md
├── CHANGELOG.md
├── references/
│   ├── coverage-map.md
│   ├── measurement-and-release-gates.md
│   ├── performance-playbook.md
│   └── version-and-router-matrix.md
└── docs/
    ├── repository-metadata.md
    └── usage-guide.md
```

## 3. Use it during development

Ask the agent to apply the skill while implementing a feature. Include any constraints that matter, such as preserving the current router, not installing dependencies, or limiting changes to a route.

Example:

> Use Next.js Performance Engineer while implementing the customer search feature. Preserve the existing architecture and API contracts. Avoid unnecessary Client Components and request waterfalls. Run the relevant project checks and report what was actually verified.

The agent should inspect the project before choosing patterns. It should not perform a broad optimization exercise unrelated to your feature request.

## 4. Audit an existing application

For an audit-only request, explicitly prohibit changes:

> Use Next.js Performance Engineer to audit the `/dashboard` and `/reports` routes. Do not modify any files. Identify measured issues, static-analysis findings, likely causes, and prioritized fixes. Include the router/version profile and note anything you could not measure.

The audit should distinguish measured facts from source-code observations and hypotheses.

## 5. Optimize a slow route

Choose a real route or journey and ask for a before/after comparison:

> Use Next.js Performance Engineer to investigate the slow `/checkout` flow. Establish a production-like baseline, identify the root cause, fix the highest-impact verified issue, and compare the same journey under equivalent conditions. Preserve payment and authorization behavior.

Do not accept a claim such as "optimized" without knowing what was measured and how.

## 6. Review a pull request

Ask the agent to review the changed code and surrounding architecture:

> Review this pull request with Next.js Performance Engineer. Focus on server/client boundaries, route prefetching, data waterfalls, cache isolation, client JavaScript, images/fonts, Tailwind output, third-party scripts, and runtime behavior. Report only credible risks with evidence and file references.

## 7. Understand verification levels

The skill chooses verification based on risk:

- **Level 1:** focused tests and applicable lint/typecheck/build checks for normal changes.
- **Level 2:** production build, browser/network inspection, and bundle/trace checks for performance-sensitive changes.
- **Level 3:** deeper lab and field measurements, server/data analysis, and before/after comparison for dedicated audits or critical journeys.

This keeps routine work practical without lowering the standard for critical performance changes.

## 8. What to expect in the final report

For an audit or optimization, expect:

1. project profile and scope;
2. prioritized findings with evidence;
3. files changed, if any;
4. tests, commands, measurements, and outcomes;
5. limitations and unverified risks; and
6. clear labels: measured, static-analysis only, hypothesis, or not verified.

If the agent could not run the app, runtime speed is not verified. Do not treat static code inspection as a performance benchmark.
