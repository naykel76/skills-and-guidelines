---
name: nk-snippets
description: >-
  Use this skill whenever creating, updating, or reviewing a VS Code snippet,
  or when asked to "make a snippet" for a Blade, Livewire, PHP, or markdown
  pattern. Do not wait for an explicit request — if a snippet is being worked
  on, this skill applies.
---

## Rules

- If no convention below covers the snippet being requested (for example a
  JTB snippet), stop and discuss one with the user before creating it. Add the
  agreed convention to this skill.

## Prefix Conventions

- `gt:` prefixes are Go Time components.
- `gtl:` prefixes are Go Time Livewire pieces.
- `lw:` prefixes are plain Livewire that works in any project.

## File Layout

- Generic snippets go in a file named for the technology, for example
  `livewire.code-snippets`.
- Go Time snippets go in a `gotime-<topic>.code-snippets` file, for example
  `gotime-livewire.code-snippets`.
