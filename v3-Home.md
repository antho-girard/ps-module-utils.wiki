# v3 — Overview

> **Legacy line, kept for maintenance.** For new modules, use the [v4 documentation](v4-Home).

The v3 line offers abstract classes, interfaces and helpers that make PrestaShop module development
easier: it structures the install process (order statuses, carriers, menus, tables, default
configuration), and handles storing, updating and retrieving the module's settings.

## How v3 works

Unlike v4 (attribute-driven, native DI), v3 relies on:

- a **service container** — the examples use PrestaShop's
  [module-lib-service-container](https://github.com/PrestaShopCorp/module-lib-service-container),
  reached through `$this->getService('...')`;
- **explicit classes per concern** — you write your own `SettingsSerializer`, `SettingsLoader`, and
  one `SettingsUpdater` (+ optional `OptionsResolver` / `ValidationData`) per sub-object;
- **PHPDoc `@var` blocks** on settings properties, used by the serializer to map stored JSON back to
  objects.

## Documentation

1. [Setup](v3-Setup)
2. [Module extended](v3-Module-extended) — the trait at the core of the library
3. [Services configuration](v3-Services-configuration)
4. [Creating the settings](v3-Creating-settings)
5. [Load settings](v3-Load-settings) / [Update settings](v3-Update-settings)
6. [Configuration page](v3-Configuration-page)
7. [Logging](v3-Logging)
8. [Installer](v3-Installer) — [Carriers](v3-Carriers), [Order statuses](v3-Order-statuses)
9. [Useful methods](v3-Useful-methods)

> Considering an upgrade? See [Migrating v3 → v4](Migrating-v3-to-v4). Your stored data stays
> compatible.
