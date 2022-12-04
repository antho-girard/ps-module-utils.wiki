## Serializer

Create a `SettingsSerializer` that extends `AbstractSettingsSerializer` and configure the `Serializer`:

```php
    /**
     * SettingsSerializer constructor.
     */
    public function __construct()
    {
        /**
         * Feel free to create customs Normalizer, Denormalizer, Encoder & Decoder
         * The Symfony documentation will help you do that
         */
        $this->serializer = new Serializer();
    }
```

## Loader

Create a `SettingsLoader` class that extends `AbstractSettingsLoader`. You'll need to implement the `deserialize()` method.
First, retrieve the content of the settings, then deserialize using the Symfony component `Serializer` (see the next chapter below).

Using this component allows you to store configuration where you want & in the format you want.

Example with a `json` configuration:

```php
    /**
     * @return Settings
     */
    protected function deserialize()
    {
        $jsonAccountSettings = \Configuration::get('YOUR_MODULE_ACCOUNT_SETTINGS', null, $this->idShopGroup, $this->idShop) ? : '[]';
        $jsonOtherSettings = \Configuration::get('YOUR_MODULE_OTHER_SETTINGS', null, $this->idShopGroup, $this->idShop) ? : '[]';

        /** @var AccountSettings $accountSettings */
        $accountSettings = $this->serializer->deserialize($jsonAccountSettings, AccountSettings::class, 'json');
        /** @var OtherSettings $otherSettings */
        $otherSettings = $this->serializer->deserialize($jsonOtherSettings, OtherSettings::class, 'json');

        $settings = new Settings();
        $settings->accountSettings = $accountSettings;
        $settings->otherSettings = $otherSettings;

        return $settings;
    }
```

## Services

Now that the classes are created, you need to create the services:

```yml
  your_module.settings.serializer:
    class: 'Your\Namespace\SettingsSerializer'
    public: true

  your_module.settings.loader:
    class: 'Your\Namespace\SettingsLoader'
    public: true
    arguments:
      - '@=service("your_module.settings.serializer").getSerializer()'

  your_module.settings:
    class: 'Your\Namespace\SettingsLoader'
    public: true
    shared: false
    arguments:
      - '@=service("your_module.settings.serializer").getSerializer()'
    factory: ['@your_module.settings.loader', 'load']
```

## Load the settings in the module

To load the settings, just get the associated service:

```php
$settings = $this->module->getService('your_module.settings');
```

In case you want to load the settings in a specific context (different shop for example), use the `SettingsLoader` service:

```php
$settings = $settingsLoader->withContext($idShop, $idShopGroup);
```