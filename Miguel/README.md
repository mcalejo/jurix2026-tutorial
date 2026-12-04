# The practical part: a tour, writing rules, hands-on

*Kind: talk materials · Speaker: Miguel Calejo · Length: 38 minutes, then the discussion · Status: revised 3 December 2026 (first draft 10 November), not rehearsed*

Miguel's three topics of the JURIX 2026 tutorial (see `../README.md`):
"A tour of the rule languages, in five families", "Writing rules from
ordinary language", and "Hands-on", then the limitations. Robert Kowalski's
part comes first (`../Bob/LEandLPS.pptx`, 0:00 to 0:30).

The clock is the tutorial's clock. The last 10 minutes are slack, on purpose.

| Time | Part | Slides |
|---|---|---|
| 0:30 | Title, and the QR code of the lab page (the room opens it now) | 1–2 |
| 0:31 | **0 · LE and LPS enhancements**: what the language and the editors added since the basics of Robert's part, and where each is documented (1 minute, not demonstrated) | 3–5 |
| 0:32 | **The tour**: twenty-one systems, one slide each, then a 3-minute live demo (a LegalRuleML document opened and translated in LE2, Daml's IOU contract in LPS2) | 6–31 |
| 0:43 | **Writing rules from ordinary language**: propose, check, decide; a 4-minute live demo with EU 261 Article 7(1) (the French version prepared, not live); the six languages | 32–35 |
| 0:50 | **Hands-on**: two exercises and one optional, 15 minutes; the exercises slide stays on the screen | 36–37 |
| 1:05 | Limitations and next steps; what to take home, with acknowledgements | 38–39 |
| 1:08 | Discussion, with Robert | — |
| 1:20 | Slack: 10 minutes, not planned | — |

The tour now has a slide for each of the twenty-one systems (9–29): at 11
minutes for the tour, that is about 30 seconds a slide, so most of them are
shown, not read. If Robert's part runs late, cut in this order: slide 31 ("What
the tour shows"), slide 35 (the languages), then section 0 (say only
"the Help menus have the rest"), then exercise 3, which is optional
already. Do not cut the hands-on below 12 minutes.

## What changed on 3 December

- **Later on 3 December:**
  - **Section 0** (slides 3–5): the language additions and the editor features that Robert's part does not show, each linked to its documentation.
  - **Source and twin links** on every system slide. *Source ↗* opens where the original comes from. For Drools and OIPA, the original is ours, written after the system's own examples. *Twin ↗* opens the twin. For the four systems whose twins are private, *Related example ↗* opens a public example instead.
  - **Slide 38** is now "Limitations, and what you can do next", with a link to why OIA's *unknown* is read as false. The OIA slide links the same explanation.
  - **The overview (key O)** now goes to the slide you click in Safari too, when the deck is opened from a file.
- **One slide per system** (21), each with the original and its twin in full,
  a link to the system's documentation (it opens in a new window), its
  principles in a sentence or two (point at them for a longer text), its
  best-known applications, and what the twin was checked against. The page
  `docs/user/integrations/systems-map.html` of LogicalEnglish2 maps the 21
  systems and their features; slide 8 links it.
- **The demo and the exercises open the originals**, not the twins: File ▸
  Open… of the LegalRuleML file and of the Daml file, and the translator writes
  the twin on the spot. The published twins are the backup only. The lab page
  serves the two originals (`lab/files/`), and asks the students to sign in
  first (the translators are for signed-in visitors).
- **Exercise 3 is Daml, not Drools.** A Drools rule base has no facts: its
  Java application inserts them, and no translator reads that Java. Opened as
  it is, the fire alarm gave rules and nothing to run. Daml's IOU contract
  carries its test script, which becomes the twin's scenario.

## What changed since the first draft (10 November)

- **Twenty-one systems, not sixteen.** The Migration Gallery
  (`docs/user/integrations/gallery.md` in LogicalEnglish2) now has LOMO (the
  EU institutions' Legal Obligation Metadata Ontology), RUML (rulemaps of
  German law), Excel workbooks and Ponens (policies on the trace of an AI
  agent), and counts DMN on its own. Each joins a family; the five families stay.
- **The translators are open source** (24 November): `migration/` in
  LogicalEnglish2, Deploy as Solidity and the Drools front end in LPS2,
  Apache 2.0. On the hosted editors, opening another system's file is free
  after signing in with Google or GitHub: no workshop account is needed.
- **The numbers** on the family slides are now those of the gallery
  (24 November). Changed: s(CASP) 21 of 21; OpenFisca and PolicyEngine 719 of
  774; DMN written back 422 of 424 (not 424); Oracle Intelligent Advisor 475
  of 476 in the public projects (the private 15 give 953 of 953, in the
  notes); Rune 103,504 fields; Daml 18 of 22 scripts.
- **German** (Logisches Deutsch) is the sixth language: on the languages slide
  and in the lab page.
- **Robert's deck** already shows both editors, with the underground notice,
  and ends with three claims. My part takes up the second (lingua franca: the
  tour) and the third (language models: part 2), and the limitations slide
  names the first (readable without training) as an open question. The
  demos do not explain the editors again.
- **Shorter**: 38 minutes instead of 45. The tour demo is 3 minutes, the
  writing demo 4 (French not live), the slide "Where the model works" is one
  line of the slide before it, the hands-on is 15 minutes with the Drools
  exercise optional (it moved to the end: "Break a rule" is now exercise 2,
  right after the twin it changes). A limitations slide is new.
- The folder `practical/` became `Miguel/`: the lab page address in `qr.tsv`
  and on slide 2 follows.

