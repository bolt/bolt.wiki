#### Plugins

Go to Settings > Plugins > Browse

* Silex Plugin
* Symfony Plugin
* Twig Support

#### Files
`~/.gitconfig`
```
[core]
        excludesfile = ~/.gitignore_global
```

`~/.gitignore_global`
```
dump.php
pimple.json
```

#### Pimple Integration

Install `sorien/silex-pimple-dumper` as a global Composer package
```
composer global require sorien/silex-pimple-dumper:^1.0
```
Create the file `dump.php` in your Bolt directory and add:
```php
<?php

require_once getenv('HOME') . '/.composer/vendor/autoload.php';

/** @var \Silex\Application $app */
if (file_exists(__DIR__ . '/app/bootstrap.php')) {
    $app = require_once __DIR__ . '/app/bootstrap.php';
} elseif (file_exists(__DIR__ . '/vendor/bolt/bolt/app/bootstrap.php')) {
    $app = require_once __DIR__ . '/vendor/bolt/bolt/app/bootstrap.php';
} else {
    echo "ABORTING: bootstrap.php not found\n";
}
$app['pimpledump.output_dir'] = __DIR__;

$pdp = new Sorien\Provider\PimpleDumpProvider();
$app->register($pdp);
$app->boot();
$pdp->dump($app);
```

Then run:
```
php dump.php
```