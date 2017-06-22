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
gawainlynch [7:29 PM] 
ping @bob @carson @ross @sahassar

sahassar [7:30 PM] 
Pong

carson [7:30 PM] 
o/

bob [7:30 PM] 
pong

gawainlynch [7:30 PM] 
OK, I think Ross is on holidays or snowed under so … rollin'
3.3 … few things poping up … https://github.com/bolt/bolt/issues/6001

bob [7:32 PM] 
#6691 is kinda bugging me.

boltissueball [7:32 PM] 
#6691 [open] [BUG] $app['query']->getContent when fetching content that has a relationship with self https://github.com/bolt/bolt/issues/6691  — assigned to rossriley

gawainlynch [7:32 PM] 
I think with Ross MIA a chunk of this is hard to cover, as they rely on him or me :slightly_smiling_face:

bob [7:32 PM] 
let's wait a few days to see if he's really off on vacation?

gawainlynch [7:33 PM] 
OK, WFM

bob [7:33 PM] 
Esp. since he said this:
> PR coming soon, just need to do a bit of testing.
It'd be a shame if someone invested time in it, when it's probably pretty close

gawainlynch [7:34 PM] 
Yeah, when Ross goes this quiet, he's either beside a pool in a resort somewhere … or hammered at work (edited)

sahassar [7:35 PM] 
Or hammered beside a pool :slightly_smiling_face:

gawainlynch [7:35 PM] 
Touché No. 2
OK so I'd really like Ross here for this, but after a couple of hell weeks of battling with transition, I'd like to follow up on last week … specifically what's going to happen with v3 & v4
Does anyone, before I continue, have feedback on what I raised about this last week?

bob [7:37 PM] 
I generally agree :slightly_smiling_face:

sahassar [7:37 PM] 
You'd have to remind me

bob [7:37 PM] 
My primary focus right now is getting 3.3 across the line, though

gawainlynch [7:38 PM] 
OK, well I'd like to propose that as an outcome … 
- Get 3.3.0 out
- Beta and stablise 3.4
- Switch full attention to 4.0-dev … this will not mean the end of life of 3.x in the mean time, but less feature focus

bob [7:39 PM] 
I'm all for it!

sahassar [7:39 PM] 
Ah, right. Agreed then, agree now :slightly_smiling_face: (edited)

gawainlynch [7:39 PM] 
i.e. Basically let's put in the work, drop the friggin' legacy crap, remove a tonne of shit, break some BC and get a workable and awesome product

sahassar [7:40 PM] 
"Move fast and break things"

bob [7:40 PM] 
Bolt 4: YOLO

gawainlynch [7:40 PM] 
But one concern I have, the project relies on "feature releases" every so often, so "nice little things" can make 3.whatevers in the meantime

sahassar [7:41 PM] 
One thing I need to say though is that anything that we do intentionally break/remove should be on a list, so that people can look it up. Anything not on that list should be "fair game" for issues and questions.

gawainlynch [7:42 PM] 
^ Agree

sahassar [7:42 PM] 
Basically, if you remove something, please let us know

bob [7:42 PM] 
Changelog / breaklog

sahassar [7:42 PM] 
Yep

gawainlynch [7:42 PM] 
I've been doing it in master's changelog since I bumped it to 4.0-dev :slightly_smiling_face:

sahassar [7:42 PM] 
Great!

gawainlynch [7:42 PM] 
Next one, and this is probably the most contentious … storage
Proposal: v3 storage layer is a transition, Bolt v4 fully switches to Doctrine ORM
  
Ross has had to do an amazing amount on his own, but it is one person versus a whole project

bob [7:44 PM] 
On that one i'll have to rely on the judgement of others.

carson [7:44 PM] 
PLEASE

gawainlynch [7:45 PM] 
I'm going to give Ross time to chime in as needed on this btw, but it has to be thought very seriously about

sahassar [7:45 PM] 
I'm asking here... Do you guys want to take on more to get done?

