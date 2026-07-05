# v3 — Creating the settings

## Main settings class

Create a class extending `AbstractSettings` and add the properties you need. Properties can be plain
types (int, string…) or dedicated objects.

**PHPDoc `@var` blocks are required on every property** — the serializer uses them to map the stored
JSON back onto typed objects.

`postLoading()` can be overridden to derive or adjust values after loading; it must return the object
itself. For example, with test & prod credentials plus a "mode" property, you can expose a single
"credentials" object for the current mode instead of branching every time.

```php
<?php

namespace DemoModuleUtils\Settings;

use AG\PSModuleUtils\Settings\AbstractSettings;

class Settings extends AbstractSettings
{
    /** @var Account */
    public $account;

    /** @var Advanced */
    public $advanced;

    public function postLoading(): static
    {
        return $this;
    }
}
```

## Sub-objects

Each sub-object is a plain class with PHPDoc-typed properties:

```php
<?php

namespace DemoModuleUtils\Settings;

class Account
{
    /** @var string */
    public $login;

    /** @var string */
    public $password;
}
```

For a property holding a **collection of objects**, type it with `@var SomeClass[]` so the serializer
can rebuild each element.

## Next

[Load settings](v3-Load-settings)
