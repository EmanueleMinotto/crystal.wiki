Hello World
```php
$mf = require_once('crystal.php');

$mf('/', function () {
    echo 'Hello World!';
});
```

second argument must be [callable](http://php.net/manual/en/language.types.callable.php), so you can use
```php
$mf('/', function () { /* ... */ });
$mf('/', 'function');
$mf('/', array($object, 'method'));
$mf('/', array('Class', 'staticMethod'));
$mf('/', 'Class::staticMethod');
$mf('/', $object); // Used with __invoke
```

HTTP request methods are the third parameter and are controlled using a regular expression.
```php
$mf('/', function () {
    echo 'Hello ' . $_POST['name'] . '!';
}, 'POST');
```

```php
$mf('/', function () {
    echo 'Hello ' . $_SERVER['REQUEST_METHOD'] . '!';
}, 'GET|POST');
```

Routes are defined using a regular expression too.
```php
$mf('/hello/world', function () {
    echo 'Hello ';
});
$mf('/hello(.*)', function () {
    echo 'World!';
});
// Output: Hello World!
```

Use [named subpatterns](http://php.net/manual/en/regexp.reference.subpatterns.php) to define parameters order.
```php
$mf('/(?P<user>[^\/]+)/(?P<verb>[^\/]+)', function ($verb, $user) {
    echo 'Output: ' . $verb . ' ' . $user . '!';
});

// http://localhost/bob/hello
// Output: hello bob!
```

**Attention:** don't forget to configure your [[webserver|Webserver Configuration]]!