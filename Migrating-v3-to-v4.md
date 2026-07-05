# Migrating v3 → v4

v4 is a major, breaking rewrite native to PrestaShop 9 / PHP 8. The **API changes**, but your
**stored data stays compatible** — so an existing module can adopt v4 without a data migration, as
long as property names are kept stable.

## Data compatibility (the good news first)

Configuration is still stored as JSON in `ps_configuration`, keyed the same way. v4 reads v3-written
JSON as long as:

- each JSON key maps 1:1 to a property name, and
- reading tolerates reordering, missing keys (older data) and unknown keys (removed fields).

So point your v4 `#[ConfigKey]` attributes at the **same configuration keys** you used in v3, keep
property names identical, and existing shops keep their settings.

```php
// v3: key used by the loader/updater  → 'CONFIG_KEY_ACCOUNT'
// v4: reuse the exact same key
#[ConfigKey('CONFIG_KEY_ACCOUNT')]
public AccountSettings $account;
```

## API changes at a glance

| Concern | v3 | v4 |
|---|---|---|
| Settings mapping | PHPDoc `@var` + explicit key handling in a loader | `#[ConfigKey]` attribute on typed properties |
| Validation | `AbstractValidationData` + `OptionsResolver` classes | `#[Assert]` attributes on the DTOs |
| Serializer | your own `SettingsSerializer extends AbstractSettingsSerializer` | built by `SettingsFactory` (deterministic) |
| Loading | `SettingsLoader extends AbstractSettingsLoader` + `deserialize()` | inject `SettingsLoader`, or `SettingsFactory::loader()` |
| Updating | one `AbstractSettingsUpdater` per sub-object (`denormalize`/`serialize`/`save`) | `SettingsUpdater::save()` / `persist()` (+ `*FromArray`) |
| Wiring | service container + `getService('...')` | native Symfony DI, import `config/services.php` |
| Config page | HTML form + `Tools::getValue()` + `ExceptionList` | Symfony Form reusing the DTO `#[Assert]` |
| Money | `AmountOfMoney` (`getAmountInCents()`) | rewritten on `moneyphp/money` (`getMinorUnits()`, richer API) |
| Presenter | `PresenterInterface` | removed |

### Removed in v4

`AbstractSettingsLoader`, `AbstractSettingsUpdater`, `AbstractSettingsSerializer`,
`OptionsResolver\*`, `Validation\*`, `PresenterInterface`, and the service-container accessor
`getService()`.

## Step-by-step

1. **Require v4** (pre-release): `composer require anthogirard/ps-module-utils:^4.0@beta`, and make
   sure the module does **not** bundle Symfony (the core provides it). See [Setup](v4-Setup).
2. **Turn each settings sub-object into a DTO.** Replace PHPDoc-only properties with typed
   properties; move validation from your `ValidationData`/`OptionsResolver` classes into `#[Assert]`
   attributes on the DTO. Keep property names.
3. **Annotate the root class.** Extend `AbstractSettings`, add `#[ConfigKey('SAME_KEY_AS_V3')]` to
   each sub-object property, initialise them in the constructor. See
   [Defining settings](v4-Defining-settings).
4. **Delete the v3 plumbing.** Remove your `SettingsSerializer`, `SettingsLoader`, the per-object
   updaters, `OptionsResolver` and `ValidationData` classes — v4 replaces them.
5. **Replace loading/saving calls.**
   - `getService('demo.settings')` → inject `SettingsLoader` and call `load(Settings::class)`
     (or `SettingsFactory::loader(...)` outside the kernel). See [Loading](v4-Loading-settings).
   - `$updater->update($array)` → `SettingsUpdater::save()/persist()` or `*FromArray()`. See
     [Updating](v4-Updating-settings).
6. **Switch service wiring** from the container config (`config/admin`, `config/front`, `common.yml`)
   to a single `config/services.yml` importing the library's `config/services.php`.
7. **Rebuild the configuration page** as a Symfony controller + Form, reusing the DTO's `#[Assert]`.
   See [Back-office configuration page](v4-Configuration-page).
8. **Update the installer** to extend the new `AbstractInstaller`, seed defaults with
   `persistFromArray()` from `install/defaults.yml`, and create tabs/carriers/order states through
   the port/adapter managers. See [Installer](v4-Installer).
9. **Money:** rename `getAmountInCents()` → `getMinorUnits()`; the new API adds arithmetic,
   comparison and allocation helpers. See [Money](v4-Money).

## Requirements change

v4 requires **PHP 8.1–8.4**, **PrestaShop 9.x**, and `ext-bcmath`. The Symfony 6.4 components are
provided by the core — do not bundle them.