gawainlynch [7:45 PM] 
Well, the final straw for me is the problem in #6750

boltissueball [7:45 PM] 
#6750 [open] [3.4] Serializable & cacheable entities https://github.com/bolt/bolt/pull/6750

sahassar [7:46 PM] 
I'm neither pro nor con, but let's just not make this another 2.3/3.0

gawainlynch [7:46 PM] 
Being able to do that, and we can't agree that breaking this is worth the hundred of hours effort, is blocking every singe feature branch I am working on right now
Due to intertwined deps

carson [7:47 PM] 
I disagree @sahassar, we should take as much time as we need to get this done right.

bob [7:47 PM] 
I read that as "intertwined derps" first :slightly_smiling_face:


gawainlynch [7:47 PM] 
So we've probably whipped it all out of Ross in the last two years, and it would be good to get a lot of this off his/our shoulders

sahassar [7:48 PM] 
carson: I mean that releases trump features. (edited)
If we never get around to releasing the awesome stuff you guys are working on we never get it into anyones hands. If it's in our grasp, sure, but let's not bite of too much

bob [7:49 PM] 
If it's needed to get to 4.0 sooner, i'm perfectly fine with _dropping_ features in the process (edited)

gawainlynch [7:50 PM] 
Ideally small regular stable feature releases are great for a project … but we have to strike a balance based on resources

bob [7:50 PM] 
Like the proverbial "live editing"

gawainlynch [7:50 PM] 
Don't ask me how much time that cost me on the forms PR from this afternoon :angry:

bob [7:50 PM] 
So, let's just drop it for now

sahassar [7:51 PM] 
Yep, agreed. As I said, I'm neither pro nor con, I just don't want too see you take on a huge undertaking that is uncertain when it will land. That just leads to stress for everyone. If this isn't that, then I'm probably :+1:

gawainlynch [7:51 PM] 
Personally, I'd love the idea of _having_ live editing … but current implementation is, well, lacking

carson [7:52 PM] 
The problem is the current implementation still needs a ton of work as well.

gawainlynch [7:52 PM] 
^ storage

carson [7:52 PM] 
And that is all on one person right now. With doctrine, there are plenty of docs and resources anyone can pick up and help out.

bob [7:54 PM] 
> Personally, I'd love the idea of _having_ live editing … but current implementation is, well, lacking
^ So, let's just forget about it now, and build it properly post 4.0, if there's demand.

sahassar [7:54 PM] 
(storage) If doctrine is more efficient (dev-time-wise), a better fit and more realistic within the timeline then what we have I'm for it. (edited)

gawainlynch [7:55 PM] 
OK, well as I mention, let's give Ross some time to chime in and we'll make a decision then

sahassar [7:55 PM] 
Right, let's table it

gawainlynch [7:55 PM] 
But I'd bet money on Ross agreeing
His aim all along was to keep it as close as possible to DORM

carson [7:56 PM] 
We should also talk about strategy though for v4 regardless of storage implementation

gawainlynch [7:56 PM] 
Fire away if you have ideas

carson [7:56 PM] 
The content class should not know about taxonomies and relations
Those should be separated. Domain Driven Design.
That’s part of the problem right now with serialization too

gawainlynch [7:57 PM] 
:+1: from me obviously, but we need to think of ways/things that are "simple" when it comes down to digesting this in Twig templates (edited)

carson [7:58 PM] 
You should call a service with a content object that gives you the relations / taxonomies
`{{ content|related }}`

gawainlynch [7:58 PM] 
WFM
Just flagging it, but yeah, that is perfect IMHO

bob [7:59 PM] 
I don't see what's wrong with `{{ content.related() }}`

carson [7:59 PM] 
@bob the content object can’t serialize then because it has to have the backing service to fetch the related content

sahassar [7:59 PM] 
I disagree. I think for the frontend group to work we have to accommodate the dumpers.

gawainlynch [8:00 PM] 
You want to look into my last few weeks then … entities with objects attached …  f'ing nightmare going forward

