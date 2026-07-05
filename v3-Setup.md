# v2 & v3 — Setup

> Classic API — see [v4 Setup](v4-Setup) for new PrestaShop 9 modules.

_We assume you are at the root of a PrestaShop project._

## Initial steps

1. Create a directory in `modules` named after your module, and `cd` into it.
2. Install the package with Composer, matching your PrestaShop version:
   - PrestaShop 9: `composer require anthogirard/ps-module-utils:^3.0`
   - PrestaShop 8: `composer require anthogirard/ps-module-utils:^2.0`
3. Create the module's main PHP file (matching the directory name).

## Composer

In `modules/yourmodule/composer.json`, disable the prepend-autoloader so the module loads its own
`vendor/` correctly:

```json
{
  "require": {
    "anthogirard/ps-module-utils": "^3.0"
  },
  "config": {
    "prepend-autoloader": false
  }
}
```

## Main class of the module

Use the `TraitModuleExtended` trait (see [Module extended](v3-Module-extended)):

```php
<?php

if (!defined('_PS_VERSION_')) {
    exit;
}

require_once __DIR__ . '/vendor/autoload.php';

class Demo extends Module
{
    use \AG\PSModuleUtils\Module\TraitModuleExtended;

    public function __construct($name = null, Context $context = null)
    {
        $this->name = 'demo';
        $this->author = 'your_name';
        $this->version = '1.0.0';
        $this->tab = 'administration';
        $this->ps_versions_compliancy = ['min' => '9.0', 'max' => '9.3'];

        parent::__construct($name, $context);

        $this->bootstrap = true;
        $this->displayName = $this->l('Demo');
        $this->description = $this->l('Demo module for PS Module Utils library');
    }

    public function install(): bool
    {
        /** @var \DemoModuleUtils\Install\Installer $installer */
        $installer = $this->getService('demo.installer');

        return $this->installModule($installer);
    }
}
```

The `Installer` is resolved from the service container via `getService()` — see
[Services configuration](v3-Services-configuration) and [Installer](v3-Installer).

## First installation

Install the module to confirm the skeleton is correct before adding settings.

## Next

[Module extended](v3-Module-extended)
