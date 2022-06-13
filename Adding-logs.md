Logs of almost every process are stored in `.log` files using `Monoloog`. The library offers a simple setup but there are still things to do.

## `LoggerFactory`

NB1: _If you haven't yet, please create an `src` directory in your modules._

NB2: _Filenames & directory names are only suggestions, you can name them how you want of course 😄_

Create a class that extends `AbstractLoggerFactory`. You will be asked to implement two methods: `getLoggerLevel()` & `getLogFilePath()`.

The first one needs to return the lowest level at which you want to log information.<br>
You can return a hard-coded value or circumstantiate it depending on the module configuration (logs enabled? logs level? etc...).

The second one returns the directory in which `.log` files will be stored.

File `modules/yourmodule/src/Logger/LoggerFactory.php`

```php
public function getLoggerLevel()
{
}

public function getLogFilePath()
{
}

```

If you want to adapt the log level based on the module configuration, for example, you can add parameters to the `__construct()` method:

```php
$this->settings = $settings;
parent::__construct();
```