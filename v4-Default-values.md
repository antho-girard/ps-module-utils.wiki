# v4 — Default values at install

Seed the module's initial configuration at install time from a declarative `install/defaults.yml`
file, rather than hard-coding defaults in PHP. The file mirrors the `Settings` object graph and is
persisted through the updater.

## `install/defaults.yml`

The installer reads three top-level keys: `hooks`, `menus` (see [Installer](v4-Installer)) and
`configuration`. The `configuration` key mirrors your settings graph exactly — including arrays of
objects and the discriminated `type` of polymorphic entries.

```yaml
# install/defaults.yml
hooks: []

menus:
  - className: 'AdminYourModuleConfiguration'
    routeName: 'admin_yourmodule_configuration'
    parentClassName: 'IMPROVE'
    visible: false
    wording: 'Your module'
    wordingDomain: 'Modules.Yourmodule.Admin'
    names:
      en: 'Your module'
      fr: 'Votre module'

# Mirrors the Settings graph — the three shapes.
configuration:
  account:
    apiKey: ''
    mode: 'test'
    debug: false
  delivery:
    zones:
      - name: 'Europe'
        cost: 4.90
        countries: ['FR', 'BE', 'DE']
  payment:
    methods:
      - type: 'card'                       # discriminator → CardPaymentMethod
        label: 'Credit card'
        enabled: true
        threeDSecure: true
        acceptedNetworks: ['visa', 'mastercard']
      - type: 'wallet'                     # discriminator → WalletPaymentMethod
        label: 'Wallet'
        enabled: true
        provider: 'paypal'
```

## Applying it

In your `Installer` (see [Installer](v4-Installer)), implement `applyDefaultConfiguration()` and hand
the `configuration` array to the updater. Defaults are often intentionally incomplete (e.g. a blank
API key), so use a **non-validating** method (`persistFromArray*`) — not `saveFromArray()`:

```php
<?php

namespace YourVendor\YourModule\Install;

use AG\PSModuleUtils\Installer\AbstractInstaller;
use AG\PSModuleUtils\Settings\SettingsFactory;
use AG\PSModuleUtils\Settings\Storage\PrestaShopConfigurationStorage;
use YourVendor\YourModule\Settings\Settings;

class Installer extends AbstractInstaller
{
    public function checkTechnicalRequirements(): void
    {
        // throw if something is missing
    }

    public function applyDefaultConfiguration(): void
    {
        SettingsFactory::updater(PrestaShopConfigurationStorage::create())
            ->persistFromArrayGlobal(Settings::class, $this->defaults['configuration']);

        $this->getLogger()->info('Default configuration applied');
    }
}
```

`$this->defaults` is the parsed `install/defaults.yml`, made available to the installer
automatically. `$this->defaults['configuration']` is the array shown above.

> **Why `persistFromArrayGlobal` and not hard-coded PHP defaults?** The YAML stays readable, lives
> next to the module, and is the single source of truth for both install seeding and documentation.
> It also denormalizes straight into the full graph — polymorphic entries included.

### Global vs contextual seeding (multistore)

There are two ways to seed, and **the choice is the module's** — pick the one that matches how your
module is meant to be used:

| Method | Where the defaults are written | Use when |
|---|---|---|
| **`persistFromArrayGlobal()`** *(recommended default)* | always the **all-shops (global)** level | you want every shop — including shops added later — to inherit a baseline. This is the safe default. |
| `persistFromArray()` | the **current install context** (all-shops, group, or the single shop the merchant installs on) | you want the defaults to follow the merchant's install scope: a deliberate single-shop install seeds only that shop. |

Why this matters: in multistore, `persistFromArray()` follows the shop context of the install (see
[Loading settings](v4-Loading-settings)). If a merchant installs the module on a single shop, it
seeds only that shop — which is correct if that is the intent, but leaves the other shops without the
YAML defaults (they fall back to the DTO's PHP property defaults on load). `persistFromArrayGlobal()`
sidesteps this by always writing the global level, which every shop reads as a fallback.

> In a **mono-shop** (non-multistore) install the two behave identically — PrestaShop stores config
> at the global level regardless. The distinction only appears in multistore.

## Re-running defaults

`applyDefaultConfiguration()` only runs on a genuine install. PrestaShop keeps the module row after
an uninstall, so a plain reinstall may report success **without** re-running `install()`. On a dev
box, force a true first install by removing the leftover `module` row (and any orphan
`ROLE_MOD_MODULE_*` rows) before reinstalling.

## Next

[Back-office configuration page](v4-Configuration-page)
