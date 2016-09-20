Agenda
======

 * Bolt 3.2 freeze ❄️
 * State of the Underscore™ (see [#5787](https://github.com/bolt/bolt/pull/5787))
 * Status of [Update bootstrap to check non-hidden config files #5748](https://github.com/bolt/bolt/pull/5748)

Actionable Items
================

 * 

Outcomes
========

 * 

Log
===

```
Bopp
ping phillipp2, carsonfull, rarila, SahAssar, rossriley, and others.
welcome, welcome. :-)
19:34
rossriley
pong
19:34
phillipp2
png
19:34
carsonfull
ponh
19:35
Bopp
Yesterday was the 3.2 feature freeze, so any _new_ features not in the PR queue (either GTG or WIP) will have to wait until 3.3 at least.
19:35
hExDJ [~hexdj@unaffiliated/hexdj] entered the room.
19:35
Bopp
so that means we'll be able to finish Ross' #5787 
19:35
[BoltIssueBall]
(notice) #5787 [open] Fix the underscore hyphen debacle https://github.com/bolt/bolt/pull/5787 
19:36
Bopp
Tobe's #5768
19:36
[BoltIssueBall]
(notice) #5768 [open] Bolt changed to make image aliases work #3703 https://github.com/bolt/bolt/pull/5768  — assigned to CarsonF
19:36
Bopp
carsonfull: is #5761 for 3.2 or later?
19:36
[BoltIssueBall]
(notice) #5761 [open] [WIP] Update FS's url plugin to use Symfony's Asset Packages https://github.com/bolt/bolt/pull/5761 
19:37
carsonfull
Bopp: Let's make it 3.3
19:37
Bopp
carsonfull: Okido.
19:37
carsonfull
I need to review the thumbnail pr in core. I think there are changes from PR in thumbs repo that haven't been synced up
19:38
Bopp
carsonfull: Ok. Would be great if you can take the lead on that.
Ross: #5748. How far along is that one?
19:38
[BoltIssueBall]
(notice) #5748 [open] Update bootstrap to check non-hidden config files https://github.com/bolt/bolt/pull/5748 
19:38
carsonfull
Sure.
19:38
rossriley
as far as I know that is ready to go
19:39
carsonfull
Do we want to allow app objects being returned and as an array with application key?
19:39
rossriley
although as @carsonfull added on that thread we will need to adjust the composer-install repo
19:39
Bopp
ok. cool.. Same for #5787 ?
19:39
[BoltIssueBall]
(notice) #5787 [open] Fix the underscore hyphen debacle https://github.com/bolt/bolt/pull/5787 
19:39
rossriley
but that’s a separate todo
19:39
carsonfull
And it's BC so it can still come first
19:40
rossriley
yes, would be grateful if one it’s in everyone gave a test just to make sure
19:40
Bopp
I'd be willing to merge those in as-is, seeing how we're entering beta for 3.2.. Testing will be good to do on those things.
19:40
rossriley
*once it’s in
19:40
Bopp
so, yes, that. :-)
carsonfull: about your question.. in practice, no we shouldn't, but at the same time it doesn't bother me really.
19:42
carsonfull
It just feels like we should have one way to do something
But I guess if it's like a shortcut it makes sense
19:42
Bopp
imho it's more important we _document_ consistently..
personally, don't care what people do beyond that. :-)
19:43
carsonfull
WFM
19:43
Bopp
so, one documented way to do something. basically
19:43
phillipp2
ah, rossriley, do you think you have some time for the custom bootstrap PR? I appreciate your current PR but we need something 3.0+
19:43SahAssar	is late
19:44
Bopp
hey there, SahAssar
19:44
carsonfull
I also wouldn't mind writing some updates for custom bootstrapping...since I was basically the one that changed it all
19:45
Bopp
Ok, cool
19:45
carsonfull
But I don't want to step on ross' toes
19:45
rossriley
phillipp2: this is effectively ok for 3.0 https://github.com/bolt/docs/blob/release/3.1/docs/extensions/custom-bootstrapping.md
19:46
Bopp
Ok, any further points to raise?
19:46
phillipp2
oh ok. thought we have that page since 2.2 and wasnt sure if that still works
maybe carsonfull could do a second check and also a check on rossriley PR
if gtg, I would merge that in then
19:48
rossriley
carsonfull: you were going to PR in your node / collection classes, you still ok to do that?
19:48
carsonfull
Yeah I am. It's been on my mind. Just trying to get this other PR I'm first
In*
19:49
Bopp
carsonfull: for 3.3, right?
19:49
carsonfull
Phillip I can look over / merge ross' pr and follow up behind him I see any changes I want to make
19:50
phillipp2
carsonfull: sounds good
19:50
carsonfull
Bopp: yeah....I wanted to go for 3.2 but the branch is getting bigger. Probably should go into 3.3
19:50
carsonfull
Just means S3 has to wait for that release :(
19:50
Bopp
Ok.
I'm going to update the roadmap for the current freeze, and merge in some things. Expect (hopefully minor) bugs to pop up. :-)
Roadmap will say we're aiming for release around 10th of october
(three weeks from yesterday)
More points to raise?
If not, i'm going to call it. </meeting>
Thanks, all!
19:53
SahAssar
#beer
19:53[BoltIssueBall]	$this->app['bartender']->setDrink('beer')->setTab('SahAssar')->serveAll();```