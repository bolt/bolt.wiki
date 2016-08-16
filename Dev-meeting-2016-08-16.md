Agenda
======

 * 

Actionable Items
================

 * 

Outcomes
========

 * 

Log
===

```
<gawainlynch> ping Bopp carsonfull gawainlynch phillipp rarila rixbeck rossriley SahAssar slick0 
<SahAssar> pong
<carsonfull> o/
<json_borne> https://msdn.microsoft.com/en-us/library/dn433243(v=vs.85).aspx
<json_borne> that stuff?
<phillipp> here, while still laughing about my bad golang jokes :D
<SahAssar> But, a low-battery pong...
<rossriley> hello
<Bopp> pong!!
<json_borne> plong
<gawainlynch> OK … SahAssar anything from issue land you want to throw in while battery is good?
<json_borne> my snair broke
<SahAssar> json_borne: https://developer.mozilla.org/en-US/docs/Web/API/Pointer_events
<SahAssar> gawainlynch: not really... It's going down, but still too high.
<gawainlynch> Other thing for tonight is 3.1.0 … schedule is 22nd and we're looking good … objections?
<phillipp> please dont press the big red button before i arrive in NL :D
<Bopp> I'd like it if evryone did some monkey-testing on 3.1 on a site,
<Bopp> to see if anything pops up. 
<rossriley> gawainlynch: is #5684 ok to go into 3.1 and then revisited for 3.2?
-[BoltIssueBall]/#boltcms- #5684 [open] Improve Hydration Process in Repeaters https://github.com/bolt/bolt/pull/5684 
<Bopp> So far, It's looking good, but a bit more real-world testing wouldn't hurt. 
<gawainlynch> rossriley: Yeah totaly … I just left it hanging for something that I could use to test in master
<SahAssar> I has some issues with extension asset paths in 3.1, but can't verify now... I'll check tomorow
<gawainlynch> SahAssar: That'd be good 
<Bopp> SahAssar: local extensions? 
<SahAssar> nope, proper ones
<Bopp> ah
<SahAssar> but on a multisite setup, so that might be it.
<[BoltGitHubBot]> [bolt] GawainLynch closed pull request #5684: Improve Hydration Process in Repeaters (release/3.1...fix/custom-fields-in-repeaters) https://git.io/v6zC0
<Bopp> Whoop!
<gawainlynch> That would probably break the current code, SahAssar :-)
* gawainlynch just had one of those "what branch did I send that to?" moments :-D
<SahAssar> Works fine for everything except the asset paths/urls...
<gawainlynch> Yeah, it needs addressing … but it is kinda sticky 
<SahAssar> righto, well, I'll bring it up again when I have a writeup with a usecase and a reproducible case.
<gawainlynch> OK … well if nothing else to be raised? … let's go test
<Bopp> yes, test!! :-)
<phillipp> i try to write a newsitem tomorrow to inform our users about our new theme/extension asset recommendations
<Bopp> phillipp: cool! 
<phillipp> i already PRed all themes (except 3) and some extensions
<phillipp> the store homepage is under 5mb on an uncached request, down from 16mb
<phillipp> thats an awesome improvement
<Bopp> yes, pretty much
<SahAssar> Alright, I'm calling it... </meeting>
```