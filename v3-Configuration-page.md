# v3 — Configuration page

In v3 the configuration screen is a classic HTML form handled in the module (or a legacy admin
controller). Organize field names to match your settings structure — arrays that mirror the
sub-objects make handling straightforward.

## Form handling

Fetch the submitted form, hand it to the relevant updater, and turn any validation failure into
displayable errors via `ExceptionList`:

```php
use AG\PSModuleUtils\Exception\ExceptionList;

$updater = $this->getService('demo.settings.account.updater');
$form = Tools::getValue('accountForm');

try {
    $updater->update($form);
} catch (ExceptionList $e) {
    $this->errors += $e->getExceptionsMessages();

    return;
}

$this->confirmations[] = $this->l('Settings updated.');
```

`ExceptionList` aggregates per-field failures:

```php
$e->getExceptionsMessages(); // string[] — messages to display
$e->getExceptions();         // the underlying exceptions
```

## Redirecting to a modern controller (optional)

If you prefer a Symfony controller for the configuration page, redirect the legacy "Configure" button
to it with the trait helper:

```php
public function getContent()
{
    $this->displayConfigurationPage('AdminDemoConfiguration');
}
```

## Next

[Logging](v3-Logging)
