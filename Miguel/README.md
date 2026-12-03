# The practical part: a tour, writing rules, hands-on

*Kind: talk materials · Speaker: Miguel Calejo · Length: 38 minutes, then the discussion · Status: revised 1 December 2026 (first draft 10 November), not rehearsed*

Miguel's three topics of the JURIX 2026 tutorial (see `../README.md`):
"A tour of the rule languages, in five families", "Writing rules from
ordinary language", and "Hands-on", then the limitations. Robert Kowalski's
part comes first (`../Bob/LEandLPS.pptx`, 0:00 to 0:30).

The clock is the tutorial's clock. The last 10 minutes are slack, on purpose.

| Time | Part | Slides |
|---|---|---|
| 0:30 | Title, and the QR code of the lab page (the room opens it now) | 1–2 |
| 0:31 | **The tour**: twenty-one systems, one slide per family, then a 3-minute live demo (the LegalRuleML twin in LE2, the Drools fire alarm in LPS2) | 3–12 |
| 0:43 | **Writing rules from ordinary language**: propose, check, decide; a 4-minute live demo with EU 261 Article 7(1) (the French version prepared, not live); the six languages | 13–16 |
| 0:50 | **Hands-on**: two exercises and one optional, 15 minutes; the exercises slide stays on the screen | 17–18 |
| 1:05 | Limitations and open questions; what to take home | 19–20 |
| 1:08 | Discussion, with Robert | — |
| 1:20 | Slack: 10 minutes, not planned | — |

If Robert's part runs late, cut in this order: slide 12 ("What the tour
shows"), slide 16 (the languages), then exercise 3, which is optional
already. Do not cut the hands-on below 12 minutes.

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
| `demos/tour_demo.md` | The script of the tour's demo |
| `demos/writing_demo.md` | The script of the drafting demo, with the English and French texts of Article 7(1) |
| `lab/index.html` | The page for the students: the three exercises, with links that open each example, and the answers. One file, no other files needed |
| `demos/eu261_drafted.le`, `demos/eu261_drafted_fr.le`, `demos/sources/` | The fallbacks of the writing demo (2 December 2026): the English draft of the LE Assistant (Claude Haiku 4.5), rules and scenarios unedited, and the French version, corrected by hand because the model kept the English keywords. Their provenance is in Logical English: each rule is labelled `with provenance` its point of Article 7(1), with a quotation that the verifier checks against the article's text in `sources/`; a fact with trailers says who drafted the program (and, in French, who corrected it); the scenario `provenance` tests it. All tests of both pass, with no warnings |
| `demos/videos/*.mp4` | Silent backup videos, to narrate live, with short subtitles: `demo1_tour` (2:30), `demo2_writing` (2:33), `exercise1_legalruleml`, `exercise2_break_a_rule`, `exercise3_drools` (2:15 each). Made on 2 December 2026 on local servers; the scripts are `jurix_*.cjs` in lpsPlus `docs/sales/videos` |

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
3. **Rehearse both demos**, save `demos/eu261_drafted.le` and
   `demos/eu261_drafted_fr.le`, and take screenshots of each step of the tour
   demo into `demos/shots/` as the fallback.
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
- The example paths of the demos and of the lab page exist in LE2 and LPS2 (1
  December). The LegalRuleML and Drools source files linked from the lab page
  download from GitHub.
- The numbers on the family slides are copied from the Migration Gallery
  (status 24 November 2026); the excerpts from the twins and their `sources/`.
- Not yet checked: the demos, the public links, the timing.
