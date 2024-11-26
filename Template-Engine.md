The [template engine](https://en.wikipedia.org/wiki/Template_processor) is a super simple way to build user interfaces.

Consider this example: you just want to display an HTML output with a variable name.

Create a file `example.html.php` with the following content:

```html
<!doctype html>
<html>
    <head>
        <title>crystal template engine</title>
    </head>
    <body>
        <p>Hello <?php echo $name; ?>!</p>
    </body>
</html>
```

and render it with the following code:

```php
$mf(function () use ($mf) {
    $tpl = $mf('template_engine');

    echo $tpl('example.html.php', array(
        'name' => 'user',
    ));
});
```

The output you'll obtain is: `Hello user!`