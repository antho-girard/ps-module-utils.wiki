# v4 — Money

`AmountOfMoney` is an immutable value object for monetary amounts, built on `moneyphp/money` (no
float arithmetic internally). Every operation returns a **new** instance. Requires `ext-bcmath`.

```php
use AG\PSModuleUtils\Utils\AmountOfMoney;
```

## Creating an amount

```php
// From the standard unit (euros, dollars…):
$price = AmountOfMoney::fromStandardUnit(19.99, 'EUR');

// From the smallest unit (cents):
$price = AmountOfMoney::fromSmallestUnit(1999, 'EUR');

// A zero amount in a given currency:
$free = AmountOfMoney::zero('EUR');
```

## Reading it

```php
$price->getAmount();          // 19.99  (float, standard unit)
$price->getMinorUnits();      // 1999   (int, smallest unit)
$price->getCurrencyCode();    // 'EUR'
$price->getCurrencyNumeric(); // '978'  (ISO 4217 numeric)
$price->formatPrice();        // localized price string
```

## Arithmetic

`add()` and `subtract()` are variadic; `multiply()` takes a factor and an optional rounding mode.

```php
$a = AmountOfMoney::fromStandardUnit(10.00, 'EUR');
$b = AmountOfMoney::fromStandardUnit(2.50, 'EUR');
$c = AmountOfMoney::fromStandardUnit(1.00, 'EUR');

$total = $a->add($b, $c);        // 13.50 EUR
$rest  = $a->subtract($b);       // 7.50 EUR
$triple = $b->multiply(3);       // 7.50 EUR
$abs   = $rest->absolute();      // always positive

// Sum a list (at least one operand):
$sum = AmountOfMoney::sum($a, $b, $c);
```

> Operands must share the same currency; mixing currencies without converting first throws.

## Comparisons

```php
$a->equals($b);
$a->greaterThan($b);
$a->greaterThanOrEqual($b);
$a->lessThan($b);
$a->lessThanOrEqual($b);
$a->compare($b);        // -1 | 0 | 1

$free->isZero();
$rest->isPositive();
$rest->isNegative();
```

## Splitting an amount without losing cents

`allocate()` distributes by ratios; `allocateTo()` splits into N as-even-as-possible parts. Both
guarantee the parts sum back to the original (the leftover cent goes to the first parts).

```php
$pot = AmountOfMoney::fromStandardUnit(10.00, 'EUR');

$parts = $pot->allocateTo(3);        // [3.34, 3.33, 3.33] EUR — sums to 10.00
$shares = $pot->allocate(70, 30);    // [7.00, 3.00] EUR
```

## Currency conversion

Convert with an explicit rate — `convertTo()` multiplies by the rate into the target currency,
`convertFrom()` applies the inverse (useful when your rate is expressed the other way round).

```php
$eur = AmountOfMoney::fromStandardUnit(100.00, 'EUR');

$usd = $eur->convertTo('USD', 1.08);     // 108.00 USD
$back = $usd->convertFrom('EUR', 1.08);  // ~100.00 EUR (inverse of the rate)
```

## Next

[Useful methods](v4-Useful-methods)
