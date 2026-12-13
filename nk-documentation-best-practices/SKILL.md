---
name: nk-documentation-best-practices
description: >-
  Use this skill whenever creating or updating documentation across any Naykel
  project. Do not wait for an explicit request — if documentation is being
  created or updated, this skill applies.
---

# NK Documentation Best Practices

Shared documentation rules across all Naykel projects. Project-specific skills
extend this one — apply both, with the project skill taking precedence where
they conflict.

The following rules apply to published documentation.

## Common Rules

- **One doc, one job.** If a page explains the mental model AND lists all
  properties AND shows a quickstart, split it.
- **Code-first.** Add prose only when behaviour is non-obvious or context is
  needed.

## Document Structure

- Every doc starts with a title and a short lead.
- Write the lead as `<p class="lead">...</p>`.
- The lead should say what the page covers and what the reader gets from it.
- Keep it concrete and free of filler.
- Add an optional Introduction before Basic Usage when readers need context or
  prerequisites to understand the first example. Introduce required files and
  link to supporting documentation before using them. Omit the section when
  the lead provides enough context; do not repeat the lead or usage steps.

## Nav Management

- When starting work on a doc not yet in the nav, add it in its real category
  with `(wip)` suffixed to the name so it is accessible during development.
- Keep nav labels and sections minimal. Add structure back only as docs are
  reviewed and agreed.

## Rule Files

Read the relevant rule file before responding — do not rely on summaries alone.

### Review Workflow → `rules/review.md`

- Read for every doc being created or updated
- `(review)` heading markers and confirmation
- `(wip)` nav markers and completion

### Component Docs → `rules/component-docs.md`

- Single-component pages
- Multi-component pages
- Variants and component families

### Support Docs → `rules/support-docs.md`

- Support document placement and navigation
- Structure appropriate to the document's purpose

### Internal Guidelines → `rules/guidelines.md`

- Conventions, prompts, and workflows
