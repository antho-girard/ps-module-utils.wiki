## Classes

Create as many classes as you have sub-objects in your `Settings` class. They need to extend `AbstractSettingsUpdater` and implement three methods.

```php
    protected function denormalize($array)
    {
        $this->serializer->denormalize($array, SubClass::class, null, ['object_to_populate' => $this->settings->subObject]);
    }

    protected function serialize()
    {
        $this->json = $this->serializer->serialize($this->settings->subObject, 'json');
    }

    protected function save($idShop = null, $idShopGroup = null)
    {
        \Configuration::updateValue('YOUR_MODULE_CONFG_KEY', $this->json, false, $idShopGroup, $idShop);
    }
```

## Services

