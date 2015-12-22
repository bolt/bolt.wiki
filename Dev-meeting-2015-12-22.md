Log
===

```
<gawainlynch> ping Bopp carsonfull rarila rixbeck SahAssar slick0 
<carsonfull> here
<Bopp> jason__: It just stores coordinates, that's all.. You can use these to build your own maps using google maps, or leafletjs
<slick0> here
<rixbeck> pronto
<gawainlynch> SahAssar fired too early :-D
<SahAssar> pong
<Bopp> #4202 for the lazy
-[BoltIssueBall]/#boltcms- #4202 [open] [Tracker] Bolt 3.0 Release Blocking Issues https://github.com/bolt/bolt/issues/4202 
<jason__> @bopp how can I get a specific part of the geolocation? for example just the latitude?
<gawainlynch> OK… So… let's have a brief one this week :-)
<Bopp> jason__: {{ dump(record.geolocation) }} and you'll see. 
<gawainlynch> slick0: If you're able to raise your head… it'd be good to touch base on docs
<gawainlynch> Until then, Bopp #4444 
-[BoltIssueBall]/#boltcms- #4444 [open] [Tracker] Missing functionality for widgets. https://github.com/bolt/bolt/issues/4444  — assigned to bobdenotter
<Bopp> ok,
<Bopp> mostly docs! 
<gawainlynch> I presume you're waiting on what happens with docs
<gawainlynch> ^ that
<Bopp> yes. I have some outlines, but i need to finish them, and get it integrated with the docs themselves
<gawainlynch> Kew
<gawainlynch> Upload ones (3 in "general") should all fall by the wayside as the extension stuff comes together
<slick0> i'll be honest, i haven't touched docs as of yet… all i know about them, is there's a tracker issue
<gawainlynch> slick0: Thanks for coming mate
<gawainlynch> More want to see how we can connect you and carsonfull up on moving "something" forward
<slick0> being kept quite busy here, but starting to lighten up a bit now for the holiday
<slick0> ok
<gawainlynch> I had a brief looks at Ross' PR for the docs, but couldn't make that work… but he went and had a birthday or something ;-)
<slick0> yea, he's at the pub, i'm sure
<gawainlynch> More power to him!
<gawainlynch> OK… Session stuff… carsonfull 
<carsonfull> Session stuff? It hasn't been touched in awhile
<gawainlynch> Yep… 
-[BoltIssueBall]/#boltcms- #3929 [open] Is the new session code supposed to set 6 cookies?  https://github.com/bolt/bolt/issues/3929  — assigned to CarsonF
-[BoltIssueBall]/#boltcms- #4220 [open] Unable to delete records https://github.com/bolt/bolt/issues/4220 
-[BoltIssueBall]/#boltcms- #3954 [open] Cannot set session ID after the session has started. https://github.com/bolt/bolt/issues/3954  — assigned to CarsonF
-[BoltIssueBall]/#boltcms- #4158 [open] Force leading period on domain for session cookies https://github.com/bolt/bolt/issues/4158  — assigned to CarsonF
-[BoltIssueBall]/#boltcms- #4157 [open] CSRF cookie for paths with trailing slash https://github.com/bolt/bolt/issues/4157  — assigned to CarsonF
* gawainlynch is lazy tonight
<Bopp> :-D
<gawainlynch> …and really tired
<rixbeck> e!
<gawainlynch> OK… so while carsonfull types out on his phone…
<carsonfull> lol
<gawainlynch> Extensions… 
<carsonfull> I have nothing to say.
<carsonfull> They need to be addressed, but extensions took prioritty
<carsonfull> priority
<gawainlynch> We're close… and for some reason I went and moved country and carsonfull has sprints… 
<gawainlynch> Extend UI is working again
<gawainlynch> Most of the framework is in place
<Bopp> yes, excellent
<gawainlynch> The next couple of days carsonfull & I are going to get the load chain back in action
<gawainlynch> …but we also have some day… some thing… at the end of the week
<carsonfull> hm?
<gawainlynch> carsonfull: Christmas
<carsonfull> oh. right
<Bopp> the thing with family, food, and drinks and friends :-)
<gawainlynch> If nobody has any attached panic to that, I am going leave that at "update" and move on…?
<carsonfull> Yeah, not to mention I have family coming in and staying for a few days
<gawainlynch> SahAssar how are you handling things with issues and base-2016?
<Bopp> yes, when it's "in", i'd like to raise my hand to update a shitload of extensions. 
<carsonfull> ^ yay
<gawainlynch> Bopp: We can do it together over beer!!!! :-)
<Bopp> sounds even better
<gawainlynch> …if you want
<SahAssar> still need some feedback but will ba handling stuff on the train tomorrow
<gawainlynch> +1
<SahAssar> sorry, on my phone, so a bit slow
* rixbeck raises hand
<gawainlynch> Fire away, Rix
<rixbeck> I have some time now and thought refactoring Pager while reading 3.0 code... any opposition?
<gawainlynch> Rix, open… what did you have in mind mate?
<carsonfull> Can we talk about this after?
<gawainlynch> You want to add another impossible todo to your list, carsonfull ;-)
<rixbeck> a little bit dirty for me still... not seems OO style still, ugly statics in 
<Bopp> rixbeck: yes, i think we're all open. But, let's open an issue on github, where you (very briefly) outline what needs to be done? 
<rixbeck> okay
<carsonfull> rixbeck: Absolutely, it is dirty and needs to be addressed
<gawainlynch> Yeah… I am with that… and +1 on less statics
<Bopp> (just keeping up the pace, and stay focused!) :-)
<Bopp> yes, agreed!!\
<gawainlynch> …and I give another +1 on rossriley's behalf for the statics part
* gawainlynch waits for slick0 to bring up Godwin
<rixbeck> lol
<gawainlynch> Only time I have ever see rossriley lose his cool was over them
<gawainlynch> OK… so given birthdays, Christmas & New Year… how are we all placed to drop the 29th and take a bit of down time and start this again on the 5th?
<Bopp> fine by me!
<carsonfull> Static methods are fine. It's when they are used like globals that they are bad
<carsonfull> Very behind
<rixbeck> carsonfull: agree
<gawainlynch> public static pushCarsonsButtons()
* gawainlynch failed
<SahAssar> agreed
<Bopp> Carson::buttonPush()
<gawainlynch> :)
<gawainlynch> </close>
<Bopp> wait!
<Bopp> i have two things! 
<gawainlynch> Oops… Fire mate, sorry
<Bopp> first of all, did we all see phillip's nice work on boltthem.es ? 
<rixbeck> no
<gawainlynch> Yeah… Freaking awesome!
<Bopp> secondly, we launched our first Bolt 3.0 site in production: http://www.writersunlimited.nl/
<Bopp> now i'm done! 
```