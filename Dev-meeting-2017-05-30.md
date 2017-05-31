Agenda
======

 * 3.3 beta/release progress [see tracker #6001](https://github.com/bolt/bolt/issues/6001) (@Bob)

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
gawainlynch OK, we're kinda-sort all around … ping @bob @carson @ross @sahassar

[19:30] 
ross pong

[19:30] 
sahassar
pong

[19:30] 
gawainlynch OK, first cab off the rank  … 3.3

[19:30] 
bob
pong

[19:31] 
gawainlynch Carson, other than what Bob just mentioned (I think on the tracker), is anything outstanding your end?

[19:31] 
bob
#6001

[19:31] 
boltissueball #6001 [open] [Tracker] Bolt 3.3 Release Blocking Issues https://github.com/bolt/bolt/issues/6001

[19:31] 
carson Yeah the default thumbnail thing

[19:31] 
and exceptions for broken images

[19:32] 
The only other two issues open on that ticket haha

[19:32] 
gawainlynch Yep, that is the answer I was expecting … what do we need (high-level) to get this over the line?

[19:32] 
carson You could do both.

[19:33] 
bob
I, personally, would be happy to get a pragmatic workaround in.

[19:33] 
carson The broken images issue has my suggestions on how to move forward

[19:33] 
gawainlynch You're happy for that?

[19:33] 
carson And I have no knowledge on the not found image not working. It still needs to be researched

[19:33] 
gawainlynch Oh, it hits me all the time

[19:33] 
bob
I know what’s going on there.

[19:34] 
gawainlynch @bob: Let's schedule some PM time and go over that one, and team up

[19:34] 
bob
sure

[19:34] 
gawainlynch @carson Consider them handed over then

[19:34] 
I'll call on your when then PRs land

[19:35] 
@bob That's going to delay my look at the Satis issue :wink:

[19:35] 
bob
No JSONfeed for you, then! :stuck_out_tongue:

[19:35] 
carson ok

[19:35] 
gawainlynch OK … so over to y'all … anything, other than JSON feeds :stuck_out_tongue: to raise?

[19:35] 
carson @gawainlynch did you find anything broken in the latest PRs from me with the script handler updates?

[19:36] 
gawainlynch @carson: not from expected use-cases

[19:36] 
bob
I’ll tag a beta 9 after the meeting, and do more monkey-testing

[19:37] 
gawainlynch If I start moving/renaming stuff and random points in the process, there are some clean ups there … but not blockers

[19:37] 
I'd call those "not supported" anyway

[19:37] 
carson Cool. Unless you find something yourself bob, the composer install process is “finished/updated” and ready to be “reviewed” by whoever you were thinking

[19:37] 
bob
Should we bump #5979 to be a bug and a blocker?

[19:37] 
boltissueball #5979 [open] [RFC] No way to re-trigger copying web assets for extensions.. https://github.com/bolt/bolt/issues/5979

[19:38] 
carson I don’t think so

[19:38] 
gawainlynch @bob: I can add that too (I think)

[19:38] 
bob
It does pop up often enough to be annoying for me.

[19:38] 
carson Isn’t that just calling composer run script anyways?

[19:38] 
gawainlynch I only have so many hours per-day of computer time though

[19:38] 
bob
(as in, having to explain to people “make the folder writable, remove all extensions, reinstall”) (edited)

[19:39] 
gawainlynch @carson: the number of paths to the point where you need it are numerous …

[19:39] 
It's one of those "just get it happening" things

[19:39] 
I can handle it though

[19:39] 
But I am being strict about my queue

[19:40] 
bob
Good. :slightly_smiling_face:

[19:40] 
gawainlynch @ross: BTW, I am back (heavily) on the config stuff

[19:41] 
ross good stuff, I imagine I'll need a big rebase on my WIP branch :wink:

[19:41] 
gawainlynch So we should have something soon to build/clear you backlog too

[19:41] 
You have no idea

[19:41] 
ross ha, I should take a day's rebasing holiday

[19:41] 
gawainlynch Funnily enough, the worst point is currently 3.2 -> 3.3

[19:42] 
3.3 -> 3.4 in some things, but EoLing 3.2 & 3.3 is going to be a happy day

[19:42] 
@ross: Include :beers:

[19:43] 
ross beere-base

[19:43] 
bob
hah!

[19:43] 
gawainlynch We have beer-merges …

[19:44] 
bob
Speaking of which: #6727

[19:44] 
boltissueball #6727 [open] Updating changelog.md and Version.php https://github.com/bolt/bolt/pull/6727

[19:45] 
gawainlynch 3.3's beta count is almost as high as 3.4's alpha…

[19:45] 
OK, K.I.S.S. … #meeting

[19:45] 
boltissueball </meeting> Failed parsing XML: 'hug' expected, No 'love' shown for bot. Program 'meeting' terminated.
```
