# v4 — Logging

The library provides a Monolog-based logger factory: a rotating log file in PrestaShop's `var/logs`,
a correlation UID on every record, and channels. Monolog is provided by the PrestaShop core at
runtime — the library does not ship it.

## LoggerFactory

Extend `AbstractLoggerFactory` and implement `getLoggerLevel()`. Give the module name a default so
the factory can be registered as a service with no arguments:

```php
<?php

namespace YourVendor\YourModule\Logger;

use AG\PSModuleUtils\Logger\AbstractLoggerFactory;
use Monolog\Logger;

class LoggerFactory extends AbstractLoggerFactory
{
    public function __construct(string $moduleName = 'yourmodule')
    {
        parent::__construct($moduleName);
    }

    public function getLoggerLevel(): int
    {
        return Logger::INFO;
    }
}
```

By default logs are written to `var/logs/{date}_{module}.log` (rotating, 3 files kept). Override
`getLogFilePath()` to change the directory.

You can make the level depend on configuration — e.g. drop to `DEBUG` when the module's debug flag is
on — by passing settings into the constructor.

## Getting a logger

```php
$factory = new LoggerFactory('yourmodule');

$logger = $factory->getLogger();
$logger->info('Something happened', ['orderId' => 42]);

// A named channel (same file, same UID):
$paymentLog = $factory->withChannel('payment');
$paymentLog->error('Capture failed', ['txn' => $id]);
```

## Correlation UID (sharing one instance)

A `UidProcessor` is created **once per factory instance**, so every record from that instance — and
from channel clones via `withChannel()` — carries the same UID. To correlate a whole process across
several services, reuse **one** factory instance. The easiest way is to register it as a **shared**
service (the Symfony DI default) and inject it everywhere:

```yaml
# config/services.yml
services:
  _defaults:
    autowire: true
    autoconfigure: true
    public: false

  # Shared by default → one logger instance, one UID across every service that injects it.
  # moduleName uses its 'yourmodule' default (scalars aren't autowired).
  YourVendor\YourModule\Logger\LoggerFactory: ~
```

```php
public function __construct(private readonly LoggerFactory $loggerFactory)
{
}
```

> A **new** factory instance means a **new** UID — creating one per call would break correlation.

## Downloading recent log files

`getLogFiles()` returns the most recent log files for the module (newest first, default 3 = the
rotation depth) as absolute paths. Expose them as back-office download links, picking the file by its
**index into that validated list** — never by a client-supplied path:

```php
use Symfony\Component\HttpFoundation\Response;

// In your admin controller (LoggerFactory injected as above):

public function indexAction(): Response
{
    return $this->render('@Modules/yourmodule/views/templates/admin/configure.html.twig', [
        // basenames for display; the download action re-derives the real path
        'logFiles' => array_map('basename', $this->loggerFactory->getLogFiles()),
    ]);
}

#[AdminSecurity("is_granted('read', request.get('_legacy_controller'))")]
public function downloadLogAction(int $index): Response
{
    $files = $this->loggerFactory->getLogFiles();

    if (!isset($files[$index]) || !is_file($files[$index])) {
        throw $this->createNotFoundException('Log file not found.');
    }

    return $this->file($files[$index]);   // safe: index into a server-side list
}
```

```yaml
# config/routes.yml
admin_yourmodule_log_download:
    path: /yourmodule/logs/{index}/download
    methods: [GET]
    requirements:
        index: '\d+'
    defaults:
        _controller: 'YourVendor\YourModule\Controller\Admin\ConfigurationController::downloadLogAction'
        _legacy_controller: AdminYourModuleConfiguration
```

```twig
<ul class="list-unstyled mb-0">
  {% for name in logFiles %}
    <li>
      <a href="{{ path('admin_yourmodule_log_download', {'index': loop.index0}) }}">
        <i class="material-icons">file_download</i> {{ name }}
      </a>
    </li>
  {% endfor %}
</ul>
```

## Next

[Money](v4-Money) · [Useful methods](v4-Useful-methods)
