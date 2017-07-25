Preparing a Bolt release
========================

Global steps: 

 - Make sure that the code is in a state that's ready for release. Verify this
   with other team members.
 - Update the changelog
 - Update the version as listed in the code itself
 - Tag the release on GitHub
 - Get the packaging script (if you don't already have it)
 - Package the release
 - Upload the files to bolt.cm/distribution
 - Upload the binaries to the GitHub Releases
 - Post about the release on bolt.cm
 - Post about the releases on the @boltcm Twitter, and the news feed that's shown in the Bolt backend. 
 - Update the topics in the IRC channel and Slack channel.

Update Changelog.md
-------------------

Changelog.md should be updated to reflect the latest changes. This can be done
periodically, as we go along, or all in one go, before release.

To find out the changes by merge between two versions, check git log. e.g. to
list the merge commits between Bolt 3.3.3 and 3.3.4 simply run:

```
git log --merges --oneline v3.3.3..v3.3.4
```

When putting together the changelog, we link to the relevant PR. You can do this
with the following regex:

`#(\d+)` => `[#\1](https://GitHub.com/bolt/bolt/pull/\1)`

All lines should have a prefix like `Added:`, `Fixed:`, `Changed:`, `Deprecation:`
or `Tests:`, and should be in alphabetical order. 

Before you tag a release, make sure you've changed the line right below the
version number from 'Not yet released' to 'Released 201X-XX-XX. Notable
changes:'. Commit the changes to git.

Update the version
------------------

Edit `src/Version.php` to have the correct version number. Commit the change to
git.

Tag the release on GitHub
-------------------------

Go to the [Releases][releases] page on GitHub, and click 'Draft a new release'.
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

The packaging script has its own repo on GitHub: https://GitHub.com/bolt/bolt-distribution

Run: 

```
git clone https://GitHub.com/bolt/bolt-distribution.git
cd bolt-distribution
```

If you're doing the release from an OSX machine, make sure you've updated
`rsync`. The bundled `rsync` in the latest OSX is pretty old (v 2.6.9) and will not
work with the packaging script. The latest version that's installable with Brew
is 3.1.2, at the time of this writing.

Packaging the distribution
--------------------------

The next step is to run the packaging script, passing in the version you'd want
to package. See these examples to pack the latest 3.2.x stable tag or the latest
3.3 beta tag:

```
sh package.sh 3.2

or 

sh package.sh -s beta 3.3
```

After running the script, which might take a minute or two, you'll have the
packaged files in the folder `files/`.

Upload the files to bolt.cm/distribution
----------------------------------------

You can upload the files to bolt.cm, using the provided script: 

```
sh publish.sh
```

This will upload the latest build from `files/` to https://bolt.cm/distribution. 
If you've packaged a _stable_ release, it will automatically link them to 
`bolt-latest.tgz` (and `.zip`, as well the 'flat' files.

This assumes - of course - bolt.cm has your SSH key. If it doesn't, one of the
core members will get you set up.

Add the binaries to the release on GitHub
-----------------------------------------

On the GitHub [Releases][releases] page, you can add the binaries to a specific
release. The main reason we're doing this, is to prevent people from
downloading a tarball directly from GitHub, expecting it to work.

To do this, edit the release you've just created, and upload the files near the
bottom of the page. After uploading, save the page, and you'll have a result
similar to this:

![](https://cloud.githubusercontent.com/assets/1833361/17901590/5b563c98-6964-11e6-9946-186ea8575e5a.png)

Post about the release on bolt.cm
---------------------------------

We don't post about every 0.0.1 release on Bolt.cm's news section, because it'd
most likely overwhelm people with the amount of releases. We're doing one every
week, two weeks tops on average.

For some releases, we _do_ post on Bolt.cm. Mainly if it's either a major or
minor release (x.0.0, x.y.0) or a security-related release.

The easiest way to do this, is to duplicate one of the news items present in
Bolt. The login is at https://bolt.cm/backend. If you don't yet have access,
ask one of the other core team members.

Regardless of whether or not we post a news item about it, the "latest version"
on the site is updated automatically. This is done by the 'publish' process.

Update Twitter and the backend news feed
---------------------------------------

Update the Twitter feed @boltcm to announce the new release there. If you
don't have access: ask either Bob or Gawain.

We should also update the news feed that's shown in Bolt's backend. To do this,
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

**NOTE:** To gain 'op' status, you will need to be a channel founder. Ask either
Bob or Gawain to grant 'op' to you in this case.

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


[releases]: https://GitHub.com/bolt/bolt/releases
[docs]: https://docs.bolt.cm
