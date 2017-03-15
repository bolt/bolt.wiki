Agenda
======

 * 3.3 Public Beta progress [see tracker 6001](https://github.com/bolt/bolt/issues/6001) (@BobdenOtter)
   * #6382 - Status on making sure it doesn't break BC.(Action: @CarsonF #6443)
   * #6437 - Investigate impact more, before deciding on way forward. (Action: @BobdenOtter)
 * Live editor modals (#6192) — reject or move to v4 (@GawainLynch)
 * Approval process for organisation extensions (@CarsonF & @GawainLynch)
 * Twig 2 — Revisit "yes/no" (previously "yes") (@GawainLynch)
 * Consistent way to get 'parsed' field data from Records and Repeaters (see #6472, #6473, #6474) (@Bob)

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
[19:29]  
gawainlynch ping @bob @carson @ross @sahassar

[19:30]  
bob Presento! :sparkles:

[19:30]  
ross hello

[19:30]  
gawainlynch …why do I feel like I forgot some people

[19:30]  
carson o/

[19:31]  
bob We haven't seen Jared in a while, and phillipp doesn't particate in the meetings.

[19:31]  
Rarila is a fossil on IRC :slightly_smiling_face:

[19:31]  
gawainlynch First order of business then

[19:31]  
3.3 Public Beta progress see tracker 6001 (@BobdenOtter)
#6382 - Status on making sure it doesn't break BC.(Action: @CarsonF #6443)
#6437 - Investigate impact more, before deciding on way forward. (Action: @BobdenOtter)

[19:31]  
boltissueball #6382 [open] [RFC] Improving Controller Reusability https://github.com/bolt/bolt/issues/6382

[19:31]  
#6443 [open] [WIP] TemplateView https://github.com/bolt/bolt/pull/6443

[19:31]  
#6437 [open] [3.3] Regression: Twig functions defined extensions, added in content no longer work. https://github.com/bolt/bolt/issues/6437   — assigned to CarsonF

[19:31]  
bob Ok,

[19:31]  
carson That’s 2 things

[19:32]  
bob We're edging closer to a stable 3.3 release.

[19:32]  
gawainlynch I got lazy, first to answer leads… all yours Carson :wink:

[19:32]  
bob last week we discussed two items that need further discussion / investigation..

[19:32]  
carson I think we still have a decided direction on TemplateView and just needs to be coded by me

[19:32]  
bob First, carson. :wink:

[19:33]  
carson #6437 needs to be talked about

[19:33]  
boltissueball #6437 [open] [3.3] Regression: Twig functions defined extensions, added in content no longer work. https://github.com/bolt/bolt/issues/6437   — assigned to CarsonF

[19:33]  
bob Yes,

[19:33]  
I looked into a few extensions..

[19:33]  
Turns out, only a select few extensions _promote_  putting stuff _in_  the content..

[19:34]  
gawainlynch That's similar to when we looked at the time too

[19:34]  
bob Like, `{{ tweet() }}`, `{{ boltforms() }}`, and `{{ passwordprotect() }}` to name a few.

[19:34]  
gawainlynch I looked some more. :wink:

[19:35]  
No matter which way we turn it, the current situation is that we have a BC break.

[19:35]  
The choice is one of the following options:

[19:35]  
- Roll with it, quickly update extensions as breakage is found.

[19:35]  
- Spend a TON more work on fixing it properly, for a limited cycle.

[19:36]  
- Revert the changes in the securitypolicy.

[19:36]  
- Fix it hackishly.

[19:36]  
As you can guess by the way I posted these options, I think we should just go with the first option.

[19:36]  
2 will take too much time

[19:36]  
3 is counterproductive.

[19:37]  
ross is the old safe_twig service removed now then?

[19:37]  
bob 4 is going against the idea that we're making stuff _better_.

[19:37]  
I think Carson knows the details best.

[19:38]  
carson It’s not removed @ross  . That BC is handled

[19:38]  
ross what about catching exceptions and falling back to safe_twig

[19:38]  
carson The problem is when you want to use those twig functions in the sandbox, or “safe_twig"

[19:38]  
safe_twig just points to main twig now

[19:39]  
ross or having a config flag to fall back to the old behaviour

[19:39]  
carson And we can’t catch the exceptions

[19:39]  
That falls under the 2nd option bob suggested

[19:39]  
We can't because that’s in compiled twig land

[19:42]  
Where I’m struggling is if extensions _should_  mark their functions as safe/able to be used in sandbox. Twig keeps those two concepts separate for a reason. And just because I use tweet extension doesn’t mean I want my editors to use it in their content

[19:42]  
bob carson the "tweet" extension is one of a very select few extensions where it makes sense to include them inline.

[19:43]  
However, I will rather put in some effort to make it work _without_  whitelisting weird stuff to keep it working.

[19:43]  
carson Ok bad example is all

[19:44]  
bob Other than that, you have a point. I'm fine with people _not_  unknowingly do these things.

[19:44]  
Hence my opinion to roll with it, and fix as we go..

[19:45]  
carson I guess in my mind the only “fix” is to tell users how to add these functions, etc. to the whitelist

[19:45]  
bob So, unless someone suddenly has a brilliant idea, I'd say we close it, and I'll fix up some extensions in the meantime.

[19:45]  
yes, docs are needed.

[19:46]  
carson Not changes on extensions though

[19:46]  
ross just want to add, that it's not just market extensions, I use twig in html all over the place in Bolt Extensions, it would be nice to have the ability to toggle off the security policy rather than have to adjust the extension code all over the place

[19:46]  
bob What's your opinion, @gawainlynch ?

[19:46]  
carson @ross  do you mean in html fields?

[19:46]  
ross yes

[19:47]  
a load of my finance calculators have terms and conditions where quote figures are passed into the html content

[19:47]  
carson We can add a global option to disable the sandbox, that’s easy.

[19:47]  
bob Would that be doable? Ah, yes.

[19:47]  
gawainlynch @bob: Well, I'm Option 1 … we're kinda in a sticky position where some BC _breakage_  is something we're probably going to have to live with given what we've got to change (edited)

[19:48]  
bob In that case, I'd like that.. But please disable by default

[19:48]  
carson The sandbox won’t be disabled by default.

[19:48]  
bob Ok, let's roll with option 1, but: a) we need some docs on how to handle it if you bummp into issues.

[19:49]  
2) We're adding a global switch to disable it, for daredevils.

[19:49]  
carson For dummies
 

[19:49]  
bob :hammer:

[19:49]  
carson @ross  how are you doing it right now?

[19:50]  
html fields, in 3.2, used safe_twig. Are you just adding all of your twig functions to both twig and safe_twig? (edited)

[19:50]  
ross I think so, I'd have to check...

[19:51]  
carson Doing so in 3.3 should automatically add them to the whitelist.

[19:51]  
bob yes, the _actual_  functions are, but not indirect things like `session`. (edited)

[19:52]  
Anyhow, I think we have agreement, let's move on. :wink:

[19:52]  
carson No I’m not done yet

[19:52]  
bob oh, ok.

[19:52]  
carson I’ve been waiting all week for this lol


[19:52]  
ross and was multiplying that by n and thinking a lot of work

[19:52]  
bob haha, sorry!

[19:53]  
ross sorry out of sequence

[19:53]  
ok, well I guess I'll have to try upgrading and report back, I just saw all the list of things that Bob had to do for the one extension...

[19:53]  
carson How is `session` being accessed bob?

[19:53]  
bob @ross  But half of those are lazy coding on my end.

[19:54]  
@carson `$app['session']->setCookie()` i believe

[19:54]  
carson In PHP? That shouldn’t throw an exception

[19:54]  
Oh wait, how are you getting app?

[19:54]  
bob It does.

[19:55]  
`$app = $this->getContainer();`

[19:55]  
carson Ok let me dig into that, because that shouldn’t be happening

[19:55]  
bob Ok, cool

[19:56]  
carson All BC should be preserved, so if this isn’t the case then I want to work through it

[19:56]  
bob Want me to update the issue with a reproducable case?

[19:56]  
carson Yes please

[19:56]  
bob :pencil:  Noted

[19:57]  
carson Bob some of your extensions weren’t marking their functions as safe the old way, so I’m not sure how they are working in 3.2

[19:57]  
But that way, `getSafe() { return true; }` and `'safe' => true` in function/filter options will automatically add them to the whitelist

[19:58]  
bob Ok, let me check, and I will update the issue with my findings

[19:58]  
carson I still want to talk about how the whitelist can be easier to edit for the users as well. I gave an example in the issue of how it could look in the config and I want everyones thoughts on that

[19:59]  
I’ll copy here

[19:59]  
ross actually allowtwig goes through twig not safe twig

[19:59]  
bob Looks nice, but overkill

[19:59]  
carson
```twig_sandbox_security_policy: # nicer name plz?
    # Twig functions
    functions:
        - passwordform
    # Twig filters    
    filters:
    # Twig tags
    tags:
    # PHP methods
    methods:
        - [Symfony\Component\HttpFoundation\Session\SessionInterface, get]
        # and maybe shortcut for multiple methods of same class
        - Symfony\Component\HttpFoundation\Session\SessionInterface:
            - get
            - has
    # PHP properties
    properties:
```

[19:59]  
bob I'm for doing what we discussed, and if this is turns out to be a complicated thing for users, we'll improve in 3.4 or 3.5.

[20:00]  
carson @ross https://github.com/bolt/bolt/blob/release/3.2/src/Legacy/Content.php#L219

[20:00]  
bob your idea looks nice, but has a sense of YAGNI.

[20:00]  
gawainlynch So then, #6443

[20:00]  
boltissueball #6443 [open] [WIP] TemplateView https://github.com/bolt/bolt/pull/6443

[20:01]  
carson Well this is a new feature so I think the config should be included in the same release

[20:01]  
ross @carson  ignore me, yes looking at 3.3

[20:01]  
carson But I guess your right that we don’t have a way to change safe_twig from config

[20:02]  
I’m still not sure whether we should allow/encourage extensions to be adding functionality inside of the sandbox.

[20:02]  
@gawainlynch what do you think about that?

[20:03]  
bob Let's first look into what you said earlier: If my use of session (for example) should work, it might turn out as a much smaller issue than we think it is now.

[20:03]  
gawainlynch I am the same, I think the sandbox should also have a matching blacklist of things that most certainly can't … but other discussion … but yeah, I don't think generally it is extension land as a 1st class there

[20:04]  
carson You’ve always said to whitelist, not blacklist

[20:04]  
gawainlynch Both

[20:04]  
The blacklist is services, that *must not*  be whitelisted

[20:05]  
e.g. sessions

[20:05]  
carson Sessions aren’t allowed right now anyways

[20:06]  
Sandbox basically has no access to $app

[20:06]  
bob Can someone who wants to create a rogue extension circumvent this by just using `$_SESSION`?

[20:06]  
carson Yes it could be circumvented. Not by `$_SESSION` though because we don’t use native sessions :wink:

[20:07]  
bob Right

[20:07]  
carson but you could add the session object as global though

[20:07]  
bob haha, brrr

[20:07]  
carson Reality is a rouge extension can do anything (edited)

[20:07]  
There’s no way to limit functionality here

[20:08]  
gawainlynch Yes, but this is inside the sandbox

[20:08]  
bob So, this is to prevent _accidental_  security issues? not conscious efforts to break stuff?

[20:09]  
carson Sorry, I mean there’s no way to limit functionality for extensions. The sandbox is to limit functionality of twig for editors, which works fine

[20:10]  
gawainlynch So someone able to create a CT record with this otherwise enabled … `$policy->addAllowedProperty('app', 'session');`

[20:12]  
carson Well `app` isn’t correct. It’s `Silex\Application`. But no I don’t think they could add a record with just session allowed

[20:12]  
gawainlynch Not add a record … access app.session within the record content

[20:12]  
carson Also you would have to add session methods as well. `addAllowedMethod('Symfony\Component\HttpFoundation\Session\SessionInterface', 'get')`

[20:12]  
gawainlynch Yes, they were added

[20:12]  
carson With both of those, then yes they could

[20:12]  
bob (that's one of the things that needs to be documented: The exception says `Silex\Application`, but it's `app` that needs whitelisting :slightly_smiling_face:  )

[20:13]  
carson @bob  it’s not the key that’s being checked its the class name

[20:13]  
`addAllowedProperty('app', '*')` won’t do anything

[20:14]  
bob ok

[20:14]  
carson @gawainlynch what are you thinking with all that?

[20:15]  
gawainlynch Calm thoughts …

[20:16]  
Seriously though, it is way too easy to have a whitelist that allows you to easily open your doors to the world

[20:16]  
carson Well it’s definitely not any harder than previously

[20:16]  
gawainlynch … and I can see the value of allowing extensions to whitelist some stuff

[20:17]  
… but given what I've already seen, the start isn't a good one

[20:17]  
carson And reality is we can’t stop extensions from adding to the whitelist. Just wondering if it should be discouraged or not

[20:17]  
gawainlynch Discouraged

[20:17]  
carson So then we need to document how extensions can instruct users to add their functionality to the whitelist if they want to

[20:18]  
which means config

[20:18]  
bob discouraged, and also documented _why_  and how to resolve, if required.

[20:19]  
carson So everyone is good with the config I presented then?

[20:19]  
gawainlynch Could you use classes that were a little more benign :wink:

[20:20]  
carson For examples? Of course

[20:20]  
bob I think the config is overkill, but i am not against it per se.

[20:20]  
carson Defaults will be empty

[20:20]  
@bob  how do we instruct users to modify the whitelist then?

[20:21]  
bob Extension authors must do it in code

[20:21]  
If its up to me

[20:22]  
carson Well that’s why I was trying to get consensus on whether it’s encouraged or not.

[20:22]  
Either way we will need to support that until 4.0 anyways because right now they can add to safe_twig

[20:23]  
bob Ok. :-)

[20:23]  
gawainlynch Third time lucky on #6437 then?

[20:23]  
boltissueball #6437 [open] [3.3] Regression: Twig functions defined extensions, added in content no longer work. https://github.com/bolt/bolt/issues/6437   — assigned to CarsonF

[20:24]  
carson Ok Bob and I will work through BC problems he is having. And we'll forgo the config option for now

[20:24]  
gawainlynch Derp … I meant #6382

[20:24]  
boltissueball #6382 [open] [RFC] Improving Controller Reusability https://github.com/bolt/bolt/issues/6382

[20:25]  
bob Agreed with carson.

[20:25]  
carson For the third time, it doesn't need to be discussed

[20:25]  
bob 6382 just needs work, right

[20:25]  
gawainlynch * Twig 2 — Revisit "yes/no" (previously "yes")

[20:26]  
bob Ok, curious about this (edited)

[20:26]  
carson What about twig 2? :confused:

[20:27]  
gawainlynch Well, we'd agreed on T2 … but Fabien bumped it to PHP7

[20:27]  
carson Do you mean for 4.0?

[20:27]  
gawainlynch Yes

[20:27]  
bob We agreed on php 7 for bolt 4 right?

[20:27]  
carson I think so

[20:28]  
gawainlynch Well, that was where I had no firm consensus

[20:28]  
I'm good with it (edited)

[20:28]  
bob I'm still hesitant, but we should move forward.

[20:29]  
I am very fine with bolt 4 for php7,

[20:29]  
If we can tell people that bolt 3.x will work fine for them on lower versions

[20:29]  
So, hey ho, let's go.

[20:30]  
gawainlynch WFM (edited)

[20:30]  
* Consistent way to get 'parsed' field data from Records and Repeaters (see #6472, #6473, #6474)

[20:30]  
boltissueball #6472 [open] Discrepancy in `{{ record.foo }}` vs `{{ record.get('foo') }}` https://github.com/bolt/bolt/issues/6472

[20:30]  
#6473 [open] [WIP] Api compatibility with legacy content objects https://github.com/bolt/bolt/pull/6473

[20:30]  
#6474 [open] [WIP] Fix/clean up  sub fields https://github.com/bolt/bolt/pull/6474

[20:31]  
bob Its three issues on GH now, about basically the same problem

[20:32]  
with my limited overview, I think the way to resolve this with the least friction, is to _add_  the missing functionality, for now.

[20:32]  
(the code in`getDevodeValue()` to new Storage, that is)

[20:33]  
but, [insert pit full of snakes.gif]

[20:33]  
carson It seemed to me that repeaters cannot use twig or markdown currently

[20:34]  
or html

[20:34]  
bob You need to do `{{ repeater.markdownfield|markdown }}` or use `|raw`

[20:34]  
carson Which is different than normal fields

[20:35]  
bob but, in a recent PR they got removed from _sub_fields (and rightly so)

[20:35]  
carson That’s the real problem

[20:35]  
bob i feel like with ross's PR we're very close to making it a ton more consistent

[20:36]  
carson No we aren't

[20:36]  
That still doesn’t do markdown or twig. ~Only marks it safe for html~ (edited)

[20:37]  
bob we can add that.

[20:37]  
carson It doesn’t even mark it as safe for html (edited)

[20:37]  
bob that's what that section of code in legacy does.

[20:38]  
Copy over those 20-something lines, and we've got a situation that is vastly more usable for end users.

[20:38]  
carson Well yes, but we don’t need `getDecodedValue`

[20:38]  
bob The downside is that we take on a piece of technical debt by doing so

[20:38]  
carson and we need a way to inject those services on the collection

[20:38]  
bob Ross mentioned to use the traits for that

[20:39]  
carson Just to not copy paste

[20:39]  
but the legacy code has an $app property, the new code doesn't

[20:40]  
bob I'm fine with that, of course. I just don't want to make it seem like I want to push the work onto someone else's plate.

[20:41]  
The copy-ish/paste-ish way I could work on.. If it's implementated otherwise, I'm afraid I'll get stuck before I get started. :confused:

[20:42]  
carson I think Ross will have to do it since he knows the most about repeaters

[20:42]  
I can’t see a way for it to not be hacky, without a ton of refactor

[20:43]  
gawainlynch AFAIK, last one:
 * Approval process for organisation extensions

[20:43]  
Want to lead on this one, Carson?

[20:44]  
carson Sure

[20:45]  
ross sorry, re the missing `app` there is the legacy service injected into content entities

[20:47]  
bob twiddles thumbs.


[20:47]  
bob pokes carson with a stick.

[20:49]  
carson With as much grace as possible, a lot of extensions in the bolt github org do things “the wrong way”. Users/devs automatically look to these as the example to write their extensions with. And so the bad code expands very quickly. I would like some kind of approval system before we allow an extension to be in the bolt org. And possibly move some current extensions out.

[20:49]  
I know I’ve contributed 0 code to current extensions, and I want to help on the high profile ones. But my time is limited

[20:49]  
bob I wouldn't mind doing that.

[20:49]  
(both parts)

[20:50]  
Especially if it helps to prevent people from spreading themselves too thin.

[20:51]  
gawainlynch OK, the magic question around this however, is how so actually move forward?

[20:52]  
bob Let's not be afraid to step on toes.. If someone wants a current extension out, say so.

[20:52]  
And we'll all agree not to take it personally.

[20:52]  
carson Can we get a list of current ones and go through them?

[20:53]  
bob sure

[20:53]  
carson Do you want me to just list them one by one?

[20:53]  
bob or make a wiki page which we can all go over?

[20:54]  
carson Sure we can do that

[20:54]  
Esp since that will take time and we are already over

[20:54]  
gawainlynch So heading on 90 minutes, anyone have anything to add?

[20:55]  
bob one thing:

[20:55]  
I'm going to visit a friend in Switzerland, so my connectivity is limited Thu - Sun, just so you all know
 

[20:55]  
I'm expecting beermerges!

[20:56]  
carson oh boy

[20:56]  
gawainlynch I might merge with a beer … if I'm lucky

[20:56]  
bob @gawainlynch Just drink Heineken.. It's practically water anyway.

[20:57]  
gawainlynch That's offensive to water

[20:57]  
:smile:

[20:57]  
bob haha

[20:57]  
ok, so, let's wrap up!

[20:57]  
gawainlynch #meeting

[20:57]  
boltissueball </meeting> Failed parsing XML: 'hug' expected, No 'love' shown for bot. Program 'meeting' terminated.
```
