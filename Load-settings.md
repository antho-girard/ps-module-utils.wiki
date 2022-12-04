Create a `SettingsLoader` class that extends `AbstractSettingsLoader`. You'll need to implement the `deserialize()` method.
First, retrieve the content of the settings, then deserialize using the Symfony component `Serializer`.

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