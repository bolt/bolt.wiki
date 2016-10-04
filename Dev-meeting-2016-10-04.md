Agenda
======

 * How did everyone's testing with the Bolt 3.2 beta go? ಠ_ಠ (@Bob)
 * [Showstoppers](https://github.com/bolt/bolt/issues?q=is%3Aopen+is%3Aissue+label%3A%22Blocking+release%22) for 3.2 stable release. Just a few left. (@Bob)

e.g.
 * Status on drop bear invasion (@YourGitHubID)

Actionable Items
================

 * 

Outcomes
========

 * `bolt/thumbs` FS rework will use `/thumbs/{mount point}/` to separate BC (@CarsonF)

Log
===

```
<gawainlynch> ping Bopp carsonfull gawainlynch rarilaDroid rixbeck rossriley SahAssar slick0 phillipp 
<Bopp> Pong!
<carsonfull> o/
<SahAssar> pong
<gawainlynch> Sorry… was in the little pinrcess room
<phillipp> pong
<gawainlynch> *princess
<rarilaDroid> Peng
<gawainlynch> OK … let's get rolling
<gawainlynch> > How did everyone's testing with the Bolt 3.2 beta go? ಠ_ಠ (@Bob)
<SahAssar> I didn't start until today :(
<gawainlynch> Bopp: BTW, there is probably a need to do another one of our TK ones in 3.2 … so I'll be back on that soon
<Bopp> @gawainlynch Sure thing.. 
<gawainlynch> I found an edge case bug too… SahAssar yours from earlier 
<SahAssar> gawainlynch: Which one?
<gawainlynch> Fix coming in Carson's branch when I can get the test working
<Bopp> I'm in the office tomorrow.. Thursday and friday is Fronteers, so i'll be of little use. 
<gawainlynch> SahAssar: The .session one … the garbage collector assumes the directory exists and the FS layer throws exceptions if you don't check first 
<SahAssar> gawainlynch: Ah, right
<gawainlynch> Bopp: Zero stress … I am thinking we are still 2-3 weeks out on release
<gawainlynch> To be safe
<Bopp> Sounds good to me.. Let's be sure the 3.2.0 goes smoothly
<gawainlynch> > Showstoppers for 3.2 stable release. Just a few left — https://github.com/bolt/bolt/issues?q=is%3Aopen+is%3Aissue+label%3A%22Blocking+release%22
<Bopp> because, if it goes well, we can recommend everybody to upgrade, because of the undersocre thing and exception screens that mean something
<gawainlynch> I have two assigned to me, should be easy fixes… and one on Bopp that I need to get a test case for
<gawainlynch> Bopp: ^ that
<gawainlynch> SahAssar: Issues … anything to report?
<Bopp> We'll prolly bump into more, when we do more testing, but I'll make sure to keep the list with [blocking issues] updated
<SahAssar> No, not really. status unchanged :(
<gawainlynch> rarilaDroid: I have been hoping you'd appear soon too … are you going to be around day time in th enext few days?
<rossriley> sorry i’m in now
<gawainlynch> Hey rossriley :-)
<rarilaDroid> gawainlynch: probably, still feeling a bit ill
<Bopp> carsonfull any ETA on the lists for docs? ;-)
<gawainlynch> rarilaDroid: Again … Oh mate :-(
<carsonfull> Yeah it's next on my non-GMO list
<rarilaDroid> gawainlynch: yeah :-) flu again
<carsonfull> Besides these bugs that have been coming up
<gawainlynch> rarilaDroid: There is no stress … just a few things in motion I'd like to get your input on … but waaaaaaaay too tired right now … and you're not well
<rarilaDroid> gawainlynch: oh, wrong smiley -- yep
<Bopp> carsonfull: I'll just keep bugging you, then. ;-)
<gawainlynch> carsonfull: Brain over the place … but did you have one to raise tonight?
<carsonfull> Bopp: That's fine. 
<carsonfull> Yeah I want to talk about my thumbnail RFC
<gawainlynch> Ah … fire away 
<carsonfull> For those that haven't looked: https://github.com/bolt/bolt-thumbs/issues/31
<carsonfull> Changing the base path is going to be a lot of work. i.e. /thumbs/ -> /thumbnails/ (or something)
<gawainlynch> …and Bopp's concerns about breaking a lot of existing docs
<carsonfull> I think putting the mount point before the size part will be a lot easier...even if it's not as pretty
<Bopp> .. which will break `save_files:`, 
<carsonfull> /thumbs/theme/5x5c/foo/bar.jpg
<carsonfull> Thoughts?
<gawainlynch> Hmm… Probably the best idea yet
<Bopp> would work for me
<carsonfull> Awesome I'll do that then. And we won't have to do a major version of thumbs repo either
<rossriley> yes I can’t see a prob with that either
<Bopp> cool
<gawainlynch> rossriley: Anything from your end?
<rossriley> nothing I can think of, i’ve got a few issues already asigned to me that I am gonna clear up
<rossriley> and I think we may finally be able to close the underscore issues
<gawainlynch> Sweet … and curious, have you had a chance to shake the tree on 3.2 yet yourself?
<gawainlynch> Past the work on under-dashes
<gawainlynch> Bopp: Anything more from your side then?
<Bopp> I'm good.
<gawainlynch> phillipp: How about you, my friend?
<phillipp> weel, i think almost everyone knows where i am working on. i may bug some people in private chats for some help :)
<Bopp> :-D
<gawainlynch> You use private messaging? ;-)
<gawainlynch> OK … SahAssar enough keyboard space?
<SahAssar> </meeting>
```
