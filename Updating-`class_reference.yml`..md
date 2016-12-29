To update the `class_reference.yml` file, do the following:

 - Make a checkout of the version you'd like to update the `class_reference.yml` file for
 - Make sure it doesn't have any extensions installed. 
 - Update `pimple.json`, as described [here](https://github.com/bolt/bolt/wiki/Developing-Bolt-in-PHPStorm).
 - Run `dump_classreference.php`
 - Overwrite the `class_reference.yml` file in the appropriate folder, like `var/versions/3.2/class_reference.yml`.

--- 

Contents of `dump_classreference.php`:

```php
<?php

// Note: before use, make sure you've run `php dump.php` first, to generate an
// updated `pimple.json`.

use Symfony\Component\Yaml\Yaml;

function getClassFilename($item)
{
    $basepath = __DIR__ . '/';

    if ($item['type'] == 'class') {
        $temp = new ReflectionClass($item['value']);
        $file = str_replace($basepath, '', $temp->getFilename());
    } else {
        $file = '';
    }

    return $file;
}

function refSort($a, $b)
{
    return strcmp($a['name'], $b['name']);
}


$app = require_once __DIR__ . '/app/bootstrap.php';
$app->boot();

$json = json_decode(implode('', file('./pimple.json')), true);

foreach ($json as $key => $item) {
    if (is_array($item['value']) && !empty($item['value'])) {
        foreach ($item['value'] as $subkey => $subitem) {
            $subitem['name'] = $item['name'] . " -&gt; " . $subitem['name'];
            $subitem['file'] = getClassFilename($subitem);

            if ($subitem['value'] != 'Bolt\Storage\Database\Schema\Table\ContentType') {
                $result[] = $subitem;
            }
        }
        $item['value'] = '<em>(array, see children below)</em>';
    }
    $item['file'] = getClassFilename($item);
    if (is_array($item['value'])) {
        $item['value'] = '(array)';
    }
    $result[] = $item;
}

usort($result, "refSort");

$yaml = Yaml::dump($result);

file_put_contents('class_reference.yml', $yaml);

```
