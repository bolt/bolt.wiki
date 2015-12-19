#### Plugins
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

`dump.php`
```php
<?php

require_once getenv('HOME') . '/.composer/vendor/autoload.php';

/** @var \Silex\Application $app */
$app = require_once __DIR__ . '/app/bootstrap.php';
$app['pimpledump.output_dir'] = __DIR__;

$pdp = new Sorien\Provider\PimpleDumpProvider();
$app->register($pdp);
$app->boot();
$pdp->dump($app);
```

Run:
```
php dump.php
```