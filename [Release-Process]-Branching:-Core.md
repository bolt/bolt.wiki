New branch preparation
======================

Update Composer Install 
-----------------------

This process describes required steps in the Bolt release process, specifically 
the [bolt/composer](https://github.com/bolt/composer) repository.

Assuming the following in examples below:
- Local `origin` is git@github.com:bolt/bolt.git
- Release branch for bolt/bolt stable is master, until the next beta, then 
  branched from master if not previously
- "3.0" is stable and "3.1" is new beta

### Branch present Bolt-stable 

Release branch for bolt/bolt stable is master, until the next beta, then
branched from master if not previously

To update `bolt/composer/install`:

```
git pull --rebase
git checkout -b release/3.0 master
git push --set-upstream origin release/3.0
git checkout master
```

### Update `composer.json`

Start in the `master` branch.

```
git checkout master
```

#### Update branch alias 

Update the branch alias for `dev-master` to match the constraint in core,
i.e. `bolt/bolt`

```
    "extra": {
        "branch-alias": {
            "dev-master": "3.1-dev"
        }
    }
```
