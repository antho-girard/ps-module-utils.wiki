# v3 — Module extended

The library's core is the trait `AG\PSModuleUtils\Module\TraitModuleExtended`. Add it to your
module's main class to gain install/uninstall orchestration, a configuration-page redirect, and
service-container access.

```php
class Demo extends Module
{
    use \AG\PSModuleUtils\Module\TraitModuleExtended;
}
```

## What the trait provides

```php
// Run the full install/uninstall flow of an Installer (see the Installer page).
public function installModule(AbstractInstaller $installer): bool
public function uninstallModule(AbstractInstaller $installer): bool

// Redirect the legacy "Configure" button to a modern (Symfony) controller.
public function displayConfigurationPage(string $controllerName): void

// Clear the Symfony cache (e.g. after registering services/routes at install).
public function removeSymfonyCache(?string $env = null): void

// Fetch a service from the module's service container.
public function getService(string $serviceName): ?object
```

## Service access

`getService()` is the entry point to the [service container](v3-Services-configuration). It is how
you obtain your installer, settings, loaders and updaters throughout the module:

```php
$installer = $this->getService('demo.installer');
$settings  = $this->getService('demo.settings');          // a loaded Settings object
$updater   = $this->getService('demo.settings.account.updater');
```

## Next

[Services configuration](v3-Services-configuration)
