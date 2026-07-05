# v3 — Update settings

Create one **updater** per sub-object, extending `AbstractSettingsUpdater`. Each implements three
protected methods — `denormalize()`, `serialize()`, `save()` — and inherits `update()`,
`updateObject()`, `validate()` and `getViolations()`.

## Updater

```php
<?php

namespace DemoModuleUtils\Settings\Updater;

use AG\PSModuleUtils\Settings\AbstractSettingsUpdater;
use DemoModuleUtils\Settings\Account;
use DemoModuleUtils\Settings\Settings;

/**
 * @property Settings $settings
 */
class AccountSettingsUpdater extends AbstractSettingsUpdater
{
    protected function denormalize(array $array): void
    {
        $this->serializer->denormalize(
            $array,
            Account::class,
            null,
            ['object_to_populate' => $this->settings->account]
        );
    }

    protected function serialize(): void
    {
        $this->json = $this->serializer->serialize($this->settings->account, 'json');
    }

    protected function save(int $idShop = null, int $idShopGroup = null): void
    {
        \Configuration::updateValue('CONFIG_KEY_ACCOUNT', $this->json, false, $idShopGroup, $idShop);
    }
}
```

Calling `$updater->update($array)` runs validation, denormalizes the input onto the current sub-object,
serializes and saves. `updateObject()` does the same starting from an object.

## OptionsResolver

An `OptionsResolver` (extending `AbstractSettingsResolver`) whitelists and normalizes the incoming
fields before they reach the updater:

```php
<?php

namespace DemoModuleUtils\Settings\OptionsResolver;

use AG\PSModuleUtils\Settings\OptionsResolver\AbstractSettingsResolver;
use Symfony\Component\OptionsResolver\Options;
use Symfony\Component\OptionsResolver\OptionsResolver;

class AccountSettingsOptionsResolver extends AbstractSettingsResolver
{
    public function resolve(array $parameters): array
    {
        return $this->resolver->resolve($parameters);
    }

    public function configureOptions(OptionsResolver $resolver): void
    {
        $resolver
            ->setDefined(['login', 'password'])
            ->setNormalizer('login', fn (Options $o, $value) => trim($value))
            ->setNormalizer('password', fn (Options $o, $value) => trim($value));
    }
}
```

## Validation data

A `ValidationData` class (extending `AbstractValidationData`) declares the constraints to run against
the incoming array:

```php
<?php

namespace DemoModuleUtils\Settings\Validation;

use AG\PSModuleUtils\Settings\Validation\AbstractValidationData;

class AccountSettingsValidation extends AbstractValidationData
{
    public function getValidationData($array): array
    {
        $constraints = [
            // 'login' => new \Symfony\Component\Validator\Constraints\NotBlank(),
        ];

        return [
            'array' => array_intersect_key($array, $constraints),
            'constraints' => array_intersect_key($constraints, $array),
        ];
    }
}
```

Violations gathered during `update()` are available via `getViolations()` (a Symfony
`ConstraintViolationListInterface`), and failures are surfaced as an
`AG\PSModuleUtils\Exception\ExceptionList` — see [Configuration page](v3-Configuration-page).

## Services

```yaml
  demo.settings.account.validation:
    class: 'DemoModuleUtils\Settings\Validation\AccountSettingsValidation'
    public: true
    arguments:
      - '@demo.module'

  demo.settings.account.resolver:
    class: 'DemoModuleUtils\Settings\OptionsResolver\AccountSettingsOptionsResolver'
    public: true

  demo.settings.account.updater:
    class: 'DemoModuleUtils\Settings\Updater\AccountSettingsUpdater'
    public: true
    arguments:
      - '@=service("demo.settings.serializer").getSerializer()'
      - '@demo.settings.account.resolver'
      - '@demo.settings'
      - '@demo.settings.account.validation'
      - '@demo.module'
```

## Next

[Configuration page](v3-Configuration-page)
