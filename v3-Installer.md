# v3 — Installer

Your `Installer` extends `AbstractInstaller`. `installModule()` (from the trait) calls
`runInstall()`, which runs the steps in order and logs each. You implement the two abstract methods
and override the steps you need.

## Install flow

`runInstall()` calls: `checkTechnicalRequirements()` → `installTabs()` → `registerHooks()` →
`installDb()` → `installOrderStates()` → `installCarriers()` → `applyDefaultConfiguration()`.

`checkTechnicalRequirements()` and `applyDefaultConfiguration()` are **abstract**.

## Example (from the demo)

The installer is built by the service container, so its dependencies (logger factory, managers,
updaters) are injected:

```php
<?php

namespace DemoModuleUtils\Install;

use AG\PSModuleUtils\Installer\AbstractInstaller;
use AG\PSModuleUtils\Installer\CarrierManager;
use AG\PSModuleUtils\Installer\OrderStateManager;
use AG\PSModuleUtils\Installer\TabManager;
use AG\PSModuleUtils\Logger\AbstractLoggerFactory;
use AG\PSModuleUtils\Tools;
use DemoModuleUtils\Settings\Updater\AccountSettingsUpdater;
use DemoModuleUtils\Settings\Updater\AdvancedSettingsUpdater;

class Installer extends AbstractInstaller
{
    public function __construct(
        \Demo $module,
        AbstractLoggerFactory $loggerFactory,
        TabManager $tabManager,
        OrderStateManager $orderStateManager,
        CarrierManager $carrierManager,
        private AccountSettingsUpdater $accountSettingsUpdater,
        private AdvancedSettingsUpdater $advancedSettingsUpdater
    ) {
        parent::__construct($module, $loggerFactory);
        $this->tabManager = $tabManager;
        $this->orderStateManager = $orderStateManager;
        $this->carrierManager = $carrierManager;
    }

    public function checkTechnicalRequirements(): void
    {
        if (!extension_loaded('curl')) {
            throw new \Exception(
                $this->module->l('You need to enable the cURL extension to use this module.', 'Installer')
            );
        }
    }

    public function applyDefaultConfiguration(): void
    {
        // Seed each sub-object from install/defaults.yml via its updater.
        $this->accountSettingsUpdater->update($this->defaults['configuration']['account']);
        $this->advancedSettingsUpdater->update($this->defaults['configuration']['advanced']);
        \Configuration::updateGlobalValue('DEMO_HASH_KEY', Tools::generateRandomString(32));
    }

    public function installOrderStates(): void
    {
        $this->orderStateManager->setLogger($this->getLogger());
        $this->orderStateManager->installOrderStates($this->defaults['orderStatuses'], $this->module->name);
    }

    public function installCarriers(): void
    {
        $this->carrierManager->setLogger($this->getLogger());
        $this->carrierManager->installCarriers($this->defaults['carriers'], $this->module->name);
    }
}
```

## Declarative data (`install/defaults.yml`)

`$this->defaults` is the parsed `install/defaults.yml`. Structure it to match what each step reads —
here `configuration`, `orderStatuses` and `carriers`:

```yaml
configuration:
  account:
    login: ''
    password: ''
  advanced:
    # ...
orderStatuses:
  - configKey: 'DEMO_OS_AWAITING'
    # names, logo, ObjectModel fields — see Order statuses
carriers:
  - configKey: 'DEMO_CARRIER_ID'
    # name, delays, ObjectModel fields — see Carriers
```

See [Carriers](v3-Carriers) and [Order statuses](v3-Order-statuses) for the manager APIs.

> Carrier **groups, zones and price/weight ranges** are the module's responsibility. The demo, for
> example, attaches groups by inserting into `carrier_group` after creation.

## Next

[Carriers](v3-Carriers) · [Order statuses](v3-Order-statuses)
