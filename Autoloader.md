Autoloader extends the [PSR-0](https://github.com/php-fig/fig-standards/blob/master/accepted/PSR-0.md) standard.

It uses PHP [SPL extensions](http://it1.php.net/manual/en/function.spl-autoload-extensions.php) and `include_path` directories.

## Usage
Add a local directory
```php
<?php

$p = ini_get('include_path');

ini_set('include_path', $p . PATH_SEPARATOR . 'vendor/path');
```

Add a remote repository
```php
<?php

$p = ini_get('include_path');

ini_set('include_path', $p . PATH_SEPARATOR . 'https://raw.github.com/fabpot/Pimple/master/lib/');
```

Get a class
```php
<?php

// get_include_path() == '.;https://raw.github.com/fabpot/Pimple/master/lib/;/var/www/'
// spl_autoload_extensions() == '.php,.class.php'

require_once 'microframework.php';

// The autoloader looks for:
// 1. ./Bar/Foo.php
// 2. ./Bar/Foo.class.php
// 3. https://raw.github.com/fabpot/Pimple/master/lib/Bar/Foo.php (accepted only if response code is 200)
// 4. https://raw.github.com/fabpot/Pimple/master/lib/Bar/Foo.class.php (like above)
// 5. /var/www/Bar/Foo.php
// 6. /var/www/Bar/Foo.class.php
$Foo = new Bar\Foo;
```

Another example
```php
<?php

// get_include_path() == '.;https://raw.github.com/fabpot/Pimple/master/lib/;/var/www/'
// spl_autoload_extensions() == '.php,.class.php'

require_once 'microframework.php';

// The autoloader looks for https://raw.github.com/fabpot/Pimple/master/lib/Pimple.php
// and download it in the sys_get_temp_dir() (if it is writable)
$Pimple = new Pimple;
```

To download libraries in one of the include_path directories add `set_time_limit(0)`.

Download a class
```php
<?php

set_time_limit(0);

// get_include_path() == '.;https://raw.github.com/fabpot/Pimple/master/lib/;/var/www/'
// spl_autoload_extensions() == '.php,.class.php'

require_once 'microframework.php';

// The autoloader looks for https://raw.github.com/fabpot/Pimple/master/lib/Pimple.php
// and download it (creating the library structure) in:
// 1. . (current directory) if the directory is writable
// 2. /var/www/ if the directory is writable
$Pimple = new Pimple;
```

## Remote usage
These recommendations are based on last example.

 * if none of those directories is writable (and the library isn't on the filesystem) the library will not be included
 * if only the `sys_get_temp_dir()` is writable Pimple will be downloaded every time
 * if `/var/www/a/b.php` use the autoloader to download Pimple in `/var/www/a/Pimple.php`, other files like `/var/www/c/d.php` will not see it and download it again.
*Suggestion*: always download libraries in the document root
 * if you set the include_path in this way `https://raw.github.com/fabpot/Pimple/master/lib/;.` and the current directory is writable, Pimple will be downloaded and written every time