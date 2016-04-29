The crystal microframework offers some utilities, like the [[404]] route.

These utilities are really simple and are defined like the [[Settings]] and [[Dependency Injection]] items.

Currently defined utilities are:

``` php
$server = $mf('server');

var_dump($server['SERVER_NAME']); // localhost

$mf('get') // -> $_GET
$mf('post') // -> $_POST
$mf('cookie') // -> $_COOKIE
$mf('env') // -> $_ENV
$mf('request') // -> $_REQUEST
$mf('server') // -> $_SERVER
```