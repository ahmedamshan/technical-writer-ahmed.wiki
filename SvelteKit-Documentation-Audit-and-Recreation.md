# SvelteKit documentation audit and recreation

**Live site:** https://ahmedamshan.netlify.app
**Full audit report (PDF):** https://ahmedamshan.netlify.app/audit-report.pdf
**Source documentation audited:** [SvelteKit docs](https://svelte.dev/docs/kit/introduction)
**Platform:** Astro Starlight

## Overview

A documentation audit and recreation project: I audited the official SvelteKit
documentation, then rewrote 30 pages across six categories against a style guide I wrote
first, rather than just reformatting the source. The goal was to demonstrate a full
documentation-audit workflow — finding real structural, clarity, and SEO problems in an
existing doc set, then fixing them systematically, not just producing new prose.

## Scope

| Category | Pages recreated |
|---|---|
| Getting started | 5 of 5 |
| Core concepts | 5 of 7 |
| Build and deploy | 5 of 11 |
| Advanced | 5 of 10 |
| Best practices | 5 of 6 |
| Appendix | 5 of 7 |

Every page not recreated was a documented exclusion (platform-specific variants, legacy
content, or content generated from JSDoc rather than authored prose) — not a silent drop.

## Process

1. Mapped the full source docs and decided scope, with a stated reason for every exclusion.
2. Wrote a style guide, an SEO checklist, and a QA checklist before touching any content,
   so all 30 pages were judged against one standard.
3. Pulled each page's canonical source markdown (not the rendered HTML) to preserve code
   accuracy, then rewrote structure and wording — restructuring headings, fixing
   terminology, adding missing SEO fields — without changing the underlying technical
   facts.
4. Ran three independent verification passes after the initial recreation: a rewrite pass
   against the Google developer documentation style guide, a live browser walkthrough
   (navigation, search, mobile viewport, dark mode), and a link/spelling audit across all
   153 external references and every internal cross-reference.
5. Did a final independent re-read of all 30 pages against the source docs one more time,
   catching a handful of remaining issues (see below) before calling it done.

## A worked example

The clearest case of a structural problem: the source's Hooks page lists eight hooks as
one flat sequence of same-weight headings, with no indication of where each one runs.

**Before:** `handle`, `locals`, `handleFetch`, `handleValidationError`, `handleError`,
`init`, `reroute`, `transport` — one flat list.

**After:** grouped into *Server hooks*, *Hooks shared by client and server*, and
*Universal hooks*, with `locals` demoted to a subsection of `handle` (since it's set
inside it, not a separate hook) and an explicit note added that the two shared hooks are
each implemented twice, once per file. Every hook, type name, and code sample was kept
exactly as the source has it — only the grouping and heading weight changed.

## What the audit actually found

Some of the more concrete issues caught along the way:

- Every one of the 30 source pages was missing a meta description — the most consistent
  SEO gap in the set.
- A `service-worker` file was documented as a directory in one page when it's a single
  file — confirmed against the source and fixed.
- One page claimed a single CLI command both scaffolds a project and starts its dev
  server, contradicting the very next paragraph on the same page.
- Two code examples demonstrating image components were missing `alt` attributes, one
  paragraph after the same page's own accessibility advice.
- A `{#key}` example passed the same prop to two different attributes — verified this
  exact mistake exists in SvelteKit's own source, then fixed it in the recreation anyway,
  since reproducing an obvious copy-paste error doesn't serve a reader.

Full page-by-page before/after rationale for all 30 pages, plus the style guide, SEO
checklist, and QA checklist, are in the [audit report PDF](https://ahmedamshan.netlify.app/audit-report.pdf).

---

_Last updated: September 7, 2026_
