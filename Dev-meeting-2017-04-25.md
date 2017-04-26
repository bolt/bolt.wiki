Agenda
======

 * 3.3 Public Beta progress [see tracker #6001](https://github.com/bolt/bolt/issues/6001) (@Bob)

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
19:29] 
gawainlynch ping @bob @carson @ross @sahassar @jkazimir (edited)

[19:29] 
bob Poingk

[19:30] 
gawainlynch Oh, and I refreshed the page … so I know you haven't snuck anything in this time :stuck_out_tongue:

[19:30] 
bob haha

[19:30] 
yeah, not much to add from me, right now.

[19:31] 
gawainlynch Really just waiting on an over-loaded Carson for 3.3?

[19:31] 
bob Still plotting and brooding on backend-redesign, but not much to show for it yet. :slightly_smiling_face:

[19:31] 
Well, there's this one minor thing on my plate.. I want to add a few more references to docs for `.bolt.yml`.

[19:31] 
carson ScriptHandler updates is the only thing left for me

[19:31] 
and tagging collection repo

[19:32] 
bob mainly to point to the correct spots from other places people might be lookinhg.

[19:32] 
carson I still have a feeling there are some doc pages that have invalid info

[19:32] 
gawainlynch Last point on #6582  … and tagging `bolt/collection`

[19:32] 
boltissueball #6582 [open] [RFC] Remove `.bolt.yml` by default. https://github.com/bolt/bolt/issues/6582

[19:32] 
bob @carson Scripthandler updates.. Is there an issue for that?

[19:32] 
@gawainlynch Yeah, that last bullet point on 6582 has my name on it.

[19:33] 
gawainlynch Yeah, sorry, meant those as both "for the audience" :smile:

[19:33] 
carson idk it’s related to removing .bolt.yml

[19:33] 
i.e. the scripthandler will remove the .bolt.yml file if the paths are just defaults

[19:34] 
bob @carson Then we should add that as a fifth bullet point to 6582

[19:34] 
carson Sure

[19:34] 
The code that checks for .bolt.yml is still there too. My branch removes that check as well

[19:35] 
bob Ok, neat

[19:35] 
gawainlynch
> I still have a feeling there are some doc pages that have invalid info

@carson Any hints on what doc pages, and what attention needs giving?

[19:36] 
carson Not sure which pages. But just info related to bootstrapping.

[19:36] 
We need to make sure the old way is completely gone

[19:36] 
and that the .bolt.yml paths aren’t listed everywhere and they are up to date on the one page we want to describe it on

[19:37] 
https://github.com/bolt/bolt-distribution/commit/292d688ee883240c322b139518eba6dcacf34236 will this still be used for 3.3 zip file flat installs?

[19:39] 
bob I think it can be much less lines, but there will be _a_ .bolt.yml for the flat version

[19:40] 
carson Yeah you only need
```paths:
    web: .
```

[19:40] 
bob That, plus one other line.

[19:40] 
carson Which one?

[19:40] 
bob I'm looking.. Gawain showed me the other day.

[19:41] 
gawainlynch Then I can update that

[19:41] 
Hang on … on 3.3+ that is all that is in the vendor one?

[19:42] 
carson “vendor one”?

[19:42] 
gawainlynch https://github.com/bolt/bolt/blob/release/3.3/.bolt.yml

[19:42] 
That's all it is using

[19:42] 
carson Yes, that’s for core though

[19:43] 
gawainlynch I am so lost

[19:43] 
carson You don’t need to change the `bolt_assets` path for user installs

[19:44] 
gawainlynch Then, "Gawain can you add to the script to remove that `bolt_assets` line in the flat install" would have been really helpful :stuck_out_tongue:

[19:44] 
carson Wait the script uses a clone of the git repo?? :facepalm:

[19:44] 
gawainlynch No!

[19:44] 
Argh

[19:44] 
carson I’m lost too then

[19:45] 
All I was saying is that 3.3+ flat web installs only need that one path in their .bolt.yml file. Normal installs don’t need the file at all

[19:46] 
gawainlynch And they are not being added to normal installs, only two different types to flat installs, as they are Composer installs with public's content moved to root

[19:47] 
The "file" in that commit is to keep the script working for 3.2 installs while we do them

