## There isn't a template engine, nor a database connection, etc...
The only two things you need to obtain these services is an autoloader and a container for dependencies, and these are provided.

For example: if you need a template engine, [Twig](http://twig.sensiolabs.org/) (that's my favourite), you have to download it using [Composer](https://getcomposer.org/) or the default [[Autoloader]] and start using it:

```php
<?php

$mf('twig', function () {
    $loader = new Twig_Loader_Filesystem('/path/to/templates');
    $twig = new Twig_Environment($loader, array(
        'cache' => '/path/to/compilation_cache',
    ));

    return $twig;
});

$mf('/', function () use ($mf) {
    echo $mf('twig')->render('index.html.twig', array(
        'foo' => 'bar',
    ));
});

?>
```

## This is a router, not a microframework
Yes, there is a router, but it's not the only thing, please consider the [[Autoloader]], [[Dependency Injection]] and [[Settings]].

## Why Vagrant has so few things?
Because the Vagrant box should be used only for tests/debug, mainly to debug the framework itself. If you want you can develop your application there, but it's not a safe or a performing place.
Consider to download only the `microframework.php` file if you want use it in your application.

## There's a bug/I have a suggestion
Report it or fix/write it, read the [[Contributing]] guidelines and open a pull request. (Thanks)