Agenda
======

 * 3.3 Public Beta progress [@see](https://github.com/bolt/bolt/issues/6001) (@BobdenOtter) 
 * Live editor modals (#6192) — reject or move to v4 (@GawainLynch)
   * lot of functionality requires new layer
   * no sponsor and last update 11 January
   * Note: Gawain will be about 33,000 feet high at this point, my concerns are:
     * Last agreement was to remove LE unless a new product owner stepped up, nobody has
     * LE still needs a lot of work
     * At the very least regular communication via a team sponsor should happen if we carry this forward
 * ~~Approval process for organization extensions (@CarsonF)~~ — Move to next week due to Gawain's absence 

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
*bob* [7:30 PM] 
@channel :bell:

[7:30]  
Let's get this show on the road.

*ross* [7:30 PM] 
checking in

*bob* [7:30 PM] 
Agenda at: https://github.com/bolt/bolt/wiki/Dev-meeting-2017-03-07

[7:31]  
First point:

*carson* [7:31 PM] 
o/

*bob* [7:31 PM] 
> 3.3 Public Beta progress @see (@BobdenOtter)

[7:31]  
There are currently 2 'blocking issues' for 3.3: https://github.com/bolt/bolt/issues/6001

*sahassar* [7:31 PM] 
Pong

*bob* [7:32 PM] 
I was a bit bummed that gawain 'downgraded' #6456 to "Question", but luckily Carson knew how to fix it.

*boltissueball* [7:32 PM] 
#6456 [closed] [3.3] Can't get template listing on themes with "links" https://github.com/bolt/bolt/issues/6456

*carson* [7:32 PM] 
:+1:

*bob* [7:33 PM] 
About the other two.. #6382

*boltissueball* [7:33 PM] 
#6382 [open] [RFC] Improving Controller Reusability https://github.com/bolt/bolt/issues/6382

*bob* [7:34 PM] 
This feels like something that will take a short while to be sorted out, right? IMHO it's not _that_  blocking, at least not for public beta..

[7:34]  
right?

*ross* [7:34 PM] 
#6443 is the solution hopefully

*boltissueball* [7:34 PM] 
#6443 [open] [WIP] TemplateView https://github.com/bolt/bolt/pull/6443

*carson* [7:34 PM] 
Yeah I just wanted to see if I could get it integrated closer

[7:35]  
i.e. a config flag instead of having to extend class and override method

[7:36]  
What do yall think about that?

[7:36]  
I guess my thought is this should be the default behavior going forward. We are just trying to maintain BC

*bob* [7:36 PM] 
It looks good to me, but I can't judge if it won't cause any issues..

*ross* [7:37 PM] 
e

*bob* [7:37 PM] 
If you deem it GTG, i'd happily merge it in though, and test it out in Beta.

*carson* [7:37 PM] 
The only side effect is it doesn’t do twig globals. Which we should be changed regardless

*bob* [7:37 PM] 
@ross  "e" ?

*ross* [7:38 PM] 
ignore that

[7:38]  
computer decided to have a freeze

*carson* [7:38 PM] 
I mean Frontend shouldn’t use globals regardless of whether it’s using TemplateView or not

*bob* [7:38 PM] 
@carson  i know that's a thing for 4.0, but if we get rid of them now, tons of shit will break.

*carson* [7:38 PM] 
And I don’t see that as BC break, rather a side effect of current/previous implementation

[7:39]  
What will break?

*bob* [7:39 PM] 
All of my extensions

*carson* [7:39 PM] 
Can I just help you upgrade those then?

*bob* [7:39 PM] 
or, at least the majority of them.

[7:39]  
Sure.

[7:39]  
If I know how, I can put in work too

*carson* [7:40 PM] 
I think all you need is given in the PR actually

*ross* [7:40 PM] 
we can't go breaking extensions like that though... it's not just the ones in the store, loads have people have built local ones based on Bob's seo one

[7:40]  
since they often ask support questions

*bob* [7:40 PM] 
I don't think that'll work for a few of them at least.

[7:41]  
a `{{ setlanguage('nl') }}` tag that sets a global `lang` won't work like that, right?

*carson* [7:41 PM] 
How does that have anything to do with the current response?

*bob* [7:42 PM] 
It sets a global var, to be used later in the template.

*carson* [7:42 PM] 
Why do you need a function for it?

*bob* [7:43 PM] 
It was just an example, i can find a ton more if needed

*sahassar* [7:43 PM] 
Okay, so the question shouldn't be "why do you need globals", the question should be if we remove them now do we break BC, right?

*bob* [7:44 PM] 
but, for my understanding... If we merge in #6443, will that break the SEO extension?

*boltissueball* [7:44 PM] 
#6443 [open] [WIP] TemplateView https://github.com/bolt/bolt/pull/6443

*sahassar* [7:44 PM] 
I can update translate (it uses one global IIRC), bob can update his, but there are probably a lot more extensions that'd break.

*carson* [7:45 PM] 
Ok so we need to support it. Suck

*bob* [7:45 PM] 
"it" ?

*carson* [7:45 PM] 
The globals

*bob* [7:45 PM] 
Yeah, we can not get rid of them now.

*carson* [7:46 PM] 
Ok we need a config flag then

*bob* [7:46 PM] 
Are we sure they will be deprecated BTW?

*carson* [7:46 PM] 
Because I’m not about to watch those twig deprecation notices for every request

*bob* [7:46 PM] 
There was this other annoyance in Twig that got un-deprecated the other day. Can't remember what exactly.

*sahassar* [7:46 PM] 
carson: Is there any way to bridge this?

*carson* [7:46 PM] 
If for some edge case they aren’t deprecated by twig, they are deprecated by us. It’s the wrong way to do things

[7:47]  
Yes I can work on BC code. We just need a way to say "I don’t need BC code here, stop giving me deprecation notices"

*sahassar* [7:47 PM] 
(bridge == getting you to not get notices and old extensions still working.)

*carson* [7:47 PM] 
Can’t do both at same time

*sahassar* [7:47 PM] 
~Ah, great :slightly_smiling_face:~ (edited)

*carson* [7:48 PM] 
Either we use twig globals or we don't

*sahassar* [7:48 PM] 
Ah, gotcha. :disappointed:

*bob* [7:48 PM] 
.. again.. how sure are we that they will be removed?

*carson* [7:48 PM] 
100%

[7:49]  
Let I said previously, we are removing them. Regardless of Twig

*ross* [7:50 PM] 
what would be the replacement way to do it?

*bob* [7:50 PM] 
Why? Will things be easier if we don't have them?

*carson* [7:50 PM] 
@ross  I gave examples in PR

*sahassar* [7:50 PM] 
My point is that if we want to 'move fast' we need a more rapid major release schedule, with less "major" work in each. We can't remove something extensions use in a X.X.

*bob* [7:50 PM] 
Agreed.

*ross* [7:50 PM] 
I mean generally, for Twig... will it just be context variables?

*carson* [7:50 PM] 
@bob Kinda

[7:51]  
@ross  yes

[7:51]  
`$view->context->get('record')` or `$response->context->get('record')` (after instanceof checks)

*bob* [7:51 PM] 
I know you and Gawain have a grand vision for 4.0, but this feel like we're taking away a useful feature.

*sahassar* [7:52 PM] 
I'm not against removing the globals btw, I'm just against removing them in a X.X

*carson* [7:52 PM] 
We aren’t taking it away. It’s just implemented differently

[7:52]  
@sahassar  You’re fine. I agree with you

*ross* [7:52 PM] 
ok, so the only way we would be able to patch it then would be to provide our own wrapper of the twig service?

*carson* [7:52 PM] 
@ross  what do you mean?

*ross* [7:52 PM] 
intercept `->addGlobal()` (edited)

*carson* [7:53 PM] 
No, that still works until 2.0. So we can still use it

[7:53]  
(for now)

[7:53]  
also users will still be able to use `{{ record }}` in Twig

[7:53]  
It’s just the PHP side that’s changing

*bob* [7:53 PM] 
^ and that's staying.

*carson* [7:54 PM] 
Yes, nothing changes in twig scripts

[7:54]  
It’s just that the Twig environment is being abused right now in PHP.

[7:55]  
The env should be agnostic of the current request/response. This is the same concept as why `$app['request']` is being removed

*bob* [7:56 PM] 
.. so, how would we then get things from the current request?

*carson* [7:56 PM] 
With listeners

*bob* [7:56 PM] 
wut?

[7:56]  
why?

[7:56]  
remember how i've complained about losing grip of how Bolt works?

[7:57]  
This is not reassuring

*carson* [7:57 PM] 
Look at any of the classes in `src/EventListener`

*sahassar* [7:57 PM] 
I think this is one of those cases where an example (as in how to get that into twig) would help greatly. (edited)

*carson* [7:57 PM] 
Those are designed to be extendable. If you want simplier, you can do `$app->before/after()`

*bob* [7:59 PM] 
In a simple extension or custom piece of code, i just want tobe able to do things like set a variable in twig or get something from request (edited)

[7:59]  
I don't want to have to write listeners to get `$_GET['q']`

*sahassar* [8:00 PM] 
bob: I don't think it's necessarily the case that it will be harder, just different.

*bob* [8:00 PM] 
It sounds like "way more verbose" at the very least

*carson* [8:01 PM] 
The listener classes are more verbose. But you don’t have to do it that way. you can do the closures with `$app->before/after()`

*sahassar* [8:01 PM] 
bob: A lot of things got less verbose in extensions for 3.0 but were still "more right". If we lay out the use cases I'm pretty sure that we can find solutions to document that are as easy as we have now, but more in line with the current right way of thinking. (edited)

*bob* [8:02 PM] 
Yeah, i'd like to see some examples for that, but i'm not at all at ease about this

*carson* [8:02 PM] 
@bob why do `$request->query->get('foo')` when you can do `$_GET['foo']`?

*bob* [8:03 PM] 
Because people always told me i had to use $request

*carson* [8:03 PM] 
It’s for separation of concerns and respecting abstraction layers

[8:04]  
And it’s the same thing here.

[8:04]  
You can point me to some code and I’ll walk you through a better way to do it.

*bob* [8:04 PM] 
Ok, but to get back to the topic where we were... Would current extensions break if we merge in #6443 ?

*boltissueball* [8:04 PM] 
#6443 [open] [WIP] TemplateView https://github.com/bolt/bolt/pull/6443

*carson* [8:05 PM] 
But for now let’s talk about config key

[8:05]  
Yes, I need to do more work on it now.

*bob* [8:05 PM] 
Ok, cool

*carson* [8:05 PM] 
`general/old_code/frontend_twig_globals`?

[8:06]  
`general/deprecated_code/frontend_twig_globals`? (edited)

*bob* [8:06 PM] 
Not cool that you need to do more work, but that we seemingly agree we shouldn't merge it in causing BC breaks in a 0.1 version.


*sahassar* [8:06 PM] 
carson: as it will only be (hopefully) used by extensions how about `general/extension_compatability_modes/frontend_twig_globals`?

[8:07]  
As in clear that it is meant for older extensions?

*carson* [8:07 PM] 
It’s still set by the user though

[8:07]  
And could be compatibility for user’s code as well

[8:08]  
And I would like it to be more general so it can be used for other keys

*sahassar* [8:08 PM] 
`compatability_modes`?

*carson* [8:08 PM] 
Like `general/deprecated_code/frontend_template_view` or something

[8:08]  
Sure that works

[8:09]  
 ```general/compatability_modes/frontend_twig_globals
general/compatability_modes/frontend_template_view
```

[8:09]  
@here That work for everyone?

*sahassar* [8:09 PM] 
:+1:

*bob* [8:09 PM] 
*compatibility <- `i` (edited)

*carson* [8:09 PM] 
Spelling is hard :slightly_smiling_face:

[8:09]  
I’ll make notes in the config about what they change as well

*bob* [8:09 PM] 
sure. works for me

*sahassar* [8:10 PM] 
carson: Perhaps a doc page too?

*bob* [8:10 PM] 
I'm still worried about how much work I have ahead of me to fix all my extension, even _before_  4.0. :confused: (edited)

*sahassar* [8:10 PM] 
Since we hope to move documentation from the comments to the docs.

*carson* [8:10 PM] 
Sure.

[8:11]  
Do we want to throw deprecation notices for the old values as well?

[8:11]  
I think we do

*sahassar* [8:11 PM] 
bob: I think most of this will be "fix once, copy paste most other places"

*bob* [8:11 PM] 
Only if we have a clear path forward on how to fix them

*sahassar* [8:11 PM] 
carson: As long as we point to the alternative, yeah

*bob* [8:11 PM] 
Deprecated things that say "This won't work soon" is not helpful

*carson* [8:12 PM] 
I’ll try to make them as helpful as possible.

*bob* [8:12 PM] 
Ok.

[8:12]  
Let's see how it turns out.

*carson* [8:13 PM] 
A little bit later we can talk through some concrete examples too

*bob* [8:13 PM] 
later than what? :slightly_smiling_face:

*carson* [8:13 PM] 
later today

[8:13]  
or sometime. idk

[8:13]  
I have a lot of code ahead of me

[8:13]  
I’ll make time though

*bob* [8:14 PM] 
Ah, ok.. thanks, but I need to get more work-work done. Still way overloaded.. :disappointed:

*carson* [8:14 PM] 
Me too :disappointed:

*bob* [8:14 PM] 
But i'll gladly take you up on that offer soon.

*carson* [8:15 PM] 
:+1:

[8:15]  
What’s next?

*bob* [8:15 PM] 
ok. second of the two on the list:

[8:15]  
(scrolling back,one sec)

*sahassar* [8:15 PM] 
"Live editor modals"

[8:15]  
#6192

*boltissueball* [8:15 PM] 
#6192 [open] [WIP] Live editor modals https://github.com/bolt/bolt/pull/6192

*bob* [8:16 PM] 
No, not yet..

[8:16]  
First this one: (edited)

*sahassar* [8:16 PM] 
Ah, sorry!

*bob* [8:16 PM] 
#6437

*boltissueball* [8:16 PM] 
#6437 [open] [3.3] Regression: Twig functions defined extensions, added in content no longer work. https://github.com/bolt/bolt/issues/6437   — assigned to CarsonF

*bob* [8:17 PM] 
As with the other thing: I can update my extension for Bolt 3.3, but it'll cause a ton of extra support requests if we break BC on this.

[8:17]  
could this also be done with a config flag?

*carson* [8:17 PM] 
It can't

*bob* [8:18 PM] 
So we'll accept breakage?

[8:19]  
Again, I can make sure my extensions get tested and updated, but stuff will break for sure if we don't fix that.

*carson* [8:19 PM] 
Ive maintained BC as best as I can with safe_twig. But the layers are fundamentally different

*bob* [8:20 PM] 
We can add a bunch more to the current "whitelist", and deprecate them for 4.0 by default?

*carson* [8:21 PM] 
Well the only thing about that is it exposes more than what was previously allowed if one doesn't have any extensions

*bob* [8:22 PM] 
Alternatively, We leave it like this for a little while, and I test some more extensions to see what the impact is.

[8:22]  
I can tell for sure that Gawain won't like that though

*sahassar* [8:24 PM] 
Currently what are the extensions that we know of that this breaks?

*bob* [8:24 PM] 
@sahassar  I'd wager any extension that would previously allow you to add tags in _content_.

*carson* [8:25 PM] 
Add tags?

[8:25]  
You mean functions?

*bob* [8:25 PM] 
boltforms, passwordprotect, disqus, instagram, tweet.

*sahassar* [8:25 PM] 
bob: Sorry if I didn't read this well enough but isn't one of the issues here that that extension accesses `app` SPs like request and session in there?

*bob* [8:25 PM] 
sorry, Twig functions, yeah

[8:26]  
Know what, let me try some more extensions, and i'll update the issue, and we revisit next week.

[8:26]  
Let's not assume things. Let's find out how big the issue is

*sahassar* [8:27 PM] 
:+1:

*bob* [8:27 PM] 
Ok, moving on:

*carson* [8:27 PM] 
I'll still think we should discuss a way forward though for new code

[8:28]  
We don't expect users to be modifying PHP do we?

*bob* [8:28 PM] 
carson agreed, but we should get 3.3 done too. It's 4 months overdue again.

[8:28]  
We are _so_  bad at short cycles

*carson* [8:28 PM] 
Well it’s not that hard to hook it up to config. And that should be done in 3.3 as that’s where the code was introduced

*bob* [8:29 PM] 
Ok, but let's revisit this next week.. We're already one hour in, and need to move on.

[8:29]  
> Live editor modals (#6192) — reject or move to v4 (@gawainlynch)

*boltissueball* [8:29 PM] 
#6192 [open] [WIP] Live editor modals https://github.com/bolt/bolt/pull/6192

*sahassar* [8:30 PM] 
I'm still for extension-ing it. We have no one maintaining it.

*bob* [8:30 PM] 
I'd say "reject". `<insert Sweet Brown gif here>`

[8:30]  
So, I agree with Sahassar

*carson* [8:30 PM] 
Yeah but I don’t even think it can be moved to an extension right now. Our base isn’t extendable enough

*bob* [8:31 PM] 
Valid concern, but not a reason to keep it in limbo indefinitely

*sahassar* [8:32 PM] 
carson: What part do you forsee being a problem?

*carson* [8:32 PM] 
I could point out specific code points that will be a problem

[8:32]  
If this guy wants to add and help with the feature, why are we saying no?

[8:33]  
(Not disagreeing about move to extension when the time comes)

*sahassar* [8:33 PM] 
carson: Because that's how both this and templatefields came about and they have both languished in core.

*carson* [8:33 PM] 
Not disagreeing but they are there now

*bob* [8:34 PM] 
.. and both pretty much broken..

*carson* [8:34 PM] 
I use both of them right now. Not broken.

*bob* [8:34 PM] 
Ross spent a _LOT_  of time making templatefields work properly with repeaters.

*sahassar* [8:34 PM] 
I love templatefields, but they would certainly be better if someone was more invested in them or if we didn't have to support them with every core feature (like repeaters).

*bob* [8:35 PM] 
But yeah, I don't realistically see us getting that PR to a point where we're comfortable supporting it soon.

*carson* [8:36 PM] 
Yall’s argument is flawed. “We want to move X into extension because no one is maintaining it in core”. “I’ll add to X”. “No, we don’t want you to because we want to move it to an extension"

[8:36]  
^ It’s a loop

*bob* [8:36 PM] 
I simply don't see us right now getting it over the line.

*carson* [8:37 PM] 
What’s wrong with it?

*sahassar* [8:37 PM] 
carson: Well, it depends on if the other person is willing to maintain an extension or has enough time to maintain it in core.

*ross* [8:37 PM] 
I've got a more long term plan for templatefields which will hopefully be easier to maintain... just gotta keep it as is for now (edited)


*carson* [8:38 PM] 
I don’t see anything wrong with merging that PR

*bob* [8:38 PM] 
Ok. I'm not going to block it, but i'm not a huge fan.

[8:38]  
Let's also revisit this next week, after gawain is back.

*carson* [8:39 PM] 
If the UX is bad or needs work, that’s another story.

*bob* [8:40 PM] 
@carson  I'd need to try it out more, before I can say something worthwhile about that..

*carson* [8:40 PM] 
But the only thing it’s changing is JS. And no one is really maintaining that right now.

*sahassar* [8:40 PM] 
carson: I think the problem is more that no one is invested in it's future.

*carson* [8:40 PM] 
You’re assuming that guy isn't

*bob* [8:41 PM] 
It'll be at the very least one more thing we'll need to refactor when 4.0 comes around.

*sahassar* [8:41 PM] 
carson:

> Well, it depends on if the other person is willing to maintain an extension or has enough time to maintain it in core.

*carson* [8:41 PM] 
Right, removal in v4.0 is a whole other topic

*bob* [8:42 PM] 
Ok, let's also park this one for now, mull it over another week.

[8:42]  
Lastly: Anything to add for right now, anyone?

*ross* [8:43 PM] 
not from me

[8:43]  
#meeting

*boltissueball* [8:43 PM] 
</meeting> Failed parsing XML: 'hug' expected, No 'love' shown for bot. Program 'meeting' terminated.

*bob* [8:43 PM] 
whoop! Time for #beer

*boltissueball* [8:43 PM] 
$this->app['bartender']->setDrink('beer')->setTab('bob')->serveAll();

*bob* [8:43 PM] 
oh no, more work. :confused:

[8:43]  
but first i'mma update the wiki
```