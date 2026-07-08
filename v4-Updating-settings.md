# v4 — Updating settings

Updating serializes each `#[ConfigKey]` property back to JSON and writes it to `ps_configuration`.
`SettingsUpdater` offers object-based and array-based methods, with validating / non-validating and
context / global / single-section variants:

| Method | Input | Writes | Validates? |
|---|---|---|---|
| `save()` | a settings object | all its keys, current shop context | ✅ yes (throws) |
| `persist()` | a settings object | all its keys, current shop context | ❌ no |
| `persistProperty()` | object + property name | **one** key, current shop context | ❌ no |
| `saveFromArray()` | class name + array | all keys, current shop context | ✅ yes |
| `persistFromArray()` | class name + array | all keys, current shop context | ❌ no |
| `persistGlobal()` | a settings object | all keys, **all-shops (global)** | ❌ no |
| `persistFromArrayGlobal()` | class name + array | all keys, **all-shops (global)** | ❌ no |

Obtain an updater exactly like a loader: **inject it** in the back office, or build it with
`SettingsFactory::updater(...)` outside the kernel.

> **Shop scope.** The "current shop context" methods follow PrestaShop's shop context (per-shop
> configuration works automatically — see [Loading settings](v4-Loading-settings)). The `*Global`
> variants always write the all-shops level regardless of context (used to seed install defaults —
> see [Default values](v4-Default-values)).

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

## persistProperty() — save a single section

`save()` / `persist()` rewrite **every** `#[ConfigKey]` of the object. That is fine when you save the
whole thing, but on a **multi-tab page** where each tab saves independently it is wrong: saving the
Account tab would also rewrite the Payment key. In multistore this has a real side effect — it would
**pin** a value that was only inherited from the global level as a per-shop override.

`persistProperty()` writes a **single** section, leaving the others untouched:

```php
// Account tab submitted → write only the 'account' #[ConfigKey], nothing else:
$updater->persistProperty($settings, 'account');
```

The property name is the settings property carrying the `#[ConfigKey]` (e.g. `account`, `payment`).
An unknown property throws an `\InvalidArgumentException` (so a typo fails loudly instead of silently
doing nothing). See the multi-tab example in
[Back-office configuration page](v4-Configuration-page).

If you *do* want to rewrite the whole object, load it first so you don't clobber sections you didn't
touch:

```php
$settings = $loader->load(Settings::class);   // load the FULL graph
$settings->account->mode = 'live';            // change one thing
$updater->persist($settings);                 // writes all keys — but nothing was lost
```

## Writing to a specific shop / shop group

The context methods take the optional `?int $idShop, ?int $idShopGroup` trailing arguments (mirroring
[loading](v4-Loading-settings)) to target a specific shop explicitly. Omit them to follow the current
context; use `persistGlobal()` / `persistFromArrayGlobal()` to force the all-shops level.

## Next

[Default values at install](v4-Default-values) · [Back-office configuration page](v4-Configuration-page)
