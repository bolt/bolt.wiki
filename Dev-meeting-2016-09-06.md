Agenda
======

 * Bolt 3.1.1 release? How 'bout the 7th? 

Actionable Items
================

 * Release tomorrow (BdO)

Outcomes
========

 * 

Log
===

```
<gawainlynch> ping Bopp carsonfull rarila2 rossriley SahAssar gawainlynch rixbeck slick0
<Bopp> there he is.
<Bopp> pong
<phillipp> i already ponged xD
<gawainlynch> …now I am on the correct WIFI
<phillipp> at TK i was always in bobs private wifi with my phone :D
<rossriley> ping pong
<Bopp> hey ross
<gawainlynch> I broke the internet 
<phillipp> you deleted the chrome icon from your desktop?
<gawainlynch> OK… so one item for tonight… 3..1.1 … Bopp is proposing the 7th and happy here, objecions?
<gawainlynch> (apart from objecting to my typing)
<rossriley> none here
<phillipp> if you guys say its ready, then i am fine
<Bopp> perhaps there are some "low hanging kumquats" to fix, to go into 3.1.1? 
<gawainlynch> OK, SahAssar is at his mothers for dinner … so a skip on issues
<Bopp> for example, this one irks me: https://github.com/bolt/bolt/issues/5705
<gawainlynch> Bopp: I think that the release is valid regardless 
<gawainlynch> #5705
-[BoltIssueBall]/#boltcms- #5705 [open] [BUG] Checkboxes revert to 0 on v3.1.0 https://github.com/bolt/bolt/issues/5705 
<gawainlynch> Yeah
<rossriley> gawainlynch: I’ve got one question on what approach you’re taking for the Config refactor…. you have a dev branch yet?
<[BoltGitHubBot]> [bolt] GawainLynch closed pull request #5680: Timed publish tweak (master...hotfix/timed-publish) https://git.io/v6uRD
<gawainlynch> rossriley: https://github.com/bolt/bolt/compare/master...GawainLynch:feature/configuration-loader
<gawainlynch> Sorry … was having a hard time with Derpy Derps
<Bopp> Ok, so I want to spend some time looking into #5705 before release, see if it's an actual bug, if nobody beats me to it.
-[BoltIssueBall]/#boltcms- #5705 [open] [BUG] Checkboxes revert to 0 on v3.1.0 https://github.com/bolt/bolt/issues/5705 
<Bopp> #tumbleweed
<gawainlynch> rossriley: It is firmly centred around loading at this point … and that is a far as I want to go with that branch 
<gawainlynch> OK, so do we have any other items?
<Bopp> one thing. 
<[BoltGitHubBot]> [bolt] GawainLynch reopened pull request #5680: Timed publish tweak (master...hotfix/timed-publish) https://git.io/v6uRD
<Bopp> This phrase should be used more often: "We need to Twig it, just a little bit."
<rossriley> ok, I’m in a slightly different spot then… I wanted to add a new Collection class that implements getChildren
<gawainlynch> rossriley: In terms of the configu service?
<rossriley> so we could build a tree of objects from YAML
>ChanServ< op #boltcms gawainlynch 
* ChanServ gives channel operator status to gawainlynch
<rossriley> initially just for mapping, but I figured it could be used across all config services
<gawainlynch> Right… Not claiming it *for* him, but if carsonfull wants to get off his honeymoon time, he has a heavy WiP prototype from almost a year ago that is a *long* way along
<gawainlynch> …implementing that
<rossriley> ok, fair enough… I could put it on ice until we can collaborate then
<gawainlynch> Yeah, don't take crap from him though … but if he's up for collaboration, I'd like to see us work with him … but there is an increasing problem of bus factor there
<gawainlynch> Wedding was over the weekend, and I think 14 days of honeymoon
<Bopp> There's also some carson-bus stuff on the docs site, by the way. 
<gawainlynch> actually… rossriley… were you going to land anything now for 3.2 … I'm getting close to nagging Bopp for the exception Twig stuff on the hour, but apart from that would like to close the branch soon
<gawainlynch> s/were you/do you think you will/
<Bopp> Festival season is over, so bring it. :-)
<rossriley> well, that was my main block of new work, but I have a couple of minor refactors that I’d like to get in….
<gawainlynch> Bopp: Where is my acceptance test template from 2015?
<gawainlynch> :-P
<gawainlynch> rossriley: For 3.2?
<rossriley> not urgent, but… depends what timescale you’re thinking
<Bopp> gawainlynch: I was going to build that off you and Silentworks "Bolt in 30 minutes" theme. 
<gawainlynch> Nothing firm … just want to prevent overruns that end up in 3.0.0
<gawainlynch> #karma Bopp 
<[BoltIssueBall]> BoltKarma for Bopp is now 232
<rossriley> pick a close date then and I’ll get what I can in then...
<Bopp> 14 days from yesterday?
<Bopp> so, 19th?
<gawainlynch> OK … Honestly, I think I'd like to release the 26th
<gawainlynch> Bopp: Yes, but I have to wait on those Twig templates, plus beta :-P
<Bopp> I'll need to Twig it, just a little bit, then. 
<phillipp> xD
<gawainlynch> Ugh… what Bopp said
* gawainlynch kan't read
<Bopp> so, Close the 19th.. Aim for release the 26th
<rossriley> ok, fine by me
<gawainlynch> Lovely … know you're busy Ross … just keen to not redo 3.0.0 … 'cause *none* of that was my fault :-P
<Bopp> We forgot to discuss dropping support for Bolt 3, and moving release/4.0 to 'master'. 
<gawainlynch> Bopp: You haven't checked GitHub in the last few minutes then
<gawainlynch> OK … so
<gawainlynch> </meeting>
```