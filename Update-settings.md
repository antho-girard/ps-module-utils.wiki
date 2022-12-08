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

The same goes with Validator & OptionsResolver classes:

```php
class AccountValidationData extends AbstractValidationData
{
    /**
     * @param mixed[] $array
     * @return mixed[]
     */
    public function getValidationData($array)
    {
        $constraints = [];
        $arrayToValidate = array_intersect_key($array, $constraints);
        $validationConstraints = array_intersect_key($constraints, $array);

        return ['array' => $arrayToValidate, 'constraints' => $validationConstraints];
    }
}
```

```php
class AccountOptionsResolver extends AbstractSettingsResolver
{
    /**
     * @param mixed[] $parameters
     * @return array|mixed|mixed[]
     */
    public function resolve($parameters)
    {
        return $this->resolver->resolve($parameters);
    }

    /**
     * @param OptionsResolver $resolver
     * @return mixed|void
     */
    public function configureOptions(OptionsResolver $resolver)
    {
        $resolver
            ->setDefined([
                'someField',
                'someOtherField',
            ]);
    }
}
```

## Services

```yml
  your_module.settings.account.validation:
    class: 'Your\Namespace\AccountValidationData'
    public: true
    arguments:
      - '@your_module.module'

  your_module.settings.account.resolver:
    class: 'Your\Namespace\AccountOptionsResolver'
    public: true

  your_module.settings.account.updater:
    class: 'Your\Namespace\AccountUpdater'
    public: true
    arguments:
      - '@=service("your_module.settings.serializer").getSerializer()'
      - '@your_module.settings.account.resolver'
      - '@your_module.settings'
      - '@your_module.settings.account.validation'
      - '@your_module.module'

```