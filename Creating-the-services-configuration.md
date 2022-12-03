To learn more about the service container, take a look at: https://github.com/PrestaShopCorp/module-lib-service-container

## Structure

First, create the following directories:

- `/modules/yourmodule/config/`
- `/modules/yourmodule/config/admin/`
- `/modules/yourmodule/config/front/`

## `yml` files

Then, create two `.yml` files: `front.yml` & `admin.yml` in the front & back directories you previously created, and fill them with this content.

```yml
imports:
  - { resource: ../common.yml }
```

With this organization, you must create a `common.yml` file as well in the `config` directory.

Please note that you are free to structure the config directory as you wish.