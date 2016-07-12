Agenda
======

* Testing #5487 (Dan)
* Create users via invitation (#5496) — https://github.com/bolt/bolt/pull/5496
* Federated Login — https://github.com/bolt/Members/issues/35
* How to handle large features from outside contributors
  * Should they need a sponsor in core so that they don't languish or go unmaintained? (for example see the liveeditor)
* Section leads:
  * Server admin (sys-ops)
  * Site admin(s)
    * bolt.cm
    * docs.bolt.cm
    * extensions.bolt.cm
  * Documentation
  * Tutorials
  * Release

Actionable Items
================

* 

Log
===

```
<insert fish sticks and carrots here>
```

```
<gawainlynch> ping Bopp carsonfull dantleech_ gawainlynch phillipp rarila rixbeck rossriley SahAssar slick0 
<phillipp> here
<SahAssar> GOOOOOOOOOOOD EVENING VIETNAM
<gawainlynch> SahAssar: Wouldn't it actually be morning there now?
<SahAssar> gawainlynch: well, me and timezones....
<gawainlynch> Yeah, it's towards my old zones I guess :-)
<phillipp> uncle SahAssar, tell us about the war :D
<Bopp> pong
<SahAssar> phillipp: There were PR's everywhere.... a few of my issues didn't even make it to resolution. It was hell.
<gawainlynch> As per frequent events, Team USA are pinned down… so we'll give rossriley as second or two
<gawainlynch> #karma SahAssar SahAssar 
<[BoltIssueBall]> BoltKarma for SahAssar is now 141
<[BoltIssueBall]> BoltKarma for SahAssar is now 142
<phillipp> SahAssar: sounds horrible. i hope you are ok! :P
<gawainlynch> OK… rossriley can catch up … when he puts the beer down
<gawainlynch> First item: Create users via invitation (#5496) 
-[BoltIssueBall]/#boltcms- #5496 [open] Create users via invitation https://github.com/bolt/bolt/pull/5496 
<Bopp> Like the idea, haven't looked into the code
<SahAssar> ^
<gawainlynch> Awesome feature … OK implmentation … not too thrilled about the extra table with a single use … any feelings?
<phillipp> yeah well, the feature is to small for an own table i think.
<Bopp> extra table?
<phillipp> so same feeling as gawain
<SahAssar> Bopp: it uses an extra table to store tokens
<Bopp> yeah, i'd like for no extra table :-)
<gawainlynch> Yeah, it has a table just for invitations … but … I think the table is valid *if* we refactor things like password resets to use the same 
<gawainlynch> That would have the benefit of keeping writes to bolt_users lower
<Bopp> hmm
* gawainlynch is throwing it out there
<rossriley> Here
<gawainlynch> #beer
<Bopp> no, there
* [BoltIssueBall] $this->app['bartender']->setDrink('beer')->setTab('gawainlynch')->serveAll();
<SahAssar> gawainlynch: But a much larger job to make it work, right?
<gawainlynch> SahAssar: Mmm … well not massive amounts
<gawainlynch> …and it ties into what is on tonight's agenda
<gawainlynch> rossriley: opinions on 5496 and the extra table yourself?
<gawainlynch> Bopp: Is there a point that the extra table *would* work for you?
<rossriley> I'm OK with the feature. Prefer to do in the users table too
<Bopp> Well, the thing is, i _like_ having as little as possible tables
<Bopp> as in: the opposite of Frupal
<Bopp> <drupal
<carsonfull> I don't know how it would work in users table 
<Bopp> there's no solid argument against it, other than that. 
<carsonfull> You aren't required to give username or password for invitation creation 
<Bopp> and "because bob doesn't like it" should be no reason for it not to get merged
<gawainlynch> Yeah, it feels a bit hacky in bolt_users … but I am not sold on a table of its own for a niche crowd/feature …
<Bopp> so, yeah, i'd prefer "no extra table", but if it's for the greater good. 
<gawainlynch> Bopp: All over that point … but I have to deal with you on Monday :-P
<Bopp> haha
<carsonfull> Separation of responsibility
<carsonfull> Single responsibility
<carsonfull> Seems hacked into the users table 
<Bopp> yeah, but it's a trade off
<phillipp> maybe stupid idea, but cant we save the invitation in the cache?
<carsonfull> We don't have a user at that point. 
<gawainlynch> carsonfull: Totally … just think that token monitoring is that SR
<SahAssar> phillipp: please no... Invalidated invites because of a cronjob is bad...
<gawainlynch> i.e. not bolt_users … but not a 100% isolated data store
<gawainlynch> Agreed with SahAssar 
<Bopp> yup
<phillipp> SahAssar: for me, an invitation is just a thing that is valid for a few mins because the other person creates the account and done
<carsonfull> Shouldn't be assumed though
<Bopp> nope
<gawainlynch> rossriley: Would a combined "token" table (removing stuff form users) work for you?
<phillipp> but there might be people out there that are so lazy that they just dont create the account
<Bopp> i have clients, and we create an account, and they log on for the first time weeks later
<SahAssar> phillipp: Well, the default cron for cache is weekly. I'd assume an invite could last up to two weeks for example
<gawainlynch> SahAssar: Yeah, but it still has to be set up
<gawainlynch> …but the admin
<Bopp> combined tokens-table in the long run sounds good
<carsonfull> Do we have a token type table?
<gawainlynch> carsonfull: Not yet
<carsonfull> I mean with that idea
<rossriley> I mean I have no real objection to either way… was just thinking whenever I have done the same thing in the past it would always be a user in the user table with an empty password and a different status
<carsonfull> Or maybe an enum in code
<SahAssar> we have bolt_authtoken, right?
<Bopp> but, why not just cram it into the bolt_users table? 
<carsonfull> rossriley: But then you have to filter those out of a select call
<carsonfull> Bopp: ^
<gawainlynch> ^
<Bopp> \0/
<rossriley> we have to filter out disabled users anyway don’t we?
<phillipp> i am not a fan of the users table. they arent users yet
<carsonfull> rossriley: Depends on the query no?
<gawainlynch> IMHO bolt_users is over crowded
<Bopp> they are, i suppose
<carsonfull> phillipp: Agreed
<Bopp> i sort-of agree, but it's what we have now
<phillipp> invitation !== user
<Bopp> yes it is
<carsonfull> Bopp: Are you saying invitation == user?
<Bopp> imho an invited user is on par with a 'created' user that never logged on.
<SahAssar> invitation means potential user... One could make the same argument about an unpublished record.
<SahAssar> (in a FE context)
<carsonfull> SahAssar: That's different
<gawainlynch> Yeah, but we are stepping into the realm of security … SRP gets kinda critical here
<carsonfull> You have everything you need for the record, its just changing the published status
<phillipp> then we have to "draft" an user when we go that route
<carsonfull> The biggest thing for me here is you don't have the main info for a user row with an invitation
<phillipp> what carson said
<carsonfull> username, password, name
<carsonfull> etc
<carsonfull> Therefore it is not a user
<Bopp> i disagree
<carsonfull> So it _shouldn't_ be done in users table, not that it can't
<Bopp> an id# in the users table -> user
<carsonfull> what do you put for the username and password column? null?
<Bopp> yes
<carsonfull> hack
<SahAssar> But IMO it seems like a invited user already has the role and some other crucial data, the fields that are "awaited" are the same fields that user could change/create anyway. Maybe I'm comming at this wrong though.
<Bopp> to be filled, when the new user accepts the invite
<gawainlynch> Actually, it won't work
<gawainlynch> We need unique indexes on user name and email
<carsonfull> That decides it then
<gawainlynch> OK, how is this for a temporary middle ground … lets merge soon(ish) and then PR updated code in RFC style?
<Bopp> ok
<gawainlynch> Following on, and ever so on topic… Federated Login — https://github.com/bolt/Members/issues/35
<carsonfull> gawainlynch: Do you care if I comment some tweaks to make?
<gawainlynch> carsonfull: Go for it mate!
<Bopp> Yes, go for it!
<carsonfull> cool
<gawainlynch> So phillipp's proposal would still need core and extension modifications … but it is a bit of work and being the one who'll get to do most of it, not interested if there is no buy-in from the core team … thoughts?
<carsonfull> That sounds very similar to OAUTH
<gawainlynch> carsonfull: That is *exactly* what we'd use
<carsonfull> So bolt implements oauth protocol that extension then uses?
<gawainlynch> https://github.com/GawainLynch/bolt-extension-oauth2-server
<gawainlynch> PoC and nothing there except the library 
<gawainlynch> But yeah, it would 99% be in extension land
<SahAssar> I'm very much for it. It'd be very useful for us at intendit, but we can ofcourse get by without it if it's a hassle to implement.
<carsonfull> I feel like this would be easier to add on if we were using symfony/security
<gawainlynch> carsonfull: Agreed … but that is slated for v4 of both
<carsonfull> of both?
<gawainlynch> Members & Bolt
<carsonfull> symfony/security or this feature?
<gawainlynch> Symfony … we did talk about it collectively in IRC a while ago, prior to doing weekly meetings
<gawainlynch> It wasn't "agreed" , but there was enough buy-in to bring it up later
<gawainlynch> Originally (as I remember… tired brain though) we were going to look at Bolt v3 … but there was no 2.3 so…
<Bopp> :-)
<SahAssar> So this is basically "not-now", "perhaps-later"
<gawainlynch> SahAssar: Well, the non-Symfony parts can be implemented now
<gawainlynch> *could be
<gawainlynch> I moved a tonne of stuff into services in 3.0 that opens the door for this
<gawainlynch> But just like extension ContentTypes … I wouldn't personally publish code if we didn't all agree
<gawainlynch> OK… moving on to SahAssar's item… How to handle large features from outside contributors
<gawainlynch> Should they need a sponsor in core so that they don't languish or go unmaintained? (for example see the liveeditor)
<gawainlynch> SahAssar: Do you want to add to this?
<gawainlynch> My thinking is this is the right direction and have started under my own steam to encourage people in that direction
<carsonfull> I would say for a limited window yeah
<gawainlynch> ^
<carsonfull> Once the feature is stable, I don't think we need to *hold* them to anything. 
<gawainlynch> carsonfull: Larger *features* … the root concern is literally things like LiveEditor
<SahAssar> gawainlynch: Well, the frustration over templatefields in 3.0-dev and how little the liveeditor has evolved I think shows that we need someone in core engaged in every major feature we add...
<carsonfull> What happened there?
<carsonfull> SahAssar: I don't think that's going to happen
<gawainlynch> carsonfull: Dan's session work is actually a good example
<carsonfull> What has he done?
<gawainlynch> …the other Dan, dantleech_ :)
<Bopp> who's the other Dan? 
<gawainlynch> carsonfull: #5535 
-[BoltIssueBall]/#boltcms- #5535 [open] Change order that options are added in SessionServiceProvider https://github.com/bolt/bolt/pull/5535 
<gawainlynch> ^ and Bopp 
<carsonfull> That's a one liner, how is that a large feature?
<gawainlynch> carsonfull: More that he wants to tackle things in session that are not done yet … and someone seems eager to point him in the right direction ;-)
<Bopp> ah, ok
<gawainlynch> Point being … all of us have *too much* on our plates
<gawainlynch> …and making ourselves bus-factor left-and-right isn't helping
<rossriley> it may be controversial but can we consider dropping the live editor feature?
<gawainlynch> ^ yes!
<SahAssar> rossriley: I'd hope to make it an extension for 4.0
<gawainlynch> (as in my vote too)
<Bopp> rossriley: its already disabled by default
<carsonfull> out of core +1
<phillipp> i am for dropping if its going to be an extension
<gawainlynch> OK… wonderful … but *someone* has to port ti
<gawainlynch> *it
<gawainlynch> …and we're all overloaded :-)
<phillipp> SahAssar: volunteered a few lines above, didnt he?
<carsonfull> No they dont
<carsonfull> Just drop it
<carsonfull> If someone wants it they can move it to an extension
<SahAssar> but that still does not solve the root problem. These dev meetings make us more coherent in these things, but other things come up. config var replacements come to mind.
<gawainlynch> carsonfull: That would be a v4 move if we're not giving options
<carsonfull> Fair
<carsonfull> SahAssar: That has come up in dev meetings
<gawainlynch> Yeah, how long did that languish for… a yar?
<gawainlynch> *year
<SahAssar> carsonfull: yep it has, but I think that if these features had a clear "lead person" in core fixing and upgrading them to new versions/enhancements it might go more smoothly
<carsonfull> Well that points to a different problem of release cycles
<SahAssar> Especially if the original contributor isn't around anymore
<gawainlynch> Sure… but we're all so worn out from 3.0-dev that there isn't much in 3.1-dev yet
<carsonfull> I don't feel very motivated to do anything until 4.0 comes up
<carsonfull> So much BC that needs to be broken in config refactor
<Bopp> Yeah, know the feeling.
<Bopp> It doesn't help that 3.0 is actually pretty f'ing good. 
<Bopp> imho, the _need_ isn't that high to refactor stuff.
<carsonfull> Until you get things like 5535 coming up
<carsonfull> But yeah its a good point. 
<gawainlynch> There is a tonne of work still to be done
<carsonfull> ^ yeah. And having a better base makes it easier for everyone to build on
<gawainlynch> Thing is (PHP side of things) take rossriley, carsonfull & me out of the picture (replaceable sure, but not the point) there is a *huge* bus-factor and it would be good if we could approach things in ways that a) gets more people across code as it changes; b) gets people like the one's mentioned able to spread their knowledge a bit more
<carsonfull> So basically documentation lol
<gawainlynch> …and less guess work for us when we do a major bump and go "how do we port templatefields"
<Bopp> .. and community-building
<gawainlynch> ^
<carsonfull> Is IRC/Slack not enough? I feel like I'm available to answer dev questions
<gawainlynch> carsonfull: Yeah, still waiting on the session docs … not so easy to say it's just that
<carsonfull> Yeah I wasn't saying it was easy. It's very grindy
<SahAssar> It's easy to answer a question. It's hard to write comprehensive docs.
<carsonfull> Exactly
<carsonfull> Esp with all the refactors
<gawainlynch> carsonfull: Yeah, that's part of it … but more so thinking about how we approach our community and encourage it, to help build long-term and capable memebers
<Bopp> .. and it's hard to get people invested.
<carsonfull> So for big features can we ask people to RFC, then we can give pointers and direction there?
<Bopp> that's part of it
<gawainlynch> Yeah, of course
<gawainlynch> …and what Bopp said
<carsonfull> That also makes it public for others to see
<carsonfull> as opposed to chat
<Bopp> ideally we don't want people to write a chunk of good code.
<Bopp> .. but someone who sticks around. 
<SahAssar> carsonfull: The point was more to make sure that someone in core is actually invested in a feature.
<Bopp> like you, me, and the handfull others we have
<carsonfull> But that's just requiring more of the core team. isn't that opposite of the direction we want to be going?
<gawainlynch> Chat is good too … but when the Dan Wolf's of the world come along, it would be good that phillipp could say "Hey, your feature looks awesome … why don't you talk to Carson or Gawain and get them to sponsor you"
<gawainlynch> carsonfull: Short term, sure … but with a goal of building people to take that work *off* you
<SahAssar> carsonfull: The point is to have someone permanent that knows the code and how to build upon it and with it.
<gawainlynch> *building people's skills
<gawainlynch> …and defining it in process
<carsonfull> Ok sure. I think I agree with that
<Bopp> carsonfull: it's an investment, surely.. but it ought to pay off in the long run
<gawainlynch> "This feature is really large, lets see if we can get you a sponsor"
<Bopp> yes, i like that 
<SahAssar> Yeah, we don't want to discourage contribution, but we also want to make sure that we know the implementation if that person might not be as invested as we are.
<gawainlynch> Thing is, that sponsor would get a good look into the code early, be in a good position to "shape" what is merged, have knowledge of what-is-where and hopefully make the new person feel awesome and wanting to takcle something bigger
<gawainlynch> SahAssar: Yes
<carsonfull> +1
<gawainlynch> Along these lines… and last point for tonight
<gawainlynch> Section leads … it would be good if we could start to pass off some low hanging pineapples to people too
<Bopp> i have 1 point to, in a bit.
<Bopp> <too
<phillipp> as I see the point "Tutorials" there on the agenda. i would like to make a few more
<gawainlynch> One (related) idea that phillipp and I were tossing around was the idea of having "featured" extensions … and that could be the role of a new and keen person in the community to give them a sense of ownership over something
<phillipp> gawainlynch: didnt we moved to a "extension of the week" competition?
<SahAssar> phillipp: suggested, not decided :)
<gawainlynch> phillipp: Yeah, better explained than my attempt :-)
<phillipp> https://github.com/bolt/marketplace-site/issues/54
<phillipp> here is the RFC
<gawainlynch> Either way … these sort of things are also "three groups"
<phillipp> actually, i like the "extension of the week" competition more than a featured extension feature
<gawainlynch> We have weekly dev meetings for a team of awesome and highly competent people … but what about the other people that are probably silently bursting at the seams to help in some way … but quickly lost in the depths of Symfony, etc
<Bopp> true
<gawainlynch> OK … there were hands in the air for items… lets get this wrapped … Bopp …
<SahAssar> btw, that seems like a silent yay vote for extension of the week and more community contribution to those parts, right?
<Bopp> ok!
<gawainlynch> SahAssar: Yeah, taken as
<carsonfull> extension of the month
<Bopp> https://github.com/AnimalDesign/bolt-translate/issues/24
<Bopp> Peter asked me for a 3.0.10 release. 
<Bopp> Any objections for me doing that tomorrow? 
<phillipp> carsonfull: a month is too long. that way we dont have much community activity and we have the same extension store homepage for a whole month
<carsonfull> ok
<gawainlynch> Bopp: Yes, objection for tomorrow … (maybe) the queue needs attention and there is a really crappy bug in >3.0.7 that will drop the OS on a server 
<Bopp> gawainlynch: OK, noted
<SahAssar> Bopp: personally, I'd love it if rossriley had the time to help me fix the open issue with repeaters before that... That way the translate extension is compatible with repeaters too when launched.
<rossriley> SahAssar: yes, no problem I’ve got some time over the next week so let me know
<SahAssar> rossriley: awesome :)
<Bopp> cool
<gawainlynch> Yeah, I have a hell-ish 2-3 days too, Bopp … plus if you can show Peter how to pull a 3.0.x@dev, that would get him the code into a working install
* gawainlynch can't do constraints :-/
<Bopp> gawainlynch: will do. 
<Bopp> i'm on an island with him tomorrow.
<Bopp> :-)
<gawainlynch> Bopp: Was that your only point
<gawainlynch> …to raise?
<Bopp> yes
<gawainlynch> Anyone with anything more?
<Bopp> #beer
* [BoltIssueBall] $this->app['bartender']->setDrink('beer')->setTab('Bopp')->serveAll();
<gawainlynch> SahAssar: Honours…
<SahAssar> </meeting> and #rose!
<SahAssar> :)
<gawainlynch> Tack! (and whatever is Swedish for "cheeers")
```