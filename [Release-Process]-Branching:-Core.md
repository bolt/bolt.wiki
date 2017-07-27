New branch preparation
======================

This process describes required steps in the Bolt release process, specifically 
the [bolt/bolt](https://github.com/bolt/bolt) repository.

Assuming the following in examples below:
- Local `upstream` branch is `git@github.com:bolt/bolt.git`
- Branches for `bolt/bolt`:
  - Stable: `3.3`
  - Beta: `3.4`
  - Alpha: `3.x`

### Branch present Bolt-stable 

Release branch for bolt/bolt stable is master, until the next beta, then
branched from master if not previously

## Getting local branch:

```
git remote update --prune
git checkout -b release/3.3 upstream/release/3.3
git push --set-upstream upstream release/3.3
```

## Stable branch

### Update `composer.json` branch alias 

```
    "extra": {
        "branch-alias": {
            "dev-3.3": "3.3.x-dev"
        }
    }
```

### Update Version.php

Once the branch has been merged initially, the alpha number should be bumped. Usually this 
will be from 0 to 1.

```
    const VERSION = '3.3.0';
```


## Beta branch

### Update `composer.json` branch alias 

```
    "extra": {
        "branch-alias": {
            "dev-3.4": "3.4.x-dev"
        }
    }
```

### Update Version.php

Beta branch should be now set to beta0 of the next minor version number.

```
    const VERSION = '3.4.0 beta 0';
```

### Update changelog.md

Add the new development version title

```
Bolt 3.4-dev
-----------

- 

Bolt 3.3.0
-----------
```

## Alpha branch

### Update `composer.json` branch alias 

```
    "extra": {
        "branch-alias": {
            "dev-3.x": "3.5.x-dev"
        }
    }
```

### Update Version.php

Beta branch should be now set to alpha0 of the next minor version number.

```
    const VERSION = '3.5.0 alpha 0';
```

Updating Bolt.cm
================

In the `docs.bolt.cm/api-docs-generator/app/config/config.yml` file, the new branch(es) added.

In the `docs.bolt.cm/production/app/config/config.yml` file, the new stable version set.