## Files

| File | What it is |
|---|---|
| `slides.md` | The slides, for Marp (marp.app). The speaker notes, with the clock, are HTML comments |
| `slides.html`, `slides.pdf` | The built slides. Run `./build.sh` after a change |
| `build.sh` | Builds the HTML and the PDF (with the notes as PDF comments); `--pptx` adds a PowerPoint of pictures; `--qr` first makes the QR codes again from `qr.tsv` |
| `qr.tsv` | The address behind each QR code in `images/` |
| `theme/jurix-practical.css` | The look: the theme of our talks and videos (`le-talk.css` of the Ulster talk), without the corner kept free for a remote speaker's camera |
| `images/` | The Logical Contracts logo, and the QR codes |
| `demos/tour_demo.md` | The script of the tour's demo: the two originals opened and translated live |
| `demos/writing_demo.md` | The script of the drafting demo, with the English and French texts of Article 7(1) |
| `lab/index.html`, `lab/files/` | The page for the students: sign in, the three exercises, and the answers; the two originals to download (`ex5-section29new-normal.lrml`, OASIS LegalRuleML specification; `SimpleIou.daml`, Daml SDK template, Apache 2.0, with its licence); a backup link to each published twin |
| `demos/eu261_drafted.le`, `demos/eu261_drafted_fr.le`, `demos/sources/` | The fallbacks of the writing demo (2 December 2026): the English draft of the LE Assistant (Claude Haiku 4.5), rules and scenarios unedited, and the French version, corrected by hand because the model kept the English keywords. Their provenance is in Logical English: each rule is labelled `with provenance` its point of Article 7(1), with a quotation that the verifier checks against the article's text in `sources/`; a fact with trailers says who drafted the program (and, in French, who corrected it); the scenario `provenance` tests it. All tests of both pass, with no warnings |
| `demos/videos/*.mp4` | Silent backup videos, to narrate live, with short subtitles: `demo1_tour`, `demo2_writing`, `exercise1_legalruleml`, `exercise2_break_a_rule`, `exercise3_daml`. `demo1_tour` and the exercises were made again on 3 December 2026, opening the originals; `demo2_writing` is of 2 December. Made on local servers; the scripts are `jurix_*.cjs` in lpsPlus `docs/sales/videos` |

To present: open `slides.html` in a browser, press **F** for full screen and
**P** for the presenter view with the notes. To edit with a live preview: the
"Marp for VS Code" extension, with `theme/jurix-practical.css` in its setting
`markdown.marp.themes`.

## Before the day

1. **Publish the lab page.** The address on slide 2 and in `qr.tsv` is
   `https://mcalejo.github.io/jurix2026-tutorial/Miguel/lab/`. The
   repository is public, but GitHub Pages is not switched on yet (the address
   gives 404 on 1 December). Switch Pages on for the branch that will hold
   `Miguel/lab/index.html`, or change the address in both places. Then run
   `./build.sh --qr`.
2. **The public servers.** Check that le2.logicalcontracts.com and
   lps2.logicalcontracts.com run the versions of late November: the German
   examples (`de/staatsangehoerigkeit`), the LOMO and RUML twins, the
   translators for a signed-in visitor, and the Comics pane of LPS2. Check
   that every link of the lab page opens the right example on the right
   scenario and query.
3. **Rehearse both demos**, signed in, and save `demos/eu261_drafted.le` and
   `demos/eu261_drafted_fr.le`. The fallback of the tour demo is the published
   twins, then the video.
4. **Time the whole part once**, with Robert's part before it: 38 minutes is
   the budget.
5. One number is still double: Oracle Intelligent Advisor, 475 of 476 (the
   gallery: the 2 public projects with tests) against 953 of 953 (the OIA
   guide: the 15 private projects). The slide shows the first and the notes
   the second; ask whether the gallery should say both.

## What was checked

- Exercise 2 ("Break a rule"), again on 1 December 2026 on the local LE2
  checkout: the twin passes all its tests; with the last condition of rule
  `ps1` deleted, 5 tests fail, all in scenario `licensed_trader`, and the
  other 3 scenarios pass.
- 3 December 2026: **every twin on the 21 system slides comes out of today's
  translators**. Each slide's original was opened as File ▸ Open… opens it, on
  local servers of the current code, and every sentence of the slide's twin is
  in the translation (the slides leave sentences out and re-break lines; none
  is written by hand). Each original block is verbatim in its source, but for
  the elisions marked `…`. Where a twin rule uses more of the source than the
  original block shows, the slide now shows it (LegalRuleML: the Override) or
  its notes say so (Blawx: sections 2 and 5; Socotra: the peril's place in the
  product).
- The same day: opening `lab/files/ex5-section29new-normal.lrml` gives the
  published LegalRuleML twin exactly, its scenarios included; opening
  `lab/files/SimpleIou.daml` in LPS2 gives the published Daml twin, but for its
  knowledge base's name. The Daml run and the refused transfer of exercise 3
  were checked on LPS2's API and recorded.
- Not every original translates in a second. Since the speed-ups of 4
  December, the Excel workbook of slide 22 takes about 80 seconds here (it was
  12 to 17 minutes), and DRR's Rune file of slide 25 about 1 minute (it was 6
  to 25). Both editors now say how long a translation should take, before a
  long one, and offer Cancel. Neither file is in the demo or the exercises.
- The numbers on the system slides are copied from the Migration Gallery
  (status 24 November 2026).
- Not yet checked: the demos and the exercises on the public servers, signed
  in (deploy the code of 3 December first), and the timing.
