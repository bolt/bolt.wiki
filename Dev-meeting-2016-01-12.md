Agenda
======

* New extension model
* Version 3 documentation site
* Documentation site
* PHP minimum version 
  * c.f. https://bolt.cm/newsitem/bolt-2-2-0-released
  * c.f. https://github.com/bolt/bolt/pull/4510#issuecomment-158612476
  * https://github.com/bolt/bolt/pull/4510



Log
===

```
<gawainlynch> ping Bopp carsonfull phillipp rarila rossriley SahAssar slick0… [BoltIssueBall]… [CastOfThousands]
<Bopp> present.
<gawainlynch> (while we wait on rarilaDroid)
<phillipp> Lord Baron Phillipp Graham-Sucks Ohlandt is here
<slick0> gift.
<carsonfull> o/
<SahAssar> omgwtfbbq
<carsonfull> mmm BBQ
<gawainlynch> phillipp: You might want to re-read that one
<phillipp> damn
* gawainlynch nods
<phillipp> *hides*
<carsonfull> lolz
<rixbeck> here
<gawainlynch> Yay
<rossriley> checking in
<gawainlynch> rixbeck & carsonfull: While we're waiting on the others… the pager PR?
<phillipp> noe you are wrong
<carsonfull> If rixbeck has worked on it I still need to review it
<gawainlynch> rixbeck: Have you had time? (I've been in bed too much, so might have missed it myself)
<carsonfull> I'll run through it really quick
<carsonfull> Yeah he has
<gawainlynch> OK
<rixbeck> gawainlynch: carsonfull says the truth :)
<gawainlynch> SahAssar & Bopp: base-2016 anything moved on that?
<Bopp> Nope, no movement. 
<SahAssar> Nope, nothing new.
<Bopp> Which is still my fault. :-)
<gawainlynch> Pfft… have you seen how long it took the extensions team to get their stuff together
<gawainlynch> carsonfull: #3831 & #4095 … does 4095 cover it, and is that complete?
-[BoltIssueBall]/#boltcms- #3831 [open] Potential BC/Functionality Break in Uploads https://github.com/bolt/bolt/issues/3831  — assigned to CarsonF
-[BoltIssueBall]/#boltcms- #4095 [open] [Feature] Thumbnails/Uploads/FileManager with remote filesystems https://github.com/bolt/bolt/issues/4095  — assigned to CarsonF
<gawainlynch> SahAssar: Any issue tracking stuff you want/need raised this week?
<carsonfull> It's close. I still think we need to update places to use new filesystem
<carsonfull> rixbeck: Let's talk after this, I have a couple comments
<rixbeck> carsonfull: ok
<SahAssar> gawainlynch: No, not really... I'll move some more back from the forums, but nothing that needs taken here :)
<gawainlynch> rossriley: Storage docs anything landing soon, or are you waiting on others?
<gawainlynch> carsonfull slick0 SahAssar & phillipp: any updates from you all on documentation site(s)
<carsonfull> Nothing here
<gawainlynch> (while we wait for rossriley to finish his beer)
<phillipp> tbh, i am waiting for the 3.0 release to continue things on the docs because i am not really up to date with the current functionality
<rossriley> ha, i wish… still no beer
<slick0> nothing here
<gawainlynch> phillipp: No stress mate
<rossriley> I should have the storage stuff finished this week...
<gawainlynch> Awesome mate
<rossriley> I’ve also been doing quite a bit of testing migrating 2.x to 3
<gawainlynch> Ah yes
<rossriley> and I was gonna suggest I start to pull together some docs for that part too
<rossriley> eg: Guidelines for upgrading an app from 2.x to 3
<gawainlynch> If you wouldn't mind, that'd be awesome
<SahAssar> #karma rossriley
<[BoltIssueBall]> BoltKarma for rossriley is now 195
<phillipp> any extension upgrade guides planned?
<rossriley> It’s pretty good to be honest
<Bopp> sounds good! 
<gawainlynch> Also who wants to tackle the Bolt\Controllers\Frontend (the plural) updates for BC?
<Bopp> in what sense?
<gawainlynch> There were some interfaces that I think were needed
<carsonfull> Yeah I'm forgetting the status of that
<gawainlynch> #4665
-[BoltIssueBall]/#boltcms- #4665 [open] Graceful Deprecation for Custom Controllers https://github.com/bolt/bolt/issues/4665 
* [BoltIssueBall] looks at that number suspiciously…
<gawainlynch> #4663
-[BoltIssueBall]/#boltcms- #4663 [open] Improve Deprecation for Bolt\Controllers\Routing https://github.com/bolt/bolt/issues/4663 
<gawainlynch> #4652
-[BoltIssueBall]/#boltcms- #4652 [open] Improve deprecation handling for controllers. https://github.com/bolt/bolt/issues/4652 
<carsonfull> I'll try to comment on those and keep the conversation there. Implementation still needs to be worked out
<gawainlynch> Cool
<gawainlynch> OK, so second last thing… extension branch just landed in PR
<carsonfull> Whoop!
<phillipp> awesome pr btw
<Bopp> With those three, i don't think I have much to offer beyond "moral support" :-)
<carsonfull> Bopp: I'll gladly accept that :D
<Bopp> yes, great PR! 
<gawainlynch> There is still stuff that need attention, but we want to agree on approach first
<SahAssar> Yep, awesome job :)
<slick0> big thumbs up from CA :)
<gawainlynch> You can all thank slick0 for the scrolling text :-)
<Bopp> :-)
<phillipp> Princess Gawain is still the highlight :P
<slick0> I totally missed the chance for a midichlorian joke, or something about LocalExtensionWalker having no lines
<Bopp> haha
<gawainlynch> Also that PR has been worked on by carsonfull and myself heavily, with overview from slick0… but we'd really appreciate feedback on approach
<Bopp> I'll go through it, and come up with something more constructive than a stupid joke about scrutinizer. 
<phillipp> the changes on the extension logic make totally sense to me
<gawainlynch> One thing that isn't mentioned is initialize() is it included as a BC of sorts
<gawainlynch> There is no more $this->app though, so a standard one still won't work
<carsonfull> I do have one comment for those listening (in regards to reviewing it)
<gawainlynch> Fire away mate
<rixbeck> Ehh.. nice one pr
* gawainlynch thinks carsonfull needs a better keyboard on his phone
<carsonfull> The register* methods were my idea. On one hand they split how services are extended, that's a bad thing for simiplisty. and it's hard to draw the line on what gets a register* shortcut method. But on the other hand Pimple 1.0 syntax is very verbose for extending services and confusing. So maybe we migrate away from some of these less common register methods once we move to Silex 2.0 / Pimple 3.0. 
<gawainlynch> Also, to add to that… something I kept nagging about in design meetings between carsonfull and I, was that the path to Silex 2 / Pimple 3 / Bolt 4 should be as close as we can get it now
<gawainlynch> OK… so the closer
<gawainlynch> PHP minimum version
<Bopp> #4671
-[BoltIssueBall]/#boltcms- #4671 [open] [RFC] Minimum PHP version for Bolt 3. https://github.com/bolt/bolt/issues/4671 
<rossriley> PHP 4
<gawainlynch> #karma Bopp 
<[BoltIssueBall]> BoltKarma for Bopp is now 207
<Bopp> PHP 5.5.9
<gawainlynch> #karma rossriley 
<[BoltIssueBall]> BoltKarma for rossriley is now 196
<Bopp> is my vote
<gawainlynch> PHP 5.5.9
<rossriley> 5.4.x is mine
<phillipp> i am for 5.5.9 too
<carsonfull> Agreed
<rixbeck> ok for me
<slick0> +1 for 5.5.9
<SahAssar> 5.5.9
<slick0> or 7.0.2
* slick0 hides
* carsonfull waits for gawainlynch to rewrite entire codebase to use ::class
<Bopp> So, seven votes for 5.5.9, one for 5.4.x 
<gawainlynch> rarilaDroid: Are you back yet?
<carsonfull> rarila doesn't care
<slick0> $app[Storage::class]->getContent(…);
<carsonfull> slick0: don't even start lol
<slick0> :P
<phillipp> ::class ALL THE THINGS
<Bopp> Guys, focus! ;-)
<gawainlynch> rossriley: So my question is to you then
<carsonfull> I thought he was joking?
<gawainlynch> How much of a "breaker" would you personally find it?
<carsonfull> oh derp. ignore me
<rossriley> no problem for me at all, I was just thinking about users having an intermediate version step
<gawainlynch> OK, then it is a majority for 5.5.9
<gawainlynch> OK… well… thanks everyone
<Bopp> IMHO: for people who can't upgrade to PHP 5.5.9 we have the perfectly capable 2.2 LTS. 
<Bopp> one more thing from me!
<slick0> password_*!! :)
<Bopp> I have one small announcement.. The year, at the (smallish) GeeUp conference, I will be holding a half-day Bolt Workshop. It'll be officially announced soon, and then we can start bugging people to sign up. http://geeuphq.com/
<gawainlynch> Bopp: Sorry, I seem to always manage to forget you :-/
<Bopp> It in may, so I can get people to use Bolt 3, for sure. 
<Bopp> *it's
<[BoltGitHubBot]> [bolt] GawainLynch opened pull request #4698: Bump PHP required version to 5.5.9 (master...php-5.4-eol) http://git.io/vzsKm
gawainlynch> </meeting>
```