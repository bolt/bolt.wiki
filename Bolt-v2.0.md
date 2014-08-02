# Bolt V2 - The Final Sprint

Scheduled to go beta by the end of August 2014. Here is a current list of outstanding todos and issues to be picked up prior to first release of Bolt 2.0.


### Admin Theme

**Tickets to address:**
* https://github.com/bolt/bolt/issues/302
* https://github.com/bolt/bolt/issues/686
* https://github.com/bolt/bolt/issues/1115
* https://github.com/bolt/bolt/issues/1173

### Frontend Theme


**Tickets to address:**
* https://github.com/bolt/bolt/issues/1222
* <s>https://github.com/bolt/bolt/issues/1319</s>
* <s>https://github.com/bolt/bolt/issues/1357</s>


### Refactoring



**Tickets to address/discard:**

* https://github.com/bolt/bolt/issues/610
* https://github.com/bolt/bolt/issues/687
* https://github.com/bolt/bolt/issues/691
* https://github.com/bolt/bolt/issues/567
* https://github.com/bolt/bolt/issues/841

### Extension Marketplace

Taken primarily from: https://github.com/bolt/bolt/issues/1392.

1. Ensure backward compatible autoloading with current extension setup.
2. Use composer.json as primary info provider, support install scripts to copy assets into public directory.
3. For the repository side, need to add support for Git hooks add some auth for extension owners and and admin auth so the submitted extensions can be managed.
4. Design theme for the Extension browser, currently based on default Foundation 5.
5. Write some documentation about how to submit an extension, how to format composer.json file, finalise the official composer.json format (maybe deprecate the extension `info()` method in favour of using only composer)
6. Security check to make sure no unescaped parameters are passed.
7. Documentation for the Extensions site.

**Tickets to address/discard:**

* https://github.com/bolt/bolt/issues/689
* https://github.com/bolt/bolt/issues/688
* https://github.com/bolt/bolt/issues/832
* https://github.com/bolt/bolt/issues/851

### Bolt.cm / Docs

**Tickets to address/discard**

* https://github.com/bolt/bolt/issues/1376
* https://github.com/bolt/bolt-docs/issues/75

### Uploads

<s>Async controller needs to be converted to use namespaces/path for operations</s>

<s>The `files()` method in `Controllers\Backend` needs to delegate to the Upload Handler.</s>

<s>Merge in as an option (for developers) the Flysystem Container that allows alternative upload filesystems.</s> 

<s>Make the above configurable per-namespace as in outcome of ticket 1393 below.</s>

**Tickets:**

* <s>https://github.com/bolt/bolt/issues/1393</s>

### Thumbnails



**Tickets:**

* https://github.com/bolt/bolt/issues/1381
* <s>https://github.com/bolt/bolt/issues/1398</s>