sahassar [8:00 PM] 
Can't we hide the twig content object behind a proxy object that handles this and still leads to cachable entries?

carson [8:00 PM] 
dump is a terrible way to avoid reading the docs.

sahassar [8:00 PM] 
carson: It is, but it is the one that is used

carson [8:00 PM] 
What’s wrong with `{{ content|related }}`?

bob [8:01 PM] 
It will make `{{ dump(content) }}` less useful

carson [8:01 PM] 
`{{ dump(content|related) }}`

bob [8:02 PM] 
you'll have to know that.

sahassar [8:02 PM] 
carson: I'm just saying this from my experience with deisgners and frontenders.
I really think this'd be a problem for that group

carson [8:02 PM] 
We can still hack around dump too if we must

gawainlynch [8:02 PM] 
`{{ dump(content.image|thumbnail) }}` … i.e. people manage that OK (edited)

bob [8:02 PM] 
you'd need _both_ `{{ dump(content) }}` and `{{ dump(content|related) }}`

sahassar [8:03 PM] 
Just like that repeaters not being dumpable like other fields have led to some frustrations here on slack and at least for me in the real world (when supporting desginers) (edited)

carson [8:03 PM] 
https://github.com/bolt/bolt/blob/release/3.3/src/Debug/Caster/FilesystemCasters.php

sahassar [8:04 PM] 
You can say that they are doing it wrong and they are, but they are part of the audience

carson [8:04 PM] 
If you dump a filesystem object, it looks like the object has those extra properties even though it doesn’t, they are just methods you can call on it

bob [8:04 PM] 
Are you saying that that is something we could then do for repeaters and related in content?

carson [8:05 PM] 
Yeah

bob [8:05 PM] 
I can live with that.

sahassar [8:05 PM] 
If it's "explorable" in that use case I'm all for it

carson [8:05 PM] 
But it’s really poor in practice
if Foo has a private ‘bar’ property, you can’t do `{{ foo.bar }}` in Twig even though it shows up in the dump
It’s probably our own fault for encouraging dump so much.

sahassar [8:06 PM] 
Sure, but either we try to train every person who uses bolt how to do it right, or we make sure that it's usable for them with their current understanding of it. Only one of those are realistic

bob [8:07 PM] 
Dump is not going anywhere.

carson [8:07 PM] 
Right, so we need to change the functionality to be “what you can do with this object” instead of “the data this object contains”
Which is a very manual and error prone process

sahassar [8:09 PM] 
I'm guessing that is what people expect, yeah. I don't know how many times I've tried to explain to people that {{record.link}} will work, even if it does not show up in the dump

carson [8:09 PM] 
Exactly, we need to change peoples mindset on what dump is for.
and convey that it doesn’t give you what you can do with the object

sahassar [8:10 PM] 
carson: Look, I'd be all for that if it was realistic, but it really isn't

bob [8:10 PM] 
This seems like a discussion for a later time.
We need to get 3.3 across the line, first

gawainlynch [8:11 PM] 
We have nothing to add to 3.3 work/discussion right now, and this discussion has to start somewhere though :slightly_smiling_face:

bob [8:11 PM] 
Actually, i think we went over it a bit too soon.

gawainlynch [8:11 PM] 
It is good to know where your & sahassar's concerns are for example (edited)

carson [8:12 PM] 
Yeah like maybe we need to extend dump to provide all the methods an object has

bob [8:12 PM] 
Yes, and i'm sure we can work that out, but at the moment my primary concern is 3.3

gawainlynch [8:12 PM] 
What is missing from the 3.3 discussion you want to bring in, Bob?

bob [8:13 PM] 
We had planned to put out an RC today, after the meeting.

gawainlynch [8:13 PM] 
@carson: BTW, that thing is a killer (in a bad way) in the Silex 2 branch :confused: (edited)

carson [8:13 PM] 
For performance? Yes it is

gawainlynch [8:13 PM] 
^

