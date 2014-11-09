# Bolt V2 – The Final Sprint

Scheduled to go beta by the end of August 2014. Here is a current list of outstanding todos and issues to be picked up prior to first release of Bolt 2.0.


### Admin Theme

_**Tickets to address:**_

* <s>Using twig {% extends %}</s> — [#302](https://github.com/bolt/bolt/issues/302)

* <s>New backend UI, using Bootstrap 3</s> — [#686](https://github.com/bolt/bolt/issues/686)

* <s>Tabs "add" feature suggestion</s> — [#1115](https://github.com/bolt/bolt/issues/1115)

* Backend templating — [#1173](https://github.com/bolt/bolt/issues/1173)


### Frontend Theme

_**Tickets to address:**_

* <s>Accessing taxonomy contents in templates</s> — [#1222](https://github.com/bolt/bolt/issues/1222)

* <s>Moving theme2014 into the repo</s> — [#1319](https://github.com/bolt/bolt/issues/1319)

* <s>Update documentation to clarify base-2014 submodule</s> — [#1357](https://github.com/bolt/bolt/issues/1357)


### Refactoring

_**Tickets to address/discard:**_

* "current" filter needs a little enhancing — [#610](https://github.com/bolt/bolt/issues/610)

* Refactor Storage.php to separate concerns — [#687](https://github.com/bolt/bolt/issues/687)

* Refactor Content object — [#691](https://github.com/bolt/bolt/issues/691)

* <s>The "preview" of the slug doesn't yet handle slugs that aren't based on title-like fields properly</s> — [#567](https://github.com/bolt/bolt/issues/567)

* <s>routing.yml breaks sitemap.xml requests</s> — [#841](https://github.com/bolt/bolt/issues/841)

### Extension Marketplace

Taken primarily from: https://github.com/bolt/bolt/issues/1392.

1. Ensure backward compatible autoloading with current extension setup.

2. Use composer.json as primary info provider, support install scripts to copy assets into public directory.

3. For the repository side, need to add support for Git hooks add some auth for extension owners and and admin auth so the submitted extensions can be managed.

4. Design theme for the Extension browser, currently based on default Foundation 5.

5. Write some documentation about how to submit an extension, how to format composer.json file, finalise the official composer.json format (maybe deprecate the extension `info()` method in favour of using only composer)

6. Security check to make sure no unescaped parameters are passed.

7. Documentation for the Extensions site.

_**Tickets to address/discard:**_

* <s>Create a "marketplace" of some sorts to keep a list of available extensions</s> — [#689](https://github.com/bolt/bolt/issues/689)

* <s>Installation / updating of extensions.</s> — [#688](https://github.com/bolt/bolt/issues/688)

* <s>Bolt fails to automatically enable extensions with the default permissions</s> — [#832](https://github.com/bolt/bolt/issues/832)

* <s>It should be possible for extensions to add 'nut' commands</s> — [#851](https://github.com/bolt/bolt/issues/851)


### Bolt.cm / Docs

_**Tickets to address/discard:**_

* Update "about" page to reflect new dependencies. — [#1376](https://github.com/bolt/bolt/issues/1376)

* Documentation is not up to date / complete / sufficient — [#75](https://github.com/bolt/bolt-docs/issues/75)


### Uploads

* <s>Async controller needs to be converted to use namespaces/path for operations</s>

* <s>The `files()` method in `Controllers\Backend` needs to delegate to the Upload Handler.</s>

* <s>Merge in as an option (for developers) the Flysystem Container that allows alternative upload filesystems.</s> 

* <s>Make the above configurable per-namespace as in outcome of ticket 1393 below.</s>

_**Tickets:**_

* <s>Discussion: Definition of upload prefix in contenttypes.yml needed</s> — [#1393](https://github.com/bolt/bolt/issues/1393)


### Thumbnails

_**Tickets:**_

* Preserve gif animation when creating thumbs. — [#1381](https://github.com/bolt/bolt/issues/1381)

* <s>Question on Thumbnail Caching</s> — [#1398](https://github.com/bolt/bolt/issues/1398)
