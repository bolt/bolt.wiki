Agenda
======

* v3.0.0 release party

Actionable Items
================

* 

Log
===

```
19:29	gawainlynch	ping Bopp carsonfull gawainlynch phillipp rarila rossriley SahAssar slick0
19:29	carsonfull	o/
19:29	phillipp	here
19:29	rarila	peng
19:29	slick0	uin
19:29	gawainlynch	foo
19:29	SahAssar	I'd like to start with proposing that we extend 3.0dev for another 14 months.
19:29	gawainlynch	/kick SahAssar
19:29	slick0	ops please
19:29	slick0	:)
19:29	rarila	SahAssar: did I hear years?
19:29	@ChanServ	mode +o gawainlynch
19:29	SahAssar	:D
19:30	rarila	thinks we should start 3.0 from scratch
19:30	Bopp	pong!
19:30	@gawainlynch	rossriley: Put down that pina colada!
19:30	Bopp	was uploading screenshots!
19:30	@gawainlynch	OK… so
19:31	RattyWork	Yay, congratulations guys :)
19:31	@gawainlynch	If I may… I just want to say a massive thank you to every one of us :-)
19:31	@gawainlynch	It has been a long and hard branch
19:31	Bopp	whoop whoop!
19:31	phillipp	:partey:
19:31	SahAssar	Thanks all!
19:31	rarila	Hip hip…!
19:31	@gawainlynch	Special thanks to carsonfull, SahAssar, rarila, rossriley & phillipp for a very different set of work in getting this over the line
19:32	rarila	also wants to thank gawainlynch for eating all that leaves
19:32	Bopp	Gawain is _right_ now clicking the buttons, to tag the release.
19:32	phillipp	well, my work just starts now xD
19:33	carsonfull	Special-er thanks to gawainlynch for the massive ammount of work he's put in and coordinating all of us slackers
19:33	Bopp	after which i'll package it, and we're ready to release Bolt 3.0.0
19:33	SahAssar	prepares to close all issues with the message "Please try again in 3.0"
19:34	slick0	prepares to rewrite half of the extensions at CA…
19:34	Bopp	slick0: it'll be som much more consistent, though :-)
19:34	slick0	Bopp: totally, i have a head start on that from some work earlier this year, making things consistent
19:35	@gawainlynch	https://github.com/bolt/bolt/releases/tag/v3.0.0
···
19:35	SahAssar	WOOOOOOOO!
19:35	carsonfull	30 mins early :P
19:36	@gawainlynch	https://github.com/bolt/bolt/commit/58f03ac0f118914d48d50c374b5345599ca25c0b#commitcomment-17421547
···
19:36	@gawainlynch	carsonfull: Yeah, that is the commit
19:36	carsonfull	Ohhh derp
19:37	@gawainlynch	OK… so… 3.1
19:37	carsonfull	YAY! So 2.2 support drops now, right? :P
19:37	phillipp	haha
19:37	@gawainlynch	2.2 is a 2016 product
19:37	rarila	carsonfull: what's a 2.2?
19:37	@gawainlynch	Wait… we did a 2.2 release?
19:37	Bopp	carsonfull: want me to check how many commits you made to 2.2 in the last six months? ;-0
19:38	carsonfull	haha
19:38	carsonfull	touche
19:38	@gawainlynch	$ git diff --stat v2.2.0..release/3.0 | tail -n1
19:38	@gawainlynch	1978 files changed, 112290 insertions(+), 63735 deletions(-)
19:38	Bopp	packaging now..
19:38	slick0	amazing
19:39	@gawainlynch	176,025 line delta
19:39	carsonfull	HUGE
19:39	@gawainlynch	carsonfull: We missed 200K ;-)
19:39	Bopp	uploading builds..
19:39	rarila	delta air lines?
19:39	phillipp	no wonder that cloning bolt takes minutes ...
19:40	carsonfull	phillipp: You should do a shallow clone, much faster
19:40	Bopp	carsonfull: A what now?
19:40	phillipp	i know but then i dont know how many versions i can go back
19:40	SahAssar	Bopp: we talked about the --depth argument on slack a while back
19:40	carsonfull	Bopp: shallow clone. Limits the number of commits it pulls down
19:40	@gawainlynch	rossriley: I figure you'll see this later… but from the bottom of my heart, thank you very much for your work and I hope your holiday is treating you well :-)
19:41	Bopp	SahAssar: haha, i completely blanked out on that! :-)
19:41	phillipp	yeah, big thanks to ross
19:41	rixdroid	join
19:41	@gawainlynch	topic Welcome to the Bolt CMS community | http://bolt.cm/ | Latest news: Bolt 3.0.0 stable released | Next dev meeting May 17 2016 @ 17:30 UTC
19:44	rixdroid	quit
19:44	carsonfull	Whoop! So 2 week vaca?
19:45	@gawainlynch	carsonfull: Yeah
19:45	slick0	Huge congrats and thanks to all!
19:45	slick0	now when's 2.3?
19:45	slick0	hides
19:45	@gawainlynch	Let us *all* take it easy for a while
19:45	SahAssar	wait, may 17 is next week
19:45	slick0	oh shoot, gawainlynch still has ops
19:45	Bopp	https://bolt.cm/newsitem/bolt-3-0-0-stable-released
···
19:46	Bopp	binaries uploaded!
19:46	@gawainlynch	SahAssar: Yeah, but that's flexi
19:46	Bopp	post posted
19:46	SahAssar	woop, posting newsitem to reddit :)
19:46	@gawainlynch	+1
19:46	Bopp	i'll do /r/php,
19:46	Bopp	you do /r/webdev, right? :-)
19:46	phillipp	i will upvote both :)
19:46	@gawainlynch	#karma Bopp carsonfull gawainlynch phillipp rarila rossriley SahAssar slick0
19:46	[BoltIssueBall]	BoltKarma for Bopp is now 223
19:46	[BoltIssueBall]	BoltKarma for carsonfull is now 106
19:46	[BoltIssueBall]	BoltKarma for gawainlynch is currently 217
19:46	[BoltIssueBall]	BoltKarma for phillipp is now 8
19:46	[BoltIssueBall]	BoltKarma for rarila is now 149
19:46	[BoltIssueBall]	BoltKarma for rossriley is now 207
19:46	[BoltIssueBall]	BoltKarma for SahAssar is now 138
19:47	[BoltIssueBall]	BoltKarma for slick0 is now 83
19:47	Bopp	SahAssar: please use https://bolt.cm/newsitem/bolt-3-0-0-stable-released as link,
···
19:47	Bopp	so it gets the correct OG:image
19:47	phillipp	i should be here more often. my karma is awful xD
19:48	SahAssar	https://www.reddit.com/r/webdev/comments/4iqg0v/bolt_300_stable_released/
···
19:50	Bopp	https://www.reddit.com/r/PHP/comments/4iqfxb/bolt_300_stable_released/
···
19:51	rarila	phillipp: you don't get karma for being here… hmm, when I think about that…
19:52	phillipp	i know but i often say things gawain likes. that could give karma xD
19:53	@gawainlynch	I am tempted to modify the tdammers code to accept phillipp's name too ;-)
19:54	phillipp	the what?
19:54	phillipp	xD
19:55	@gawainlynch	So after I first wrote the karma feature into the bot, tdammers logged on to a second client and a different nick and gave himself karma (to prove that he could and be funny)
19:55	@gawainlynch	So I gave him something like -1000 and then he came up with the idea that his should go backwards
19:55	@gawainlynch	#karma tdammers
19:55	[BoltIssueBall]	BoltKarma for tdammers is now -1063
19:55	@gawainlynch	#karma tdammers
19:55	[BoltIssueBall]	BoltKarma for tdammers is now -1064
19:57	phillipp	lol
19:59	SahAssar	#karma phillipp phillipp
19:59	[BoltIssueBall]	BoltKarma for phillipp is now 9
19:59	[BoltIssueBall]	BoltKarma for phillipp is now 10
19:59	SahAssar	phillipp: double digits now ;)
19:59	phillipp	whoop xD
20:01	SahAssar	btw bopp: "You've always been able to specify your own content-types in extensions"... Isn't extensions the place where we can't specify contenttypes?
20:02	rarila2	join
20:03	rarila	quit
20:07	phillipp	quit
20:08	Guest35145	join
20:08	Guest35145	nick ___Ian
20:10	@gawainlynch	SahAssar: Ah crap… I missed that too
20:10	@gawainlynch	Still not telling anyone the secret to how to do an extension CT :-P
20:14	SahAssar	:D
20:14	SahAssar	I guess I'll have to pry it out of you someday
20:34	rossriley	looks like i missed a karma party
20:34	@gawainlynch	rossriley: !
20:34	@gawainlynch	Glad you made it mate
20:34	carsonfull	#karma rossriley
20:34	[BoltIssueBall]	BoltKarma for rossriley is now 208
20:34	@gawainlynch	#karma rossriley
20:34	[BoltIssueBall]	BoltKarma for rossriley is now 209
20:34	SahAssar	#karma rossriley
20:34	[BoltIssueBall]	BoltKarma for rossriley is now 210
20:35	RattyWork	quit
20:36	RattyWork	join
20:47	rossriley	congrats everyone, who’d have thought it would be such a journey
20:48	@gawainlynch	Yeah, that is so very tur
20:48	@gawainlynch	*true
20:49	Bopp	The "CMS Airship" guy has an opinion to voice, too: https://www.reddit.com/r/PHP/comments/4iqfxb/bolt_300_stable_released/d309ibw
···
20:51	carsonfull	Yeah that's not very good. Really that whole area needs to be scrapped and rewritten with symfony/security
20:52	rossriley	there’s nothing wrong with md5’ing that, I had a check over it too to make sure there was no problem
20:53	carsonfull	Yeah you're right. I spoke too soon
20:55	SahAssar	rossriley: got time for a quick OT question?
20:56	carsonfull	Bopp: It's not to revalidate sesssion, but unvalidate if those change right?
20:57	rossriley	SahAssar: yes
20:57	SahAssar	rossriley: IIRC you used shopify a bit, right? Ever used it with langify?
20:58	@gawainlynch	SahAssar: Can you try https://bolt.cm on your phone for me please
···
20:58	rossriley	SahAssar: no, afraid not, the ones I’ve used have all been english only stores
20:59	@gawainlynch	"This is a local shop, for local people"
21:00	SahAssar	gawainlynch: looks fine... did the only other guy in the world with a windows phone in the world complain to you?
21:00	Bopp	carsonfull: oh, you are correct.
21:00	@gawainlynch	SahAssar: No, two Android users so far
21:00	SahAssar	rossriley: Ah, gotcha.
21:00	@gawainlynch	…but I am seeing it with cURL
21:01	RattyWork	quit
21:01	SahAssar	what did they say? that it is inaccessible or just a bit broken?
21:01	RattyWork	join
21:01	Bopp	"certificate error"
21:01	@gawainlynch	One might be inacc. but cURL and one phone are getting cert errors
21:02	rarila2	gets that too
21:02	SahAssar	I'm guessing you used https://mozilla.github.io/server-side-tls/ssl-config-generator/ to generate the config?
···
21:02	@gawainlynch	SahAssar: Yeah, but HSTP is off
21:03	SahAssar	You mean HSTS?
21:03	@gawainlynch	SahAssar: No… I mean HSTS!!!! :-P
21:03	SahAssar	:D
21:03	rossriley	fails on windows phone, on browserstack
21:03	@gawainlynch	When did people stop terminating these acronyms in "protocol"
21:04	SahAssar	https://www.ssllabs.com/ssltest/analyze.html?d=bolt.cm
···
21:04	SahAssar	Seems to have some chain issues, but that should just be the OCSP stapling, and it should download the intermediates fine...
21:05	@gawainlynch	Yeah, that's what it looks like
21:05	rossriley	yes, tls, 1.0 needs to be on
21:05	SahAssar	But the handshakes fail on WP8 and
21:05	[BoltIssueBall]	notes that if code was poetry, WordPress would have been written in Go… It's more like "code is pooetry if you ask this bot"
21:05	@gawainlynch	Try now
21:05	rossriley	no, sorry I think it’s tls 1.1 that needs to be enables
21:05	SahAssar	Ah, only TLS 1.2 was on?
21:06	@gawainlynch	Look… #kitten
21:06	[BoltIssueBall]	starts to meow at gawainlynch… *purr* *purr*
21:06	SahAssar	I actually have a kitten in my lap right now :)
21:08	SahAssar	Yep, seems fine noe
21:08	SahAssar	*now
21:09	@gawainlynch	Can you re-try one more time
21:09	@gawainlynch	(was doing a bunch of "don't ask, restart")
21:10	rossriley	still no for me
21:10	SahAssar	Alright, during one of those restarts it seemed to work...
21:10	rarila2	no on android
21:11	@gawainlynch	SahAssar: But not now
21:11	@gawainlynch	?
21:11	SahAssar	nope
21:11	@gawainlynch	SahAssar: Now?
21:11	SahAssar	Yep, working!
21:12	@gawainlynch	OK… disabled TLS and it works :-P
21:12	SahAssar	I'm trying on IE8 on WinXP, so it should work pretty much everywhere now :)
21:12	@gawainlynch	</joke>
21:12	SahAssar	feels dirty
21:12	@gawainlynch	hands SahAssar some BoltSoap
21:14	SahAssar	grabs the steel wool and a some Boltsoap
21:16	@gawainlynch	Holy freaking crap-balls… I so can't Nginx some days :-D
21:17	SahAssar	Oh, I thought that bolt.cm was still on apache
21:18	Bopp	SahAssar: new server
21:18	Bopp	website, docs are moved.
21:18	Bopp	others are still on the old one
21:18	rarila2	never change a running server ;-)
21:18	Bopp	we need to keep the old one for a while, because i dont think Pilex 0.1 runs on PHP 7.0.6 :-)
21:19	Bopp	http://news.bolt.cm/pilex
···
21:19	rarilaDroid	join
21:19	rarila2	quit
21:20	SahAssar	Now that is nostalgia... I'm gonna try to boot up my first bolt site and see if it runs
21:20	@gawainlynch	Bopp: We'll run up a VM running Debian 2.0 :-P
21:20	SahAssar	I think it was on 0.8.X
21:20	RattyWork_	join
21:20	@gawainlynch	Bolt 0.8?
21:21	RattyWork	quit
21:22	RattyWork	join
21:22	SahAssar	yep, that was when I first used bolt, but then I didn't use it until 2.0dev again
21:22	SahAssar	other stuff came between
21:25	RattyWork_	quit
21:54	@gawainlynch	SahAssar: I didn't know Bolt even existed before v3.0.0
21:54	@gawainlynch	You learn something new every day
21:55	SahAssar	gawainlynch: well, you have racked up an impressive number of commits in the last 3 hours :)
21:55	@gawainlynch	Ha! You want to see yesterday
21:56	@gawainlynch	I was committing to PHPixie like nobody's business
21:57	@gawainlynch	But this new fangled Bolt thing… well…
```