# Blocker
* [ ] API set + flight check
* [ ] On non-flighted machines, what should we show (ASK SAUNDERS).  E.g., link to how to get Insider Fast?  Blog?...
* [ ] Test WAC & MAC
* [x] Have console act like a true queue (clearing local storage as soon as it reads off).
* [x] Don't use unpkg, use our local package instead
* [ ] Fix platform issue re. initial #GETTING_DATA getting stuck

# High ROI, medium work
* [x] Navigate to dashboard on "run"

# Minor TODOs
* [ ] [Nico to do the UI work] Expose info about LogData.source (source function that caused the console.log)
* [x] Text about Chakra
* [x] Scroll behavior (on both summary and welcome screen)
* [x] Console:  instead of rendering list of comments, render text explaining what it is
* [x] Console - color based on 'info' | 'warn' | 'error'
* [x] CamelCase / namespaces?...


***

# Postponed, or doesn't meet the bar:
* [ ] Samples.  (Maybe need to also do a "lastOpened" fix in parallel with that)
* [ ] Jump to details on clicking on an item (esp. error item) **[NOT EASY, DEFERRING]**
* [ ] Move runner status to front page (?). **[WONT FIX]**
* [ ] console.log of string shows up as quotes

# Can't repro
* [ ] On breaking function heartbeat shouldn't die
* [ ] Heartbeat seems to quit after some time, even though runner still works (?)