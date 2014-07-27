```php
<?php
// Source code on 2012-01-01
$mf('/([a-zA-Z]+)', function ($name) {
  echo 'Hi ' . $name;
}, 'GET|POST');
?>
```

If after some time this microframework will change adding the possibility to set the method as an array
```php
<?php
// Source code of 2013-01-01 (current)
$mf('/([a-zA-Z]+)', function ($name) {
    echo 'Hello ' . $name;
}, array('GET', 'POST'));
?>
```

old things can be saved changing variable names
```php
<?php
// Source code of 2013-01-01 (current)
$mf('/([a-zA-Z]+)', function ($name) {
    echo 'Hello ' . $name;
}, array('GET', 'POST'));

// Source code of 2012-01-01
$mf_old('/([a-zA-Z]+)', function ($name) {
    echo 'Hi ' . $name;
}, 'GET|POST');
?>
```

This is used for a fast replacement of old `$mf` functions in your codebase by replacing the variable,
when you've done and started relaxing you can update your old source.
```php
<?php
// Source code of 2013-01-01 (current)
$mf('/([a-zA-Z]+)', function ($name) {
    echo 'Hello ' . $name;
}, array('GET', 'POST'));

// Source code of 2012-01-01
// updated on 2013-01-02 to current version
$mf('/([a-zA-Z]+)', function ($name) {
    echo 'Hi ' . $name;
}, array('GET', 'POST'));
?>
```

Backward compatibility is not guaranteed forever, of course.