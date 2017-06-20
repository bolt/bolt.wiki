Agenda
======

 * 3.3 beta/release progress [see tracker #6001](https://github.com/bolt/bolt/issues/6001) (@Bob)
 * [RFC] Symlink handling in core [#6740](https://github.com/bolt/bolt/issues/6740) (@GawainLynch)
 * [PR][Docs] Bolt 3.3+ Amazon S3 Remote Filesystem https://github.com/bolt/docs/pull/740
 * [PR] Allow opt in to new setcontent queries [#6622](https://github.com/bolt/bolt/pull/6622)
 * Discuss "Recommended" installation method for newcomers. (@bob)
   * related, see [#726](https://github.com/bolt/docs/pull/726)
 * Fix `setPriority` for widgets or not? [#746](https://github.com/bolt/docs/pull/746) (@bob)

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
bob :bell: Ping @ross, @sahassar, @gawainlynch, @carson

[19:31] 
sahassar pong

[19:32] 
bob
Gawain is out and about tonight, so i'll do the honors today.

[19:32] 
bob
pokes @carson

[19:32] 
bob
First:

[19:32] 
3.3 beta/release progress see tracker #6001 (@bob)

[19:32] 
boltissueball #6001 [open] [Tracker] Bolt 3.3 Release Blocking Issues https://github.com/bolt/bolt/issues/6001

[19:33] 
bob
There's currently one issue open, that Ross is working on..

[19:33] 
carson o/

[19:33] 
ross yes, that is 3.2 and up

[19:33] 
so not specific to 3.3

[19:33] 
bob
I need to finish some documentation tidbits. (more about that later)

[19:34] 
@ross It's not specific to 3.3, but it might be good to have it fixed in 3.3.0, right?

[19:34] 
ross yes definitely

[19:35] 
bob
About the release of 3.3 final: I'd like to put out a 3.3 RC soon, so that it can get some more real-world testing, before we release it, in the week of 2 july.

[19:36] 
That's the week i'm back from a week of Roskilde festival, so I'll be available for troubleshooting and community-stuff, right after the release..

[19:36] 
That week when i'm gone, you all can have a merge-party for open PR's :wink:

[19:37] 
Next on the Agenda:

[19:37] 
[RFC] Symlink handling in core #6740 (@gawainlynch)

[19:37] 
boltissueball #6740 [open] [RFC] Symlink handling in core https://github.com/bolt/bolt/issues/6740

[19:37] 
bob
@carson Did you have time to look into that link we found about making symlinks work for "local" filesystems?

[19:38] 
bob
twiddles thumbs..

[19:39] 
carson The skip links flag? It’s already merged

[19:39] 
bob
Not "skip links"... "make links work"

[19:40] 
carson Yeah that’s #5460

[19:40] 
boltissueball #5460 [open] Links are not supported https://github.com/bolt/bolt/issues/5460  — assigned to CarsonF

[19:40] 
bob
Doesn't 5460 just _ignore_ them?

[19:41] 
carson That’s what Gawain PRed with #6744

[19:41] 
boltissueball #6744 [closed] [3.3] Skip symlinks instead of throwing exceptions on local filesystems https://github.com/bolt/bolt/pull/6744

[19:41] 
carson IMO #6740 is a duplicate of #5460

[19:41] 
boltissueball #6740 [open] [RFC] Symlink handling in core https://github.com/bolt/bolt/issues/6740

[19:41] 
#5460 [open] Links are not supported https://github.com/bolt/bolt/issues/5460  — assigned to CarsonF

[19:41] 
carson And nothing has changed there. It just needs to be implemented in our FS local adapter

[19:42] 
bob
Yeah, but they are not _working_, right?

[19:42] 
which is what i'd like

[19:43] 
a while ago you had a link for a flysystem extension that made symlinks work for local filesystems, remember?

[19:44] 
carson No, it was an RFC about how the functionality could be implemented. See my comment on the original issue

[19:44] 
bob
ok, will do.

[19:44] 
So, this is still open.

[19:44] 
ross I guess it's more a feature request now, if it's not actively breaking things

[19:45] 
bob
Strictly speaking, it's a regression.

[19:45] 
carson re still open: Yes. And I would close the second issue as a duplicate of the first (edited)

[19:45] 
bob
It _used_ to work, but now it doesn't :slightly_smiling_face:

[19:45] 
carson Because we now use the FS abstraction in config loading where before we didn’t.

[19:46] 
ross yes, I would like to get them back again if we can

[19:46] 
carson I don’t think anyone disagrees :slightly_smiling_face:

[19:46] 
bob
Even when we did, it was working.. It was just "unsupported officially", until Frank disabled them

[19:47] 
I'll close the second one, and add the first to milestone 3.4.. Let's try to get it fixed! :slightly_smiling_face:


[19:47] 
(after the meeting)

[19:47] 
onwards..

[19:47] 
> [PR] Allow opt in to new setcontent queries #6622

[19:47] 
boltissueball #6622 [open] Allow opt in to new setcontent queries https://github.com/bolt/bolt/pull/6622

[19:48] 
ross I'm going to rework some stuff on that

[19:48] 
bob
Who needs something done for that? or is it ready to go in?

[19:48] 
Ah, ok.

[19:48] 
ross I'm half way through

[19:48] 
gawainlynch did some changes that I've cherry-picked in

[19:48] 
bob
Ok, cool! No rush.

[19:48] 
Just mentioning it, because it was on the agenda.. Wonder who put it there.. :slightly_smiling_face: (edited)

[19:48] 
ross just need to move the version check into the extension now

[19:49] 
bob
Cool

[19:49] 
Ok, next point:

[19:49] 
> Discuss "Recommended" installation method for newcomers. (@bob)
related, see #726

[19:50] 
Carson, you've done a real nice job on improving the `composer create-project` setup

[19:51] 
I've been meaning to do some work on the install section for Bolt, because there's still a bunch of people dropping off, without even getting Bolt running.

[19:51] 
We need to streamline the docs for that, and eventually get a web-based installer (for which gawain made a prototype, but that's for later)

[19:51] 
right now, I want to make the docs cleaner,

[19:52] 
one of the things is guide people who don't know anything to the simplest, quickest install.

[19:52] 
This is what I have now:

[19:53] 
bob
uploaded this image: 27053892-49cd52d0-4fbf-11e7-825a-0c0df0bfbe75.png
Add Comment

[19:53] 
gawainlynch @ross: If you mean Bolt's version check, I am also about to delete that in a branch dependant on the serialisation one

[19:53] 
(back!)

[19:53] 
bob
I'd like to put "Quick install" on top, right above the revamped create project one.

[19:53] 
ross gawainlynch, sorry no... the version of the query engine

[19:53] 
gawainlynch Ignore me then

[19:54] 
bob
@gawainlynch Welcome back.. hope you had a nice afternoon!

[19:54] 
carson How is “manual download and extraction” different than “quick install”?

[19:55] 
gawainlynch @bob: Did, thank you … I _think_ that gets closer, but there are … ^

[19:55] 
carson 1. zip file 2. composer create-project 3. integrate into existing

[19:55] 
bob
@carson Because one is "here's a zip. the end" and the other gets you a working setup on your local environment.

[19:56] 
carson Well then let’s merge those

[19:56] 
bob
@carson I realize that in the eyes of us as core team, they are identical, but in the eyes of "novice users" they certainly are not.

[19:56] 
@carson You do make a valid point, though.

[19:57] 
carson SFTP upload should be separate though. That applies to all install methods (if you want to use FTP)

[19:57] 
bob
I'll rework the "manual download" page into "just get the file in the first step described here (link to "quick") and do as you please."

[19:58] 
And, about the next point: Perhaps you're right, and it should be split off into a section for "deploy"..

[19:58] 
I'll work on that.

[19:59] 
carson Deploy section :+1:

[19:59] 
bob
I have from a reliable source, someone is working on a nifty little "nut deploy" command.

[20:00] 
We should be able to use deployer.org too, soon.

[20:00] 
gawainlynch Yeah, what I don't want as an outcome is that we work our butts off to help, and miss the mark and only bring ourselves more work

[20:00] 
carson deployment is such a hard thing and a little different everywhere you go…

[20:00] 
idk a builtin tool concerns me

[20:01] 
bob
@carson It'll be "one of the options"

[20:01] 
gawainlynch @carson: BTW, what is referred to is "simple" for those that can't use deployer, or the like

[20:01] 
carson can it be done as an extension instead?

[20:02] 
bob
Basically it just "SFTP's the whole thing, skipping files that are unchanged"

[20:02] 
gawainlynch Even Bob wouldn't need it, it is to cover those that can't composer

[20:02] 
@carson: I think there is 1 LLoC that would hit core (edited)

[20:02] 
carson oh does it literally just shell to ftp?

[20:03] 
gawainlynch No, separate package … but *does* use our filesystem

[20:03] 
It's on my TODO to talk over with you

[20:03] 
carson cool

[20:04] 
gawainlynch But first I wanted Bob to look at it from the PoV of the target audience

[20:04] 
If it wasn't suitable there, the code would be deleted

[20:04] 
bob
I liked the prototype!

[20:05] 
gawainlynch I'm not one that thinks about leaving a legacy, deleting code is nothing to me :stuck_out_tongue:

[20:05] 
bob
I'm certain it'll be a suitable option for a good percentage of bolt users

[20:05] 
gawainlynch OK, I'll hash bits over soon with Carson and then go from there (edited)

[20:06] 
bob
Anyhow, I'll do more work on the installation (and deploy) section, To Be Continued™

[20:06] 
cool

[20:06] 
Final point on the agenda:

[20:06] 
gawainlynch @carson: It needs adaptors (already written) for those two protocols in our FS base

[20:06] 
sahassar is just flagging I have one more after the final one

[20:06] 
gawainlynch (both tiny)

[20:07] 
carson ok cool cool

[20:07] 
bob
@sahassar Noted.

[20:07] 
> Fix setPriority for widgets or not? https://github.com/bolt/docs/pull/746

[20:07] 
sahassar Ah, that was the one I was gonna bring up

[20:07] 
It's the same in 2.2

[20:07] 
gawainlynch @bob: sahassar and I are on it … we'll fix in 4 and check 2.x to update the docs appropriately (edited)

[20:08] 
bob
It turns out the `priority` parameter for widgets _works_, but is the other way around from what any sane person would expect.

[20:08] 
sahassar Anyone opposed to matching how priority is used in silex for our assets?

[20:08] 
gawainlynch ^not opposed (edited)

[20:08] 
sahassar (In 4.0 that is)

[20:08] 
bob
as in: "lower priority goes first"

[20:08] 
gawainlynch 1 is higher that -1

[20:08] 
sahassar bob: currently, yes, but highest priority first is what we want to switch to (edited)

[20:09] 
carson silex’s is “higher priority goes first”

[20:09] 
gawainlynch Someone ballsed it up in either the 2.x or my port to 3.x

[20:09] 
bob
yes, the question is when do we fix this.

[20:09] 
carson It’s an extension?

[20:09] 
sahassar gawainlynch: It's the same in 2.2

[20:09] 
bob
we have two options:

[20:10] 
- We consider it a bug, meaning we can fix it now.

[20:10] 
gawainlynch @bob: 3.x probably not … @sahassar thanks, still hadn't got to it

[20:10] 
bob
- We consider it "not a bug", and change it in 4.0, because Backwards compatibility

[20:10] 
sahassar IMO we can't fix now, a lot of stylesheets and js depends on load order

[20:10] 
gawainlynch It is a bug, but fixing it in a stable major is BC breaking

[20:11] 
carson Yeah agreed. Wait until 4.0

[20:11] 
bob
- We introduce a _new_ `order` parameter that works alongside `priority`, that both has a sane order, _and_ a name that more closely resembles what it does

[20:11] 
gawainlynch ^ please no

[20:11] 
bob
Ok.

[20:11] 
sahassar :+1: for inverting priority, :-1: for adding more options to do the same thing

[20:12] 
bob
Is the consensus we'll go with "Fix it in 4.0", then?

[20:12] 
gawainlynch Yeah, WFM

[20:12] 
Smoother transition for people :slightly_smiling_face:

[20:12] 
bob
Ok, after the meeting i'll open an issue for that targeted at 4.0 milestone

[20:12] 
gawainlynch Which is something I want to raise

[20:13] 
I think there is one, isn't there?

[20:13] 
sahassar I'll add a note to the PR saying that this is subject to change in 4.0 (edited)

[20:13] 
bob
Ok, agenda is done.. round table... @gawain.

[20:13] 
https://github.com/bolt/bolt/milestone/16 <- 4.0 milestone (edited)

[20:15] 
gawainlynch OK … we need to start to keep our minds headed toward what needs to be done, and there is #### tonnes, to get 4.0 into full swing … 3.x is starting to show the pain of early release, and the ratio of BC provision to v4 transition for me is about 20:1

[20:16] 
i.e. time to get 3.3 out, 3.4 into beta, 3.5 happening … and then I think we need to accept that at that point that "features" for v3 are limited to none

[20:16] 
bob
Works for me.

[20:16] 
3.3 is _this_ close.

[20:16] 
gawainlynch That doesn't mean 3.5 becomes LTS

[20:17] 
bob
we can 3.4-beta right after

[20:17] 
gawainlynch or that there is no 3.6 or 3.7

[20:17] 
But seriously, we need to start just ripping stuff out (edited)

[20:17] 
bob
.. just that it'll be clear that we'll focus our effort on 4.0, instead of features for 3.x, right?

[20:18] 
gawainlynch Well, 3.x work should concentrate, IMHO, on getting people to 4.x

[20:18] 
This is meant as a discussion, btw (edited)

[20:19] 
carson Agreed. For example, Translations. The refactor will probably come with new features, but the point is to deprecate the old way we were doing it

[20:19] 
bob
IMHO it depends on what you'd consider ripping out.

[20:19] 
Translations yes please.

[20:19] 
gawainlynch 2/3's of the code base :stuck_out_tongue: (edited)

[20:19] 
bob
no. :stuck_out_tongue:

[20:19] 
gawainlynch Actually, you will be surprised how much is going to drop (edited)

[20:20] 
carson In 4.0 you mean?

[20:20] 
sahassar IMO a part of the problem is that the more that is in flux in the base code the harder it is to polish user features meant to go on top

[20:20] 
gawainlynch Symfony Sec alone I think wipes out +1K LLoC

[20:20] 
bob
Well, if it's removing deprecated stuff, i'm all for it..

[20:20] 
gawainlynch @carson: yes

[20:20] 
bob
"removing code" is fine. as is "refactoring"

[20:20] 
gawainlynch (drop === remove)

[20:20] 
bob
"removing an existing feature" is not..

[20:21] 
carson I don’t think everything coming in 4.0 needs to be available in 3.x though. Symfony Security can’t really be implemented side by side.

[20:21] 
gawainlynch @bob: We're all on the same page, except where that feature is overload/repeating/redundant/damaging

[20:22] 
carson And I don’t want symfony security on silex 1.x anyways

[20:22] 
bob
@gawainlynch Obviously.. Like :fire: live editing :fire:

[20:22] 
gawainlynch @carson: Not my point, the SF sec example was more about how much internal code we can replace with upstream components

[20:22] 
carson I know. I was making a separate point.

[20:22] 
gawainlynch Missing it, sorry :confused:

[20:23] 
@bob: we'll that one wasn't on my radar, but a lot of what I though people would arc up at already is gone in master via PR

[20:23] 
carson Ideally, in a perfect world, you could implement all your code changes necessary for 4.0 on 3.x release.

[20:23] 
gawainlynch We're not Symfony … yet :wink:

[20:24] 
carson Then 4.0 just removes deprecated code that you aren’t using

[20:24] 
I know, that was my point.

[20:24] 
gawainlynch I know, on page now and adding lighthearted humour

[20:24] 
(trying to add)

[20:25] 
But yeah, we're not in a perfect world, and increasingly the core team is under more RL pressure … that affects what time we have to spend on Bolt

[20:26] 
i.e. We need to think in terms of efficiency too

[20:26] 
carson So yeah there are going to be BC breaks in 4.0 that you can’t change to until you are on 4.0.

[20:26] 
Like the storage layer needs changes still

[20:26] 
sahassar I think we are all fine with that.

[20:27] 
bob
That's unavoidable, and i'm fine with it too

[20:27] 
gawainlynch @sahassar: Yes, agreed, but the problem is that when the focus is on 3.x and huge amounts of 4.x work is blocked as a result

[20:29] 
sahassar gawainlynch: Right. We have a number of features already in 3.4, and 3.5 as a stabilization release sounds good to me. That should free up the little bolt-time folks have to work on 4.0, right? (edited)

[20:29] 
gawainlynch Increasingly I am also seeing statements like "but it works", when you tell someone not to do something in a way we know is broken in SF3/Silx2/Twig2 … but they don't care, it works and they'll be pissed at _us_ when they ignored us and upgrade

[20:29] 
@sahassar: It is more about team focus

[20:29] 
We have to deliver a product people _want_ to use

[20:30] 
So we need to decide what that delivery target/result is

[20:30] 
…and where to spend resources

[20:31] 
Side note: I am setting up a bot to auto-email Carson anytime anyone recommends `app.paths` :stuck_out_tongue:

[20:31] 
(or whatever that was)

[20:31] 
sahassar :us: :fire: app.paths :fire: :us:

[20:31] 
carson :skull:

[20:32] 
gawainlynch Achieved … but yeah, seed of thought planted … `</gawain>`

[20:32] 
carson Can we close that issue?

[20:32] 
bob
No.

[20:33] 
carson #6566

[20:33] 
boltissueball #6566 [open] [RFC] Asset() replacing Paths variable makes templating more obscure https://github.com/bolt/bolt/issues/6566

[20:33] 
bob
It's a very valid concern.

[20:33] 
carson What’s the solution then?

[20:33] 
bob
I don't know.

[20:33] 
gawainlynch My vote is :fire: :-1:

[20:33] 
carson Also having multiple ways to do things increases complexity

[20:33] 
bob
But closing it will do no good.

[20:34] 
gawainlynch We have so much on our plates, we spend hours documenting things … come on

[20:34] 
bob
I'm hoping to get a better grasp on what it it that `asset` does under the hood, so i can come up with a way to improve the UX on that.

[20:34] 
gawainlynch RTFM or STFU

[20:35] 
Yeah, we can improve docs, sure

[20:35] 
bob
Improving TFM on that part we've done, and it helps a tonne.

[20:35] 
But i'd like to do more.

[20:35] 
I was actually working on that page, today.

[20:35] 
carson We’ve talked about making the theme the default package. I have concerns about that. But that’s really the only thing we can do (as far as code changes go) (edited)

[20:36] 
bob
I - for one - would welcome that.

[20:36] 
gawainlynch I for one say :-1: … and I support making it easier for that group

[20:36] 
sahassar I think that issue is closeable as long as we have docs saying what package maps to what fs. I spent way too long trying to figure out where the `extensions` package mapped to

[20:37] 
gawainlynch As I argued (somewhere) originally … what asset are you trying to load by default, you assume theme, Fred assumes files, Mary, thumbs (edited)

[20:38] 
carson The extensions package is basically internal. Don’t use that directly

[20:38] 
That’s only used for mapping the asset objects (Javascript, Stylesheet)

[20:38] 
gawainlynch "Bolt's the default, right?"

[20:39] 
sahassar carson: but if loading extension assets in a template isn't that what I should use? (edited)

[20:39] 
gawainlynch Yeah, I know … random choice … and only debating a point

[20:39] 
carson @sahassar an extension template? or theme template? (edited)

[20:40] 
bob
Just for reference:

[20:40] 
bob
added this Plain Text snippet
$ ag '{{ asset' .                    (release/3.3✱)
partials/_footer.twig
20:<script src="{{ asset('js/jquery.min.js', 'theme') }}"></script>
21:<script src="{{ asset('js/foundation.js', 'theme') }}"></script>
22:<script src="{{ asset('js/app.js', 'theme') }}"></script>
Add Comment Click to expand inline 9 lines

[20:40] 
bob
the base theme uses it exclusively with 'theme'

[20:40] 
carson well of course it does

[20:40] 
sahassar carson: Say you need to load assets that are contained in an extension in a template (be it an extension template or a theme template), which package should I use?

[20:41] 
carson it the problem is when someone goes to use that function in another area, like for an extension, and thinks they can use the default package

[20:41] 
@sahassar Yeah I guess extension. I just don’t like the way it is implemented. and I don’t think we could change it bc of BC.

[20:42] 
@sahassar it’s like `asset('carson/extension/file.jpg', 'extensions')` right?

[20:42] 
sahassar carson: No, it's from the webroot

[20:42] 
That's what threw me off

[20:43] 
I assumed it was either from the extension folder or from the vendor folder, but it's webroot

[20:43] 
bob
(i'm making mental notes, to improve the relevant page in docs. :wink: ) (edited)


[20:43] 
carson Right. I don’t like that

[20:43] 
There was a reason though…

[20:43] 
gawainlynch There was :confused:

[20:45] 
sahassar Yeah, I get that, I'm not saying that bad descisions were made, I'm just saying that if we can communicate those exceptions... I was almost about to say that we wouldn't have as many issues/questions :smile:

[20:45] 
bob
(@sahassar I ninja-fixed your typo, and will merge in)

[20:45] 
sahassar bob: Thanks! (edited)

[20:45] 
carson We don’t have to maintain BC for assets right? They were introduced in 3.3?

[20:46] 
gawainlynch How fast can you land the PR :wink:

[20:46] 
AFK … diner on table and family expectations

[20:46] 
bob
Ok, we're about to wrap up, i suppose!

[20:46] 
Have a nice evening.

[20:47] 
@carson Yeah, I suppose now would be the time to sneak in changes to that.

[20:47] 
carson `ExtensionInterface::getWebDirectory` returns the web root, but it should return the web directory for the extension.

[20:48] 
Let me think about it.

[20:48] 
bob
:+1:

[20:49] 
carson @gawainlynch could we change that without breaking BC?

[20:50] 
bob
I'm sure gawain will get back to you on that after dinner / tomorrow..

[20:50] 
Ok, anything left for tonight's meeting?

[20:51] 
If not, I hope you all will enjoy Bolt's 5th birthday tomorrow, with beer and cake, virtual or not.. :beer: :confetti_ball: :cake: (edited)

[20:52] 
</meeting>
```
