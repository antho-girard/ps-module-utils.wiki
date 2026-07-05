# v3 — Order statuses

`OrderStateManager` creates order states from declarative data. Each entry is hydrated into an
`OrderState` ObjectModel, so it accepts any `OrderState` field, plus `configKey`, per-language
`names`, and an optional `logo`.

## API

```php
public function installOrderStates(array $orderStates, string $moduleName): void
public function createOrderState(array $moduleOrderState, array $languages, string $moduleName): void
public function setLogger(Logger $logger): void
```

## Declaring order states

```yaml
# install/defaults.yml
orderStatuses:
  - configKey: 'DEMO_OS_AWAITING'
    names:
      en: 'Awaiting payment'
      fr: 'En attente de paiement'
    logo: 'awaiting.gif'        # in views/img/icons/ (optional)
    color: '#4169E1'
    logable: false
    paid: false
    invoice: false
    send_email: false
```

## Installing

```php
$this->orderStateManager->setLogger($this->getLogger());
$this->orderStateManager->installOrderStates($this->defaults['orderStatuses'], $this->module->name);
```

Creation is **idempotent**: the manager looks up the state by `configKey` and skips it if it already
exists and isn't deleted. Otherwise it hydrates the `OrderState`, sets `name` per language (falling
back to `en`), saves it, copies the `logo` from `views/img/icons/` to `img/os/`, and stores the new
id under `configKey`.

## Next

[Useful methods](v3-Useful-methods)
