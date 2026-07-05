# v3 — Logging

Logs are written to `.log` files with Monolog. The library gives you a base factory; you implement
two methods.

## LoggerFactory

Extend `AbstractLoggerFactory` and implement `getLoggerLevel()` (the lowest level to log) and
`getLogFilePath()` (the directory for the `.log` files). Both are abstract in v3.

```php
<?php

namespace DemoModuleUtils\Logger;

use AG\PSModuleUtils\Logger\AbstractLoggerFactory;
use DemoModuleUtils\Settings\Settings;
use Monolog\Logger;

class LoggerFactory extends AbstractLoggerFactory
{
    /** @var Settings */
    private $settings;

    public function __construct(Settings $settings)
    {
        $this->settings = $settings;
        parent::__construct();
    }

    public function getLoggerLevel(): int
    {
        return Logger::DEBUG;
    }

    public function getLogFilePath(): string
    {
        return _PS_MODULE_DIR_ . '/demo/logs/';
    }

    public function withSettings(Settings $settings): LoggerFactory
    {
        return new self($settings);
    }
}
```

Passing `Settings` into the constructor lets the level depend on configuration (e.g. verbose logs
toggled in the back office).

## Getting a logger

```php
$logger = $factory->getLogger();
$logger->info('Something happened', ['orderId' => 42]);

// Named channels:
$paymentLog = $factory->withChannel('payment');   // returns a channel-scoped logger
$factory->setChannel('payment');                   // sets the channel on the factory's logger
```

## As a service

```yaml
  demo.logger.factory:
    class: 'DemoModuleUtils\Logger\LoggerFactory'
    public: true
    arguments:
      - '@demo.settings'
```

## Next

[Installer](v3-Installer)
