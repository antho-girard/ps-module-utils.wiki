# v4 — Overview

> **Requires PrestaShop 9.x and PHP 8.1–8.4.** For older modules, see the [v3 documentation](v3-Home).

PS Module Utils takes the tedious, error-prone parts of module development — storing and reloading
configuration, seeding defaults at install, wiring the back-office form, creating tabs, carriers and
order states — and turns them into a few typed classes and attributes.

## What it does

- **Configuration as typed objects.** You describe your settings once, as plain PHP classes with
  `#[ConfigKey]` and Symfony `#[Assert]` attributes. The library serializes them to/from
  `ps_configuration`, validates them, and hands you back typed objects — anywhere (controller,
  install script, CLI).
- **Rich shapes.** Flat sub-objects, arrays of objects, and even **polymorphic collections** are
  supported out of the box.
- **Seamless Symfony Form integration.** The same `#[Assert]` constraints drive back-office form
  validation — a single source of truth, no duplicated rules.
- **Install helpers.** A declarative `defaults.yml` plus port/adapter managers for tabs, carriers
  and order states, all resilient and testable.
- **Extras.** A Monolog-based logger factory (with log-file download helper) and an `AmountOfMoney`
  value object built on `moneyphp/money`.

## Requirements

- PHP `>=8.1 <8.5`
- PrestaShop **9.x** — the Symfony 6.4 components (Serializer, Validator, PropertyInfo,
  PropertyAccess) are provided by the PrestaShop core at runtime; the library does not ship them.
- `ext-bcmath` (used by `moneyphp/money`)

## Installation

The v4 line is currently published as a **pre-release**, so opt in explicitly:

```bash
composer require anthogirard/ps-module-utils:^4.0@beta
```

Or set it in the module's `composer.json` and adjust the stability:

```json
{
  "require": {
    "anthogirard/ps-module-utils": "^4.0@beta"
  },
  "minimum-stability": "beta",
  "prefer-stable": true
}
```

## Where to go next

1. [Setup](v4-Setup) — module skeleton and service wiring
2. [Defining settings](v4-Defining-settings) — the configuration objects
3. [Loading](v4-Loading-settings) / [Updating](v4-Updating-settings) settings
4. [Default values at install](v4-Default-values)
5. [Back-office configuration page](v4-Configuration-page)

> The examples throughout this documentation are taken from a real, working demo module (`sample`)
> that exercises the whole library on PrestaShop 9.
