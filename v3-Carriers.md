# v3 — Carriers

`CarrierManager` creates carriers from declarative data. Each entry is hydrated into a `Carrier`
ObjectModel, so it accepts any `Carrier` field, plus `configKey` (stored globally so you can find the
carrier later) and per-language `delays`.

## API

```php
public function installCarriers(array $carriers, string $moduleName): void
public function createCarrier(array $moduleCarrier, array $languages, string $moduleName): Carrier
public function setLogger(Logger $logger): void
```

## Declaring carriers

```yaml
# install/defaults.yml
carriers:
  - configKey: 'DEMO_CARRIER_ID'
    name: 'Demo carrier'
    active: true
    is_free: false
    shipping_handling: false
    shipping_external: true
    need_range: true
    range_behavior: 0
    delays:
      en: '2-3 days'
      fr: '2 à 3 jours'
```

## Installing

```php
$this->carrierManager->setLogger($this->getLogger());
$this->carrierManager->installCarriers($this->defaults['carriers'], $this->module->name);
```

For each entry, the manager hydrates a `Carrier`, sets `delay` per language (falling back to `en`),
saves it, copies the logo from `views/img/carrier_icon_17.png`, and stores the new id under
`configKey` via `Configuration::updateGlobalValue()`.

## Groups, zones and ranges

A bare carrier has no rate and won't appear at checkout — **groups, zones and price/weight ranges are
your responsibility**. For example, attach customer groups after creation:

```php
$idCarrier = (int) \Configuration::getGlobalValue('DEMO_CARRIER_ID');
$groups = \Group::getGroups(\Configuration::get('PS_LANG_DEFAULT'));

\Db::getInstance()->delete('carrier_group', 'id_carrier = ' . $idCarrier);
foreach ($groups as $group) {
    \Db::getInstance()->insert('carrier_group', [
        'id_carrier' => $idCarrier,
        'id_group' => (int) $group['id_group'],
    ]);
}
```

## Next

[Order statuses](v3-Order-statuses)
