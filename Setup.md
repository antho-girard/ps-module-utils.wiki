## Initial steps

_We assume that you are at the root of a PrestaShop project_

1. Create a directory in `modules` with the name of your module, and `cd` to this directory
2. Using composer, install the package `composer require anthogirard/ps-module-utils`
3. Create the main PHP file of the module (that should match the one of the current directory)

## Composer

File `modules/yourmodule/composer.json`

Edit & complete your `composer.json` file. Do not forget to disable the `prepend-autoloader`:

```json
  "config": {
    "prepend-autoloader": false,
    "platform": {
      "php": "5.6"
    }
  },
```

## Main class of the module

File `modules/yourmodule/yourmodule.php`

Make the class extend one of these, depending on the type of module you're developing:

- `AG\PSModuleUtils\Module\ModuleExtended`
- `AG\PSModuleUtils\Module\CarrierModuleExtended`
- `AG\PSModuleUtils\Module\PaymentModuleExtended`

```php
use AG\PSModuleUtils\Module\ModuleExtended;

require_once __DIR__.'/vendor/autoload.php';

if (!defined('_PS_VERSION_')) {
    exit;
}

class YourModule extends ModuleExtended
{
}
```

Add the basic lines in the  `__construct` method:

```php
$this->name = 'yourmodule';
$this->author = 'Your name';
$this->version = '1.0.0';
$this->tab = 'tab_of_your_choice';
parent::__construct();
$this->bootstrap = true;
$this->displayName = $this->l('Your module name');
$this->description = $this->l('Your module description');
```

## First installation

To make sure everything you've done up until now is good, go & try to install the module.

## Next step

[[Adding logs]]
 