bob [8:14 PM] 
But - for example - I spent a few evenings on getting JSONAPI to run on Bolt 3.3, but couldn't (edited)
We are _really_ close, but not there yet.

carson [8:15 PM] 
@bob What’s wrong? Could you not figure out how to do it?

bob [8:15 PM] 
And I would really, _really_ like to get it out, so we can focus on the next release(s) again.

gawainlynch [8:15 PM] 
Nope, and with Ross' absense, kinda hard to clear the blocker
That's why I was short on 3.3 discussion (edited)

bob [8:16 PM] 
@carson: #6764, #6765, #6691

boltissueball [8:16 PM] 
#6764 [open] Implement missing `hasParameter` method. https://github.com/bolt/bolt/pull/6764
#6765 [open] "Notice: Undefined index: templatefields"  https://github.com/bolt/bolt/issues/6765
#6691 [open] [BUG] $app['query']->getContent when fetching content that has a relationship with self https://github.com/bolt/bolt/issues/6691  — assigned to rossriley

carson [8:16 PM] 
Ah all storage stuff

gawainlynch [8:16 PM] 
Same bug, no? (edited)

sahassar [8:16 PM] 
Looks to me like they are different bugs

bob [8:16 PM] 
6765 is possibly a duplicate of 6691...
the other one isn't.
But, it isn't just the specific bug.. I'm out ot the country after tomorrow,
back on july 4th.

gawainlynch [8:17 PM] 
Well the method you were calling in the first case doesn't exists so was going to a forwarder… NOTABUG … but the end result of changing that looks pretty close

bob [8:17 PM] 
We won't make July 5th for release, i think

gawainlynch [8:18 PM] 
(just flagging/connecting dots) (edited)

bob [8:18 PM] 
Yes, I know it's probably really close, but not the point i'm trying to make

carson [8:18 PM] 
What’s the point?

bob [8:18 PM] 
I'm saying that I can't tag / package 3.3RC tonight.
Unless I can do it tomorrow, i won't be able to until at least july 4th.

gawainlynch [8:19 PM] 
That's fine, and expected … with Ross being MIA the last few days, I thought it obvious

bob [8:19 PM] 
Which means we won't make july 5th

gawainlynch [8:20 PM] 
I think the reasons for _this_ delay fall into the valid category mate :slightly_smiling_face:

bob [8:21 PM] 
well, that sucks

gawainlynch [8:21 PM] 
I'll do my best to make sure everything is shiny in, or related to, `release/3.3` for your return (edited)

bob [8:22 PM] 
That's very much appreciated.

gawainlynch [8:22 PM] 
De nada :slightly_smiling_face:

carson [8:22 PM] 
Can I bring up the extension asssets path thing

gawainlynch [8:22 PM] 
Yes, sure

bob [8:22 PM] 
Still, I really had hoped to have RC out before I left.

carson [8:23 PM] 
I think ExtensionInterface::getWebDirectory should be replaced with getAssetDirectory

sahassar [8:23 PM] 
In 4.0?

carson [8:23 PM] 
Wondering if anyone is accessing that directly, because if not we can just remove it and not worry about BC
in 3.3

sahassar [8:23 PM] 
Isn't that a breaking change?

carson [8:24 PM] 
Yes

gawainlynch [8:24 PM] 
Back in 3.0, you needed that if you wanted to add an asset outside of the loader class
It works fine now
But I've just ripped it out of a couple of places myself

carson [8:25 PM] 
Also does anyone who has managed extensions installed know if the web directory given to the extension is the web root or the specific asset folder
If it’s the latter its more of a mute point and just a name change (edited)

sahassar [8:26 PM] 
Look, I'm all for progress, but can we either please pump the breaks on breaking changes or just do the chrome release schedule with one breaking release every 6 weeks or just abandon semver?

carson [8:26 PM] 
Hey usually I’m the one encouraging BC lol.

