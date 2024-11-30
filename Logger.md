Crystal provides a logger to help developer tracking informations.<br />
The logger is provided in two different ways based on the PHP version that's used, if it's on PHP 5 the logger is provided as a function, if it's on PHP 7 or newer versions it's provided as an object with an interface similar to the interface provided by [PSR-3](https://www.php-fig.org/psr/psr-3/).

Both the implementations use [`syslog`](https://www.php.net/manual/en/function.syslog.php), so you can manage the implementation through [`openlog`](https://www.php.net/manual/en/function.openlog.php).

### PHP 5 version

```php
$mf(function () use ($mf) {
    $logger = $mf('logger');

    $logger('info', 'lorem ipsum', array(
        'foo' => true,
    ));
    $logger('debug', 'dolor sit amet');
});
```

### PHP 7+ version

```php
$mf(function () use ($mf) {
    $logger = $mf('logger');

    $logger->info('lorem ipsum', [
        'foo' => true,
    ]);
    $logger->debug('dolor sit amet');
});
```
