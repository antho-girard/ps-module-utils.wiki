# v4 — Useful methods

`AG\PSModuleUtils\Tools` is a small collection of static helpers.

```php
use AG\PSModuleUtils\Tools;
```

## Strings & files

```php
Tools::hash('some value');              // stable hash of a string
Tools::generateRandomString();          // random string, default length 7
Tools::generateRandomString(16);        // custom length

Tools::copy($source, $destination);     // copy a file (throws on failure)
```

## HTTP headers

```php
$headers = Tools::getServerHttpHeaders(); // request HTTP headers as an associative array
```

## Payment module helpers

For payment modules, fetch the currencies and countries a module is allowed to operate in, for a
given language (and optionally a specific shop):

```php
public static function getPaymentCurrencies(int $idModule, int $idLang, ?int $idShop = null): array
public static function getPaymentCountries(int $idModule, int $idLang, ?int $idShop = null): array
```

```php
$currencies = Tools::getPaymentCurrencies($this->id, (int) $this->context->language->id);
$countries  = Tools::getPaymentCountries($this->id, (int) $this->context->language->id);
```

Each returns an array of rows (currency / country records) suitable for building a payment option or
filtering by the customer's context.
