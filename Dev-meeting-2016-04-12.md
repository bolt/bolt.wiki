Agenda
======

* Blockers
  * Beta 3 or RC 1
* 

Actionable Items
================

* 

Log
===

```
<gawainlynch> ping Bopp carsonfull gawainlynch phillipp rarilaDroid rossriley SahAssar slick0 
<slick0> pong
<Bopp> pong
<SahAssar> pong
<phillipp> gnop
<carsonfull> here
<gawainlynch> … and rixbeck if you're home
<gawainlynch> OK… while we wait on Ross
<gawainlynch> carsonfull: #4095 
-[BoltIssueBall]/#boltcms- #4095 [open] [Feature] Thumbnails/Uploads/FileManager with remote filesystems https://github.com/bolt/bolt/issues/4095  — assigned to CarsonF
<Bopp>  #tumbleweed
<Bopp> ;-)
<carsonfull> Still in progress. Working on S3 directories. Turns out it's not an easy problem to solve
<gawainlynch> carsonfull: Able to give any rough ETA?
<carsonfull> Getting closer to solution though
<Bopp> cool
<gawainlynch> For those curious… I have #5161 and will get to that
-[BoltIssueBall]/#boltcms- #5161 [open] Create Project from single composer.json throws errors https://github.com/bolt/bolt/issues/5161 
<carsonfull> Still needs a few days of actual work
<gawainlynch> WFM… as per our discussion privately, we'll coordinate that
<carsonfull> Cool
<gawainlynch> rossriley would be great for input on #5117 #5142 #5143 but isn't here yet
-[BoltIssueBall]/#boltcms- #5117 [open] Database entities won't hydrate if columns use captials https://github.com/bolt/bolt/issues/5117 
-[BoltIssueBall]/#boltcms- #5142 [open] Imagelist in templatefields is quirky: Doesn't "stick", Stack not working. https://github.com/bolt/bolt/issues/5142  — assigned to rossriley
-[BoltIssueBall]/#boltcms- #5143 [open] Templatefields (and repeaters) should NOT allow templateselect. https://github.com/bolt/bolt/issues/5143 
<gawainlynch> Other than that… anyone have anything to raise? Or is it #beer time?
* [BoltIssueBall] $this->app['bartender']->setDrink('beer')->setTab('gawainlynch')->serveAll();
<gawainlynch> Bopp?
<slick0> no #whisky?
* [BoltIssueBall] pours a nip of Glenavon Special for slick0.
<phillipp> one thing i am not sure if its a bug:
<Bopp> gawainlynch: what? :-)
<gawainlynch> Anything to raise/add, Bopp?
<Bopp> oh, right
<Bopp> i'm super-derpy today, sorry. :-)
<phillipp> today i installed the members extension (dev-master) on beta 2. when i hit the check update button in the backend, it shows me 2.x.x of the extension. not sure if thats correct
<gawainlynch> It's going around the office mate ;-)
<Bopp> just wanted to note that Beta 2 is out, and so far seems to go failry smoothly
<gawainlynch> phillipp: That isn't correct
<phillipp> then i make an issue after the meeting
<gawainlynch> phillipp: Log it if you could
<Bopp> I was a bit worried that the "outside or webroot" thing would cause more issues, as would "php 5.5.9". 
<Bopp> but so far, so good. 
<gawainlynch> Yeah… I think we'll see the complaints on that post stable
<SahAssar> Heads up: I'm going to open an RFC about renaming some config settings to make things more consistent :)
<SahAssar> For deprecation in 3.1 and removal in 4.0 that is
<Bopp> gawainlynch: as an aside.. that weird path on the assets thing i showed you yesterday, that was all PEBCAK. 
<phillipp> i'll invite graham xD
<Bopp> SahAssar: Sure thing! 
<gawainlynch> SahAssar: Has my vote
<gawainlynch> SahAssar: I've wanted to do a whole clean up and reshuffle on that file too
<gawainlynch> …for a while
<gawainlynch> OK… anything else?
<gawainlynch> 5… 4… 3…
<Bopp> ok.
<phillipp> #nobeer
<Bopp> hope ros chimes in later on those issues. :-)
<SahAssar> </meeting>
```