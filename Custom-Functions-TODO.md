# Blocker
* [ ] Re-submit **manifest**  (**SAUNDERS**)
* [ ] ScriptLab.MySnippetName2.GetData() vs SCRIPTLAB.MYSNIPPETNAME2.GETDATA  (**SAUNDERS**)
* [ ] Fix API set and flight check (**FIX MAC! and decide what to do on WAC**)
* [ ] On non-flighted machines, what should we show (ASK SAUNDERS).  E.g., link to how to get Insider Fast?  Blog?...
* [ ] When should this feature go live?  Now or later?
* [x] Have console act like a true queue (clearing local storage as soon as it reads off).
* [x] Don't use unpkg, use our local package instead
* [ ] Fix platform issue re. initial #GETTING_DATA getting stuck (also update NPM package in Yeoman, getting started, etc.)
* [ ] On breaking a function, heartbeat shouldn't die!  Only does when you have 0 scripts alive.

# High ROI, medium work
* [x] Navigate to dashboard on "run"

# Minor TODOs
* [ ] Runner doesn't scroll nicely
* [ ] Expose info about LogData.source (source function that caused the console.log)
* [x] Text about Chakra
* [x] Scroll behavior (on both summary and welcome screen)
* [x] Console:  instead of rendering list of comments, render text explaining what it is
* [x] Console - color based on 'info' | 'warn' | 'error'


***

# Postponed, or doesn't meet the bar:
* [ ] Samples.  (Maybe need to also do a "lastOpened" fix in parallel with that)
* [ ] Jump to details on clicking on an item (esp. error item) **[NOT EASY, DEFERRING]**
* [ ] Move runner status to front page (?). **[WONT FIX]**
* [ ] console.log of string shows up as quotes

# Can't repro
* [ ] Heartbeat seems to quit after some time, even though runner still works (?)