bob [8:27 PM] 
I'm fine with merging that in now.. It's not like we _don't_ have a handful of BC-breaking changes in 3.3 already

carson [8:27 PM] 
It’s just from what I’ve seen everyone is extending the SimpleExtension class, meaning changes to AbstractExtension or ExtensionInterface don’t matter

bob [8:27 PM] 
So, let's just roll with it

carson [8:27 PM] 
If it’s going to mean a lot of work or any work for people, I don’t want that

sahassar [8:28 PM] 
carson: Yeah, but the simpleextension isn't the only part of our public api, right?

carson [8:28 PM] 
In theory no

sahassar [8:29 PM] 
I don't mean it's going to break a lot of extensions, but the point of this isn't "we only break 5% of extensions", the point is "we won't break if we can help it unless we bump major versions", right?

bob [8:29 PM] 
We've already broken the majority for 3.3

sahassar [8:29 PM] 
So if it's not critical, and it changes a public api in a way that breaks, we should not do it, right?
bob: Not a good reason

bob [8:30 PM] 
Most have been patched already, though

sahassar [8:31 PM] 
Please tell me if I'm wrong, but let's just go with one standard.

bob [8:32 PM] 
@sahassar I _do_ agree with you, but this is something that was only working properly since 3.3 anyways, right?
I don't think it'll affect many people _now_
but if we release 3.3 without the change, it might break for more people later.

sahassar [8:33 PM] 
bob: You might be right, and I'm partially lashing out now because of other stuff, but I think we can all agree that BC has been pretty "lax",

bob [8:34 PM] 
Agreed on that too, and i'm not happy about that either, but that station has passed.

sahassar [8:34 PM] 
I'm just saying that if the answer is yes to "Isn't that a breaking change?" then we should probably not do it in a non-major

gawainlynch [8:34 PM] 
@sahassar: Yeah, to an extend is has … But I can vouch for a 20:1 ratio of BC versus forward moving time spend wrt code
I seriously thought I was going to have to give myself a week off PC time yesterday, with the storage stuff and trying to keep BC acceptable at least

sahassar [8:36 PM] 
gawainlynch: Right, and I'm not saying that we/you don't put up a good fight. But if we want to break shit, let's bump majors. Or abandon semver. Either way works, but we can't have our cake and eat it too

gawainlynch [8:36 PM] 
The problem is extensions

sahassar [8:37 PM] 
Yeah, cause they are the ones using the APIs

gawainlynch [8:37 PM] 
We don't know when we release vX if it will be OK to run that extension on vY, so there is no point them setting that as allowable constraints

sahassar [8:38 PM] 
Right, but I repeat 'if the answer is yes to "Isn't that a breaking change?" then we should probably not do it in a non-major'
This isn't an unknown, this is a certain.

gawainlynch [8:38 PM] 
I think BoltForms (entirety) took me 5 minutes to port to the v4 Silex branch FWIW
But that is now
But, there is no way that is practical for most developers making extensions to support v4 & v3 _now_ (edited)

sahassar [8:40 PM] 
I'm not saying we can be compatible with all extensions in a minor, but I'm saying that *when we know* it breaks a public API we need to either bump majors, wait, or abandon semver (edited)

gawainlynch [8:40 PM] 
Abandoning SemVer is a :-1:  from me
Oh, and generally I agree on all your points … problem here is history (edited)
… and the roadblocks it have gifted us

bob [8:41 PM] 
Yeah, I don't think Sahassar sees that as a valid option, but it is "a" way to deal with breakage.
But, none of us is named "Taylor" or "That guy from codeception", so we'll stick with semver.

sahassar [8:41 PM] 
Yeah, abandoning semver is the last option on the list for a reason :slightly_smiling_face:

gawainlynch [8:42 PM] 
Figured :wink:
But yeah, most of the discussion I have with Carson of late is "HTF do we deal with BC on this?"
Sorry, what might not appear valid in that, is that I am connecting it to the reason to go nuts on v4
Let's get rid of the crap that keeps forcing these decisions

