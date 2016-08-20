## Introduction

This is intended to document the steps involved in doing a release of Bolt.

### Assumptions

#### Tracker
A [GitHub issue](https://github.com/bolt/bolt/issues) used to list and record open, closed, and moved issues.

```
Open
-------

- #1000 A koala ate my Clippy
- #1555 History in the making **[Fixed in #1234]**

Closed
---------

- ~~#1111 Dude, where's my car?~~ **[Fixed in #2468]**

Moved
---------

- #1 Port Bolt to Go to keep [BoltIssueBall] happy https://github.com/bolt/bolt/issues/1 **[Moved to X.Y]**
```

* Tracker cleared
  * Tracker points marked as "moved", have tracking points added to next appropriate tracker ()
* 

## Alpha & Beta

## Stable
 - Merge development branch to master
 - ~~Update `$values['bolt_version']` and `$values['bolt_name']` in `src/Application.php`~~
 - Run unit tests
 - Execute test schedule
 - Tag this change as 'bolt_version'
 - Push to GitHub
 - Create archives
