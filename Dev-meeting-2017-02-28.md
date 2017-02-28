Agenda
======

 * ~~Beta 2~~ Beta 3 progress (@BobdenOtter)
 * Tidying up local extensions/docs, easing some of the migration issues (@rossriley) 
 * Live editor modals (#6192) — reject or move to v4 (@GawainLynch)
   * lot of functionality requires new layer
   * no sponsor and last update 11 January

e.g.
 * Status on drop bear invasion (@YourGitHubID)

Actionable Items
================

 * 

Outcomes
========

 * 

Log
===

Starting at: http://boltcms.slackarchive.io/development/-/1487890874.00631/1488307898.006411/1488306645006348/

```
bob [7:30 PM] 
Ping @channel

carson [7:30 PM] 
o/

ross [7:31 PM] 
evening all

bob [7:31 PM] 
Ok, guess Gawain is still asleep, as he should be, since it's 05:30 where he is, I believe.

[7:31]  
Let's proceed this week without him, he can read the log.

[7:31]  
First up on the agenda:

[7:31]  
> Beta 2 Beta 3 progress (@BobdenOtter)

sahassar [7:32 PM] 
pong

bob [7:32 PM] 
We've made a few nice improvements and fixes since last week.. I'm still buried in work though, so didn't get around to doing the write-up

[7:33]  
We've also fixed a sneaky bug in the packaging script, so I suggest to pack a 3.3 beta 3 on the hush-hush, as well as a 3.2.8 soon.

[7:33]  
both the beta and stable packages were affected by said bug.

[7:34]  
.. unless somebody objects, that is. :slightly_smiling_face:

carson [7:34 PM] 
Can those tags wait on the cookie_domain bug @sahassar  opened?

bob [7:34 PM] 
certainly..

[7:35]  
Is there an ETA on that one?

carson [7:35 PM] 
Need to talk to Gawain about it first, but hopefully today or tomorrow

bob [7:36 PM] 
Ok, cool.

[7:36]  
Next point:

[7:36]  
> Tidying up local extensions/docs, easing some of the migration issues (@rossriley)

[7:36]  
So far, I think they're coming along nicely. (edited)

ross [7:37 PM] 
I wanted to have a quick discussion on whether we need to address the lack of asset syncing

bob [7:37 PM] 
@ross  I'm leaning towards "no", for now.

[7:38]  
local extensions are/should be site specific, so the dev can put their own stuff in `public/`

ross [7:38 PM] 
I've just got an eye on the support time we might have to spend as people upgrade to 3.3

bob [7:38 PM] 
Or, differently put: I'd rather have _no_  automatic sync, than a quickly done one.

[7:39]  
I'm in favor of going for 3.3 without it, and if people are annoyed, we'll make a proper one for 3.4

ross [7:39 PM] 
ok

[7:40]  
if we recommend symlinks.... is that going to throw up any issues with the filesystem stuff?

bob [7:40 PM] 
We should _document_  the lack of syncing assets though.. that's a valid point

[7:40]  
in my experience: Symlinks + flysystem = that cartoon of that dog on fire.

ross [7:40 PM] 
ordinarily I'd just symlink public/extensions/vendor/name to the equivalent real folder

carson [7:41 PM] 
Yeah that’s not going to work well

[7:41]  
Is this just for development or for production?

bob [7:41 PM] 
carson We shouldn't see them as completely separate

carson [7:41 PM] 
If it’s for development we can just have a route that returns the asset

bob [7:42 PM] 
esp. the people who will make good use of "local extensions" are also the people who often don't have a strict seperation between DEV, ACC and PROD. :wink:

carson [7:42 PM] 
Although that may not work well if we are trying to do filesystem checks as well

[7:43]  
So maybe a nut command that does the sync manually?

bob [7:43 PM] 
carson I would like that.

[7:44]  
but again: Either we make sure it's robust, or postpone to 3.4..

[7:44]  
A buggy implementation will require _more_  support than no implementation

ross [7:45 PM] 
yes as a possible solution I was thinking of making a nut command that mirrors the folders...

carson [7:45 PM] 
What’s the source folder though?

bob [7:46 PM] 
:crystal_ball:

ross [7:46 PM] 
when you drop the composer.json it's not always obvious

carson [7:46 PM] 
Oh right we did standardize that for composer.

[7:46]  
Not with our ext interface though

ross [7:46 PM] 
we had a bolt-assets extra config i think

[7:47]  
I mean, we could add to the interface, getAssetDirectories()

[7:47]  
that returns an array of relative folders

[7:47]  
but, more work that we don't have time for 3.3

bob [7:47 PM] 
Agreed.

[7:48]  
Let's roll with what we have, and add some sort of asset sync for 3.4, if needed.

[7:48]  
(or perhaps we should suggest to people to just put their local extensions inside the webroot... )

[7:48]  
:runner:

[7:49]  
Kidding aside, we'll decide if we need one, based on experience after 3.3 final.

[7:49]  
Next point:

[7:49]  
> Live editor modals (#6192) — reject or move to v4 (@gawainlynch)

boltissueball [7:49 PM] 
#6192 [open] [WIP] Live editor modals https://github.com/bolt/bolt/pull/6192

bob [7:50 PM] 
Gawain is not here, so let's keep this one on the agenda until next week, ok?

[7:51]  
No objections it seems, moving on..

[7:51]  
Anyone have any final issues to raise for right now?

ross [7:51 PM] 
I can't think of anything too pressing

bob [7:51 PM] 
Okido.. @sahassar, @carson  ?

sahassar [7:52 PM] 
Nope :slightly_smiling_face:

carson [7:52 PM] 
I don’t think so

bob [7:52 PM] 
Ok, in that case `</meeting>`

[7:52]  
#beer

boltissueball [7:52 PM] 
$this->app['bartender']->setDrink('beer')->setTab('bob')->serveAll();

ross [7:52 PM] 
#beer #beer

boltissueball [7:52 PM] 
$this->app['bartender']->setDrink('beer')->setTab('ross')->serveAll();
```
