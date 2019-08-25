## There isn't a template engine, nor a database connection, etc...
The only two things you need to obtain these services is an autoloader and a container for dependencies, and these are provided.

For example: if you need a template engine, [Twig](http://twig.sensiolabs.org/) (that's my favourite), you have to download it using [Composer](https://getcomposer.org/) or the default [[Autoloader]] and start using it:

```php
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
```

## This is a router, not a microframework
Yes, there is a router, but it's not the only thing, please consider the [[Autoloader]], [[Dependency Injection]] and [[Settings]].

## There's a bug/I have a suggestion
Report it or fix/write it, read the [[Contributing]] guidelines and open a pull request. (Thanks)

Following the original idea, nothing was defined in the test environment.
The framework is tested using Travis CI and [phpt files](http://qa.php.net/phpt_details.php) through PHPUnit.

[![Build Status](https://travis-ci.org/EmanueleMinotto/crystal.svg?branch=master)](https://travis-ci.org/EmanueleMinotto/crystal)