The crystal microframework works with PHP 5.3+, so PHP 7 is included, but some features are available only since PHP 7 using [anonymous classes](http://php.net/manual/en/language.oop5.anonymous.php).

Main PHP 7 features are based on [PHP FIG](http://www.php-fig.org/), because it's the only organization (with PHP itself) considered really cross-framework. Crystal already implements PSR-0 without the PHP 7 requirement, anyway other PSRs require classes, so PHP 7 is required.

## Logger

See https://www.php-fig.org/psr/psr-3/

If the interface `Psr\Log\LoggerInterface` and the class `Psr\Log\LogLevel` are available, than a `$mf('logger')` utility becomes available too.

In the following example we will write `logger is here {"foo":"bar"}` in the [`syslog`](http://php.net/manual/en/function.syslog.php).
``` php

// in this example we are using Composer to download the
// dependency psr/log for the interface and the class required
require_once 'vendor/autoload.php';
$mf = require_once 'crystal.php';

$mf('/', function () use (&$mf) {
    $mf('logger')->info('logger is here', [
        'foo' => 'bar',
    ]);
});

```

The logger class can be used to decorate an already existing logger, to do this use it with the `setLogger` method.

For example:
```php

// $sharedLogger must be an instance of \Psr\Log\LoggerInterface
$mf('logger')->setLogger($sharedLogger);

// $sharedLogger will be used instead of syslog
$mf('logger')->info('logger is here', [
    'foo' => 'bar',
]);

```

## Container

See https://www.php-fig.org/psr/psr-11/

If the interface `Psr\Container\ContainerInterface` is available, than a `$mf('container')` utility becomes available too.
The container will have the same values of those defined in [[Dependency Injection]].

```php
class Bar
{
    public $foo = 5;
}

$mf('bar', function () {
    return new Bar;
});

$mf('/', function () use ($mf) {
    var_dump(
        $mf('container')->has('bar'),
        $mf('container')->has('test'),
        $mf('container')->get('bar')
    );
});

// bool true
// bool false
// object(Bar)[5]
//   public 'foo' => int 5
```