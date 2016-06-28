Agenda
======

* Vision for 3.x, 4.x & 5.x
  * Need for an otherwise churn free (BC breaking) major
    * What qualifies for removal/BC break:
      * Marked as deprecated as at 3.0.0 to be removed in 4.0?
      * Nothing except phputil … and minor library's major version bumps, e.g. slugify v1 to v2
      * Nothing … except phputil
* Policy changes
  * Large features and BC breaking refactors should go under heavier review and discussion
* Testing #5487
* Where can team members time be better used, i.e. 
  * Is there something that people would like to collectively see done by someone (e.g. Gawain, or Bob, or `<insert name here>`). 
  * Possibilities might include:
    * Config
    * Documentation
    * Exception handling
    * Storage
* Google Street Maps requiring API key

Actionable Items
================

* Policy changes written up (Gawain)
* Maps PR (Svante)

Log
===

```
<gawainlynch> ping Bopp (MIA) carsonfull gawainlynch phillipp rarila2 rossriley rixbeck SahAssar slick0 
<slick0> pong
<gawainlynch> (delay due to bolt.cm work)
<rossriley> check
<SahAssar> pong
<gawainlynch> FYI Phil is having trouble still
<gawainlynch> OK… so the people needed are here for first part
<gawainlynch> Vision for 3.x, 4.x & 5.x … suggestion standing is that we have a low churn major this year to hold out the amount of time our users are scrambiling
<gawainlynch> (spelling… hard)
* phillipp (258a297f@gateway/web/cgi-irc/kiwiirc.com/ip.37.138.41.127) has joined #boltcms
<phillipp> now i am in, lol
<gawainlynch> For now… just did what was asked and rebooted
<gawainlynch> Regards vision… how do we all feel about that?
<gawainlynch> +1 from me btw
<slick0> +1
<gawainlynch> BTW… agenda items come from across the team and those that made them feel free to claim them, just running with anon-factor for now :-)
<phillipp> feel about what?
<gawainlynch> Vision for 3.x, 4.x & 5.x … suggestion standing is that we have a low churn major this year to hold out the amount of time our users are scrambling
<rossriley> yes +1 from me
<SahAssar> gawainlynch: As we spoke about in private, I think that the major user-facing points are consistencey of configs and documentation
<SahAssar> *consistency
<gawainlynch> SahAssar: Coming to that :-)
<SahAssar> Ah, gotcha
<gawainlynch> So what that mean wrt to "What qualifies for removal/BC break"
<gawainlynch> My list:
<gawainlynch> Marked as deprecated as at 3.0.0 to be removed in 4.0?
<gawainlynch> Nothing except phputil … and minor library's major version bumps, e.g. slugify v1 to v2
<gawainlynch> Nothing … except phputil
<gawainlynch> </slight humour>
<gawainlynch> Quiet seriously though, were is the feeling of the line to be drawn?
<gawainlynch> *quite 
<rossriley> for me it’s overall impact/surface area of breaking changes
<gawainlynch> rossriley: So if we re-do config (example) then the BC break should be v5 but the new stuff can be any time and update docs accordingly?
<gawainlynch> (while waiting) Policy changes… namely: Large features and BC breaking refactors should go under heavier review and discussion … thoughts/objections?
<rossriley> yes that’s my thinking
<SahAssar> Sounds good to me.
<phillipp> gawainlynch: yeah, sounds good
<gawainlynch> Tonight's fav of mine… and dantleec1 couldn't stay long enough: #5487
-[BoltIssueBall]/#boltcms- #5487 [open] [RFC] Testing https://github.com/bolt/bolt/issues/5487 
<rossriley> I guess unless we decided that it was essential in config to break BC and so agreed that we keep a minimum in all other areas
<rossriley> so the suface area fr upgrading apps was just to rewrite / tweak user’s configs
<gawainlynch> Yeah… I know I was one of the overly-gun-ho for 3.0-dev so shall reel in
<gawainlynch> SahAssar: You raised Google Street Maps requiring API key
<gawainlynch> Where is that at?
<rarila2> gaw; when init. geoocation
<SahAssar> gawainlynch: Either we transition to OSM an nomatim or we require people to set up an API key for bolt, or we include a key that will get exploited on other sites since we can't add the domain for every bolt site.
<rarila2> l
<rarila2> SahAssar: b)
<SahAssar> That's basically our options as I see it, and no 3 is off the table.
<gawainlynch> SahAssar: I am totally against using a standardised key myself… for that reason
<SahAssar> I don't like 2 since it requires that we have included functionality that requires a google account
<SahAssar> So I'm for 1
<gawainlynch> Can we do both?
<phillipp> we should still have the option to use gmaps
<rarila2> SahAssar: 1) needs somehow a map server
<phillipp> as fallback for people who want/need it
<phillipp> but OSM as default
<gawainlynch> phillipp: Yeah, we're on both sides… we use both heavily 
<SahAssar> Yep, but that means maintaing two different apis for maps and geolocation. If it was up to me we'd spin off the geolocation and video field as separate extensions.
<SahAssar> Those are the two requiring remote API's
<phillipp> having them as extensions would be fine for me too
<rarila2> SahAssar: geolocation is already prepared to add another api
<SahAssar> rarila2: Sorry, what do you mean?
<rarila> SahAssar: the foundation is already there to support another api - though of adding osm quite some time ago but using that is not quite as easy
<SahAssar> rarila: Ah, great :)
<rarila> SahAssar: you only would add soem code here: https://github.com/bolt/bolt/blob/release/3.0/app/src/js/widgets/fields/fieldGeolocation.js
<gawainlynch> rarila: But what is your scope to work on this, and SahAssar yours too
<SahAssar> I still feel that we should not include anything in bolt core that requires an external api, especially anything that needs a key.
<rarila> gawainlynch: AFAIK you need some server that holds the map data - don't think that there is a free one to use?!
<gawainlynch> SahAssar: Absolutely… but c.f. the previous conversation about churn
<SahAssar> gawainlynch: Well, I could probably setup a mapping server, but the costs wouldn't be trivial.
<gawainlynch> OSM requires self-hosts mapping servers?
<SahAssar> gawainlynch: for maps, no, but for geocoding you usually will need one IIRC.
<gawainlynch> OK… realitygaps if you're around … you've done a bit with this?
<SahAssar> There are open ones, but I think they are very heavily rate-limited.
<gawainlynch> Yeah, that would also make sense
<phillipp> ok i am more and more in favor of external extensions for such fields
<gawainlynch> phillipp: Agreed… but we have to handle BC
<phillipp> ah, sure
<gawainlynch> One of the main things (I think) we didn't handle well (and I am a lot to blame) in 3.0 is the size of churn
<phillipp> when is the earliest possible version to remove the fields from core?
<gawainlynch> phillipp: 4.0 but the suggestion is to keep it minimal 
<SahAssar> gawainlynch: I don't think there is any way to handle BC except to have users generate their own keys. OSM and google maps will generate different addresses and so on, so the only way to have results be consistent is to keep google maps.
<gawainlynch> rossriley: While you're quietly ninjaing… opinions on #5487?
-[BoltIssueBall]/#boltcms- #5487 [open] [RFC] Testing https://github.com/bolt/bolt/issues/5487 
<phillipp> hmm
<gawainlynch> SahAssar: Yeah, and a key seems the lowest cost (short term)
<SahAssar> gawainlynch: yep, it's literally a one line twig change in 2.2 at least (haven't looked at 3.0 yet).
<gawainlynch> Guessing it should be the same in 3.0 
<gawainlynch> SahAssar: Given you have "done it", would you be interested in PRing something? RFC probably too heavy handed a start for this
<rossriley> gawainlynch: I’ll have a look over prophecy, not seen it before 
<SahAssar> gawainlynch: sure :)
<gawainlynch> rossriley: Yeah, I have only looked at it briefly too … but it really does make a firmer separation
<gawainlynch> …and simpler test code
<gawainlynch> SahAssar: +1
<gawainlynch> If nobody minds, I am going to bump the last item until next week
<gawainlynch> …and move the remaining discussion to then too
<SahAssar> Sure, WFM.
<gawainlynch> Who want the honours?
<SahAssar> </meeting>
```