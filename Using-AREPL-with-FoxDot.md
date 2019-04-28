set AREPL.showGlobalVars to False - this offers a big speed improvement when importing FoxDot
and currently if you have it set to True and you try importing FoxDot arepl will silently crash 😬 
^ Will be fixed next release!

Go through [normal foxdot setup](https://github.com/Qirky/FoxDot) (start up supercollider, FoxDot.start...), open arepl, type in `from FoxDot import * #$end`, wait a few seconds for it to load, type in your code, and use control+enter to run it.

<!--Note that AREPL.showGlobalVars setting can be turned off for a big speed improvement when importing FoxDot (showing ALL of the foxdot vars takes a while)-->