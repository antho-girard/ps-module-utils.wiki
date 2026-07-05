# v4 — Setup

This page sets up an empty module so the rest of the documentation can build on it.

## 1. Install the library

From your module directory:

```bash
composer require anthogirard/ps-module-utils:^4.0@beta
```

Make sure the module autoloads its own `vendor/` and does **not** bundle Symfony (the PrestaShop
core provides it — bundling it breaks the container):

```json
{
  "require": {
    "anthogirard/ps-module-utils": "^4.0@beta"
  },
  "minimum-stability": "beta",
  "prefer-stable": true
}
```

## 2. Main module class

Use the `TraitModuleExtended` trait — it wires install/uninstall to the library's installer and adds
a few helpers.

```php
<?php

if (!defined('_PS_VERSION_')) {
    exit;
}

require_once __DIR__ . '/vendor/autoload.php';

use YourVendor\YourModule\Install\Installer;
use YourVendor\YourModule\Logger\LoggerFactory;

class YourModule extends Module
{
    use \AG\PSModuleUtils\Module\TraitModuleExtended;

    public function __construct($name = null, ?Context $context = null)
    {
        $this->name = 'yourmodule';
        $this->author = 'Your name';
        $this->version = '1.0.0';
        $this->ps_versions_compliancy = ['min' => '9.0', 'max' => '9.99'];

        parent::__construct($name, $context);

        $this->bootstrap = true;
        $this->displayName = $this->trans('Your module', [], 'Modules.Yourmodule.Admin');
        $this->description = $this->trans('What it does.', [], 'Modules.Yourmodule.Admin');
    }

    public function install(): bool
    {
        return $this->installModule(new Installer($this, new LoggerFactory($this->name)));
    }

    public function uninstall(): bool
    {
        return $this->uninstallModule(new Installer($this, new LoggerFactory($this->name)));
    }
}
```

`Installer` and `LoggerFactory` are your own classes — see [Installer](v4-Installer) and
[Logging](v4-Logging). You can start with a minimal `Installer` and grow it.

## 3. Service wiring

The library ships a ready-to-import service file. A PrestaShop 9 module's service entry point
**must** be `config/services.yml` (the core loads that filename), but a YAML file can import a PHP
one — so import the library's `config/services.php` from there:

```yaml
# config/services.yml
imports:
  - { resource: '../vendor/anthogirard/ps-module-utils/config/services.php' }

services:
  _defaults:
    autowire: true
    autoconfigure: true      # REQUIRED for admin controllers (service subscribers)
    public: false

  # Your back-office controller(s), forms, etc. go here.
  YourVendor\YourModule\Controller\Admin\ConfigurationController:
    public: true
```

This makes `SettingsLoader` and `SettingsUpdater` available for constructor injection in modern
admin controllers. Out-of-kernel contexts (install, CLI, upgrade scripts) don't use this file — they
build the services through `SettingsFactory` instead (see [Loading settings](v4-Loading-settings)).

> **Why not a top-level `config/services.php`?** On PrestaShop 9.0.x the module service loader only
> looks for `config/services.yml` by name. A standalone `services.php` would be ignored. Importing it
> from `services.yml` is the supported path.

## Next

[Defining settings](v4-Defining-settings)
