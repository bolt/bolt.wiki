Agenda
======

 * 3.3 Public Beta progress [see tracker #6001](https://github.com/bolt/bolt/issues/6001) (@BobdenOtter)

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

19:31]  
bob :clock730:

[19:31]  
@channel :bell:

[19:32]  
gawainlynch Here… derp … was helping with diner

[19:32]  
ross here

[19:32]  
sahassar here

[19:32]  
bob Cool.

[19:32]  
gawainlynch So first off:
* 3.3 Public Beta progress see tracker #6001 (@BobdenOtter) (edited)

[19:32]  
boltissueball #6001 [open] [Tracker] Bolt 3.3 Release Blocking Issues https://github.com/bolt/bolt/issues/6001

[19:33]  
bob I'm guessing most of those are on Carson and Ross' plates.

[19:33]  
gawainlynch All of these are connected to … ^ that

[19:34]  
ross they're all on carson actually.. but I can helpout on one to speed things up

[19:35]  
gawainlynch nudges Carson while ordering his lunch

[19:35]  
carson :skull:

[19:35]  
bob pokes Carson with a stick :dusty_stick:

[19:35]  
bob :dusty_stick:

[19:35]  
gawainlynch hugs Carson

[19:36]  
carson #6437 the ball is not in my court

[19:36]  
boltissueball #6437 [open] [3.3] Regression: Twig functions defined extensions, added in content no longer work. https://github.com/bolt/bolt/issues/6437   — assigned to CarsonF

[19:36]  
carson If someone else could snag #6455 that would be great

[19:36]  
boltissueball #6455 [open] [3.3] Regression: No .htaccess throws exception when Apache checks are disabled. https://github.com/bolt/bolt/issues/6455   — assigned to CarsonF

[19:36]  
carson The other 3, yes :confused:

[19:36]  
bob #6437 we decided "wontfix" and live with the slight BC break, yes.. Shall I just close it?

[19:36]  
boltissueball #6437 [open] [3.3] Regression: Twig functions defined extensions, added in content no longer work. https://github.com/bolt/bolt/issues/6437   — assigned to CarsonF

[19:37]  
ross do you want me to sort the apache one carson?

[19:37]  
carson Please

[19:37]  
gawainlynch Grabbed 6455

[19:37]  
Oh

[19:37]  
:smile:

[19:37]  
carson Well you two can fight over it then

[19:37]  
ross ha, defeated

[19:37]  
gawainlynch Go for it Ross

[19:38]  
I was preempting out of guilt

[19:39]  
bob Closed 6437 with "We've decided to _not_  revert the work done wrt SecurityPolicy, and instead mitigate the slight BC break by adding better notices for developers to fix it in their extensions. (see #6504, for a WIP) "

[19:39]  
boltissueball #6504 [open] Improving the wording and looks of the SecurityPolicy and Twig-in-content errors. https://github.com/bolt/bolt/pull/6504

[19:39]  
carson Perfect, thanks Bob

[19:39]  
sahassar :+1:

[19:40]  
carson I was working on the exception stuff. and I must’ve been tired because I reset —hard accidentally :facepalm:  I stopped working on it after that

[19:41]  
gawainlynch `git reflog`

[19:41]  
Or everything dirty?

[19:41]  
carson dirty

[19:41]  
gawainlynch Ouch

[19:42]  
carson wait no. I committed an asdf commit (edited)

[19:42]  
bob [insert Christina Aguilera gif]

[19:42]  
gawainlynch Look in `git reflog` and create a new branch off the last commit to that branch name

[19:43]  
carson it’s in reverse order right?

[19:43]  
newest at top?

[19:43]  
bob yes

[19:43]  
carson Nice! Thanks Gawain that saved me some time :slightly_smiling_face:

[19:44]  
gawainlynch You're very welcome my friend, very welcome :slightly_smiling_face: (edited)

[19:44]  
bob :+1:

[19:44]  
carson You git to wear the git guru hat today :100:

[19:44]  
sahassar #git

[19:44]  
boltissueball says you have three choices: 1. man git, 2. nicely ask gawainlynch, or 3. do it the xkcd way: https://xkcd.com/1597/

[19:44]  
carson (pun intended)

[19:44]  
sahassar number 2 never fails :slightly_smiling_face: (edited)

[19:44]  
bob hehehe

[19:45]  
gawainlynch Anyway … beta … waiting on Carson & now Ross for blockers … then on to glory

[19:45]  
carson So getting back to it, yes I have work to do :smile:

[19:46]  
Can 6382 and 6443 be combined on the list?

[19:46]  
The second is the solution to the first

[19:47]  
That just leaves me with two things

[19:47]  
bob I'll do that!

[19:47]  
Done

[19:48]  
gawainlynch So do we have matters of business to raise?

[19:48]  
bob Think we're good for now.

[19:48]  
ross I'm gonna do an RFC for this feature flag support


[19:49]  
so you can comment on that when I get it up

[19:49]  
gawainlynch Yeah, the lack of that is really on my nerves right now :smile:

[19:49]  
ross I have a plan

[19:49]  
carson That probably relates to what I was going to do with `compatibility` config flags

[19:51]  
gawainlynch uploaded this image: Don't worry, I have a plan.jpg

[19:51]  
carson There’s a difference between `experimental` and `compatibility`, but if a feature can’t be implemented without breaking BC that seems like a `compatibility` flag to me

[19:51]  
bob I have a sneaky suspicion gawainlynch snuck off to stir in the pots. :wink:

[19:52]  
ah, he was making dank memes. :smile:

[19:53]  
Soooo, we good for tonight?

[19:53]  
carson Sure

[19:53]  
gawainlynch Who's turn?

[19:53]  
carson #meeting

[19:53]  
boltissueball </meeting> Failed parsing XML: 'hug' expected, No 'love' shown for bot. Program 'meeting' terminated.```
```

