Welcome to the crystal wiki!

This is a PHP (5.3+) microframework based on [anonymous functions](http://php.net/manual/en/functions.anonymous.php).

```php
$mf = require_once('crystal.php');

$mf('/', function () {
    echo 'Hello World!';
});
```
## Features
 * requested URLs matched using regular expressions
 * request methods (matches using regular expressions too)
 * differenced [FIFO](http://en.wikipedia.org/wiki/FIFO) [queues](http://en.wikipedia.org/wiki/Queue_%28abstract_data_type%29) for each `$priority`
 * command line usage
 * integrated [[Dependency Injection]] and settings system
 * named patterns
 * [PSR-0](http://www.php-fig.org/psr/psr-0/) [[autoloader]]
 * an [[Autoloader]] based on the [PSR-0](https://www.php-fig.org/psr/psr-0/) standard
 * a [[Dependency Injection]] system, based on [PSR-11](https://www.php-fig.org/psr/psr-11/)
 * a [[Template Engine]]
 * a [[Logger]] available from PHP 5, based on [PSR-3](https://www.php-fig.org/psr/psr-3/)
 * a [[Database]] interaction system
 * **no external dependencies, just a single PHP file!**