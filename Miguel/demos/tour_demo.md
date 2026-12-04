# Demo of the tour: a twin, written live

*Slide "Demo · A twin, live" · 3 minutes, at 0:40 of the tutorial clock · Status: revised 3 December 2026 (the originals are opened and translated live), not yet rehearsed*

The LE2 half is exercise 1 of the hands-on, and the LPS2 half is exercise 3
(the optional one). The room sees each step once, and then does it: go fast.

Nothing is prepared in Logical English. Each half opens the original program of
the other system, as it is published, and the translator writes the twin on the
spot. The published twins, written by the same translators from the same files,
are the backup only.

## Before

- **Sign in** to the LE editor (Google or GitHub). The translators are free, but
  the hosted editors use them only for a signed-in visitor. One sign-in covers
  both editors.
- The two originals, on the desktop (the same files as on the lab page,
  `lab/files/`):
  - `ex5-section29new-normal.lrml`, the LegalRuleML of section 29;
  - `SimpleIou.daml`, Daml's IOU contract with its test script.
- Two browser tabs, already open:
  - LE2: <https://le2.logicalcontracts.com/editor/index.html>
  - LPS2: <https://lps2.logicalcontracts.com/ide>
- Zoom the browser to 125 % so the back of the room can read.

## Steps

1. **LE2 tab.** Say: "This is a LegalRuleML document from the specification:
   section 29 of the Australian National Consumer Credit Protection Act. A
   person must not engage in a credit activity without a licence. I open it as
   it is." **File ▸ Open…**, `ex5-section29new-normal.lrml`. The twin opens in a
   new tab, with the translator's note: what it translated, and SPINdle's check
   of the scenarios it drafted.
2. **File ▸ Show the Original…** The LegalRuleML opens beside the twin. Point at
   `lrml:Prohibition`, then at `is forbidden that` in rule `ps1`; then at the
   `lrml:Override` near the end, and at the twin's condition "it is not the case
   that the party holds a credit licence", which comes from it.
3. Scenario `unlicensed_trader`, query `obligations`, **Query**. Two answers:
   Alice must pay 200 penalty units and 2000 civil penalty units. Click the
   first answer: the explanation shows rule `reparation_1_1` and the violated
   prohibition.
4. Scenario `licensed_trader`, query `prohibitions`, **Query**. No answer.
   Click **Why not**: the tree stops at "it is not the case that bob holds a
   credit licence".
5. **LPS2 tab.** Say: "Daml, the contract language of the Canton Network: an
   IOU that its owner can transfer, with the test script that Daml's own
   template ships." **File ▸ Open…**, `SimpleIou.daml`. The twin opens:
   the choice `Transfer` with `controller owner` became a constraint, and the
   script `test_iou` became the scenario. **Run**. On the **Timeline**: Dora
   creates the IOU for Alice at cycle 2, Alice transfers it to Bob at cycle 3,
   Bob to Charlie at cycle 4.
6. Only if the clock allows (it usually will not): in the scenario's last line,
   write `alice` for `bob`, and **Run** again. The transfer at cycle 4 is
   refused (a cross on the Timeline): only the owner may transfer the IOU, as in
   Daml. That is exercise 3.

## If the network or the sign-in fails

- Open the published twins instead, and say so: they were written by the same
  translators from the same files.
  - LE2: <https://le2.logicalcontracts.com/editor/index.html?example=migration/legalruleml/ex5_section29new/ex5_section29new&scenario=unlicensed_trader&query=obligations>
  - LPS2: <https://lps2.logicalcontracts.com/ide?example=migration/daml/simple_iou/simple_iou.le>
- If nothing loads: play `videos/demo1_tour.mp4` and narrate it.

## Facts checked

- 3 December 2026, on local servers of the current code: opening
  `ex5-section29new-normal.lrml` gives a twin identical to the published
  `examples/migration/legalruleml/ex5_section29new/ex5_section29new.le` of
  LogicalEnglish2, its scenarios included (the translator drafts them and checks
  them with SPINdle). Opening `SimpleIou.daml` in LPS2 gives the published
  `examples/migration/daml/simple_iou/simple_iou.le`, but for its knowledge
  base's name (`simpleiou`, from the file's name).
- The Daml run: cycles 2, 3 and 4 as in step 5. With `alice` in the last line,
  the transfer at cycle 4 is refused, and `iou2` stays with Bob to the end.
- The public servers must run the code of 3 December or later: the earlier
  LPS2 shows an export's refusal in the status line only, and the earlier LE2
  image cannot open some other systems' files (see the deployment notes of
  LogicalEnglish2, `testing/migration_smoke/README.md`). Neither affects this
  demo, but deploy before the day anyway.
- Robert's part already shows both editors. Do not explain the editors again:
  only what is new, the translation, the original beside it, and its scenarios.
