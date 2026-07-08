# v4 — Loading settings

Loading reads the `#[ConfigKey]` values from `ps_configuration`, deserializes each into its typed
sub-object, and returns the fully-built root object. There are two ways to obtain a `SettingsLoader`,
depending on where you are.

## In the back office (dependency injection)

Once the library's `config/services.php` is imported (see [Setup](v4-Setup)), `SettingsLoader` is
autowirable. Inject it into a controller and call `load()`:

```php
<?php

namespace YourVendor\YourModule\Controller\Admin;

use AG\PSModuleUtils\Settings\SettingsLoader;
use PrestaShopBundle\Controller\Admin\PrestaShopAdminController;
use PrestaShopBundle\Security\Attribute\AdminSecurity;
use Symfony\Component\HttpFoundation\Response;
use YourVendor\YourModule\Settings\Settings;

class DashboardController extends PrestaShopAdminController
{
    public function __construct(private readonly SettingsLoader $loader)
    {
    }

    #[AdminSecurity("is_granted('read', request.get('_legacy_controller'))")]
    public function indexAction(): Response
    {
        $settings = $this->loader->load(Settings::class);

        // Fully typed — your IDE knows the shape.
        $mode = $settings->account->mode;
        $zones = $settings->delivery->zones;          // ShippingZone[]
        $methods = $settings->payment->methods;        // AbstractPaymentMethod[] (Card/Wallet)

        return $this->render('@Modules/yourmodule/views/templates/admin/dashboard.html.twig', [
            'mode' => $mode,
            'zoneCount' => count($zones),
        ]);
    }
}
```

## Outside the kernel (install, CLI, upgrade, front controller)

There is no container to autowire from, so build the loader with the factory. The storage adapter's
`create()` instantiates PrestaShop's `Adapter\Configuration` directly, so it works without a
container:

```php
use AG\PSModuleUtils\Settings\SettingsFactory;
use AG\PSModuleUtils\Settings\Storage\PrestaShopConfigurationStorage;
use YourVendor\YourModule\Settings\Settings;

$loader = SettingsFactory::loader(PrestaShopConfigurationStorage::create());

$settings = $loader->load(Settings::class);
```

## Multistore: context and fallback

Called without a shop id, `load()` follows the **current shop context** (mono-shop, group or
all-shops), mirroring PrestaShop's native configuration. So in a shop context it reads that shop's
values — and PrestaShop resolves each key with a **fallback chain**: shop → shop group → global. A
shop that has no per-shop override transparently reads the global (install-seeded) value.

That fallback is exactly why install defaults are seeded globally (see
[Default values](v4-Default-values)): they become the baseline every shop inherits until it defines
its own override.

## Loading for a specific shop / shop group

`load()` also accepts an explicit shop and shop-group id, to read a given shop regardless of the
current context:

```php
public function load(string $settingsClass, ?int $idShop = null, ?int $idShopGroup = null): AbstractSettings
```

```php
$settingsForShop2 = $loader->load(Settings::class, idShop: 2);
```

## What you get back

- Every `#[ConfigKey]` property is deserialized into its declared type.
- Arrays of objects are rebuilt element by element; polymorphic collections get their concrete
  classes (from the discriminator).
- Missing keys (no per-shop value, no group value, no global value — e.g. a brand-new install) fall
  back to the defaults declared on the classes (the DTO's PHP property defaults).
- `postLoading()` is invoked on the root object before it is returned.

## Turning settings back into an array

`normalize()` produces the plain array representation (handy for templates, APIs, or debugging):

```php
$data = $loader->normalize($settings);
// ['account' => ['apiKey' => '...', 'mode' => 'test', 'debug' => false], 'delivery' => [...], ...]
```

## Next

[Updating settings](v4-Updating-settings)
