## HTML Form

When you are building the configuration forms, to handle them easily, make sure to organize field names smartly. For example, use arrays that match your settings structure.

## Form handling

```php
    $updater = $this->module->getService('your_module.settings.account.updater');
    $form = Tools::getValue('yourForm');
    try {
        $updater->update($form);
    } catch (ExceptionList $e) {
        $this->errors += $e->getExceptionsMessages();

        return;
    }
```