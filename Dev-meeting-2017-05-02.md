Agenda
======

 * 3.3 Public Beta progress [see tracker #6001](https://github.com/bolt/bolt/issues/6001) (@Bob)
 * Move 3.4 to beta immediately after 3.3.0 release, and feature work to 3.x branch. Goal: 3.4.0 release 4 weeks after 3.3.0 (@GawainLynch)
   * Maintain bugfix support on 3.2 until 3.4.0
 * Deprecating `{{ link() }}` Twig function, see http://symfony.com/blog/new-in-symfony-3-3-weblink-component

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

```
19:32]  
gawainlynch ping @bob @carson @ross @sahassar

[19:32]  
ross Hello

[19:32]  
sahassar pong
19:32]  
bob 
 Here

[19:33]  
gawainlynch OK … so the becoming-regular one of the rank: 3.3 Public Beta progress see tracker #6001 (@bob)

[19:33]  
boltissueball #6001 [open] [Tracker] Bolt 3.3 Release Blocking Issues https://github.com/bolt/bolt/issues/6001

[19:33]  
carson Working on script handler currently!

[19:34]  
gawainlynch Waiting on Carson for bolt/collection tagging, and ^

[19:34]  
carson It’s getting very close

[19:34]  
bob 
 Good stuff!

[19:34]  
gawainlynch OK, so this leads into: Move 3.4 to beta immediately after 3.3.0 release, and feature work to 3.x branch. Goal: 3.4.0 release 4 weeks after 3.3.0

[19:34]  
bob 
 Bolt/collection is really nice btw


[19:35]  
before we move on..

[19:35]  
gawainlynch Sorry, Bob … floor's yours

[19:35]  
bob 
 Extensions have $this->getConfig(),

[19:35]  
which returns a plain array.

[19:36]  
You can override it to get a parameter bag or Bag back

[19:36]  
But, I think we should move to it being the latter as the standard,

[19:36]  
gawainlynch BC

[19:37]  
bob 
 but I assume we can do that in 4.0 only, right

[19:37]  
gawainlynch Yeah, an array type hint will burn you

[19:37]  
bob 
 Unless we add a $this->getConfigBag() to it.

[19:37]  
carson I almost want to wait on that until after config refactor

[19:37]  
we may have a different API then for extensions

[19:37]  
gawainlynch ^

[19:38]  
bob 
 Ok, no rush though.. Just wanted to have mentioned it. :slightly_smiling_face:

[19:38]  
gawainlynch I have had extensions targeted for them for a while

[19:38]  
sahassar :+1: for it when it's time :slightly_smiling_face:

[19:39]  
gawainlynch So … releases and branches

[19:39]  
bob 
 Okido

[19:39]  
gawainlynch Anyone object to a short-cycle 3.4 as above?

[19:39]  
bob 
 Not at all

[19:40]  
ross Yes I'm :+1:

[19:40]  
carson Just hope I can get translations done in time

[19:40]  
bob 
 if not, we can bump that to 3.5 imho.. Numbers are free.

[19:40]  
ross I accidentally misjudged the release schedule and have a 3.4 project going live soon anyway.

[19:41]  
gawainlynch Carson, we can be a little flexible on that … a little … but otherwise lets aim for 3.5

[19:41]  
ross So I've done some testing :grinning:

[19:41]  
carson Bokay (edited)

[19:41]  
gawainlynch @ross About to go live with 3.4 too :slightly_smiling_face:

[19:42]  
Last one on the list: Deprecating {{ link() }} Twig function, see http://symfony.com/blog/new-in-symfony-3-3-weblink-component

[19:42]  
bob 
 Yes please.

[19:42]  
gawainlynch Should we react, or shrug

[19:42]  
carson Do we have a link function?

[19:42]  
bob 
 We have this: https://docs.bolt.cm/3.2/templating/linking-in-templates#

[19:43]  
Link is not really documented,

[19:43]  
gawainlynch Yeah, only documented one tiny place

[19:43]  
bob 
 and three functions to do linky things is hard enough for a lot of people.

[19:43]  
gawainlynch OK, I'll PR the two branches

[19:43]  
bob 
 if we use link(), let’s please get rid of it sooner rather than later.

[19:43]  
carson honestly you could remove url from docs. I’ve never used it

[19:43]  
bob 
 I have.

[19:44]  
sahassar My problem with link was that it outputed the whole <a>

[19:44]  
bob 
 It’s useful for hacking API-like things

[19:44]  
carson I can’t even find link ugh

[19:44]  
gawainlynch In Html I tink

[19:44]  
carson Yep thanks

[19:45]  
gawainlynch OK … So anyone have things to raise?

[19:45]  
bob 
 Euhm.

[19:45]  
I don’t think so

[19:46]  
gawainlynch @sahassar … it's been a while … honours?

[19:47]  
sahassar #meeting

[19:47]  
boltissueball  </meeting> Failed parsing XML: 'hug' expected, No 'love' shown for bot. Program 'meeting' terminated.
```
