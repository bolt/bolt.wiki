```
Nov 10 18:33:12 <gawainlynch>	OK… calling all core devs
Nov 10 18:33:36 <rossriley>	checking in
Nov 10 18:33:47 <SahAssar>	red 5, checking in
Nov 10 18:34:06 <carsonfull>	Go for carson
Nov 10 18:34:18 <gawainlynch>	Bopp: Put down the game controller
Nov 10 18:34:25 <gawainlynch>	rarila: Are you back yet?
Nov 10 18:34:27 <Bopp>	Present!
Nov 10 18:34:37 <gawainlynch>	OK…Yay!
Nov 10 18:34:39 *	slavka` has quit (Ping timeout: 246 seconds)
Nov 10 18:35:32 <gawainlynch>	OK… so there are, as I see, a few prominent areas needing love to get 2.3 out… Storage, session, file system and UI/UX
Nov 10 18:35:52 <gawainlynch>	rossriley: You're the strong silent type… shall you start with storage work?
Nov 10 18:36:14 <Bopp>	#4204 
Nov 10 18:36:15 -[BoltIssueBall]/#boltcms-	#4204 [closed] Triage preparation https://github.com/bolt/bolt/pull/4204 
Nov 10 18:36:41 <Bopp>	sorry, #4202
Nov 10 18:36:41 -[BoltIssueBall]/#boltcms-	#4202 [open] [Tracker] Bolt 2.3 Release Blocking Issues https://github.com/bolt/bolt/issues/4202 
Nov 10 18:36:58 <gawainlynch>	Background we probably want to detail what help we need from each other, and how we need that to play out
Nov 10 18:37:23 <rossriley>	yes, I’ve just gone through and assigned the ones from there I can sort out
Nov 10 18:37:40 <Bopp>	Thing is, I'd like to step up, and help out on most of the open issues, but feel that most are out of my league.. 
Nov 10 18:37:59 <gawainlynch>	rossriley: What do you need help on? Where are you specifically struggling?
Nov 10 18:38:19 <Bopp>	Or, to put differently: If i'd fix them the way i'd fix them, i'm probably only getting in the way of doing it properly :-)
Nov 10 18:38:21 <rossriley>	repeating fields needs a bit more
Nov 10 18:38:25 <rossriley>	TLC
Nov 10 18:38:38 <gawainlynch>	rossriley: That is more in the JS area?
Nov 10 18:38:48 <rossriley>	yes, all the fields are working now...
Nov 10 18:39:15 <rossriley>	although some config validation would be nice… that’s fairly straightforward for anyone else to help out on
Nov 10 18:39:33 <rossriley>	there’s some types that I think we should disallow in repeating fields for now...
Nov 10 18:39:35 <gawainlynch>	As in YAML vaildation?
Nov 10 18:39:38 <rossriley>	yes
Nov 10 18:39:48 <carsonfull>	Oh boy
Nov 10 18:39:54 <gawainlynch>	carsonfull: Yeah, my thought too
Nov 10 18:39:59 <carsonfull>	Can that be a 2.4 thing?
Nov 10 18:40:00 <SahAssar>	rossriley: Which types specifically?
Nov 10 18:40:05 <rossriley>	slug, templatefields, and repeats themselves
Nov 10 18:40:21 <gawainlynch>	We (Carson and I) wanted to tackle this for 2.3 but pushed to 2.4
Nov 10 18:40:25 <rossriley>	don’t want to have to deal with recursive repeat fields in this version :-)
Nov 10 18:40:28 <carsonfull>	I'd rather run validation as content types are parsed from yaml to actual objects
Nov 10 18:40:45 <carsonfull>	objects = php classes
Nov 10 18:40:58 <gawainlynch>	carsonfull: Agreed… but we also should think about how we might safeguard things now with a view to that
Nov 10 18:41:09 <rossriley>	yes, that’s fair enough for 2.4, but just someting simple like we do now already on the contenttypes
Nov 10 18:41:15 <carsonfull>	"beta"
Nov 10 18:41:24 <rossriley>	same as we check for duplicates / reserved words etc
Nov 10 18:41:52 <carsonfull>	gawainlynch: Are you taking notes for all of this somewhere?
Nov 10 18:41:57 <gawainlynch>	Yeah, but we have a behemoth to get out the door, we're not going to get all features to "fully supported mode"
Nov 10 18:42:02 <gawainlynch>	carsonfull: Logging
Nov 10 18:42:19 <rossriley>	I’ve assigned 4209, 4210, 4344 and 4360 to me, those should be fairly straightforward to sort
Nov 10 18:42:23 <carsonfull>	Because that's not a pain to parse through
Nov 10 18:43:03 <gawainlynch>	rossriley: Thanks mate
Nov 10 18:43:06 <carsonfull>	As long as it works as intended, I say it's fine for this release.
Nov 10 18:43:34 <Bopp>	yeah, me too. 
Nov 10 18:43:53 <gawainlynch>	Yeah, there is fine for release, and then a fully fledged supported and advertised feature
Nov 10 18:44:11 <carsonfull>	Oh like s3 uploads?
Nov 10 18:44:14 *	carsonfull hides
Nov 10 18:44:14 <gawainlynch>	Think templatefields
Nov 10 18:44:41 <gawainlynch>	carsonfull: That bit is next
Nov 10 18:44:57 <carsonfull>	I think documentation on that feature would go further than validation at this point
Nov 10 18:45:07 <carsonfull>	Just an example to go off of even
Nov 10 18:45:10 <gawainlynch>	carsonfull: #4108
Nov 10 18:45:11 -[BoltIssueBall]/#boltcms-	#4108 [open] Filter db tables (was Port #3949 to 2.3) https://github.com/bolt/bolt/issues/4108  — assigned to CarsonF
Nov 10 18:45:23 <carsonfull>	Yes, there's that
Nov 10 18:45:23 <gawainlynch>	Bopp: #4260 
Nov 10 18:45:24 -[BoltIssueBall]/#boltcms-	#4260 [open] Link for "View (saved version) on site" re-opens the record editor https://github.com/bolt/bolt/issues/4260  — assigned to GawainLynch
Nov 10 18:45:59 <gawainlynch>	rossriley: I think #4338 will get caught up in your assigned work
Nov 10 18:45:59 -[BoltIssueBall]/#boltcms-	#4338 [open] "Relationships" shows only 'from' relations, not the 'to' ones.  https://github.com/bolt/bolt/issues/4338 
Nov 10 18:46:32 <rossriley>	gawainlynch: I was gonna volunteer to take that one over too, I think the approach I’ve got working for taxonomies will apply too
Nov 10 18:46:32 <Bopp>	gawainlynch: what about 4260? Should I dive in and fix that? 
Nov 10 18:46:48 <gawainlynch>	Bopp: That has your name all over it
Nov 10 18:47:03 <gawainlynch>	Bopp: Looks like a simple controller/Twig miscommunication
Nov 10 18:47:17 <gawainlynch>	rossriley: That is pretty much my thought
Nov 10 18:47:40 <gawainlynch>	The whole collection approach seems to align with a few things flying around
Nov 10 18:47:44 <rossriley>	so, there’s two jobs left on repeating fields… one which will probably be for rarila 
Nov 10 18:47:52 <Bopp>	sure.. Wasn't that the issue where I got wholly confused to why the heck reocord was an \Bolt\Content object, and still didn't have the link() method available?
Nov 10 18:48:23 <Bopp>	Least I could do is dive in, and document what's happening if i can't fix it
Nov 10 18:48:31 <SahAssar>	rossriley: templateselect isn't one of them is it? Does it make sense in a repeating field?
Nov 10 18:48:35 <gawainlynch>	Bopp: Argh… yeah… I might have partly solved that… chat to me if you need later
Nov 10 18:48:53 <Bopp>	gawainlynch: Ok. Lemme assign it to me for now, though.. 
Nov 10 18:48:58 <rossriley>	SahAssar: I’m all for disallowing certain fields, yes… we can always come back and add
Nov 10 18:49:17 <Bopp>	rossriley: agreed with SahAssar.. templateselect makes not much sense as a repeating field. 
Nov 10 18:49:23 <rossriley>	we just need to handle it in the validation to say field: xxxx is not supported as part of repeating fields
Nov 10 18:49:28 <gawainlynch>	What about we start with a short white list of what we know will work easily?
Nov 10 18:49:45 <rossriley>	gawainlynch: ones that worked are ticked off on the tracker
Nov 10 18:49:57 <gawainlynch>	Yeah, only one missing at last look :-)
Nov 10 18:50:11 <gawainlynch>	rossriley: Stellar effort btw
Nov 10 18:50:17 <Bopp>	:+1:
Nov 10 18:50:28 <SahAssar>	#karma rossriley
Nov 10 18:50:30 <[BoltIssueBall]>	BoltKarma for rossriley is now 182
Nov 10 18:50:31 <gawainlynch>	rossriley: If you had to estimate a time frame (roughly) on those issues you've self-assigned?
Nov 10 18:50:52 <rossriley>	i think about a week
Nov 10 18:51:02 <gawainlynch>	carsonfull: Going to kick the second stage of this conversation going as your time is the shortest
Nov 10 18:51:08 <rossriley>	although the two-way relationships I haven’t dived in too deeply yet
Nov 10 18:51:21 <gawainlynch>	carsonfull: File system… update us all
Nov 10 18:51:30 <gawainlynch>	rossriley: Yeah, that one looks hard
Nov 10 18:51:59 <gawainlynch>	rossriley: What I kept hitting was the depth of the object relationships
Nov 10 18:52:50 <gawainlynch>	There is overlap at points that are either derp, or deliberate but not properly traced… I might be wrong and am still waiting on a working xdebug
Nov 10 18:53:06 <Bopp>	gawainlynch: didn't we discuss to do it "the dirty way", if that turned out to be the bottleneck?
Nov 10 18:53:20 <carsonfull>	So iterators & finder is the biggest thing left in FS repo. I've got most of it written and just need to copy and modify tests from symfony/finder. After that I have a branch in core...probably way behind at this point. We just need to move native functions to use filesystem objects. also return false has been replaced with exceptions so those need to be handled accordingly
Nov 10 18:53:24 <gawainlynch>	Bopp: Yeah, also not so easy
Nov 10 18:53:31 <Bopp>	gawainlynch: ok.
Nov 10 18:53:44 <gawainlynch>	Bopp: Part of the problem is how the relations get built
Nov 10 18:53:47 <carsonfull>	Also the filesystem UI needs a bit of an update for the permissions. 
Nov 10 18:54:02 <carsonfull>	Hoping bopp/rarila can help with that
Nov 10 18:54:38 <gawainlynch>	carsonfull: Realistic estimate on when you can ask for help?
Nov 10 18:54:55 <rarila>	SahAssar: thx! I will tell her
Nov 10 18:54:59 <rarila>	back
Nov 10 18:55:16 <gawainlynch>	Nice timing, rarila 
Nov 10 18:55:16 <Bopp>	carsonfull: Sure thing
Nov 10 18:55:25 <carsonfull>	rossriley: I'm confused on the work you've done for the Local adapter permissions. But our local adapter is out of date from upstream....and I think the main reason we extended it previously has been fixed
Nov 10 18:55:46 <carsonfull>	I'm wondering how the extra "read only" permission is going to work as well
Nov 10 18:55:54 <rarila>	Bopp: just one thing: that select makes it impossible to save a 0 value to the db
Nov 10 18:56:30 <carsonfull>	gawainlynch: For iterators probably 15 hours..? Hard thing is finding that time at this point.
Nov 10 18:56:36 <SahAssar>	rarila: If it's required a 0 value should not be allowed.
Nov 10 18:57:00 <gawainlynch>	carsonfull: Yep, get that… this is not "contract" this is let's see where we're at
Nov 10 18:57:11 <Bopp>	rarila: that is correct, but let's discuss that on the github issue, and not in between this meetup :-)
Nov 10 18:57:13 <SahAssar>	rarila: That's at least the spec.
Nov 10 18:57:26 <rarila>	Bopp: didn't know there's a meetup
Nov 10 18:57:35 *	#boltcms :You're not a channel operator
Nov 10 18:57:44 <rossriley>	rarila: it’s here and you’re the guest speaker :-)
Nov 10 18:57:55 <gawainlynch>	Bopp: #4281 is also in your court if you don't mind
Nov 10 18:57:56 -[BoltIssueBall]/#boltcms-	#4281 [open] Extension's query dialogue break when no stable versions are available https://github.com/bolt/bolt/issues/4281  — assigned to bobdenotter
Nov 10 18:58:00 <carsonfull>	gawainlynch: I'm more concerned about all the little things in core that need to be updated, but I know everyone else can help with that as they see it
Nov 10 18:58:14 <rarila>	rossriley: I'd like to thank the family, the director, …
Nov 10 18:58:19 <gawainlynch>	carsonfull: Yeah, and I am in a better time zone for you in a few hours
Nov 10 18:58:59 <carsonfull>	Definitely
Nov 10 18:59:01 <Bopp>	gawainlynch: Sure, i'll take on 4281. 
Nov 10 18:59:35 <rarila>	gawainlynch: cool, then we three can merge in things without Bopp ;-))
Nov 10 18:59:41 <gawainlynch>	Bopp & rarila: There are a few outstanding UI/UX issues in that list and they're all "Koala" to me
Nov 10 18:59:57 <gawainlynch>	Either of you have input on how to get those done?
Nov 10 19:00:08 <Bopp>	gawainlynch: which ones? 
Nov 10 19:00:10 <gawainlynch>	#4223 
Nov 10 19:00:11 -[BoltIssueBall]/#boltcms-	#4223 [open] Clearing a templatefields selection doesn't clear the warning https://github.com/bolt/bolt/issues/4223  — assigned to rarila
Nov 10 19:00:28 <rarila>	gawainlynch: I did comment on that
Nov 10 19:00:47 <Bopp>	rarila: if you could take that one, that'd be great
Nov 10 19:00:48 <gawainlynch>	rarila:  I know, listing them out… but I think we've got all of them under tow
Nov 10 19:01:12 <rarila>	Bopp: i would need help of gawainlynch, as I'd written
Nov 10 19:01:17 <Klauso>	http://i.imgur.com/Ujuids9.png yeah that works, guys)   and it works great)
Nov 10 19:01:24 <SahAssar>	gawainlynch: still not sure if that is an issue, As far as I can tell it's working as expected.
Nov 10 19:01:25 <gawainlynch>	rarila: can do
Nov 10 19:01:41 <rarila>	gawainlynch: same kind of teamwork as with listings
Nov 10 19:01:52 <gawainlynch>	SahAssar: There is an issue… but can't prove/disprove now as master is broken
Nov 10 19:02:04 <gawainlynch>	rarila: More than happy!
Nov 10 19:02:05 <gawainlynch>	:-)
Nov 10 19:02:11 <Bopp>	Klauso: Please make that into an extension! :-)
Nov 10 19:02:27 <gawainlynch>	SahAssar: OK, updates from the issue manager?
Nov 10 19:02:41 <Klauso>	already done, Bopp)
Nov 10 19:02:55 <Bopp>	Klauso: cool 
Nov 10 19:03:21 <Bopp>	I'd like to have a bunch of things done on the base-2016 theme, will need to list them out. 
Nov 10 19:03:22 <Klauso>	it needs 2 files, so i can post it as gist if you're interested.
Nov 10 19:03:26 <gawainlynch>	So I think if I have understood this correctly, we have about 40 hours of rossriley time pending and (adjusting) about 30 hours of carsonfull time… sound about reasonable?
Nov 10 19:03:35 <Bopp>	I like where it's going, but it needs a bunch of work, still 
Nov 10 19:03:36 <SahAssar>	gawainlynch: let's keep this actionable, after the meet.
Nov 10 19:03:48 <SahAssar>	:9
Nov 10 19:03:57 <gawainlynch>	Next and hopefully final point… CA have offered to help us with developer time in their next sprint
Nov 10 19:04:06 <gawainlynch>	…to get 2.3 out
Nov 10 19:04:43 <gawainlynch>	That would need collaboration, but provide support… requests I can pass on to CA?
Nov 10 19:05:16 <gawainlynch>	SahAssar: Sure
Nov 10 19:05:34 <carsonfull>	gawainlynch: Can we just work on getting some specific action items on that master ticket for 2.3. Maybe then they can just pick some of those?
Nov 10 19:06:26 <gawainlynch>	carsonfull: Can you define them… that is part of the problem, there are "bug" issues… but we've drifted from defined objectives and this is the start of a refocus
Nov 10 19:06:32 <SahAssar>	We need to indicate in the tracker what anyone has started work on, so that it's easier to see what holes to fill, no?
Nov 10 19:06:45 <gawainlynch>	SahAssar: "assigned"
Nov 10 19:07:21 <gawainlynch>	Having catch ups like this is really helpful to keep everyone updated too
Nov 10 19:08:07 <carsonfull>	I know there's a lot of confusion around session issues. I'll try to take a look at that
Nov 10 19:08:24 <carsonfull>	I had a master ticket for my fs stuff...I think it's a bit outdated now though
Nov 10 19:08:30 <carsonfull>	4095
Nov 10 19:08:37 <gawainlynch>	carsonfull: Yeah, some of them have not been seen in a while… others are nasty to reproduce
Nov 10 19:09:52 <SahAssar>	just asking here, but "assigned" !== "started work on", right?
Nov 10 19:09:59 <gawainlynch>	rossriley: So you are not in need of CA help, you're happy to carry what you have?
Nov 10 19:10:06 <gawainlynch>	…or Gawain help ;-)
Nov 10 19:10:32 <gawainlynch>	SahAssar: Correct… but that's where it gets sticky
Nov 10 19:10:50 <gawainlynch>	People float in and out of objectives, 'cause we're human
Nov 10 19:11:29 <SahAssar>	Yep, got it :)
Nov 10 19:11:35 >ChanServ<	op #boltcms gawainlynch 
Nov 10 19:11:35 *	ChanServ gives channel operator status to gawainlynch
Nov 10 19:11:43 <[BoltGitHubBot]>	[bolt] rossriley opened issue #4422: [Tracker] Repeating Fields Push to the Finish http://git.io/v8MJO
Nov 10 19:11:52 <Bopp>	gawainlynch: if we find it hard to "assign" a fenced off issue to ca… How about instead one of us helps them get started on bringing one of their improvements to a level so it can be released as an extension. 
Nov 10 19:12:19 <carsonfull>	...because we are all slammed
Nov 10 19:12:26 <gawainlynch>	Bopp: That reminds me… I need to send you a draft email
Nov 10 19:12:57 <gawainlynch>	carsonfull: I know… my point is there is help available… we just need to understand how to make that help helpful :-)
Nov 10 19:13:36 <carsonfull>	I'll try to update my ticket tonight with what's left to be done
Nov 10 19:13:54 <Bopp>	well, having something that "works" for your project, and getting it to work for the general populace are two different things.. I'm sure that i could break what they have in a short time, and keep them occupied with fixing it :-)
Nov 10 19:14:03 <carsonfull>	As you said, once FS is ready for core. we could probably merge it in and have a bunch of people help out
Nov 10 19:14:13 <Bopp>	.. or that
Nov 10 19:14:36 <carsonfull>	Not trying to deny your point Bopp
Nov 10 19:14:44 <rossriley>	yes, I’m happy…. just added a tracker for repeating fields
Nov 10 19:15:02 <gawainlynch>	rossriley: Elegant as always my friend :-)
Nov 10 19:15:05 <Klauso>	sorry for disturbing. If your brains are not tired yet, could you help me create a name for that extension please) it collects some global and per-route data for metas, sharing, etc..
Nov 10 19:15:26 <Bopp>	carsonfull: no worries.. getting 2.3 out has priority.. 
Nov 10 19:16:15 <gawainlynch>	OK… so… does anyone have unheard voice?
Nov 10 19:16:56 <Bopp>	On my personal list, i have some leftover things for widgets.. But, they are not showstoppers and could go into 2.3.x or whatever. 
Nov 10 19:17:10 <gawainlynch>	Bopp & SahAssar: base-2016
Nov 10 19:17:11 <carsonfull>	Bopp: bugs?
Nov 10 19:17:20 <carsonfull>	Ooo yeah that!
Nov 10 19:17:25 <Bopp>	carsonfull: no, extra config options mainly
Nov 10 19:17:57 <SahAssar>	Bopp: regarding base-2016: I'll be reworking that. but any input you have is more than welecome.
Nov 10 19:18:08 <carsonfull>	ah
Nov 10 19:18:12 <carsonfull>	gawainlynch: I'm good
Nov 10 19:18:37 <gawainlynch>	OK, Bopp, carsonfull, rarila, rossriley, SahAssar… November 17 18:30 UTC to touch on this again?
Nov 10 19:18:45 <Bopp>	SahAssar: theme.yml, smaller headings, more images, areas for widgets. 
Nov 10 19:18:50 <Bopp>	(in one sentence)
Nov 10 19:19:05 <gawainlynch>	Not trying to do this "every week", just let us get this one out the door
Nov 10 19:19:24 <carsonfull>	Sure...holidays coming up too...
Nov 10 19:19:26 <Bopp>	gawainlynch: Yes, I'm all in! 
Nov 10 19:19:34 <rarila>	rossriley: you did take over that issue with upload paths?!
Nov 10 19:19:45 <SahAssar>	Bopp: got it, saved, and hopefully done soon :)
Nov 10 19:20:40 <gawainlynch>	OK, calling it as that… rossriley is probably pumping out code… </meeting>
Nov 10 19:20:47 *	gawainlynch has changed the topic to: Welcome to the Bolt CMS community | http://bolt.cm/ | Latest news: Bolt 2.2.13 stable released | Development branch feature frozen | Dev meeting 18:30 UTC November 17
Nov 10 19:20:51 *	gawainlynch removes channel operator status from gawainlynch
Nov 10 19:21:13 <rossriley>	yes, good for me
```