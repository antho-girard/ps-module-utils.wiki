# v4 — Installer

`TraitModuleExtended` delegates install/uninstall to your `Installer`, which extends
`AbstractInstaller`. The base class orchestrates the steps; you override only what you need.

## Install flow

`runInstall()` runs these steps in order (each logs to the module logger):

1. `checkTechnicalRequirements()` — **abstract**, you implement it
2. `installTabs()` — back-office menus/permissions
3. `registerHooks()` — from `defaults.yml` → `hooks`
4. `installDb()` — runs `install/install.sql` if present
5. `applyDefaultConfiguration()` — **abstract**, you implement it (see [Default values](v4-Default-values))

`installCarriers()` and `installOrderStates()` are also available; call them from the step that
suits your module (typically from `runInstall` via an override, or from `applyDefaultConfiguration`).

Two methods are abstract and therefore required; everything else has a sensible default you can
override.

## A minimal installer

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
        if (!extension_loaded('curl')) {
            throw new \Exception('The cURL extension is required.');
        }
    }

    public function applyDefaultConfiguration(): void
    {
        // Global seeding: the defaults become the fallback for every shop. See Default values for
        // the global-vs-contextual trade-off.
        SettingsFactory::updater(PrestaShopConfigurationStorage::create())
            ->persistFromArrayGlobal(Settings::class, $this->defaults['configuration']);

        $this->getLogger()->info('Default configuration applied');
    }
}
```

`$this->module`, `$this->getLogger()` and `$this->defaults` (parsed `install/defaults.yml`) are
provided by the base class.

## Tabs (menus + permissions)

Declare tabs in `defaults.yml` under `menus`, then create them with the library `TabManager`. An
**invisible** tab is enough to register a controller in the permission system so `#[AdminSecurity]`
grants access to a Symfony-route configuration page.

```yaml
# install/defaults.yml
menus:
  - className: 'AdminYourModuleConfiguration'   # = route _legacy_controller + #[AdminSecurity] target
    routeName: 'admin_yourmodule_configuration'
    parentClassName: 'IMPROVE'                   # parent tab class (resolved to its id)
    visible: false                               # invisible: permissions only
    wording: 'Your module'                       # menu label (translation key)
    wordingDomain: 'Modules.Yourmodule.Admin'
    names:                                       # legacy per-language names
      en: 'Your module'
      fr: 'Votre module'
```

```php
use AG\PSModuleUtils\Installer\TabManager;

public function installTabs(): void
{
    $tabManager = TabManager::create();
    $tabManager->setLogger($this->getLogger());
    $tabManager->installTabs($this->defaults['menus'], $this->module->name);
}
```

`installTabs()` is **resilient**: a tab that fails to create is logged and skipped, the others still
install. `create()` is a static factory that wires the real PrestaShop gateway; the manager itself is
framework-agnostic (and unit-tested).

> `className` must equal the route's `_legacy_controller` and the `#[AdminSecurity]` target — that is
> the link between the tab, the permission slug, and the controller.

## Carriers

Declare carrier data as an array (any `Carrier` ObjectModel field is accepted, plus `configKey` and
per-language `delays`), then create them with `CarrierManager`:

```php
use AG\PSModuleUtils\Installer\CarrierManager;

public function installCarriers(): void
{
    $manager = CarrierManager::create();
    $manager->setLogger($this->getLogger());

    $manager->installCarriers([
        [
            'configKey' => 'YOURMODULE_CARRIER_ID',   // stored (global) so you can find the carrier later
            'name' => 'Your carrier',
            'active' => true,
            'is_free' => false,
            'shipping_handling' => false,
            'range_behavior' => 0,
            'shipping_external' => true,
            'need_range' => true,
            'delays' => ['en' => '2-3 days', 'fr' => '2 à 3 jours'],
        ],
    ], $this->module->name);
}
```

Creation is idempotent (skipped if the `configKey` already points to a live carrier) and resilient.
A logo at `views/img/carrier_icon_17.png` is copied automatically. **Groups, zones and price/weight
ranges remain your module's responsibility** — a bare carrier has no rate and won't show at
checkout.

## Order states

Same pattern with `OrderStateManager` — `configKey`, per-language `names`, an optional `logo`, and
any `OrderState` ObjectModel field:

```php
use AG\PSModuleUtils\Installer\OrderStateManager;

public function installOrderStates(): void
{
    $manager = OrderStateManager::create();
    $manager->setLogger($this->getLogger());

    $manager->installOrderStates([
        [
            'configKey' => 'YOURMODULE_OS_AWAITING',
            'names' => ['en' => 'Awaiting payment', 'fr' => 'En attente de paiement'],
            'logo' => 'awaiting.gif',       // in the module's img directory (optional)
            'color' => '#4169E1',
            'logable' => false,
            'paid' => false,
            'invoice' => false,
            'send_email' => false,
        ],
    ], $this->module->name);
}
```

## Uninstall

`runUninstall()` mirrors install. To remove a tab, call `uninstallTab()`:

```php
TabManager::create()->uninstallTab('AdminYourModuleConfiguration');
```

## Next

[Logging](v4-Logging) · [Money](v4-Money)
