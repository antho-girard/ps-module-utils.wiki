# v3 — Services configuration

v3 wires its classes through a service container. The examples use PrestaShop's
[module-lib-service-container](https://github.com/PrestaShopCorp/module-lib-service-container), which
`getService()` reads from.

## Directory structure

Create the config directories:

- `/modules/yourmodule/config/`
- `/modules/yourmodule/config/admin/`
- `/modules/yourmodule/config/front/`

## YAML files

Put a `services.yml` in both the `admin/` and `front/` directories, each importing a shared file:

```yaml
# config/admin/services.yml  (and config/front/services.yml)
imports:
  - { resource: ../common.yml }
```

Then create `config/common.yml` with the services common to both contexts. You are free to organize
the directory as you wish; keep front-only and admin-only services in their respective files.

## Declaring services

A minimal `common.yml` declaring the module itself, the installer and the settings stack:

```yaml
# config/common.yml
services:
  demo.module:
    class: 'Demo'
    factory: ['Module', 'getInstanceByName']
    arguments:
      - 'demo'

  demo.installer:
    class: 'DemoModuleUtils\Install\Installer'
    public: true
    arguments:
      - '@demo.module'
      - '@demo.logger.factory'
      - '@demo.tab.manager'
      - '@demo.order_state.manager'
      - '@demo.carrier.manager'
      - '@demo.settings.account.updater'
      - '@demo.settings.advanced.updater'
```

The settings-specific services (serializer, loader, updaters) are shown on the
[Load settings](v3-Load-settings) and [Update settings](v3-Update-settings) pages, and the install
managers on the [Installer](v3-Installer) page.

## Next

[Creating the settings](v3-Creating-settings)