sahassar [8:44 PM] 
Anyway, I just think we need to put some more thought into this going forward. If a PR breaks any kind of compatability with *public* APIs IMO it should say that in the description. If it is at risk of breaking it it should include that in a section like so:

```Risks:
    Extensions using getWebDirectory
```

bob [8:45 PM] 
Yes, and i think we agreed on that.. 3.3 soon, 3.4 beta right after, onwards to Bolt 4

gawainlynch [8:45 PM] 
…and a few thousand LoC in the process

sahassar [8:45 PM] 
That way we can discuss it in the comments/review

gawainlynch [8:45 PM] 
@sahassar: If by section you mean release notes, etc, :+1:

sahassar [8:46 PM] 
gawainlynch: I mean in the PR so that it can be approved before merging

carson [8:46 PM] 
Ok so maintaining BC for this, got it :slightly_smiling_face:

gawainlynch [8:47 PM] 
:heart:

sahassar [8:47 PM] 
carson: Sorry if I flew off the handle on this one

carson [8:47 PM] 
No stress man, I do that twice a week

gawainlynch [8:47 PM] 
Hahahahaha… You should have heard my JavaScrap rants this week if you think that was off the handle :smile:

carson [8:48 PM] 
Let’s migrate all of our js code to kotlin :wink:


sahassar [8:48 PM] 
I've been dealing with a lot of this at work, and a lot of this at intendit before that, and I really feel that we could do this a lot better than we and most other people do.
And I do feel that if done right it'd ease the dev-life for everyone

gawainlynch [8:49 PM] 
Yeah, that is also part (again) of why it's time to v4 … make the breaks … make them in a major … document

bob [8:49 PM] 
:slightly_smiling_face:
@carson :face_with_rolling_eyes:

carson [8:50 PM] 
Hehe only kidding.

bob [8:51 PM] 
Anyhow, anything for the meeting for right now?

gawainlynch [8:51 PM] 
Not from I

carson [8:51 PM] 
Oh wait
the assets go into a vendor folder in the webroot?

gawainlynch [8:51 PM] 
slams on the brakes

carson [8:51 PM] 
so it’s `{{ asset('extensions/vendor/carson/ext/web/foo.js', 'extensions') }}`? (edited)

gawainlynch [8:52 PM] 
Yeah, hadn't got back to that tab, but that looks "right"

sahassar [8:52 PM] 
carson: Until 4.0 IMO :wink:

gawainlynch [8:53 PM] 
BTW, just want to flag something with the keenness here around 4.0 … it will be ready when it is ready, so we need to keep 3.x as flagship for a while

carson [8:53 PM] 
That’s way different than `carson/ext/foo.js`
I keep working on my thing. :zipper_mouth_face:

sahassar [8:54 PM] 
gawainlynch: I'm keen for it, but I'm more keep for keeping compatability where the version suggests (edited)

carson [8:54 PM] 
@gawainlynch :+1:

bob [8:55 PM] 
Yeah, 3.3 and subsequent 3.x's will need to serve us for a while, and that's fine.

gawainlynch [8:55 PM] 
@sahassar: Agree, and we are now at the point of impossible, hence the conversation to prevent more BC breakage

bob [8:56 PM] 
When 3.3 is stable, it's solid, and will work for us just fine

gawainlynch [8:56 PM] 
You want to start playing with 3.4 :heart:

bob [8:56 PM] 
after 3.3 is out. :stuck_out_tongue:

gawainlynch [8:56 PM] 
Totally, but there are some nice things hiding under the covers

bob [8:57 PM] 
I know. :slightly_smiling_face:

carson [8:57 PM] 
Ok I’m off for now :wave:

bob [8:57 PM] 
Laters!
So, meeting over?

sahassar [8:59 PM] 
#meeting

boltissueball [8:59 PM] 
</meeting> Failed parsing XML: 'hug' expected, No 'love' shown for bot. Program 'meeting' terminated.
```
