# Hi, I'm Seid 👋

Independent developer from Montenegro, focused on JavaScript, Node.js, TypeScript tooling, and practical open-source engineering.

I learn and contribute by studying established codebases, reproducing bugs, writing focused regression tests, and documenting behavior clearly.

## Open-source projects

| Project | What it does |
| --- | --- |
| [node-project-doctor](https://github.com/Sjehd/node-project-doctor) | Zero-dependency Node.js CLI for auditing project configuration, scripts, runtime requirements, lockfiles, and repository hygiene. |
| [fetch-retry-policy](https://github.com/Sjehd/fetch-retry-policy) | Dependency-free Fetch wrapper with bounded retries, HTTP-compliant Retry-After parsing, abort handling, and safe-method defaults. |
| [http-security-headers](https://github.com/Sjehd/http-security-headers) | Zero-dependency CLI and library for auditing HTTP security response headers with actionable findings. |
| [env-contract-check](https://github.com/Sjehd/env-contract-check) | Compares `.env.example` and `.env` variable names without printing secret values. |
| [jsonl-check](https://github.com/Sjehd/jsonl-check) | Streaming JSON Lines validator with line-numbered diagnostics and machine-readable reports. |
| [vite-worker-migration-check](https://github.com/Sjehd/vite-worker-migration-check) | AST-based Vite worker migration audit with a CLI and reusable GitHub Action. |

These projects are small, early-stage developer tools. Their repositories include tests and CI; npm registry publication and external adoption are not claimed.

## Upstream activity

- [projectlyceum/projectlyceum #11](https://github.com/projectlyceum/projectlyceum/pull/11) — merged 7 December 2026; added copy controls to fenced Markdown code blocks while keeping the renderer as a Server Component and handling clipboard-unavailable states.
- [nodejs/undici #6344](https://github.com/nodejs/undici/pull/6344) — merged 6 December 2026, then reverted upstream in [#6347](https://github.com/nodejs/undici/pull/6347). Listed as merged-then-reverted, not as a lasting code change.
- [ngrx/platform #5244](https://github.com/ngrx/platform/pull/5244) — open documentation PR promoting standalone Store APIs; affected lint, test, build, install, and schematics checks passed, awaiting maintainer review.
- [React #38648](https://github.com/facebook/react/pull/38648) — open pull request; the DCO check requires the contributor's personal certification.
- [typescript-eslint #13294](https://github.com/typescript-eslint/typescript-eslint/issues/13294) — reproducible issue report with an accepting-PRs label; no pull request is claimed.

I do not count closed, duplicate, fork-only, or unmerged work as merged upstream contributions.

## Engineering approach

- Reproduce before proposing a fix.
- Keep changes small and reviewable.
- Add regression tests for reported behavior.
- Run relevant tests, lint, type checks, and formatting.
- Pin GitHub Actions to verified upstream commit SHAs and keep workflow permissions scoped.
- Follow each project's contribution and licensing requirements.
- Record the actual outcome of every upstream review.

## Current focus

JavaScript and Node.js tooling, TypeScript infrastructure, test reliability, dependency compatibility, and maintainable developer tools.

---

*Learning in public. Building useful tools. Improving established projects one carefully verified contribution at a time.*
