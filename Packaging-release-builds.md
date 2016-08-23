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

In the textfield for the description, paste the raw Markdown list of all
changes, copied from the Changelog.md.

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

Edit `package.sh` to edit the line at the top that determines the actual filename of the packaged `.zip` and `.tgz` files that will be generated.

```
VERSION="3.1.0"

or 

VERSION="3.2.0-beta3"

```

The next step is to run the packaging script, passing in the version you'd want to package, in the form of a Composer version constraint:

```
sh package.sh 3.0.x

or 

sh package.sh ^3.1

or

sh package.sh ^3.2@beta
```

After running the script, which might take a minute or two, you'll have the packaged files in the folder `.files/`. 

Upload the files to bolt.cm/distrubution
----------------------------------------

You can upload the files to bolt.cm, using scp: 

```
scp files/* bolt@bolt.cm:/home/bolt/sites/bolt.cm/distribution/
```

This assumes - of course - bolt.cm has your SSH key. If it doesn't, one of the core members

[releases]: https://github.com/bolt/bolt/releases
