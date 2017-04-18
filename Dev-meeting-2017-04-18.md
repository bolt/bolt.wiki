Agenda
======

 * 3.3 Public Beta progress [see tracker #6001](https://github.com/bolt/bolt/issues/6001) (@Bob)
 * Better monitoring of "Install type", for statistics (Like 'git', 'composer', 'custom' or 'distro'). (@Bob)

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
bob [7:30 PM] 
@channel :bell: Dev-meeting time!

ross [7:31 PM] 
i'm here

bob [7:31 PM] 
@gawainlynch will be absent tonight, so i'll do the honours today.

bob [7:31 PM] 
is poking @carson @sahassar

sahassar [7:31 PM] 
pong

carson [7:31 PM] 
o/

bob [7:31 PM] 
Hey ross, hey sahassar, hey carson
Let's get started..
first order of business.. Things to do for Bolt 3.3. #6001

boltissueball [7:32 PM] 
#6001 [open] [Tracker] Bolt 3.3 Release Blocking Issues https://github.com/bolt/bolt/issues/6001

bob [7:32 PM] 
Carson pushed updates to #6443, and it should be GTG now..

boltissueball [7:32 PM] 
#6443 [open] TemplateView https://github.com/bolt/bolt/pull/6443

bob [7:33 PM] 
If @ross has no objections, feel free to 'approve' it, and merge it in!

ross [7:34 PM] 
I haven't tried it on a real app yet, but a quick look seems to be ok, and it's bound to be a big improvement
so let's get it in the beta and I'll test properly

bob [7:34 PM] 
Great! :shipit:
carson, you were asked for a review on https://github.com/bolt/collection/pull/1 by Gawain.
If you can get that out of the way, we can tag either a 1.0.0 stable or beta on bolt/collection, for the Bolt 3.3 beta. :slightly_smiling_face:

carson [7:36 PM] 
Yeah I can get that tonight

bob [7:36 PM] 
Ok, great!
Some other stragglers: https://github.com/bolt/docs/pull/674
I think the current status of that is "Much better than what we have right now", and while we all agree it _could_ be better, I don't think it has priority.
So, let's get that one *in*, mmkay? (edited)

carson [7:38 PM] 
I disagree. If it has wrong info then it is confusing

bob [7:38 PM] 
Ok, then what needs to be done to get it over the line?
Can I do anything?
I've personally used that description to migrate a handful of old local extensions.

carson [7:40 PM] 
Address the comments Gawain and I have made on the PR.

bob [7:41 PM] 
Ok. I'm not entirely clear on how to change it, though.

carson [7:42 PM] 
Which part?

bob [7:44 PM] 
I just have no idea what exact things you'd want to change into what.

carson [7:45 PM] 
Ok well I don’t have time to re-explain my comments right now. But I can try to commit to the PR tonight?

bob [7:45 PM] 
Ok, sure thing. :slightly_smiling_face:
I'm positive that it'll be OK with me, as long as i can still follow along.

carson [7:46 PM] 
I do have one thing too

bob [7:46 PM] 
Ok.

carson [7:48 PM] 
Currently the composer-install repo’s .bolt.yml file is outdated. Bolt’s default configuration now matches composer-install structure. So we can just remove the file. Or we can change the paths.
Here’s what they would become: https://github.com/bolt/bolt/blob/release/3.3/src/Configuration/PathResolver.php#L30-L40

bob [7:49 PM] 
If that would make `.bolt.yml`optional, i'm all for it.

carson [7:49 PM] 
Yes that’s correct

ross [7:49 PM] 
how about commenting those and leaving the file empty apart from the comments?

bob [7:50 PM] 
Good idea, i think

ross [7:50 PM] 
we can mention the application and services and extensions sections too in there

carson [7:50 PM] 
Currently, the composer script handler generates that file, so all comments would be removed

bob [7:51 PM] 
_removing_ it will be troublesome. We tried to move it to `bolt.yml` and had to undo that, because people updating would have lingering otdated files causing trouble

ross [7:51 PM] 
can we not add a header to the generation script?

carson [7:51 PM] 
Not neccessarily
There’s no BC breaks so having the old file is still fine

ross [7:52 PM] 
or maybe a very simple one with a link to a sample if it's not too hard

bob [7:52 PM] 
So, overall, good idea, but let's consider the execution carefully.
carson ah, right.
We'd also need to remove the check that checks the file is present, but that should be easy.

carson [7:53 PM] 
Ok. We just need to get the script handler and that file in sync with what’s currently changed  in 3.3. Preferably before next beta.

ross [7:53 PM] 
carson, one other thing I wanted to raise, any further thoughts on the feature flags issue.... wondered what your thoughts were on config vs services I want to get moving on this soon for 3.4?

carson [7:53 PM] 
I’m all for removing the file exists check

ross [7:54 PM] 
#6530

boltissueball [7:54 PM] 
#6530 [open] [RFC] Allowing Users to Simply Opt-in to Features https://github.com/bolt/bolt/issues/6530

carson [7:54 PM] 
Yeah I commented on it

ross [7:55 PM] 
so you think it's ok to define these in config.yml?

carson [7:56 PM] 
I think it is yeah. Gawain worries about config refactor but I don’t think that should be a problem
I just used the config.yml for my compatibility flags in the TemplateView PR
`compatibility/twig_globals` and `compatibility/template_view`

ross [7:57 PM] 
ok, well I'll look at that then and see if I can pull off something similar with the setcontent switch

carson [7:57 PM] 
:+1:

bob [7:57 PM] 
:+1:
ha!

carson [7:58 PM] 
So back to .bolt.yml. Do we want to make the file optional or provide it with commented out values? I prefer the first, as old data doesn’t get outdated with updates. And we can document the file in the docs

ross [7:58 PM] 
what about a commented out link to the docs page?

bob [7:58 PM] 
Or both?
provide a default with comments and link to docs.
.. but don't break if the file is missing.

carson [7:59 PM] 
Ok that’s not optional file then

bob [7:59 PM] 
yes it is :slightly_smiling_face:

ross [7:59 PM] 
bob, I think carson means that once it's written we don't have the ability to push out changes to it
whereas if it's just a link then we can change what's on the docs page

carson [8:00 PM] 
Until the link changes

ross [8:01 PM] 
i believe good urls never change :wink:

carson [8:01 PM] 
That’s very true.
But not sure if our docs are there yet.

bob [8:01 PM] 
The _old_ one will still work, but newer versions will have a new link

ross [8:01 PM] 
we do have the ability to 301 something though don't we?

carson [8:01 PM] 
Yeah
I think so

bob [8:01 PM] 
sure

sahassar [8:02 PM] 
Isn't the problem that we can't version it across installs since it is gitignored? (edited)

carson [8:02 PM] 
Ok so empty file with link to doc page is where we are heading?

bob [8:02 PM] 
an empty file which is optional, right

sahassar [8:03 PM] 
So an upgraded install will either point to an old version, or an unupgraded will point to a too new version

carson [8:03 PM] 
I don’t really see the benefit in that. Why would someone be looking there?
@sahassar there’s no BC breaks, so old version === new version

bob [8:04 PM] 
Ok, next point..
> Better monitoring of "Install type", for statistics (Like 'git', 'composer', 'custom' or 'distro'). (@bob)

carson [8:04 PM] 
Oh…alright then…

bob [8:05 PM] 
unless you have things to add for right now? I thought we agreed?
I saw noone typing for a while, so i thought we'd move on. :wink:

carson [8:06 PM] 
Empty file with one liner doc url comment.

bob [8:06 PM] 
.. which is optional.

carson [8:06 PM] 
Right but the optional is pointless since everyone will have it

bob [8:07 PM] 
you're forgetting the novice user

carson [8:07 PM] 
I am?

bob [8:07 PM] 
novice user sets up bolt locally, never touches .bolt.yml
uploads the whole thing using FTP, but "misplaces" .bolt.yml
on live site breaks, because file is missing.

carson [8:08 PM] 
Right so they will have the default file

bob [8:08 PM] 
so, we should include an empy file with comment by default.

carson [8:08 PM] 
If they don’t FTP it, but they have a customized paths then it will still break for them

bob [8:08 PM] 
.. but if the file goes missing, bolt shouldn't break

carson [8:08 PM] 
like having the web root in the project root

bob [8:08 PM] 
yes, but that's not the default.

carson [8:09 PM] 
Right, but since the file is optional. We don’t know any better
FTP is a separate issue all together.

bob [8:09 PM] 
So, you're saying we should include the empty file with a comment, but keep it mandatory?

carson [8:10 PM] 
Well no. I think it should be optional, and not included by default

bob [8:10 PM] 
I'd like that best, _if_ it won't break for people updating.

carson [8:11 PM] 
It won’t break

bob [8:11 PM] 
Ok, then we'll do that.

carson [8:11 PM] 
For the FTP issue I had an idea too
Have a “.something” file that’s always included, we can check for that file to exist and if it doesn’t then FTP didn’t upload hidden files
included in bolt’s core files

bob [8:12 PM] 
:thinking_face:
i think i'd like that.

carson [8:13 PM] 
So like `file_exists('vendor/bolt/bolt/.travis.yml')`

bob [8:13 PM] 
Let me include that in bolt/configuration-checks. I think it'd be a good fit there.

carson [8:13 PM] 
Ok

bob [8:13 PM] 
:+1:

carson [8:13 PM] 
I wasn’t sure which files were included in the dist zip files
but preferably something that will always be there.

bob [8:14 PM] 
Let's try to wrap up soon, I've told Judith 30 minutes ago that i'd be ready for dinner in ten minutes. :slightly_smiling_face:
@carson I'll look into that.

carson [8:14 PM] 
Ok I’ll PR changes to ScriptHandler tonight then

bob [8:15 PM] 
Cool, I'll open an issue (for tracking) for the .bolt.yml thing

carson [8:15 PM] 
Thanks

bob [8:15 PM] 
and handle the bolt-configuration checks.
Anything else for right now?
(my thing about "Better monitoring of "Install type"," can wait until next week. :slightly_smiling_face: )
3..

carson [8:16 PM] 
I’m good

bob [8:16 PM] 
2..
1..
0.5..
</meeting>
Thanks, all..
I'll update the wiki after dinner, and get started with my tasks.
```
