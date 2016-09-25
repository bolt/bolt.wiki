New branch preparation
======================

This process describes required steps in the Bolt release process, specifically 
the [bolt/bolt](https://github.com/bolt/bolt) repository.

Assuming the following in examples below:
- Local `origin` is git@github.com:bolt/bolt.git
- Release branch for bolt/bolt stable is master, until the next beta, then 
  branched from master if not previously
- "3.0" is stable and "3.1" is new beta

### Branch present Bolt-stable 

Release branch for bolt/bolt stable is master, until the next beta, then
branched from master if not previously

To update `bolt/bolt`:

```
git fetch --all
git checkout -b release/3.0 origin/master
git push --set-upstream origin release/3.0
git checkout master
```

## New release branch

### Update `composer.json` branch alias 

From:
```
    "extra": {
        "branch-alias": {
            "dev-master": "3.1-dev"
        }
    }
```

To:
```
    "extra": {
        "branch-alias": {
            "dev-release/3.1": "3.1-dev"
        }
    }
```

### Update Version.php

Once the branch has been merged initially, the alpha number should be bumped. Usually this 
will be from 0 to 1.

```
    const VERSION = '3.1.0 alpha 1';
```


## Master branch

### Update `composer.json` branch alias 

From:
```
    "extra": {
        "branch-alias": {
            "dev-master": "3.1-dev"
        }
    }
```

From:
```
    "extra": {
        "branch-alias": {
            "dev-master": "3.2-dev"
        }
    }
```

### Update Version.php

Master branch should be now set to alpha0 of the next minor version number.

```
    const VERSION = '3.2.0 alpha 0';
```

### Update changelog.md

Add the new development version title

```
Bolt 3.2-dev
-----------

- 

Bolt 3.1.0
-----------
```

Updating Bolt.cm
================

In the `dev.bolt.cm` directory, the following scripts need the new branch added:
 * `sami/sami-config-bolt-api.php`
 * `sami/sami-config-bolt-api-internal.php` 


Also a local release branch tracking origin needs to be created in the `repository/` directory (clone of `bolt/bolt`)
