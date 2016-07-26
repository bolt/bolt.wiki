Agenda
======

* End of 2.2 LTS … set a date
* ~~Symfony 2.8 EoL~~
* Interest in a CMF content type component? (Dan)
* Team pages
* Job pages
* Testing #5487 (Dan)

Actionable Items
================

* 

Log
===

```
<gawainlynch> ping Bopp carsonfull ogrixbeck rarilaDroid rossriley slick0 … and in the ninja's corner … dantleech_ 
<phillipp> still here
<gawainlynch> No way! :-)
<phillipp> 🏃
<slick0> ping pong pang peng pung
<Bopp> pong!!
<Bopp> You're too early!
<gawainlynch> Welcome back, slick0 … feels like I haven't spoken with you in, oh, 2 minutes :-D
<slick0> :)
<gawainlynch> OK while waiting on rossriley, phillipp the team pages … how's it coming along?
<[BoltGitHubBot]> [bolt] svivian opened issue #5594: [BUG] Unable to rename files https://git.io/vK53Z
<rarilaDroid> Kawhooom
<phillipp> bad gawain, bad :( havent started yet, only a few thoughts on layout and stuff
<gawainlynch> OK … so we're all aware that Symfony 2.8 is EoL?
<phillipp> hope to get started on them this week
<dantleech_> 2.8 ?
<Bopp> Wasn't, until now
<rarilaDroid> gawainlynch: no
<dantleech_> http://symfony.com/roadmap
<Bopp> http://symfony.com/doc/current/contributing/community/releases.html
<dantleech_> 2.8 is long term support
<gawainlynch> Ugh … wrong version … I can't read
<Bopp> gawainlynch: you sure? 
<Bopp> haha
<gawainlynch> I give up … :-D
<SahAssar> :D
<phillipp> i like their version visualisation. we need that too xD
<Bopp> phillipp: go ahead. ;-) 
<gawainlynch> OK… let's try this one… End of 2.2 LTS 
<phillipp> i knew that was coming :P
<dantleech_> wow 2.2 is old
<SahAssar> I though 2.2 LTS was at least until the end of the year and then dependent on usage stats?
<gawainlynch> Current agreement was to aim for end of 2016 … what are peoples thoughts?
<Bopp> we said: "one year after 3.0 is released" 
<gawainlynch> Bopp: We put that in print?
<gawainlynch> Last I was working on was 12/2016
<rarilaDroid> Bopp: human or dog years? ;-)
<SahAssar> " Bolt 2.2 will receive maintenance releases for 6 months after the release of Bolt 2.3, and it will get security updates for at least 12 months or longer, as long as there's sufficient demand."
<gawainlynch> Yeah, feels a bit like that rarilaDroid :-D
<Bopp> gawainlynch: yes
<SahAssar> From https://bolt.cm/newsitem/bolt-2-2-beta-released
<Bopp> ha, was just copying that too
<gawainlynch> I'm missing the "year after 3.0" part 
<SahAssar> gawainlynch: year after 2.3 === year after 3.0
<Bopp> 2.3 became 3.0
<gawainlynch> The above text says 6 months… there are 12 in a year last I looked 
<SahAssar> "and it will get security updates for at least 12 months or longer, as long as there's sufficient demand."
<Bopp> ah, hmm
<gawainlynch> …unless they went and changed on me …I didn't get the memo
<gawainlynch> I think we have differing definitions on some things
<Bopp> ok, so, what's your plan regarding supporting it? 
<gawainlynch> To me, end of LTS is end of MRs
<Bopp> we stopped adding features already
<gawainlynch> MRs aren't features … that's where we are understanding differently 
<phillipp> what the hell are MRs?
<SahAssar> Ah, I thought end of LTS meant full EOL, including security patches.
<Bopp> I know, was just stating that. 
<Bopp> maintenance release.
<phillipp> ah
<phillipp> can we start writing words out pls? xD
<gawainlynch> Bug fixes !== maintenance release
<Bopp> "pls" 
<phillipp> 😂
<gawainlynch> #karma Bopp 
<AndChat|102836> lol
<[BoltIssueBall]> BoltKarma for Bopp is now 227
<Bopp> gawainlynch: I know.
<Bopp> ok, so, what's your plan regarding supporting it?
<gawainlynch> Bopp: OK … so … at the point we stop MRs, we should be either closing off issues or moving them to 3.x-current
<Bopp> Sure thing. I suppose that'll be mostly "closing" then. 
<SahAssar> Well, AFAIK we only have one 2.2 issue, and that is also an issue in 3.0
<gawainlynch> Well, I am thinking it would be good to get 2.2 off our plate sooner rather than later, so end bug fixes in November and run with "sats" as a measure (as published) for need to pay security updates any attention 
<Bopp> sats?
<gawainlynch> "stats" == statistics when *I* can spell 
<Bopp> Ah, ok. 
<Bopp> Yeah, sounds good. 
<gawainlynch> SahAssar: Next time I am going to defer to you, you manage the issues and I am stepping in again :-D
<Bopp> currently, 2.2 isnt' that much of a burden
<gawainlynch> Just wanted to keep in on the roster
<SahAssar> yeah, 2.2 maintenance lately has mostly just been HTTPoxy, right?
<Bopp> yeah
<gawainlynch> dantleech_: Quickly testing and #5487
-[BoltIssueBall]/#boltcms- #5487 [open] [RFC] Testing https://github.com/bolt/bolt/issues/5487 
<Bopp> gawainlynch: you mentioned bumping it to 2.3, not too long ago, right? 
<dantleech_> well
<dantleech_> i made a pr which rudely moved all the tests into a functional directory and namespace
<gawainlynch> rossriley: Have you got free of work yet?
<gawainlynch> dantleech_: Yeah, and are you operating Work in Progress as available right now?
<dantleech_> gawainlynch: not sure what you mean?
<dantleech_> the PR is WIP
<gawainlynch> Oh, sorry … failing at thought today … I just meant that apart from feedback, the test failures just mean WiP still
<dantleech_> yearp
<gawainlynch> i.e. you don't need help, other than feedback
<dantleech_> no, if rossriley agrees i can finish it off
<gawainlynch> OK… so final one … dantleech_ your CMF point now that we have Bopp alive and well
<dantleech_> yeah
<dantleech_> so maybe it is interesting for you.
<Bopp> yeah! Alive and well! :-)
<dantleech_> i am creating a CMF content-type component
<dantleech_> which basically does what Bolt does r.e. content types
<dantleech_> i.e. you define them in a YAML file
<dantleech_> it then generates the Symfony Forms required
<dantleech_> provides a way to define assets
<dantleech_> and handles storage
<dantleech_> and also builds the view on the frontend
<Bopp> ah, ok. 
<dantleech_> this is a very rough and slightly out-of-date overview: https://github.com/symfony-cmf/content-type/blob/master/docs/introduction.rst
<dantleech_> but if you were considering moving to Symfony forms in 4.0 maybe its worth a look
<dantleech_> it could be a 1-1 mapping with the current bolt system i think
<Bopp> I believe we are. At least "considering it", right Gawain? 
<gawainlynch> Bopp: Yeah, it is your area of passion, so I was keen to get you to look/assess
<Bopp> I'm just a bit wary for the output. Symfony's forms don't generate nice semantic HTML.
<dantleech_> Bopp: you can theme it
<gawainlynch> ^
<Bopp> "theming" is not the problem
<Bopp> It's an actual, fundamental gap between how a "human" interprets a form, and how a "computer" generates one from a schema. 
<gawainlynch> I'm not sure I see how that comes into effect … there is a tonne of control over output with SF
<Bopp> Which is _fine_ for straight up forms, but i don't readily see how we could replace Bolt's "edit content" stuff with it. 
<dantleech_> Bopp: i think its 1-1 replacement. you have edit content partials atm for each field
<dantleech_> right?
<Bopp> regardless, seems interesting. 
<gawainlynch> ^W^W^W
<dantleech_> for the symfony form you just have a block representing the field instead of a "partial"
<Bopp> dantleech_: in most cases, but there's more logic involved with some other fields. 
<dantleech_> you can add logic to the templates too :)
<dantleech_> and also build the view in PHP before the template
<dantleech_> so pass services etc to the twig template
<dantleech_> or whatever
<gawainlynch> Yeah, everything is either available as an object or Twig template
<phillipp> how much SF experience do you need to make new field types then?
<dantleech_> phillipp: its pretty easy i think
<gawainlynch> http://symfony.com/doc/current/cookbook/form/create_custom_field_type.html
<dantleech_> but thats subjective
<phillipp> dantleech_: people who get how SF works find that always easy
<dantleech_> yep
<gawainlynch> Yep
<dantleech_> form framework is actually horendously complicated sometimes
<SahAssar> It would give us some things that we have been lacking like proper constraints and so on, right? I haven't "got" SF forms, but I'm guessing I will sooner or later like most others.
<Bopp> That's a valid point to consider. 
<dantleech_> but creating types is easy
<phillipp> SF still confuses me and it would scare people a bit when they need to learn it to provide new field types
<gawainlynch> SF has been on the radar of a few people for the backend (one of them being me)
<dantleech_> but you get LOTS of advantages over the current system
<gawainlynch> phillipp: About what it is now
<dantleech_> well, quite a lot
<dantleech_> also less maintenance for you guys
<gawainlynch> Yeah
<Bopp> :-)
<gawainlynch> Would be interesting to see some PoC
<Bopp> Let's look into it, yes. 
<phillipp> so, if people arent forced to learn the whole SF thing to just make a quick field type, its ok for me
<gawainlynch> OK… anything else to raise?
<dantleech_> for my part i am going to carry on working on this component and integrate with Sylius
<dantleech_> but would be really great if you were interested in getting on board
<dantleech_> if you find it relevant
<gawainlynch> Cool … the main blocker for implementing these things at the mo' is generally time and available effort
<dantleech_> would potentially allow sharing content types between CMSes :)
<dantleech_> yep
<gawainlynch> SahAssar: Would you like the honours?
<phillipp> "would potentially allow sharing content types between CMSes" dont we want people to use Bolt instead from moving away from it? :D
<SahAssar> </meeting>
<SahAssar> :)
<gawainlynch> :-)
<dantleech_> phillipp: the ecosystem will evolve into one big CMS one day
<Bopp> phillipp: you can't keep people _in_ your ecosystem by locking them in, mate. ;-)
<SahAssar> phillipp: lock in is never good... we keep people by being awesome, not by building a cage.
<Bopp> hahaha
<phillipp> Bopp: Apple can :P```
