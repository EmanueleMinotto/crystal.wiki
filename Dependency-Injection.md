Some days ago [Faryshta Mextly](https://plus.google.com/u/0/101549844949845796518/posts/dSE5pU3E4Y5) told me that this isn't a microframework, it's only a routing system, and he was right, so 
I started thinking which services should a framework have and final solution was a 
[dependency injection](http://en.wikipedia.org/wiki/Dependency_injection) system that could be used for every other service.

It works like the routing system, except for the first parameter that must match the [regular expression](http://www.php.net/manual/en/language.variables.basics.php) `[a-zA-Z_\x7f-\xff][a-zA-Z0-9_\x7f-\xff]*` and every parameter is stored in the `$GLOBALS` variable.
Second parameter should be an [`anonymous function`](http://it2.php.net/manual/en/functions.anonymous.php), but can be a [`callable`](http://php.net/manual/en/language.types.callable.php).

```php
<?php
class Bar
{
    public $foo = 5;
}

$mf('bar', function () {
    return new Bar;
});

$mf('/', function () use ($mf) {
    var_dump($mf('bar') -> foo);
});

var_dump(
    $bar,
    $bar(),
    $bar() -> foo
);
// object(Closure)[2]
// object(Bar)[5]
//   public 'foo' => int 5
// int 5
// int 5
?>
```