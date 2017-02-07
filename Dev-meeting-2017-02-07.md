Agenda
======

 * Installer progress (@GawainLynch)
 * Beta progress (@GawainLynch)
 * Road to v4: v3 life cycle, specifically deprecation & replacement before 4.0-dev goes full-swing … What's left?
   * Config loading & services
   * DTO & Twig
   * Forms
   * ResourceManager (?)
   * Legacy (should we move `Users` & `Config` to `Bolt\Legacy`?)
   * CSS & associated elements (depends partly of Forms)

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
19:29	+gawainlynch	ping Bopp carsonfull_ gawainlynch rossriley SahAssar
19:29	+SahAssar	pong
19:30	+Bopp	pong
19:30	+rossriley	hello
19:31	+gawainlynch	Ah, cool … let's roll
19:31	+carsonfull_	o/
19:31	+gawainlynch	OK, so Bopp beta
19:32	tompato_	join
19:32	+Bopp	Ok, inching closer with every bug we fix,
19:32	+Bopp	in my opinion there's one thing holding us back.
19:32	+gawainlynch	BTW, did you see the speed up on #6363
19:32	[BoltIssueBall]	#6363 [open] [Tests] Chhh…changes https://github.com/bolt/bolt/pull/6363
19:33	+Bopp	When we do the "beta posting", i'll need to have a good writeup on why/how/what we did to change the local extensions
19:33	+Bopp	and, i REALLY like them so much better than the old implementation.
19:33	+Bopp	Only thing we need to resolve is this:
19:33	+Bopp	https://github.com/bolt/local-extension-boilerplate/blob/master/src/BoilerplateExtension.php#L37-L41
···
19:33	chrispg21	quit
19:33	+Bopp	Carson said it's "a bug", so we need to fix that, so that isn't necesary.
19:34	+Bopp	if that's done, I can finish up the latest tiny bit of the docs,
19:34	+Bopp	and we're golden.
19:34	+Bopp	so, @carsonfull_ :-)
19:34	+carsonfull_	PR incoming
19:34	+Bopp	carsonfull_: Hero!
19:35	+gawainlynch	So, now for a broader oe …
19:35	+gawainlynch	Road to v4: v3 life cycle, specifically deprecation & replacement before 4.0-dev goes full-swing … What's left?
19:35	+gawainlynch	Config loading & services
19:35	+gawainlynch	DTO & Twig
19:35	+gawainlynch	Forms
19:35	+gawainlynch	ResourceManager (?)
19:35	+gawainlynch	Legacy (should we move Users & Config to Bolt\Legacy?)
19:35	+gawainlynch	CSS & associated elements (depends partly of Forms)
19:36	+gawainlynch	I'll move back onto the last of the config loading soon, when my body is up to it … that will unlock work for Ross and I in other branches,
19:36	+carsonfull_	Translations
19:36	tompato_	quit
19:36	+Bopp	Updated backend. :-)
19:36	rarila	join
19:36	+gawainlynch	carsonfull_: Where is RM at now>
19:36	+gawainlynch	?
19:37	rarila	late, sorry :)
19:37	+gawainlynch	Evening, rarila
19:37	+gawainlynch	rarila: Just on the last main point from https://github.com/bolt/bolt/wiki/Dev-meeting-2017-02-07 is you have input
···
19:37	+carsonfull_	There are only two usages left of RM
19:38	+carsonfull_	Translations
19:38	+carsonfull_	and listing templates code
19:38	+carsonfull_	Both I'm hoping to tackle in 3.4
19:38	+gawainlynch	What about the Helpers
19:38	+carsonfull_	They are all deprecated
19:38	+carsonfull_	Any deprecated code still uses RM
19:39	+gawainlynch	OK, I see your point
19:39	+gawainlynch	Any progress on the forms PR collaboration?
19:39	rarila	gawainlynch: drop bear invasion?
19:39	+carsonfull_	You mean user invitations?
19:40	netrace	quit
19:40	+gawainlynch	rarila: Hmm … fair call, but no the last non-example :-P
19:41	rarila	gawainlynch: Don't know what's going on, so now input :)
19:42	+gawainlynch	OK, so anything anyone wants to raise, or are we all in limbo on 3.3? :-)
19:42	+Bopp	limbo?
19:42	+Bopp	I think we're getting closer to 3.3 and then it's new features for 3.4 time. :-)
19:42	+gawainlynch	Oh, just a metaphoric state of mind, that attention is more on that
19:43	+Bopp	One small question: Will your being in AUS affect the weekly meetings?
19:43	+carsonfull_	#6365
19:43	[BoltIssueBall]	#6365 [open] Fix determining base path for dev extensions in src folder https://github.com/bolt/bolt/pull/6365
19:43	[BoltGitHubBot]	[bolt] CarsonF opened pull request #6365: Fix determining base path for dev extensions in src folder (release/3.3...bugfix/extension-src-magic) https://git.io/vDBeR
19:43	+gawainlynch	It's 04:30 in Queensland and 05:50 in the other two states… so good question
19:44	+Bopp	carsonfull_: Cool!
19:44	rarila	gawainlynch: oh, time for your annual visit down under?!
19:44	+Bopp	Just keep us posted.. I don't mind doing it earlier / later in the day.
19:45	+gawainlynch	Haven't been in nearly 18 months … this is a "I desperately need downtime" trip, rarila
19:45	+gawainlynch	Bopp: Yeah, the one when I am in QLD, I might get someone to step up for
19:46	hExDJ	join
19:46	rarila	gawainlynch: oh, I remember me posting this link of the koala visiting the hospital as if it was yesterday
19:46	+gawainlynch	:-)
19:46	+SahAssar	gawainlynch: Don't keep this in mind, just get some rest. :)
19:46	+Bopp	gawain: Lemme know!
19:47	+Bopp	we'll handle ourselves..
19:47	+gawainlynch	SahAssar: Any Bolt I am doing right now is just for fun and a little distraction during the day … recharger plugged in
19:48	+Bopp	opened pull request #6366: Replace Twig with Blade. (release/3.3…feature/blade) https://git.io/vDBSD
···
19:48	+gawainlynch	Yeah, so next Tuesday is that one … so I'll leave it in your capable hands
19:48	+SahAssar	gawainlynch: Great, but I have a feeling you are the kind of princess that has a hard time to turn off and relax for a bit ;)
19:49	+Bopp	opened pull request #6367: Only allow configuration via XML. Boo YML! (release/3.3…feature/moar-xml) https://git.io/hdgryx
···
19:49	+gawainlynch	SahAssar: It's also a, um, well one of those trips I am spending with family as time is running out for some … so yeah, plenty to keep me away
19:50	+gawainlynch	Approves #6367
19:50	+gawainlynch	H'okay then …
19:50	+gawainlynch	#meeting
19:50	[BoltIssueBall]	</meeting> Failed parsing XML: 'hug' expected, No 'love' shown for bot. Program 'meeting' terminated.
```
