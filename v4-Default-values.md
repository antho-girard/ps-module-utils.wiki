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
the `configuration` array to `persistFromArray()`. Defaults are often intentionally incomplete (e.g.
a blank API key), so use the **non-validating** `persistFromArray()` — not `saveFromArray()`:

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
            ->persistFromArray(Settings::class, $this->defaults['configuration']);

        $this->getLogger()->info('Default configuration applied');
    }
}
```

`$this->defaults` is the parsed `install/defaults.yml`, made available to the installer
automatically. `$this->defaults['configuration']` is the array shown above.

> **Why `persistFromArray` and not hard-coded PHP defaults?** The YAML stays readable, lives next to
> the module, and is the single source of truth for both install seeding and documentation. It also
> denormalizes straight into the full graph — polymorphic entries included.

## Re-running defaults

`applyDefaultConfiguration()` only runs on a genuine install. PrestaShop keeps the module row after
an uninstall, so a plain reinstall may report success **without** re-running `install()`. On a dev
box, force a true first install by removing the leftover `module` row (and any orphan
`ROLE_MOD_MODULE_*` rows) before reinstalling.

## Next

[Back-office configuration page](v4-Configuration-page)
