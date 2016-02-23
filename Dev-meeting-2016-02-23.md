Agenda
======

* New extension model
  * How to communicate with extension devs
* Release management/managers (stable & dev)
* List of blockers: 
  * #4202 <- Getting smaller! 
* Thoughts on Open PR's? 
  * #4881
  * #4794
* Bob gives a quick update on docs for 3.0:
  * Working on updating the codebase: Silex app, allow for more levels of hierarchy
  * Integrated the cheatsheet
  * Some things left: https://github.com/bolt/docs/issues/303
* The Styleguide - https://github.com/bolt/bolt/wiki/style-guide
* New default theme. Some comments about the new approach

Log
===

```
<gawainlynch> ping Bopp carsonfull gawainlynch :-P phillipp rarilaDroid2 rossriley SahAssar slick0 
<phillipp> here and awake
<rarilaDroid> Here and (almost ) asleep
<geggleto> Bopp: yeah yeah i get the hint
<gawainlynch> rarilaDroid: I was wondering if that ping would get you to updated your nick :-P
<rossriley> here
<rarilaDroid> gawainlynch: no, it was bopps question
<Bopp1> Back! 
<rarilaDroid> Pack
<Bopp1> haha
<phillipp> :D
<geggleto> Bopp1: how would I go about adding that functionality?
<gawainlynch> OK… so I bumped to -alpha5 today as planned
<rarilaDroid> Any questions? No? Beertime ;-)
<phillipp> serious alcohol problem ...
<phillipp> :P
<gawainlynch> I was taking with carsonfull this morning EU time and he's butting his head against the session work due to PSR-7 … but should get something in soon
<Bopp1> Yesterday I did some quick testing to see if the packaging scripts still work, but i had some weird things happening. 
<gawainlynch> Bopp: Yeah… they're dangerously broken right now
<Bopp1> Will need to try again, to determine if that was me being tired and derpy, or ..
<SahAssar> pong!
<Bopp1> hey SahAssar :-)
<gawainlynch> Welcome, SahAssar 
<gawainlynch> rossriley: In your department, are you still quietly working on storage docs?
<gawainlynch> (or bugs)
<rossriley> bit of both
<Bopp> :+1:
<gawainlynch> Bopp: You wanted to do an update on docs progress
<Bopp> Yes, 
<Bopp> I'm still making progress on that.. Going pretty well, but could be going quicker. :-)
<Bopp> I do like that the cheatsheet is now integrated.. One less thing to maintain, or for people to miss out on. 
<gawainlynch> Quick survey… whose using master in 
<gawainlynch> …RL?
<rossriley> yes
<rarilaDroid> Nope
<phillipp> nope
<Bopp> We are, but an "alpha 3"-ish version
<rossriley> but only small stuff
<gawainlynch> Bopp: Um… about that
<gawainlynch> There is a rumour that is running -alpha5 ;-)
<Bopp> Winternachten isn't ;-)
<gawainlynch> Ah
<Bopp> :-p
<gawainlynch> OK… so we have a couple… and yes, the extension thing
<SahAssar> nope
<gawainlynch> SahAssar: Do you guys have any plans wrt it yet?
<Bopp> http://bob.biz.tm/ <- raspberry on alpha 4 ;-)
<rarilaDroid> gawainlynch: brokeN in too many places, I guess
<gawainlynch> rossriley: I presume the stability, wrt known issues, is OK
<gawainlynch> s/wrt/apart from/
<gawainlynch> So this brings us to beta plan
<gawainlynch> Next week *is* March
<rossriley> yes, it’s pretty good… as I’ve said before… the only issues are with extensions / porting custom controllers
<Bopp> Ah, yes.. things to for that: 
<Bopp> - write up some blogposts to get the hype train going 
<Bopp>  - fix up the distro script 
<Bopp>  - get the docs for 3.0 online somewhere.
<Bopp> so, those all require some work at least.
<SahAssar> not yet, during spring
<Bopp> (and I'm not even talking about a new base theme)
<gawainlynch> Bopp: But will it get done… still waiting on my acceptance test theme :-P
<Bopp> how's your "bolt in 30 minutes" tutorial coming along, then? 
<Bopp> :-p
<geggleto> 30 minutes? :X takes like 3
<rarilaDroid> geggleto: it includes drinking two beers
<gawainlynch> Bopp: Great: http://www.sitepoint.com/using-boltcms-build-small-business-website/
<Bopp> Anyhow, sticking to the subject. 
<Bopp> I think all of these will require a bit of work, and in between the other things i'm working on, i doubt i'll be able to get that done this week.
<geggleto> Ah gotcha
<Bopp> putting in a bunch of time on Bolt stuff, but it's spreaded thin. :-)
<gawainlynch> Spreaded… You going all trailer park on us?
<gawainlynch> Anyone have any comments on #4794 #4881 
-[BoltIssueBall]/#boltcms- #4794 [open] Fix canonical link in source to prevent duplicate content. https://github.com/bolt/bolt/pull/4794 
-[BoltIssueBall]/#boltcms- #4881 [open] [WIP] Making a "Configuration notices" aside. https://github.com/bolt/bolt/pull/4881 
<Bopp> gawainlynch: My english is still better than your dutch. ;-)
<gawainlynch> Haha!
<rossriley> +1 for the aside idea for notices
<Bopp> rossriley: Yeah, I think the IDEA is good.. I'd like some pointers on the implementation 
<gawainlynch> Mag ik een biertje
<Bopp> As in: should i keep the "checks" where they are now? abstracted into a class / listener? 
<rossriley> the only issue will be separating things that are quite serious from things we can ignore
<Bopp> or.. just roll with it for now, and fix properly in 3.x ?
<gawainlynch> carsonfull: When you're reading this up… I think we're heading for a new listener on this one, but might be worth just getting it in, with private methods for the callout
<Bopp> I'm leaning towards "It's working! Merge and ship and fix in that order"
<gawainlynch> Bopp: Yeah, just covering the BC risk
<gawainlynch> But yeah, agree
<Bopp> as long as its not publicly callable, the risk is limited, right? 
<gawainlynch> That's exactly my point
<Bopp> cool. 
<gawainlynch> I was coupling that with CDO
* gawainlynch nudges carsonfull 
<gawainlynch> OK… does anyone have anything else?
<Bopp> yes, the other issue. 
<rarilaDroid> As for "aside" notices I like to remember you that they are down below in mobile mode
<Bopp> Carson is working on the canonical stuff.. I'd like an ETA on that if possible, so i can fix my stuff to match his. 
<Bopp> rarilaDroid: Seems like an UI issue we wont solve for 3.0 
<rarilaDroid> Bopp: yeah, just had that come to mind
<gawainlynch> Bopp: He's seeking help from me… but I am stuck on client stuff at the moment
<Bopp> rarilaDroid: good point to keep in mind, when we do the bump to Bootstrap 4, and a (slight) redesign
<SahAssar> I'd just like to raise that we might want a permanent solution to #4439 in 3.0 too before we release
-[BoltIssueBall]/#boltcms- #4439 [open] Contenttype owner does not have Edit option under Actions in Overview Screen https://github.com/bolt/bolt/issues/4439 
<Bopp> … kind of related to that.. Sebastiaan started preliminary work on setting up a styleguide: https://github.com/bolt/bolt/wiki/style-guide
<Bopp> SahAssar: If that's an issue in 3.0 as well, please add it to the list.. 
<Bopp> ok, and _really_ the last one from me: I've been working on a new default theme.. Nothing to show for it yet, but a lot of thinking on it.. 
<Bopp> I think we should approach it from two ends: 
<Bopp> - On the one end, i'm making a document with requirements and wishes, and functional things.
<Bopp> - on the other end, I'm setting up a _really_ generic Foundation 6 theme, that is really easy to tinker with, and requires little documentation by us.
<Bopp> when both of them are a bit further along, we can discuss these, and use the latter to make the former. 
<phillipp> sounds good
<Bopp> Much work to do on that, but I think it'll be really flexible. 
<gawainlynch> So this is a 3.0.0 thing?
<Bopp> both for people who want to poke in the CSS to change H1 fonts, 
<phillipp> how is foundation 6 implemented? just the compiled files or with whole build process?
<Bopp> as well as for people who run sass, and want to finetune all aspects in theri gulp files. 
<Bopp> phillipp: So, both. 
<Bopp> gawainlynch: Yes. 
<phillipp> ah nice
<phillipp> so i will finally learn how to use foundation 6 properly :)
<Bopp> gawainlynch: A major release in 2016 with a "base-2014" theme will not do. 
<gawainlynch> But base-2016 is already default ;-)
<gawainlynch> Seriously though…
<gawainlynch> Are we going to step back into the dragging zone?
<Bopp> No, please not. 
<Bopp> I'll be done with these, before #4202 dries up. ;-)
-[BoltIssueBall]/#boltcms- #4202 [open] [Tracker] Bolt 3.0 Release Blocking Issues https://github.com/bolt/bolt/issues/4202 
<gawainlynch> 4202 includes #4444 
-[BoltIssueBall]/#boltcms- #4444 [open] [Tracker] Missing functionality for widgets. https://github.com/bolt/bolt/issues/4444  — assigned to bobdenotter
<Bopp> Honestly, it'll take a few weeks, but I'm making good progress. 
<Bopp> Funny thing is, #4444 is part of that. 
<Bopp> In my head it's a larger thing, encompassing "smoothening out the experience for newcomers" 
<gawainlynch> OK… we're hitting the 30 minute mark… anyone have anything?
<Bopp> Ok, one thing! 
<Bopp> for the record! 
<Bopp> I'm still release manager for 2.2.x! 
<geggleto> wihaha
<Bopp> (just wanted to say that, so Phillipp can't bring it up anymore, that we never talk about that) ;-)
<phillipp> lol
<gawainlynch> Bopp: Yeah, and I think that mantle is staying… but it would be nice for one of two things
<gawainlynch> a) a new RM for 3.0
<gawainlynch> b) you go to to 3.0 on release, and someone takes up 2.2
<Bopp> that last one sounds like a really boring, ungrateful things. 
<Bopp> <thing
<gawainlynch> It's a chance to get mentoring on a slow release branch
<Bopp> I wouldn't mind staying on for 2.2 for as long as it's with us, though. 
<Bopp> true, true. 
<Bopp> Would there be any takers for that position? 
<Bopp> (insert tumbleweed emoji here) 
<Bopp> ;-)
<rixdroid> 😊
<phillipp> not myarea :)
<phillipp> *not my area
<gawainlynch> OK… so one of those things to keep in the pipeline then… zero stress
<gawainlynch> </meeting>
```
