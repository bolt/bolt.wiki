Preparing a Bolt release
========================

Global steps: 

 - Make sure that the code is in a state that's ready for release. Verify this
   with other team members.
 - Update the changelog
 - Update the version as listed in the code itself
 - Tag the release on Github
 - Get the packaging script (if you don't already have it)
 - Package the release
 - Upload the files to bolt.cm/distribution
 - Upload the binaries to the Github Releases
 - Post about the release on bolt.cm
 - Post about the releases on the @boltcm twitter, and the newsfeed that's shown in the Bolt backend. 
 - Update the topics in the IRC channel and Slack channel.

Update Changelog.md
-------------------

Changelog.md should be updated to reflect the latest changes. This can be done
periodically, as we go along, or all in one go, before release.

`#(\d+)` => `[#\1](https://github.com/bolt/bolt/pull/\1)`

Before you tag a release, make sure you've changed the line right below the
version number from 'Not yet released' to 'Released 201X-XX-XX. Notable
changes:'. Commit the changes to git.

Update the version
------------------

Edit `src/Version.php` to have the correct version number. Commit the change to
git.

Tag the release on github
-------------------------

Go to the [Releases][releases] page on Github, and click 'Draft a new release'.
We use the following format for the naming:

 - `Beta release Bolt X.X.X-betaX.` for beta releases.
 - `Maintenance release Bolt X.X.X.` for maintenance releases.
 - `Minor release Bolt X.X.0.` for minor releases according to Semver.
 - `Major release Bolt X.0.0.` for major releases according to Semver.

Make sure the 'Target:'-pulldown is set to the correct version of Bolt that you
wish to tag a release for. In the textfield for the description, paste the raw
Markdown list of all changes, copied from the Changelog.md.

If it's a beta release, be sure to check the 'This is a pre-release'-button. 

Setting up the packaging script
-------------------------------

Run: 

```
https://github.com/bolt/bolt-distribution.git
cd bolt-distribution
```

If you're doing the release from an OSX machine, make sure you've updated
Rsync. The bundled Rsync in the latest OSX is pretty old (v 2.6.9) and will not
work with the packaging script. The latest version that's installable with Brew
is 3.1.2, at the time of this writing.

Packaging the distribution
--------------------------

Edit `package.sh` to edit the line at the top that determines the actual
filename of the packaged `.zip` and `.tgz` files that will be generated.

```
VERSION="3.1.0"

or 

VERSION="3.2.0-beta3"

```

The next step is to run the packaging script, passing in the version you'd want
to package, in the form of a Composer version constraint:

```
sh package.sh 3.0.x

or 

sh package.sh ^3.1

or

sh package.sh ^3.2@beta
```

After running the script, which might take a minute or two, you'll have the
packaged files in the folder `.files/`.

If you're packaging a _stable_ version, you'll need to manually copy the
`.tar.gz` and `.zip` with the version numbers to `bolt-latest.tar.gz` and
`bolt-latest.zip` respectively. Doing this will allow people to copy/paste the
snippet from [docs.bolt.cm][docs] to easily install Bolt.

Upload the files to bolt.cm/distribution
----------------------------------------

You can upload the files to bolt.cm, using scp: 

```
scp files/* bolt@bolt.cm:/home/bolt/sites/bolt.cm/distribution/
```

This assumes - of course - bolt.cm has your SSH key. If it doesn't, one of the
core members will get you set up.

Add the binaries to the release on Github
-----------------------------------------

On the Github [Releases][releases] page, you can add the binaries to a specific
release. The main reason we're doing this, is to prevent people from
downloading a tarball directly from github, expecting it to work.

To do this, edit the release you've just created, and upload the files near the
bottom of the page. After uploading, save the page, and you'll have a result
similar to this:

![screen shot 2016-08-23 at 19 02 59](https://cloud.githubusercontent.com/assets/1833361/17901590/5b563c98-6964-11e6-9946-186ea8575e5a.png)

Post about the release on bolt.cm
---------------------------------

We don't post about every 0.0.1 release on Bolt.cm's news section, because it'd
most likely overwhelm people with the amount of releases. We're doing one every
week, two weeks tops on average.

For some releases, we _do_ post on Bolt.cm. Mainly if it's either a Major or
Minor release (x.0.0, x.y.0) or a security-related release.

The easiest way to do this, is to duplicate one of the news items present in
Bolt. The login is at https://bolt.cm/backend. If you don't yet have access,
ask one of the other core team members.

Regardless of whether or not we post a news item about it, we do need to update
the 'latest version' in two locations:

  - https://bolt.cm/backend/editcontent/blocks/10
  - https://bolt.cm/backend/editcontent/pages/2

Both of those should mention the latest version we've just released. 

Update Twitter and the backend newsfeed
---------------------------------------

Update the twitter feed @boltcm to announce the new release there. If you
don't have access: ask either Bob, Gawain or Phillip.

We should also update the newsfeed that's shown in Bolt's backend. To do this,
create a new post in https://news.bolt.cm/pilex. As with the regular news postings,
we don't do this for every single 0.0.1 update, but it doesn't hurt to keep it
updated regularly.

Update the topics in IRC and Slack
----------------------------------

Finally, we should update the topics in the IRC channel and Slack channel. 

For Slack this is trivial. Just click the message on the top of the screen and
edit it. For IRC you'll need to 'op' yourself in order to change it:

```
/msg ChanServ op #boltcms YourNameHere 
/topic Message-goes-here.
```

A good boilerplate for the message is this, but feel free to tweak it to
circumstances:

```
Welcome to the Bolt CMS community | https://bolt.cm/ | Latest news: Bolt 3.0.12
stable released | Next dev meeting Aug 16 2016 @ 17:30 UTC | 3.1 release
scheduled for 22/08 — Testing welcome.
```

Done
----

After all these steps you're done. Grab yourselves a beer, wine or whatever you
fancy. 🍻 🍷 🍵


[releases]: https://github.com/bolt/bolt/releases
[docs]: https://docs.bolt.cm