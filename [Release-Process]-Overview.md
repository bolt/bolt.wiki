## Introduction

This is intended to document the steps invovled in doing a release of Bolt

## Alpha & Beta

## Stable
 - Merge development branch to master
 - ~~Update `$values['bolt_version']` and `$values['bolt_name']` in `src/Application.php`~~
 - Run unit tests
 - Execute test schedule
 - Tag this change as 'bolt_version'
 - Push to GitHub
 - Create archives
