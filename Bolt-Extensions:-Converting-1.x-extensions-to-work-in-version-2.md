The release of Bolt 2.0 includes an upgrade of the way extensions and themes are managed and installed, the main code structure stays the same but if you create or manage an existing extension there will be a few upgrade steps needed before you can use them.

## 1. Package description File

Bolt now uses <a href="https://getcomposer.org/">Composer</a> to manage the install and also the meta information about your extension. You will need to create a `composer.json` file in the root of your project. See the extensions page for full documentation.

## 2. Autoloading responsibility

Previously, Bolt took care of finding and managing your extensions. Now your extension must be able to register itself. The only way to do this is by adding an autoload file to your `composer.json` file. This will look something like this:

```
.....
"autoload": {
        "files": [
            "init.php"
        ]
.....
```
This file will be run when a Bolt app is created and will be passed a single variable `$app`. All you need to do in this file is register your extension, and declare any namespaces. Here's an example of how the SeaOfClouds Tweet Widget registers itself.

```
//init.php
<?php

use SeaOfCloudsWidget\Extension;

$app['extensions']->register(new Extension($app));

```

Try and avoid doing anything else in this file, your extension's `initialize()` method will still be called and this is where you should do any more complicated setup.

## 3. Changes to the Extension Interface

One additional method has been added to the `BaseExtensionInterface` which you will need to implement. An extra method `getName()` gives the Extensions manager an access key to refer to the extension. This will need to return a string. For example:
```
    public function getName()
    {
        return "boltwidget";
    }
```


## 4. PSR-4 Namespaces

The new marketplace will only load classes to <a href="http://www.php-fig.org/psr/psr-4/">PSR-4 autoload specification</a>. If your initialisation script needs to load other classes within the extension source code you will need to specify this in the `composer.json` file. If this is the case, your autoload section will need to look like the following:

```
"autoload": {
    "files": [
        "init.php"
    ],
    "psr-4": {
        "Myextension\\": ""
    }
},
```

## 5. PSR-4 and Case Sensitivity

Please also check the case-sensitivity of your class names to ensure they can be PSR-4 loaded. Previously extensions were named as lowercase `extension.php` but if you use the recommended init file above then the line `new Extension($app)` will try to load an uppercase `Extension.php` file.