---
name: nk-livewire-best-practices
description: >-
  Use this skill whenever creating, modifying, or reviewing Livewire components
  in a Naykel (Gotime) project. Do not wait for an explicit request — if a
  Livewire component is involved, this skill applies.
---

# Naykel Livewire Best Practices

Patterns and conventions for Livewire components built on the Naykel Gotime
framework.

## Config First

Read `config/resources.php` before building. If the requested resource or
component entry is missing, use the requirements in the request to create it.

Build the component from its config entry. If the request conflicts with an
existing entry, flag the conflict before changing the config.

Ask only when a missing decision blocks requested work.

## Livewire Config

If `config/livewire.php` does not exist, publish it with
`php artisan livewire:config`.
<!-- Use the published config to set `class_namespace` and `view_path` to -->

## Rule Files

- [Resource config](rules/resource-config.md) for config, routes and buttons.
- [Index component](rules/index-component.md) for list views.
- [Form component](rules/form-component.md) for routed and modal forms.
- [Form object](rules/form-object.md) for form properties and validation.
- [File uploads](rules/file-uploads.md) when a form handles uploads.
