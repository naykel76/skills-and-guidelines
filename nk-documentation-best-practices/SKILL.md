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

- **One doc, one job.** Keep each page focused on a single subject and purpose.
  Usage examples, properties and behaviour belong together when they explain
  the same component. Move independent concepts, detailed walkthroughs and
  unrelated reference material to separate pages and link to them.
- **Code-first.** Add prose only when behaviour is non-obvious or context is
  needed.
- **Say it once.** Do not repeat a point in another section or page. Link to it
  instead.
- **Only what the rules call for.** Do not add sections, claims or examples
  that these rules do not call for.
- **Check the source.** Before stating how anything works, open the code it
  describes. For a package, that includes its views, its service provider and
  its `stubs/` folder. Do not state anything you have not opened.

## Document Structure

- Every doc starts with a title and a short lead.
- Write the lead as `<p class="lead">...</p>`.
- The lead should say what the page covers and what the reader gets from it.
- State the purpose in general terms. Do not list parts, steps or examples in
  the lead. Keep it free of filler.
- Most docs have no Introduction. Leave it out by default.
- Add an Introduction before Basic Usage only when the reader cannot follow the
  first example without context the lead cannot carry, such as why the feature
  exists, how it relates to other parts of the system, or which files are
  involved. It must have real substance.
- A single prerequisite, such as one file name or one setup line, is not an
  Introduction. Put it as the first line of Basic Usage.
- Introduce required files and link to supporting documentation before using
  them. Do not repeat the lead or the usage steps.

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
