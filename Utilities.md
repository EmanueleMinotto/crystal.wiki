The crystal microframework offers some utilities, like the [[404]] route.

These utilities are really simple and are defined like the [[Settings]] and [[Dependency Injection]] items.

Currently defined utilities are:

``` php
$server = $mf('server');

var_dump($server['SERVER_NAME']); // localhost

$mf('get') // -> $_GET (with double access)
$mf('post') // -> $_POST (with double access)
$mf('cookie') // -> $_COOKIE (with double access)
$mf('env') // -> $_ENV (with double access)
$mf('request') // -> $_REQUEST (with double access)
$mf('server') // -> $_SERVER (with double access)

$mf('utils:double-access'); // -> Closure containing the double access utility

$data = array( ... );
$data = $mf('utils:double-access', $data); // shortcut for the double access utility
```