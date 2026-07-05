# v4 — Defining settings

Configuration is described as plain PHP classes. No base class is required for the sub-objects; only
the **root** settings class extends `AbstractSettings`, and its properties are bound to
`ps_configuration` keys with the `#[ConfigKey]` attribute.

## The root settings class

Each `#[ConfigKey]` property maps to one configuration key. The value stored under that key is the
JSON serialization of the property. `#[Assert\Valid]` cascades validation into the sub-object.

```php
<?php

namespace YourVendor\YourModule\Settings;

use AG\PSModuleUtils\Settings\AbstractSettings;
use AG\PSModuleUtils\Settings\Attribute\ConfigKey;
use Symfony\Component\Validator\Constraints as Assert;

class Settings extends AbstractSettings
{
    #[ConfigKey('YOURMODULE_ACCOUNT')]
    #[Assert\Valid]
    public AccountSettings $account;

    #[ConfigKey('YOURMODULE_DELIVERY')]
    #[Assert\Valid]
    public DeliverySettings $delivery;

    #[ConfigKey('YOURMODULE_PAYMENT')]
    #[Assert\Valid]
    public PaymentSettings $payment;

    public function __construct()
    {
        // Initialise sub-objects so a brand-new install has a complete graph.
        $this->account = new AccountSettings();
        $this->delivery = new DeliverySettings();
        $this->payment = new PaymentSettings();
    }
}
```

> **Property names are the JSON keys.** Keep them stable: stored data stays readable across releases
> as long as names map 1:1 (reading tolerates reordering, missing and unknown keys).

The library supports three shapes of sub-object. All three are shown below.

## Shape 1 — a flat sub-object

Typed scalars, with validation constraints. Constraint messages are translation keys, so the
back-office form can display them translated.

```php
<?php

namespace YourVendor\YourModule\Settings;

use Symfony\Component\Validator\Constraints as Assert;

class AccountSettings
{
    #[Assert\NotBlank(message: 'YOURMODULE.error.account.api_key_required')]
    public string $apiKey = '';

    #[Assert\Choice(choices: ['live', 'test'], message: 'YOURMODULE.error.account.mode_invalid')]
    public string $mode = 'test';

    public bool $debug = false;
}
```

## Shape 2 — an array of objects

A sub-object holding a homogeneous collection. The `@var ShippingZone[]` docblock is what lets the
serializer type each element; `#[Assert\Valid]` cascades validation into every item.

```php
class DeliverySettings
{
    /** @var ShippingZone[] */
    #[Assert\Valid]
    public array $zones = [];
}

class ShippingZone
{
    #[Assert\NotBlank(message: 'YOURMODULE.error.zone.name_required')]
    public string $name = '';

    #[Assert\PositiveOrZero(message: 'YOURMODULE.error.zone.cost_invalid')]
    public float $cost = 0.0;

    /** @var string[] */
    public array $countries = [];
}
```

> The `@var Type[]` docblocks are **required** for arrays of objects — that is how the serializer
> knows what class to build for each element. (`phpdocumentor/reflection-docblock`, a library
> dependency, reads them.)

## Shape 3 — a polymorphic collection

Elements are different concrete classes sharing a common base. Symfony's `#[DiscriminatorMap]` maps a
`type` value stored in JSON to the concrete class to instantiate on load, and writes it back on save.

```php
use Symfony\Component\Serializer\Attribute\DiscriminatorMap;
use Symfony\Component\Validator\Constraints as Assert;

class PaymentSettings
{
    /** @var AbstractPaymentMethod[] */
    #[Assert\Valid]
    public array $methods = [];
}

#[DiscriminatorMap(typeProperty: 'type', mapping: [
    'card' => CardPaymentMethod::class,
    'wallet' => WalletPaymentMethod::class,
])]
abstract class AbstractPaymentMethod
{
    #[Assert\NotBlank(message: 'YOURMODULE.error.payment.label_required')]
    public string $label = '';

    public bool $enabled = true;
}

class CardPaymentMethod extends AbstractPaymentMethod
{
    public bool $threeDSecure = true;

    /** @var string[] */
    public array $acceptedNetworks = [];
}

class WalletPaymentMethod extends AbstractPaymentMethod
{
    #[Assert\NotBlank(message: 'YOURMODULE.error.payment.provider_required')]
    public string $provider = '';
}
```

Stored as JSON, one method looks like `{"type":"card","label":"Credit card","enabled":true,...}`.
On load, the `type` selects `CardPaymentMethod`; on save, `type` is added back automatically.

## Post-loading hook

Override `postLoading()` on the root class to derive values after the object graph is loaded (it
must return `$this`). Useful, for example, to expose the credentials of the currently selected mode:

```php
public function postLoading(): static
{
    // e.g. compute a convenience property from loaded values
    return $this;
}
```

## Next

[Loading settings](v4-Loading-settings) · [Updating settings](v4-Updating-settings)