[19:47] 
https://github.com/bolt/bolt-distribution/blob/master/include/functions.sh#L189-L204

[19:48] 
carson Ok

[19:48] 
This is wrong though: https://github.com/bolt/bolt-distribution/blob/master/include/functions.sh#L197

[19:49] 
gawainlynch Yes, you would like me to remove the last line from the file it imports

[19:50] 
carson Well I’d rather you just create a new file. That seems less error prone

[19:52] 
bob (i'm here, btw.. just reading along with the discussion :wink: )

[19:52] 
carson I just definitely wouldn’t expect the repo’s .bolt.yml to be used in a production install.

[19:53] 
Wouldn’t it be better to define what is need vs what is not needed from git repos config?

[19:53] 
gawainlynch PRs welcome

[19:54] 
carson Fine.

[19:54] 
After my core changes, i’ll do that too

[19:55] 
bob :slightly_smiling_face:

[19:55] 
gawainlynch I'm updating it now, I just mean it's a long winding, almost rant, that can be ask simple as "Can you change a line in a file", or a PR

[19:56] 
carson Sorry wasn’t trying to do either. Just didn’t want to come off bossy. I probably failed there too lol

[19:58] 
bob Ok, other points to go over? :slightly_smiling_face:

[19:58] 
gawainlynch https://github.com/bolt/bolt-distribution/commit/d3fbb6d0d0599a05d59c689b4a0b9567534bd890


[19:59] 
carson Is the if statement checking if 3.3+?

[19:59] 
gawainlynch No, just the presence of, which isn't there is 3.2

[19:59] 
carson Well right, but to determine if the version is 3.3+ (edited)

[20:01] 
gawainlynch OK, well, yes it is checking something to make an assumption of 3.3+

[20:01] 
`vendor/bolt/bolt/.bolt.yml` doesn't exists in the repo before `release/3.3`

[20:01] 
carson Yeah I know.

[20:02] 
I won’t fight that battle today :slightly_smiling_face:

[20:02] 
Meeting done?

[20:02] 
gawainlynch When we drop 3.2 the block goes

[20:02] 
It's a hack while I am on low-work time


[20:02] 
#meeting

[20:02] 
boltissueball </meeting> Failed parsing XML: 'hug' expected, No 'love' shown for bot. Program 'meeting' terminated.19:29] 
gawainlynch ping @bob @carson @ross @sahassar @jkazimir (edited)

[19:29] 
bob Poingk

[19:30] 
gawainlynch Oh, and I refreshed the page … so I know you haven't snuck anything in this time :stuck_out_tongue:

[19:30] 
bob haha

[19:30] 
yeah, not much to add from me, right now.

[19:31] 
gawainlynch Really just waiting on an over-loaded Carson for 3.3?

[19:31] 
bob Still plotting and brooding on backend-redesign, but not much to show for it yet. :slightly_smiling_face:

[19:31] 
Well, there's this one minor thing on my plate.. I want to add a few more references to docs for `.bolt.yml`.

[19:31] 
carson ScriptHandler updates is the only thing left for me

[19:31] 
and tagging collection repo

[19:32] 
bob mainly to point to the correct spots from other places people might be lookinhg.

[19:32] 
carson I still have a feeling there are some doc pages that have invalid info

[19:32] 
gawainlynch Last point on #6582  … and tagging `bolt/collection`

[19:32] 
boltissueball #6582 [open] [RFC] Remove `.bolt.yml` by default. https://github.com/bolt/bolt/issues/6582

[19:32] 
bob @carson Scripthandler updates.. Is there an issue for that?

[19:32] 
@gawainlynch Yeah, that last bullet point on 6582 has my name on it.

[19:33] 
gawainlynch Yeah, sorry, meant those as both "for the audience" :smile:

[19:33] 
carson idk it’s related to removing .bolt.yml

[19:33] 
i.e. the scripthandler will remove the .bolt.yml file if the paths are just defaults

[19:34] 
bob @carson Then we should add that as a fifth bullet point to 6582

[19:34] 
carson Sure

[19:34] 
The code that checks for .bolt.yml is still there too. My branch removes that check as well

[19:35] 
bob Ok, neat

[19:35] 
gawainlynch
> I still have a feeling there are some doc pages that have invalid info

@carson Any hints on what doc pages, and what attention needs giving?

