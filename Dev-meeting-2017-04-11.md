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

```
gawainlynch [7:28 PM] 
ping @bob @carson @ross @sahassar @jkazimir

bob [7:28 PM] 
Yo!!

[7:29] 
You're _WAY_ too early!

[7:29] 
:wink:

gawainlynch [7:29 PM] 
My clock is out of sync (edited)

ross [7:29 PM] 
i'm in, early party

bob [7:30 PM] 
:tea: #tea

boltissueball [7:30 PM] 
has boiled some water, and begins to brew bob a nice cup of tea.

gawainlynch [7:30 PM] 
I had NTP updates turned off while travelling

sahassar [7:30 PM] 
pong

gawainlynch [7:31 PM] 
@ross I still haven't heard from Carson on #6557 … so after the meeting, if he still hasn't had time I do the branches regardless

boltissueball [7:31 PM] 
#6557 [open] [3.3] [Deprecations] Switch YamlUpdater to use Bolt filesystem for YAML handling https://github.com/bolt/bolt/pull/6557

ross [7:31 PM] 
cool

gawainlynch [7:32 PM] 
So … the ongoing item
* 3.3 Public Beta progress see tracker #6001 (@BobdenOtter)

boltissueball [7:32 PM] 
#6001 [open] [Tracker] Bolt 3.3 Release Blocking Issues https://github.com/bolt/bolt/issues/6001

bob [7:33 PM] 
Let's merge bolt/thumbs#41, and open a new issue for the issue that it surfaced?

boltissueball [7:33 PM] 
#41 [closed] Issue 40 better rss item links https://github.com/bolt/bolt/pull/41

ross [7:33 PM] 
if @carson is about and wants to push up what he's done on #6382 I'm happy to finish off

boltissueball [7:33 PM] 
#6382 [open] [RFC] Improving Controller Reusability https://github.com/bolt/bolt/issues/6382

ross [7:33 PM] 
I have a few projects that I was trying to port to 3.3 so I've got something real-world to test against

gawainlynch [7:34 PM] 
@bob WFM

bob [7:34 PM] 
Cool

carson [7:34 PM] 
I’ll get TemplateView up today or tomorrow. Just finishing up a dependency

bob [7:35 PM] 
Hey Carson,

[7:35] 
And the last one on that list: #6504

boltissueball [7:35 PM] 
#6504 [open] Improving the wording and looks of the SecurityPolicy and Twig-in-content errors. https://github.com/bolt/bolt/pull/6504

bob [7:36 PM] 
I don't want to keep more on your plate than necessary, and i'd still be happy to revert to the previous working-but-less-savvy solution, to get it in.

[7:36] 
(being: Not inserting HTML, but trhowing an exception.. Just not a _specific_ exception)

carson [7:37 PM] 
Yeah I would be fine with that for now

[7:38] 
Feel free to rebase my commit out of that branch I still have a local copy

bob [7:38 PM] 
euhm.. yeah..

gawainlynch [7:38 PM] 
@bob Shall I :wink:

bob [7:39 PM] 
Yes please. :slightly_smiling_face:

carson [7:39 PM] 
You can just remove the entire catch block

[7:41] 
I’m looking at 6557 right now


gawainlynch [7:42 PM] 
6504 updated with dropped commit


carson [7:43 PM] 
The third commit isn’t needed either. and the second should be squashed into the first

bob [7:44 PM] 
yes to both

gawainlynch [7:44 PM] 
@carson done

carson [7:45 PM] 
I still think the catch block can be removed too. but if not then remove the logger call

gawainlynch [7:46 PM] 
Let's just keep scope on the PR, get it in and worked on later

bob [7:46 PM] 
Yup

carson [7:46 PM] 
This is very much in scope of the PR

[7:47] 
You’re going to have double exception messages in the log with how it currently is

bob [7:48 PM] 
Hmm, that's true too

gawainlynch [7:49 PM] 
Also done

bob [7:50 PM] 
Haven't you reverted too much now?

gawainlynch [7:50 PM] 
No, that's Carson's point … it's getting caught later anyway

bob [7:51 PM] 
Ok.

gawainlynch [7:51 PM] 
grumbles something about `Legacy`

carson [7:51 PM] 
Can you revert the quote changes in SecurityPolicy file as well?

bob [7:51 PM] 
No!

[7:52] 
They look better with single quotes.

[7:52] 
It's the small things that matter.

gawainlynch [7:53 PM] 
Singles are grammatically correct too, FWIW

carson [7:53 PM] 
Ok I’m not going to fight that. I’ll keep that in mind when I’m coding so I can be consistent

[7:54] 
Can the commit message be updated to reflect what’s actually being changed?

bob [7:54 PM] 
I can update the text in the PR.

carson [7:56 PM] 
That’s not the same thing :slightly_smiling_face:

gawainlynch [7:57 PM] 
OK, solutions or nadda

bob [7:57 PM] 
I changed the PR text.

carson [7:57 PM] 
Gawain can you update the commit message?

gawainlynch [7:59 PM] 
I did

bob [7:59 PM] 
:shipit:

carson [7:59 PM] 
Thanks!

gawainlynch [8:00 PM] 
So, anything more? (edited)

carson [8:01 PM] 
Nothing from me

bob [8:01 PM] 
sp?

gawainlynch [8:02 PM] 
can't tttyyyyyppe

gawainlynch [8:02 PM] 
#meeting

bob [8:02 PM] 
I hopefully have a full set of wireframes by next week.

[8:02] 
.. for discussion.

[8:02] 
.. if needed.

[8:02] 
#meeting

boltissueball [8:02 PM] 
</meeting> Failed parsing XML: 'hug' expected, No 'love' shown for bot. Program 'meeting' terminated.

bob [8:03 PM] 
*cough*

bob [8:03 PM] 
:wink:

gawainlynch [8:03 PM] 
:+1:

bob [8:45 PM] 
Updated #6001

boltissueball [8:45 PM] 
#6001 [open] [Tracker] Bolt 3.3 Release Blocking Issues https://github.com/bolt/bolt/issues/6001
```