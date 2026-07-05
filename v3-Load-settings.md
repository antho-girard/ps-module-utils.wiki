# v3 — Load settings

Loading in v3 is done by your own `SettingsSerializer` and `SettingsLoader`, wired as services.

## Serializer

Create a `SettingsSerializer` extending `AbstractSettingsSerializer` and configure a Symfony
`Serializer`. A `PhpDocExtractor` lets the `ObjectNormalizer` read your `@var` blocks; an
`ArrayDenormalizer` handles `@var Type[]` collections.

```php
<?php

namespace DemoModuleUtils\Settings\Serializer;

use AG\PSModuleUtils\Settings\Serializer\AbstractSettingsSerializer;
use Symfony\Component\PropertyInfo\Extractor\PhpDocExtractor;
use Symfony\Component\Serializer\Normalizer\ArrayDenormalizer;
use Symfony\Component\Serializer\Normalizer\ObjectNormalizer;
use Symfony\Component\Serializer\Serializer;

class SettingsSerializer extends AbstractSettingsSerializer
{
    public function __construct()
    {
        $objectNormalizer = new ObjectNormalizer(null, null, null, new PhpDocExtractor());

        $this->serializer = new Serializer(
            [$objectNormalizer, new ArrayDenormalizer()],
            [new SettingsJsonEncoder()]
        );
    }
}
```

## Loader

Create a `SettingsLoader` extending `AbstractSettingsLoader` and implement `deserialize()`: read each
config key, deserialize it, and assemble the `Settings` object. Because you control this method, you
can store configuration wherever and in whatever format you want.

```php
<?php

namespace DemoModuleUtils\Settings;

use AG\PSModuleUtils\Settings\AbstractSettings;
use AG\PSModuleUtils\Settings\AbstractSettingsLoader;

class SettingsLoader extends AbstractSettingsLoader
{
    protected function deserialize(): AbstractSettings
    {
        $settings = new Settings();

        $jsonAccount = \Configuration::get('CONFIG_KEY_ACCOUNT', null, $this->idShopGroup, $this->idShop) ?: '[]';
        $jsonAdvanced = \Configuration::get('CONFIG_KEY_ADVANCED', null, $this->idShopGroup, $this->idShop) ?: '[]';

        /** @var Account $account */
        $account = $this->serializer->deserialize($jsonAccount, Account::class, 'json');
        /** @var Advanced $advanced */
        $advanced = $this->serializer->deserialize($jsonAdvanced, Advanced::class, 'json');

        $settings->account = $account;
        $settings->advanced = $advanced;

        return $settings->postLoading();
    }
}
```

## Services

```yaml
  demo.settings.serializer:
    class: 'DemoModuleUtils\Settings\Serializer\SettingsSerializer'
    public: true

  demo.settings.loader:
    class: 'DemoModuleUtils\Settings\SettingsLoader'
    public: true
    arguments:
      - '@=service("demo.settings.serializer").getSerializer()'

  # A ready-to-use, loaded Settings object (factory calls load()).
  demo.settings:
    class: 'DemoModuleUtils\Settings\Settings'
    public: true
    shared: false
    factory: ['@demo.settings.loader', 'load']
```

## Loading in the module

```php
// The loaded Settings object:
$settings = $this->getService('demo.settings');

// For a specific context (another shop), use the loader:
$loader = $this->getService('demo.settings.loader');
$settings = $loader->withContext($idShop, $idShopGroup);
```

`setContext()` / `withContext()` let you (re)load for a given shop or shop group.

## Next

[Update settings](v3-Update-settings)
