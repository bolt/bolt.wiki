Agenda
======

* Exception handling
  * General
  * Storage Layer
* Version 3 documentation site
  * Should we add generated API-docs?
  * Should we add cheatsheet.bolt.cm to the docs? 
  * Third navigation level for cleaner docs
  * Better searchable docs using [Algolia.com's service](https://community.algolia.com/docsearch/) (free for us and almost no work)
* Rethinking the base-2016 theme ([See #4792](https://github.com/bolt/bolt/issues/4792))

Log
===

```
<phillipp> here
<carsonfull> here
<slick0> pong
<SahAssar> pong
<rixdroid> here
<gawainlynch> Yay! we have rarila!
* gawainlynch nudges Bopp 
<rossriley> here
<Bopp> oh1
<gawainlynch> OK
<Bopp> here! 
<Bopp> was distracted by you being wrong in that issue. ;-)
<gawainlynch> Bopp: You wanted to lead with base-2016 discussion tonight?
<gawainlynch> Bopp: I am correct
<gawainlynch> But that can wait
<Bopp> we'll continue this later. 
<gawainlynch> … I have noodles… and a meeting
<Bopp> Anyhow.. Base 2016! 
<Bopp> #4792
-[BoltIssueBall]/#boltcms- #4792 [open] [RFC] Revised process for new base-2016 theme. https://github.com/bolt/bolt/issues/4792 
<phillipp> so you want to rebuild?
<Bopp> I realised we need to take a step back in regards to the new base-2016 theme. 
<gawainlynch> OK… my buy in… +1 Foundation, +1 easy for people like me who can't template… but I want pretty
<Bopp> phillipp: even worse: start over ;-)
<phillipp> xD
<gawainlynch> Welcome back, Rix
<phillipp> i am for foundation too (so Bopp can show me how to use it properly :P)
<rixbeck> :)
<Bopp> I like the current theme. I really do. In it's current form it's not very suited as the DEFAULT theme for the various ways noobs will want to use it. 
<gawainlynch> SahAssar: Opinions?
<rarilaDroid2> HERE!
<gawainlynch> rarilaDroid2: Opinions?
<Bopp> So, imho we need to take a step back, and get the vision right first, and then build the actual theme.
<SahAssar> Agreed on most points, it's just that we have a tight schedule to work with here.
<rarilaDroid2> gawainlynch: none
* AndChat|102836 has quit (Read error: Connection reset by peer)
<gawainlynch> SahAssar: I think rossriley, carsonfull and I are the holdups on schedule
<gawainlynch> Sorry, rossriley… dumping you in with the losers there ;-)
<rossriley> ha… i don’t disagree
<rarilaDroid2> gawainlynch: not in my sphere
<SahAssar> gawainlynch: yep, that was more of a "so lets get it done" more than a "we don't have time"
<[BoltGitHubBot]> [bolt] bobdenotter opened pull request #4794: Fix canonical link in source to prevent duplicate content. (master...fix/no-index-php-in-canonical) https://git.io/vgIs0
<Bopp> I'm sure we can get started on this quickly. I really think we should do Bolt 3 with a theme that beginners will be able to work with. :-)
<gawainlynch> SahAssar: +1
<Bopp> Me and SahAssar will get cracking ;-)
<gawainlynch> Bopp: Agreed
<gawainlynch> carsonfull: Sessions?
<gawainlynch> carsonfull & rossriley: #4095 & #3831
-[BoltIssueBall]/#boltcms- #4095 [open] [Feature] Thumbnails/Uploads/FileManager with remote filesystems https://github.com/bolt/bolt/issues/4095  — assigned to CarsonF
-[BoltIssueBall]/#boltcms- #3831 [open] Potential BC/Functionality Break in Uploads https://github.com/bolt/bolt/issues/3831  — assigned to CarsonF
<gawainlynch> Bopp & rossriley: #4453 done?
-[BoltIssueBall]/#boltcms- #4453 [open] Duplicate queries in `master` https://github.com/bolt/bolt/issues/4453 
<carsonfull> Sessions is coming...thinking through some hard problems on CSRF and AJAX
<carsonfull> Uploading I still need to look at
<Bopp> I haven't looked at that in a while. I can run my monkeytest again, to see how it is now.. 
<carsonfull> and all file manager stuff
<Bopp> I'll self-assign #4453 for now. 
-[BoltIssueBall]/#boltcms- #4453 [open] Duplicate queries in `master` https://github.com/bolt/bolt/issues/4453 
<gawainlynch> Bopp: Dank je
<gawainlynch> Bopp: #4794 it's corner case, but what if that matches a route already?
-[BoltIssueBall]/#boltcms- #4794 [open] Fix canonical link in source to prevent duplicate content. https://github.com/bolt/bolt/pull/4794 
<phillipp> uh he learned dutch xD
<Bopp> gawainlynch: irrelevant. I'll show you tomorrow. 
<gawainlynch> Bopp: Mkay
<gawainlynch> rossriley: Are you still here?
<rossriley> i am indeed
<carsonfull> Bopp: What's the use case where a user would be visiting index.php? Do we link them there?
<rarilaDroid2> gawainlynch: pubtime ;-)
<gawainlynch> rossriley: OK storage docs, how goes?
<rossriley> #4453 my part is still so do
-[BoltIssueBall]/#boltcms- #4453 [open] Duplicate queries in `master` https://github.com/bolt/bolt/issues/4453  — assigned to bobdenotter
* rixbeck sings pubtime lovers
<rossriley> I’m very nearly done… I’ve just got a PR against Bolt/master for some tweaks to the custom field init
<rossriley> and then the corresponding docs for that
<Bopp> Nice!
<gawainlynch> That has landed in queue or is about to?
<rossriley> about to
<gawainlynch> Lovely
<gawainlynch> So you're pluging away then
<rossriley> it’s just to handle that we have the new field manager and also the legacy one.. so I’m doing a helper that uses the new manager to also copy to the legacy one...
<gawainlynch> Ah cool
<gawainlynch> Actually… that brings me to something I have been stugglign with
<gawainlynch> Due to Symfony 2.8 a lot of exceptions are move to events
<gawainlynch> *caught and moved to
<gawainlynch> Has anyone done anything much with SF3/2.8 that would like to help out?
<carsonfull> Ha that's funny
<gawainlynch> carsonfull: I know :-/
<gawainlynch> Problem being that Bopp and I are hitting lots of stuff that's really hard to debug without xdebug, and it would be good to get that feedback back
<gawainlynch> I can run xdebug… but yeah
<Bopp> Yeah, white screens of nothing are hard to debug. :-)
<carsonfull> Just need to change error reporting
<carsonfull> leve
<carsonfull> l
<Bopp> carsonfull: nope
<gawainlynch> carsonfull: On E_ALL
<Bopp> at least, i couldn't get it to work
<carsonfull> E_ALL doesn't include everything
<gawainlynch> The only way I could get everything was display_errors
<gawainlynch> It's largely in the event now
<carsonfull> what event?
<gawainlynch> Kernel exception
<gawainlynch> But PHP is getting knickers in a twist somehwere
<gawainlynch> *spelling
<gawainlynch> OK, let's put that on a burner
<carsonfull> Oh do you have an error handler to throw ErrorExceptions?
<gawainlynch> LowLevelCough
* rixdroid has quit (Ping timeout: 264 seconds)
<carsonfull> Oh haha
<gawainlynch> Yeah, 3.1
<carsonfull> It's not a low level exception though?
<carsonfull> Low level is before we have framework setup
<rossriley> gawainlynch: can’t we add something to listen to onKernelException?
<rossriley> and forward onto the normal error handler?
<carsonfull> Just throw ErrorException instead
<gawainlynch> carsonfull: Dude, I am trying to be funny :-P
<carsonfull> Oh ok
<gawainlynch> rossriley: Yeah, the unspoken "humour" here is that carsonfull and I have spent a lot of time on this, and it appears hard as we are catching things in bad place and fighting with Symfony's attempt to manage it
<rossriley> ah ok
* Neal is now known as nealmarques
<gawainlynch> …but it's not easy and someone that has skill + time would be really handy right now
<Bopp> Dumb suggestion: Can't we disable symfony's handling of it, until we're good?
<gawainlynch> Bopp: Not that I am aware of… it's injected statically 
<Bopp> hmm
<carsonfull> No it's not Symfony that's the problem
<gawainlynch> We could switch to Lava-rel
<carsonfull> It's our code
<phillipp> ...
<phillipp> you ...! :P
<slick0> gawainlynch: ops, please
<Bopp> I bet CodeIgniter doesn't have this problem.
<gawainlynch> carsonfull: Not arguing… just that Symfony's *valid* changes are showing up our mistakes
<carsonfull> I know
<gawainlynch> slick0: I would, but I am nervous :-P
<slick0> :)
<gawainlynch> OK… I am not seeing a lot in terms of resolution on anything right now
<Bopp> anyhow, focus, young padawans. ;-)
<gawainlynch> Does anyone have anything to add?>
<Bopp> one thing. 
<gawainlynch> *on any dev matters?
<rixbeck> Bopp: lol
<nealmarques> symfony>codeigniter>laravel 
<phillipp> the documentation stuff
<Bopp> i'm making progress on the docs refactor. 
<carsonfull> rossriley: Does \Bolt\Storage\Field\FieldInterface do anything now?
* Krystian has quit (Client Quit)
<Bopp> soon, we'll be able to server multiple versions, and be able to store them in more than 2 layers. 
<phillipp> there are 2 things from me
* Bopp hands mic to phillipp
<gawainlynch> Bopp: Lodewijk will be happy… he was bugging me today about that :-)
<phillipp> first, a third navigation level to make everything a bit cleaner. but i just read that Bopp is already working on it?
<rossriley> carsonfull: yes
<Bopp> phillipp: yes mate. 
<rossriley> it’s still driving  the field templates.
<phillipp> the second thing: better searchable docs
<rossriley> I’m working on a bridge to handle things while we deprecate it
* AndChat|102836 has quit (Client Quit)
<phillipp> there is a service from algolia (like a hosted elasticsearch) https://community.algolia.com/docsearch/
<carsonfull> rossriley: So where is the new edit template defined? 
<rossriley> plus the new fields will also implement it until we deprecate
<gawainlynch> rossriley: WRT storage… are there any objections to start refactoring out some magic on static entity classes?
<phillipp> its free for opensource projects and they would do all the things for us
<Bopp> phillipp: also working on that! your suggestion is up in the air.. It depends on whether we can keep the versions separate.
<carsonfull> rossriley: And can we have a view template as well?
<rarilaDroid2> rossriley: called bridge over troubled water? ;-)
<rossriley> rarilaDroid2: perfect name
<Bopp> phillipp: if you search for "template" and the first 6 hits are the same page, only in 6 different versions, it's no good. 
<rossriley> gawainlynch: no, what you thinking?
<Bopp> phillipp: one thing that WILL help with that: More levels means "smaller pages", so the search results will point closer to where you need to go. 
<phillipp> Bopp: i think they are aware of it. it works on the laravel documentation too
<gawainlynch> rossriley: Just that it would be good to replace @method with getFoo() setFoo() in the known entities
<Bopp> phillipp: You'll need to show me sometime, then. ;-)
<rossriley> oh, yes no problem with that at all
<gawainlynch> Lovely… just been caught a few times recently
<phillipp> Bopp: sure
<gawainlynch> rossriley: Totally get that it is in build stage, btw
* rixdroid has quit (Ping timeout: 240 seconds)
<gawainlynch> Magic just complicates things at times
<carsonfull> rossriley: If we had a view template for fields we could separate them all into their own twig templates and it would be easier to override
<Bopp> phillipp: Cool. 
<phillipp> Bopp: I'll tell you more about the devmeeting
<phillipp> *after the devmeeting
<Bopp> :+1:
<gawainlynch> OK… anything else important?
<Bopp> I'm done for now. 
<gawainlynch> </meeting>
```