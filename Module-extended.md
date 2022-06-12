In order to use the library properly, you need your module to extend one of the Extended classes:
- `AG\PSModuleUtils\Module\ModuleExtended`
- `AG\PSModuleUtils\Module\CarrierModuleExtended`
- `AG\PSModuleUtils\Module\PaymentModuleExtended`

These classes extend the native `Module`, `CarrierModule` & `PaymentModule` classes and have extra methods that help handle install/uninstall processes, display configuration page and use the service container.

To learn more about that, check this `Trait`: https://github.com/antho-girard/ps-module-utils/blob/master/lib/Module/TraitModuleExtended.php