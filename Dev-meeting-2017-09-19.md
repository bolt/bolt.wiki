Agenda
======

 * 3.4.0 beta (@GawainLynch)
   * [milestone 3.4](https://github.com/bolt/bolt/milestone/22) / [Blocking issues](https://github.com/bolt/bolt/issues/6412)
 * Base-2018 theme, see [#7005](https://github.com/bolt/bolt/issues/7005) (@Bob)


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
[19:30] 
gawainlynch ping @bob @carson @lenvanessen @ross @sahassar


[19:30] 
bob Pong https://media.tenor.com/images/a2270391680b4ddbfb856bff743c2627/tenor.gif (272kB) 


[19:31] 
gawainlynch :stuck_out_tongue:


[19:31] 
sahassar Pong


[19:31] 
gawainlynch You know … it just struck me, after all this time of everyone answering "pong" … are you all trying to tell me I smell?


[19:32] 
bob Is that an aussie thing? :wink:


[19:32] 
gawainlynch Must be … "pong" === bad smell


[19:32] 
bob yup, never heard it in that context.


[19:32] 
gawainlynch "Pwar, you pong mate! Go 'ave a shower will ya"



[19:33] 
bob riiiiiight


[19:33] 
:stuck_out_tongue:


[19:33] 
gawainlynch Anyhoo … waiting on some of the others


[19:34] 
bob
They must be busy updating their iDevices to IOS 11.


[19:34] 
carson Here ish


[19:34] 
gawainlynch Hi-ish


[19:34] 
I suspect Ross is going to chime in any second … so "roll out"


[19:35] 
@bob: base-2018 — go


[19:35] 
bob Ok, i've written some words about base-2018


[19:35] 
gawainlynch `<blink>`s


[19:35] 
bob and made some crude wireframes, since those are the best wireframes.


[19:35] 
#7005


[19:35] 
boltissueball #7005 [open] We need a new `base-2018` theme. [encore] https://github.com/bolt/bolt/issues/7005  — assigned to bobdenotter


[19:36] 
bob
If anybody has feedback on that, i'd be happy to hear it.


[19:36] 
And apart from that i'll steadily move forward to getting it designed and coded up.


[19:37] 
Hoping @jmarsh will wake from his holiday-induced slumber, and he can help me out with the first part. :slightly_smiling_face:


[19:37] 
Permitted he has time,that is.


[19:37] 
gawainlynch Yeah, I think largely you are going to have to lead with `git commit`s on that


[19:38] 
bob Yup, i'd like to get it _designed_ by someone else.


[19:38] 
gawainlynch If I have learned one thing, commit and let ~Carson~ people complain is the best way


[19:38] 
:wink:


[19:38] 
bob
but I'll happily take the lead in the coding part, because i've written Twig for Bolt default themes before


[19:39] 
gawainlynch I'll happily review the Twig … but design I am out of my element in


[19:39] 
Actually speaking of … @sahassar have you make any progress on the docs stuff you wanted to tackle


[19:40] 
carson Would it not be better to get some mockups done first?


[19:40] 
bob
@carson Que?


[19:40] 
gawainlynch Wire frames are in the issue :slightly_smiling_face:


[19:40] 
carson What do we think needs to change?


[19:40] 
gawainlynch (I should shut up now, I am guessing)


[19:41] 
bob
@carson Please _read_ it first, as i'm sure it'll answer most of your questions (edited)


[19:42] 
lenvanessen Pong


[19:42] 
carson Sorry. You're right


[19:43] 
bob Anyhow, feel free to leave feedback, but let's move on for now. (edited)


[19:44] 
gawainlynch OK then … beta… also Bob


[19:45] 
bob Ok, We've tackled some nasty DBAL issues (thank you, @gawainlynch)


[19:45] 
There are a few minor things in the pipeline, i think


[19:46] 
But we should be almost ready to go for Beta 3.4


[19:46] 
#6999 and #7002 are kinda tricky, though


[19:46] 
boltissueball #6999 [open] [3.4] Pagination is missing on overview pages in backend. https://github.com/bolt/bolt/issues/6999


[19:46] 
#7002 [open] [3.4] Imagelist fields causing exception in overview https://github.com/bolt/bolt/issues/7002


[19:47] 
gawainlynch Ah 6999 … I was waiting on Ross for that one  … Yeah, that is hard … very hard


[19:48] 
7002 isn't easy, but that leads on to a discussion I want Ross here for too … Mainly SoC


[19:50] 
bob System on a Chip?


[19:51] 
kidding aside, I don't know that acronym.


[19:51] 
gawainlynch Separation of Concerns


[19:51] 
bob
Right!


[19:52] 
@ross Do you think you'll have time to go over them with Gawain?


[19:53] 
(guessing ross will see the notification, when he's back online)


[19:53] 
gawainlynch Yeah, was giving him time


[19:53] 
OK … well … anyone … anything?


[19:53] 
bob one thing.. 3.3.4


[19:54] 
gawainlynch I was hoping to sneak Ross' fix from today in :smile:


[19:54] 
bob Any incoming things we should wait for?


[19:54] 
Right!


[19:54] 
gawainlynch Hence why he was rather key to this whole conversation


[19:54] 
bob
Let's see if we can wait a bit for that, because that'd be good to have..


[19:55] 
other than that, 3.3.4 has a really nice list of fixes over 3.3.3


[19:55] 
so, let's get it out, as soon as reasonably responsible as possible. :wink:


[19:56] 
gawainlynch Yeah, the delta is making me nervous


[19:56] 
… as in nervous about getting any larger


[19:56] 
bob So.. Shall we set, like, thursday as the latest?


[19:58] 
gawainlynch Well, I'm not a fan of time limiting common sense … but none of the 3.3 bugs are themselves time critical, and getting the delta back down means we can go back to fast tagging again … so sure


[19:59] 
bob Ok,cool.


[19:59] 
That's it from me for today! :slightly_smiling_face:


[19:59] 
gawainlynch Same from me then


[20:00] 
#meeting


[20:00] 
boltissueball </meeting> Failed parsing XML: 'hug' expected, No 'love' shown for bot. Program 'meeting' terminated.
```