# Demo of the tour: a twin, live

*Slide "Demo · A twin, live" · 3 minutes, at 0:40 of the tutorial clock · Status: revised 1 December 2026, not yet rehearsed*

The LE2 half is exercise 1 of the hands-on, and the LPS2 half is exercise 3
(the optional one). The room sees each step once, and then does it: go fast.

## Before

- Two browser tabs, already open and logged out (the room has no account):
  - LE2: <https://le2.logicalcontracts.com/editor/index.html?example=migration/legalruleml/ex5_section29new/ex5_section29new&scenario=unlicensed_trader&query=obligations>
  - LPS2: <https://lps2.logicalcontracts.com/ide?example=migration/drools/fire_alarm/fire_alarm.le>
- Zoom the browser to 125 % so the back of the room can read.

## Steps

1. **LE2 tab.** Say: "This is the twin of a LegalRuleML document from the
   specification: section 29 of the Australian National Consumer Credit
   Protection Act. A person must not engage in a credit activity without a
   licence."
2. **File ▸ Show the Original…** The LegalRuleML opens beside the twin.
   Point at `lrml:Prohibition` and then at `is forbidden that` in rule `ps1`.
3. Scenario `unlicensed_trader`, query `obligations`, **Query**. Two answers:
   Alice must pay 200 penalty units and 2000 civil penalty units. Click the
   first answer: the explanation shows rule `reparation_1_1` and the violated
   prohibition.
4. Scenario `licensed_trader`, query `prohibitions`, **Query**. No answer.
   Click **Why not**: the tree stops at "it is not the case that bob holds a
   credit licence".
5. **LPS2 tab.** Say: "Drools' own fire alarm example. Drools changes a
   working memory; the twin changes the world." **Run**. On the
   **Timeline**: fires start at cycle 11, at cycle 12 the sprinklers turn on
   and the alarm goes on, at cycle 22 they turn off.
6. Only if the clock allows (it usually will not): right-click the event
   "an alarm goes on" for the rule that made it happen, or open the new
   **Comics** pane, which tells the same run as a comic strip. Check before
   the day that the public LPS2 has the Comics pane (added 25 November).

## If the network fails

Take the screenshots of each step before the day, into `demos/shots/`
(not made yet), and show them instead.

## Facts checked

- The scenario names, the query names and the expected answers are those of
  `examples/migration/legalruleml/ex5_section29new/ex5_section29new.le` in
  LogicalEnglish2; its tests pass (10 November 2026).
- The cycles of the fire alarm are those of the README of
  `examples/migration/drools/` in LPS2.
- 1 December 2026: both example paths still exist in LE2 and LPS2; the LE2
  twin's tests still pass; LPS2's menu item is still *View ▸ The original
  this was converted from*. Not checked again: the cycles on the public
  server.
- Robert's part already shows both editors (the underground notice in LE2 and
  in LPS2). Do not explain the editors again: only what is new, the twin, the
  original beside it, and its scenarios.
