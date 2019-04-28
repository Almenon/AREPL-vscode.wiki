set AREPL.showGlobalVars to False - this offers a big speed improvement when importing FoxDot

_currently its set to True and you import FoxDot Arepl will silently crash_ 😬 

_This will be fixed next release!_

---

Go through [normal foxdot setup](https://github.com/Qirky/FoxDot) (start up supercollider, FoxDot.start...), open arepl (see [readme](https://github.com/Almenon/AREPL-vscode)), type in `from FoxDot import * #$end`, wait a few seconds for it to load, type in your code, and use control+enter to run it.

<!--Note that AREPL.showGlobalVars setting can be turned off for a big speed improvement when importing FoxDot (showing ALL of the foxdot vars takes a while)-->