# v4 — Back-office configuration page

The big win of v4: your `#[Assert]` constraints are the **single source of truth**. A Symfony Form
bound to your settings object validates through those same attributes, so after `$form->isValid()`
you just `persist()` — no duplicated rules, no manual `Tools::getValue()` parsing.

This page builds a complete configuration screen with **one form per tab**, each with its own Save
button. Each tab persists **only its own section** (`persistProperty()`) so saving one tab never
rewrites the others — which matters in multistore (see the note below).

## Route

A module's admin route needs a `_legacy_controller` — it drives back-office permissions and matches
the tab created at install (see [Installer](v4-Installer)).

```yaml
# config/routes.yml
admin_yourmodule_configuration:
    path: /yourmodule/configuration
    methods: [GET, POST]
    defaults:
        _controller: 'YourVendor\YourModule\Controller\Admin\ConfigurationController::indexAction'
        _legacy_controller: AdminYourModuleConfiguration
```

## Controller

Inject the library's `SettingsLoader` / `SettingsUpdater`. Build one form per editable section, bind
each to its sub-object, and on submit persist **only that section** with `persistProperty()`.

```php
<?php

namespace YourVendor\YourModule\Controller\Admin;

use AG\PSModuleUtils\Settings\SettingsLoader;
use AG\PSModuleUtils\Settings\SettingsUpdater;
use PrestaShopBundle\Controller\Admin\PrestaShopAdminController;
use PrestaShopBundle\Security\Attribute\AdminSecurity;
use Symfony\Component\Form\FormInterface;
use Symfony\Component\HttpFoundation\Request;
use Symfony\Component\HttpFoundation\Response;
use YourVendor\YourModule\Form\AccountType;
use YourVendor\YourModule\Form\DeliveryType;
use YourVendor\YourModule\Settings\Settings;

class ConfigurationController extends PrestaShopAdminController
{
    public function __construct(
        private readonly SettingsLoader $loader,
        private readonly SettingsUpdater $updater
    ) {
    }

    #[AdminSecurity("is_granted('update', request.get('_legacy_controller'))")]
    public function indexAction(Request $request): Response
    {
        $settings = $this->loader->load(Settings::class);

        // One form per section, bound to its own sub-object.
        $accountForm = $this->createForm(AccountType::class, $settings->account);
        $deliveryForm = $this->createForm(DeliveryType::class, $settings->delivery);

        // Only the submitted form becomes valid (forms have distinct names).
        if ($response = $this->handleSection($request, $accountForm, $settings, 'account')) {
            return $response;
        }
        if ($response = $this->handleSection($request, $deliveryForm, $settings, 'delivery')) {
            return $response;
        }

        return $this->render('@Modules/yourmodule/views/templates/admin/configure.html.twig', [
            'accountForm' => $accountForm->createView(),
            'deliveryForm' => $deliveryForm->createView(),
            'activeTab' => $request->query->get('tab', 'account'),
        ]);
    }

    private function handleSection(Request $request, FormInterface $form, Settings $settings, string $tab): ?Response
    {
        $form->handleRequest($request);

        if ($form->isSubmitted() && $form->isValid()) {
            // Validated by the form via the DTO's #[Assert] — persist without re-validating.
            // Persist ONLY this section (the tab name is the settings property): the other keys are
            // left untouched, so saving one tab never rewrites (or, in multistore, pins) the others.
            $this->updater->persistProperty($settings, $tab);
            $this->addFlash('success', 'Settings updated.');

            return $this->redirectToRoute('admin_yourmodule_configuration', ['tab' => $tab]);
        }

        return null;
    }
}
```

Register the controller as a public, autoconfigured service:

```yaml
# config/services.yml
services:
  _defaults:
    autowire: true
    autoconfigure: true      # REQUIRED — injects the container into the controller
    public: false

  YourVendor\YourModule\Controller\Admin\ConfigurationController:
    public: true
```

## Form types

**No validation constraints here** — they live on the DTOs as `#[Assert]` and are applied
automatically when the form validates its `data_class`.

