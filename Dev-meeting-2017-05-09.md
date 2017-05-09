Agenda
======

 * 3.3 Public Beta progress [see tracker #6001](https://github.com/bolt/bolt/issues/6001) (@Bob)
 * Discuss Embed.ly replacement
   * https://blog.embed.ly/the-best-is-yet-to-come-f5aac2bd6b13
   * https://noembed.com/
   * http://urlembed.com/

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
19:31]  
gawainlynch ping @bob @carson @sahassar @ross

[19:31]  
carson here

[19:31]  
bob 
 pong!

[19:32]  
gawainlynch OK, the other two can join as they get here … Carson how goes that PR of yours? (edited)

[19:33]  
carson Haven’t had a lot of time in the past several days. Hoping to get back to it tonight/tomorrow.  I know there’s a time crunch here.

[19:33]  
gawainlynch Well, yeah … but RL too … let me know if/what I can help with

[19:33]  
Second point is kinda moot, already done

[19:34]  
bob 
 "Second point" is #6582 ?

[19:34]  
boltissueball #6582 [open] [RFC] Remove .bolt.yml by default. https://github.com/bolt/bolt/issues/6582

[19:34]  
gawainlynch Yes, that is waiting on Carson's PRs

[19:34]  
bob 
 ok, on the same page again. :slightly_smiling_face:

[19:35]  
gawainlynch So that leaves us with moving on getting 3.3 out the door … anyone have anything to raise? (edited)

[19:35]  
bob 
 I have one other thing..

[19:35]  
Bumping bolt.cm to 3.3

[19:35]  
if I do that locally, and push to git..

[19:35]  
gawainlynch It already isn't it?

[19:35]  
ross Whoops late but here

[19:35]  
bob 
 how do we deploy that, these days?

[19:37]  
Bolt backend is on 3.2.6, because I'm afraid that if i update, i'm going to break some carefully thought out deploy-process

[19:37]  
gawainlynch git pull && composer install

[19:37]  
bob 
 I can manage that!

[19:37]  
Ok, anybody object if I do that tonight?

[19:37]  
gawainlynch It will break

[19:38]  
carson We should talk about moving that to a composer install too

[19:39]  
gawainlynch
```
    "require": {
…
        "ohlandt/user-profiles": "^2.0",
…
    },
```

[19:39]  
It already is a Composer install

[19:39]  
carson git pull?

[19:39]  
bob 
 I'm not going to touch that conversion, unless I can properly log in on the server.

[19:39]  
gawainlynch Yes, the project is in git

[19:39]  
carson So at some point there should be a composer update, no?

[19:40]  
gawainlynch I know for a fact that user-profiles breaks heavily on 3.3 for all the reason I warned about

[19:40]  
@carson; It is just a Composer project repo, so Bolt etc lives in vendor

[19:41]  
carson I got that. Same question

[19:41]  
gawainlynch  Yes, we do a composer update in a local install, test, commit, push, pull, composer install (edited)

[19:41]  
carson Cool that’s what I wanted to verify :+1: (edited)

[19:42]  
gawainlynch Yeah, done properly, just no fancy deploy script

19:43]  
bob 
 Ok, so i will start working on updating the site.. See if I can kickstart Phillipp's extension too.

[19:43]  
gawainlynch @carson https://github.com/bolt/site-bolt-cm

[19:43]  
bob 
 But, that thing I mentioned remains: What do we need to do so i can log in to the server again?

[19:43]  
gawainlynch @bob: It will never work

[19:44]  
bob 
 Then we switch if off.

[19:44]  
gawainlynch I tried to explain that again and again, but just got arguments

[19:45]  
bob 
 ok, no need to argue that point again.. The extension is gone.

[19:45]  
I'll update, sans that extension

[19:45]  
gawainlynch WFM … I mean it can be done … just not how it is now, and lots of work that nobody has time for

[19:45]  
bob 
 everything is possible, but nobody's got the time for it, so it's gone.

[19:45]  
let's move on.

[19:46]  
gawainlynch :+1:

[19:46]  
Anything else then?

[19:46]  
bob 
 What do we need to do so i can log in to the server again?

[19:46]  
gawainlynch Will you have some "free-ish" time tomorrow?

[19:47]  
bob 
 sure

[19:47]  
gawainlynch OK, let's have a look at it then, it was something stupid that I did that was blocking Ross … so probably the same deal

[19:47]  
But, on huge over spend of active time right now :smile:

[19:47]  
(today)

[19:48]  
bob 
 I can log in as 'bolt@bolt.cm', but that user doesn't have sudo rights, so there's not much I can do myself (edited)

[19:48]  
gawainlynch Yeah, and that use must not have sudo … we'll get you in :slightly_smiling_face:

[19:48]  
bob 
 I understand

[19:50]  
gawainlynch I just added my key to your account, and I can ssh in to your account

[19:50]  
bob 
 So weird.

[19:51]  
gawainlynch Anyway, we'll check more tomorrow

[19:51]  
bob 
 We'll try tomorrow

[19:51]  
yes.

[19:51]  
I'll work some on the site locally, in the meantime

[19:52]  
gawainlynch Try now

[19:53]  
bob 
 working±

[19:53]  
gawainlynch I only had your TK key there, just added your other one

[19:53]  
bob 
 :facepalm:

[19:53]  
gawainlynch self :facepalm:

[19:53]  
bob 
 anyhow, cool

[19:53]  
I'm back to work

[19:53]  
gawainlynch OK, you should be GTG then :slightly_smiling_face:

[19:54]  
Given there is quiet … shall we call it today then?

[19:54]  
bob 
 Yes, i'm good..

[19:55]  
Hopefully Carson has some time to finish his two PR's, and we can wrap up 3.3

[19:55]  
gawainlynch Yeah, I'm doing everything I can to keep his back covered at the moment with that … so we'll get there :slightly_smiling_face:

[19:55]  
#meeting

[19:55]  
boltissueball  </meeting> Failed parsing XML: 'hug' expected, No 'love' shown for bot. Program 'meeting' terminated.
```
