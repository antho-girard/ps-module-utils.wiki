# v3 — Useful methods

## Tools

`AG\PSModuleUtils\Tools` gathers static helpers:

```php
use AG\PSModuleUtils\Tools;

Tools::hash('some value');                       // stable hash of a string
Tools::generateRandomString();                   // random string (default length 7)
Tools::generateRandomString(32);
Tools::copy($source, $destination);              // copy a file (throws on failure)
Tools::getServerHttpHeaders();                   // request HTTP headers as an array

Tools::getIsoCurrencyCodeById($idCurrency);      // ISO 4217 code for a currency id

// Payment module helpers (for a language, optionally a shop):
Tools::getPaymentCurrencies($idModule, $idLang, $idShop = null);
Tools::getPaymentCountries($idModule, $idLang, $idShop = null);

// The Order that owns a cart:
$order = Tools::getOrderByCartId($cartId);
```

## AmountOfMoney

`AG\PSModuleUtils\Utils\AmountOfMoney` is an immutable monetary value object.

```php
use AG\PSModuleUtils\Utils\AmountOfMoney;

$price = AmountOfMoney::fromStandardUnit(100, 'EUR');
$price->getAmount();          // 100.0
$price->getAmountInCents();   // 10000
$price->getCurrencyCode();    // 'EUR'
$price->formatPrice();        // localized price string

$sum  = AmountOfMoney::sum([$a, $b], 'EUR');
$diff = AmountOfMoney::subtract($a, $b, 'EUR');
$usd  = $price->convertTo('USD', 1.08);
```

> In v4 this class was rewritten on `moneyphp/money` with a richer API (`getAmountInCents()` became
> `getMinorUnits()`, arithmetic/comparison/allocation helpers were added). See [v4 Money](v4-Money).

## Presenter

`AG\PSModuleUtils\Presenter\PresenterInterface` is a tiny contract for transforming an object into a
view-friendly representation (e.g. for templates):

```php
interface PresenterInterface
{
    public function present(mixed $object): mixed;
}
```

Implement it in your module to shape settings or entities for display.

> This interface was removed in v4.
