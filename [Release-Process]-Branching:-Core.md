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

### Update `composer.json`

Start in the `master` branch.

```
git checkout master
```

#### Update branch alias 

Update the branch alias for `dev-master` to match the constraint in core,
i.e. `bolt/bolt`

##### New release branch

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

##### Master branch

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