```php
// src/Form/AccountType.php
class AccountType extends AbstractType
{
    public function buildForm(FormBuilderInterface $builder, array $options): void
    {
        $builder
            ->add('apiKey', TextType::class, ['label' => 'API key', 'required' => false])
            ->add('mode', ChoiceType::class, [
                'label' => 'Mode',
                'choices' => ['Live' => 'live', 'Test' => 'test'],
            ])
            ->add('debug', CheckboxType::class, ['label' => 'Verbose logs', 'required' => false]);
    }

    public function configureOptions(OptionsResolver $resolver): void
    {
        $resolver->setDefault('data_class', AccountSettings::class);
    }
}
```

An **array of objects** maps to a `CollectionType` of a per-item form:

```php
// src/Form/DeliveryType.php  (bound to DeliverySettings)
$builder->add('zones', CollectionType::class, [
    'label' => false,
    'entry_type' => ShippingZoneType::class,
    'allow_add' => true,
    'allow_delete' => true,
    'prototype' => true,
    'by_reference' => false,
]);

// src/Form/ShippingZoneType.php  (bound to ShippingZone)
$builder
    ->add('name', TextType::class, ['label' => 'Zone name', 'required' => false])
    ->add('cost', NumberType::class, ['label' => 'Cost', 'scale' => 2, 'required' => false])
    ->add('countries', CollectionType::class, [
        'label' => 'Countries (ISO codes)',
        'entry_type' => TextType::class,
        'allow_add' => true,
        'allow_delete' => true,
        'required' => false,
    ]);
```

> **Polymorphic collections** (e.g. `payment`) are not a standard Symfony Form case. The simplest
> approach is to leave them out of the form: since each tab persists only its own section
> (`persistProperty`), a section that no tab writes is simply never touched. Edit it with a dedicated
> per-type UI or a JSON editor if needed.

## Template

Render each form with PrestaShop's **UI Kit form theme** (this is what gives the fields the native
back-office look). Apply it per form, at the top of the template.

```twig
{% extends '@PrestaShop/Admin/layout.html.twig' %}

{% form_theme accountForm '@PrestaShop/Admin/TwigTemplateForm/prestashop_ui_kit.html.twig' %}
{% form_theme deliveryForm '@PrestaShop/Admin/TwigTemplateForm/prestashop_ui_kit.html.twig' %}

{% block content %}
  <ul class="nav nav-tabs" role="tablist">
    <li class="nav-item">
      <a class="nav-link{{ activeTab == 'account' ? ' active' : '' }}" data-toggle="tab" href="#tab-account">
        {{ 'Account'|trans({}, 'Modules.Yourmodule.Admin') }}
      </a>
    </li>
    <li class="nav-item">
      <a class="nav-link{{ activeTab == 'delivery' ? ' active' : '' }}" data-toggle="tab" href="#tab-delivery">
        {{ 'Shipping zones'|trans({}, 'Modules.Yourmodule.Admin') }}
      </a>
    </li>
  </ul>

  <div class="tab-content">
    <div class="tab-pane fade{{ activeTab == 'account' ? ' show active' : '' }}" id="tab-account">
      {{ form_start(accountForm) }}
      <div class="card">
        <div class="card-body">{{ form_widget(accountForm) }}</div>
        <div class="card-footer text-right">
          <button type="submit" class="btn btn-primary">{{ 'Save'|trans({}, 'Admin.Actions') }}</button>
        </div>
      </div>
      {{ form_end(accountForm) }}
    </div>

    <div class="tab-pane fade{{ activeTab == 'delivery' ? ' show active' : '' }}" id="tab-delivery">
      {{ form_start(deliveryForm) }}
      <div class="card">
        <div class="card-body">
          {% for zone in deliveryForm.zones %}
            <div class="border rounded p-3 {{ loop.first ? '' : 'mt-3' }}">
              <h4 class="mb-3">{{ 'Zone'|trans({}, 'Modules.Yourmodule.Admin') }} #{{ loop.index }}</h4>
              {{ form_widget(zone) }}
            </div>
          {% endfor %}
        </div>
        <div class="card-footer text-right">
          <button type="submit" class="btn btn-primary">{{ 'Save'|trans({}, 'Admin.Actions') }}</button>
        </div>
      </div>
      {{ form_end(deliveryForm) }}
    </div>
  </div>
{% endblock %}
```

## The `getContent()` bridge

Wire the module's legacy "Configure" button to the Symfony route:

```php
public function getContent()
{
    Tools::redirectAdmin($this->get('router')->generate('admin_yourmodule_configuration'));
}
```

## Next

[Installer](v4-Installer) — creating the tab that grants this page's permissions.
