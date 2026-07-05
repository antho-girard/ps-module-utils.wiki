# v4 — Updating settings

Updating serializes each `#[ConfigKey]` property back to JSON and writes it to `ps_configuration`.
`SettingsUpdater` offers two families of methods: **object-based** (`save` / `persist`) and
**array-based** (`saveFromArray` / `persistFromArray`).

| Method | Input | Validates? |
|---|---|---|
| `save()` | a settings object | ✅ yes (throws on violations) |
| `persist()` | a settings object | ❌ no |
| `saveFromArray()` | class name + array | ✅ yes |
| `persistFromArray()` | class name + array | ❌ no |

Obtain an updater exactly like a loader: **inject it** in the back office, or build it with
`SettingsFactory::updater(...)` outside the kernel.

## save() — validate then write

`save()` runs the `#[Assert]` constraints first and throws a `SettingsValidationException` if any
fail; nothing is written in that case.

```php
use AG\PSModuleUtils\Settings\Exception\SettingsValidationException;
use AG\PSModuleUtils\Settings\SettingsUpdater;

class ExampleController extends PrestaShopAdminController
{
    public function __construct(
        private readonly SettingsLoader $loader,
        private readonly SettingsUpdater $updater
    ) {
    }

    public function toggleDebugAction(): Response
    {
        $settings = $this->loader->load(Settings::class);
        $settings->account->debug = true;

        try {
            $this->updater->save($settings);
            $this->addFlash('success', 'Saved.');
        } catch (SettingsValidationException $e) {
            foreach ($e->getViolations() as $violation) {
                // $violation->getMessage() is your #[Assert] message (a translation key).
                $this->addFlash('error', (string) $violation->getMessage());
            }
        }

        return $this->redirectToRoute('admin_yourmodule_dashboard');
    }
}
```

`getViolations()` returns a Symfony `ConstraintViolationListInterface`, so each violation exposes
`getPropertyPath()`, `getMessage()`, `getInvalidValue()`, etc.

## persist() — write without validating

Use `persist()` when validation already happened elsewhere — most importantly, right after a Symfony
Form has validated the object through the very same `#[Assert]` attributes (see
[Back-office configuration page](v4-Configuration-page)). Re-validating would be redundant.

```php
if ($form->isSubmitted() && $form->isValid()) {
    $this->updater->persist($form->getData());   // already validated by the form
}
```

## Array-based updates

Handy when the data comes as an array (e.g. a YAML file or an API payload) rather than a built
object. The array is denormalized into the settings graph first.

```php
$updater->persistFromArray(Settings::class, [
    'account' => ['apiKey' => 'sk_live_xxx', 'mode' => 'live', 'debug' => false],
    'delivery' => [
        'zones' => [
            ['name' => 'Europe', 'cost' => 4.90, 'countries' => ['FR', 'BE', 'DE']],
        ],
    ],
]);
```

`saveFromArray()` is the validating variant (throws `SettingsValidationException` the same way as
`save()`). `persistFromArray()` is the main tool for [seeding defaults at install](v4-Default-values).

## Partial updates

There is no per-key write method: you load the whole object, change what you need, and save. Because
each `#[ConfigKey]` is a separate row, saving rewrites every key — so always load first to avoid
clobbering sections you didn't touch:

```php
$settings = $loader->load(Settings::class);   // load the FULL graph
$settings->account->mode = 'live';            // change one thing
$updater->persist($settings);                 // other sections preserved
```

## Writing to a specific shop / shop group

Every method takes the optional `?int $idShop, ?int $idShopGroup` trailing arguments, mirroring
[loading](v4-Loading-settings).

## Next

[Default values at install](v4-Default-values) · [Back-office configuration page](v4-Configuration-page)
