## Main settings class

Create a class that extends `AbstractSettings` then add the properties you need.

Properties can be either classic types (int, string...) or dedicated objects.

**IMPORTANT:** PHPDoc blocks are required for all properties in order to be mapped from the stored version of the data to the settings object.

A method named `postLoading()` can be overridden to apply changes or add additional properties. For example, if you have test & prod credentials plus a property for the mode, you can create a `stdClass` "credentials" with only the credentials of the current mode rather than doing the same logic every time you'll need to use them.

This method is called when settings are loaded and must return the object itself.

Example:

```php
<?PHP

namespace Your\Namespace;

use AG\PSModuleUtils\Settings\AbstractSettings;

/**
 * Class Settings
 */
class Settings extends AbstractSettings
{
    /** @var Account $account */
    public $account;
    
    /** @var OtherSettings $otherSettings */
    public $otherSettings;

    /**
     * @return Settings
     */
    public function postLoading()
    {
        return $this;
    }
}
```