[19:36] 
carson Not sure which pages. But just info related to bootstrapping.

[19:36] 
We need to make sure the old way is completely gone

[19:36] 
and that the .bolt.yml paths aren’t listed everywhere and they are up to date on the one page we want to describe it on

[19:37] 
https://github.com/bolt/bolt-distribution/commit/292d688ee883240c322b139518eba6dcacf34236 will this still be used for 3.3 zip file flat installs?

[19:39] 
bob I think it can be much less lines, but there will be _a_ .bolt.yml for the flat version

[19:40] 
carson Yeah you only need
```paths:
    web: .
```

[19:40] 
bob That, plus one other line.

[19:40] 
carson Which one?

[19:40] 
bob I'm looking.. Gawain showed me the other day.

[19:41] 
gawainlynch Then I can update that

[19:41] 
Hang on … on 3.3+ that is all that is in the vendor one?

[19:42] 
carson “vendor one”?

[19:42] 
gawainlynch https://github.com/bolt/bolt/blob/release/3.3/.bolt.yml

[19:42] 
That's all it is using

[19:42] 
carson Yes, that’s for core though

[19:43] 
gawainlynch I am so lost

[19:43] 
carson You don’t need to change the `bolt_assets` path for user installs

[19:44] 
gawainlynch Then, "Gawain can you add to the script to remove that `bolt_assets` line in the flat install" would have been really helpful :stuck_out_tongue:

[19:44] 
carson Wait the script uses a clone of the git repo?? :facepalm:

[19:44] 
gawainlynch No!

[19:44] 
Argh

[19:44] 
carson I’m lost too then

[19:45] 
All I was saying is that 3.3+ flat web installs only need that one path in their .bolt.yml file. Normal installs don’t need the file at all

[19:46] 
gawainlynch And they are not being added to normal installs, only two different types to flat installs, as they are Composer installs with public's content moved to root

[19:47] 
The "file" in that commit is to keep the script working for 3.2 installs while we do them

[19:47] 
https://github.com/bolt/bolt-distribution/blob/master/include/functions.sh#L189-L204

[19:48] 
carson Ok

[19:48] 
This is wrong though: https://github.com/bolt/bolt-distribution/blob/master/include/functions.sh#L197

[19:49] 
gawainlynch Yes, you would like me to remove the last line from the file it imports

[19:50] 
carson Well I’d rather you just create a new file. That seems less error prone

[19:52] 
bob (i'm here, btw.. just reading along with the discussion :wink: )

[19:52] 
carson I just definitely wouldn’t expect the repo’s .bolt.yml to be used in a production install.

[19:53] 
Wouldn’t it be better to define what is need vs what is not needed from git repos config?

[19:53] 
gawainlynch PRs welcome

[19:54] 
carson Fine.

[19:54] 
After my core changes, i’ll do that too

[19:55] 
bob :slightly_smiling_face:

[19:55] 
gawainlynch I'm updating it now, I just mean it's a long winding, almost rant, that can be ask simple as "Can you change a line in a file", or a PR

[19:56] 
carson Sorry wasn’t trying to do either. Just didn’t want to come off bossy. I probably failed there too lol

[19:58] 
bob Ok, other points to go over? :slightly_smiling_face:

[19:58] 
gawainlynch https://github.com/bolt/bolt-distribution/commit/d3fbb6d0d0599a05d59c689b4a0b9567534bd890


[19:59] 
carson Is the if statement checking if 3.3+?

[19:59] 
gawainlynch No, just the presence of, which isn't there is 3.2

[19:59] 
carson Well right, but to determine if the version is 3.3+ (edited)

[20:01] 
gawainlynch OK, well, yes it is checking something to make an assumption of 3.3+

[20:01] 
`vendor/bolt/bolt/.bolt.yml` doesn't exists in the repo before `release/3.3`

[20:01] 
carson Yeah I know.

[20:02] 
I won’t fight that battle today :slightly_smiling_face:

[20:02] 
Meeting done?

[20:02] 
gawainlynch When we drop 3.2 the block goes

[20:02] 
It's a hack while I am on low-work time


[20:02] 
#meeting

[20:02] 
boltissueball </meeting> Failed parsing XML: 'hug' expected, No 'love' shown for bot. Program 'meeting' terminated.
```
