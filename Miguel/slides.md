---
marp: true
theme: jurix-practical
paginate: true
html: true
size: 16:9
title: The practical part — a tour, writing rules, hands-on
author: Miguel Calejo, AINexus and Logical Contracts
footer: 'Logical English as a Lingua Franca · JURIX 2026 tutorial · Toulouse, 8 December 2026'
---

<!-- _class: title -->
<!-- _paginate: false -->
<!-- _footer: '' -->

<img class="logo" src="images/lc-logo.png" alt="Logical Contracts">

<script>
/* The overview (key O) tells this page which slide was clicked through the browser's local storage.
   Safari does not pass that message between two pages opened from files on the disk, so the
   thumbnail also sends the slide number directly, and this page goes to it. */
(function () {
  var view = new URLSearchParams(location.search).get('view');
  if (view === 'overview') {
    document.addEventListener('click', function (ev) {
      var svg = ev.target.closest && ev.target.closest('svg[data-marpit-svg]');
      if (!svg) return;
      var i = Array.prototype.indexOf.call(document.querySelectorAll('svg[data-marpit-svg]'), svg);
      if (i >= 0) window.parent.postMessage({ jurixSlide: i + 1 }, '*');
    }, true);
  } else if (!view) {
    window.addEventListener('message', function (ev) {
      var n = ev.data && ev.data.jurixSlide;
      if (typeof n === 'number' && location.hash !== '#' + n) location.hash = '#' + n;
    });
  }
})();
</script>

<script>
/* The floating navigation panel (Marp's on-screen controller) can be dragged by its dark
   background, out of the way of what a slide shows. A double click puts it back. The position is
   kept only while the page is open. */
(function () {
  if (new URLSearchParams(location.search).get('view')) return;
  function setup() {
    var osc = document.querySelector('.bespoke-marp-parent > .bespoke-marp-osc');
    if (!osc) return setTimeout(setup, 200);
    osc.style.cursor = 'move';
    osc.title = 'Drag to move; double click to put back';
    var drag = null;
    osc.addEventListener('pointerdown', function (ev) {
      if (ev.button !== 0 || ev.target.closest('button')) return;
      var r = osc.getBoundingClientRect(), p = osc.offsetParent.getBoundingClientRect();
      drag = { dx: ev.clientX - r.left, dy: ev.clientY - r.top, p: p, w: r.width, h: r.height };
      osc.setPointerCapture(ev.pointerId);
      ev.preventDefault(); ev.stopPropagation();
    });
    osc.addEventListener('pointermove', function (ev) {
      if (!drag) return;
      var x = Math.max(0, Math.min(ev.clientX - drag.dx - drag.p.left, drag.p.width - drag.w));
      var y = Math.max(0, Math.min(ev.clientY - drag.dy - drag.p.top, drag.p.height - drag.h));
      osc.style.left = x + 'px'; osc.style.top = y + 'px';
      osc.style.bottom = 'auto'; osc.style.transform = 'none';
      ev.stopPropagation();
    });
    var end = function (ev) { if (drag) { drag = null; ev.stopPropagation(); } };
    osc.addEventListener('pointerup', end);
    osc.addEventListener('pointercancel', end);
    osc.addEventListener('dblclick', function (ev) {
      if (ev.target.closest('button')) return;
      osc.style.left = osc.style.top = osc.style.bottom = osc.style.transform = '';
    });
  }
  if (document.readyState === 'loading') document.addEventListener('DOMContentLoaded', setup);
  else setup();
})();
</script>

# Twenty-one rule systems, one readable language
## A tour, writing rules from ordinary language, and hands-on

Miguel Calejo · AINexus and Logical Contracts
JURIX 2026 tutorial · Toulouse · 8 December 2026

<!--
The clock is the tutorial's clock: Robert's part is 0:00 to 0:30. Mine is 38 minutes:
- 0:30 Title and the lab page (1 minute).
- 0:31 Section 0, LE and LPS enhancements (1 minute, two slides, no demonstration).
- 0:32 The tour of twenty-one systems (11 minutes, with a 3-minute live demo).
- 0:43 Writing rules from ordinary language (7 minutes, a 4-minute live demo).
- 0:50 Hands-on (15 minutes). Robert and I walk around the room.
- 1:05 Limitations, and what to take home (3 minutes).
- 1:08 Discussion, until 1:20. 1:20 to 1:30 is slack: do not plan anything for it.
If Robert runs late, cut in this order: the "What the tour shows" slide, the languages slide, section 0 (say only "the Help menus have the rest"), then exercise 3 of the hands-on (it is optional already). Never cut the hands-on below 12 minutes.
Robert's last slide made three claims. The third one, "LLMs can help to write LE", is part 2 of this talk. The second, "LE as a lingua franca", is the tour.
Ask the room to open the lab page now: the QR code is on the next slide, and the page loads while the tour runs.
-->

---

# Open this now, for later

<div class="cols wide-left">
<div>

The lab page has the exercises, the links, and the answers.

- A laptop with a web browser is enough
- Nothing to install, no account needed
- No laptop? Work with your neighbour

<span class="small">The page: <code>mcalejo.github.io/jurix2026-tutorial/Miguel/lab/</code></span>

</div>
<div class="center">

<img class="qr" src="images/qr-lab.svg" alt="QR code of the lab page">
<div class="qr-caption">the lab page</div>

</div>
</div>

<!--
Time: 0:30. The address assumes GitHub Pages on the tutorial repository (see README.md, "Before the day"). If the address changes: change it here and in qr.tsv, then ./build.sh --qr.
-->

---

<!-- _class: divider -->

# 0 · Other LE and LPS features

Not covered so far: language, IDE

<!--
Time: 0:31. Two slides, one minute in all: say what exists and where it is documented, do not demonstrate. Robert showed the core: rules as beliefs, negation as failure, variables with "a" and "the", and the three kinds of goals of LPS.
-->

---

# The language 

<div class="dense">

| Feature | What | Example |
|---|---|---|
| **Provenance** | Each rule names the text it comes from; explanations quote it | `rule ps1 with provenance the Act at section 29:` |
| **Included resources** | A program uses other programs, shipped libraries (dates and periods, rounding, lists, text), Prolog files, and scenarios kept elsewhere | `the knowledge base tax includes these resources: lib/temporal.` |
| **Scenarios as tests** | A scenario states facts; its expected answers make it a test that runs on every change | `q expects answers ["…"].` |
| **Regulatory constructs** | Library with obligations, prohibitions and permissions; `otherwise` cascades; decision tables | `a party is obliged that …` |
| **Constants and functions** | Names for fixed values; templates for functional notation | `the constants are:` · `the functions are:` |
| **Five more languages** | Portuguese, Spanish, French, Italian and German | `la langue cible est : prolog.` |

</div>

<div class="maplink">All of it: <a href="https://le2.logicalcontracts.com/docs/user/reference/language" target="_blank" rel="noopener">the Logical English syntax summary ↗</a> · <a href="https://lps2.logicalcontracts.com/docs/user/reference/le-for-lps" target="_blank" rel="noopener">Logical English for LPS ↗</a></div>

<!--
Only six, out of many: the reference has the rest (aggregates, dates, memorable templates, case searches, views, …).
Provenance is what the tour relies on: every twin's rule says where in the source it comes from.
The shipped libraries: temporal (dates and periods), rounding, lists, text, maths, deontic; language reference §14.
-->

---

<!-- _class: compact -->

# The IDE

<div class="cols">
<div>

### Logical English editor (LE2)

- **Explanations** of every answer, and **Why not** for a query with no answer
- **What if**: scenario variations, and **Flip**: the smallest change that changes the answer
- **Case searches**: every case the rules allow, not only the scenarios
- **Radial Tree** of a query, and the **Proof Game**, a proof built by the user
- **Assistants** (a language model): from a text to LE; write facts in English
- **Test report**, readable documents, and **File ▸ Open** of 21 other systems

</div>
<div>

### LPS editor (LPS2)

- **Timeline** of events, actions and fluents, and an **animation** of the world
- **Asking why** an action happened, or was refused
- **Legal view**: who may do what, and when
- **Deploy as Solidity**: a contract to an Ethereum ledger

### Documentation

<a href="https://le2.logicalcontracts.com/docs/user/guide/editor" target="_blank" rel="noopener">How to use the LE2 editor ↗</a> · <a href="https://le2.logicalcontracts.com/docs/user/tutorials/querying-a-program" target="_blank" rel="noopener">Querying a program ↗</a> · <a href="https://le2.logicalcontracts.com/docs/user/guide/proof-game" target="_blank" rel="noopener">The Proof Game ↗</a> · <a href="https://le2.logicalcontracts.com/docs/user/guide/assistants" target="_blank" rel="noopener">The assistants ↗</a> · <a href="https://lps2.logicalcontracts.com/docs/user/guide/ide" target="_blank" rel="noopener">Using the LPS2 editor ↗</a>

</div>
</div>

<!--
The exercises use only a few of these: the test report (exercise 2) and the timeline (exercise 3). The rest is for later: every one is in the Help menu of each editor.
-->

---

<!-- _class: divider -->

# 1 · A tour of twenty-one rule systems, in five families

For each system: a real program fragment and its Logical English twin

<!--
Time: 0:32. This part ends at 0:43.
The proposal said sixteen. Since then, five more: LOMO (EU law), RUML (German rulemaps), Excel workbooks, Ponens (policies for AI agents), and DMN counted on its own.
The pace is fast on purpose. The slides stay online, and the Migration Gallery has every number: nobody must read every line now.
-->

---

<!-- _class: compact -->

# Briefing for our speedy tour

<div class="big">

A **twin** is the translation of a program of another system into Logical English (LE), or into LE for LPS, when the program deals with state changes over time.

</div>

- A **translator** writes each twin: it is a deterministic program, NOT a language model. The same original input gives the same LE/LPS twin
- What it cannot translate goes to the twin as a **TODO** comment, with the source text
- The twin carries **scenarios**, plus queries and their expected answers from the **source system's own engine**. Scenarios are sets of facts; a query with its expected answers is a test
- **File ▸ Show the Original…** shows the source from where our twin was translated
- **IMPORTANT**: we have yet no formal proofs of equivalence (twin = translation(original)...)...BUT we have test suite compliance on all.
- **ANNOUNCEMENT:** all LE and LE for LPS translators are now **open source** (Apache 2.0), since November

<!--
The key word is "checked". We do not claim that a twin is right because it reads well. We claim that it gives the same answers as the source system, on the cases we could run, and we say how many.
A twin and its ledger: the ledger lists what was translated, what was not, and why.
Open source: the folder migration/ of LogicalEnglish2 (and Deploy as Solidity, the Drools front end in LPS2). On the hosted editors, File ▸ Open of another system's file is free after signing in with Google or GitHub.
-->

---

# Five families, twenty-one systems

<div class="dense">

| Family | Systems | Twin will be translated from: |
|---|---|---|
| **Legal and academic formalisms** | LegalRuleML · s(CASP) and Prolog · Blawx · Epilog · L4 · LOMO | LE (L4 contracts, Epilog games: LPS) |
| **Rules as Code** for statutes, taxes, benefits | Axiom RuleSpec · PolicyEngine and OpenFisca · Catala · RUML | LE |
| **Decision management** | Drools · DMN · Oracle Intelligent Advisor · Excel workbooks | LPS, LE |
| **Industry configurations, finance, compliance** | Socotra · Oracle Insurance Policy Administration · Rune (Digital Regulatory Reporting) · Ponens | LE, LPS |
| **Ledgers and contracts** | Solidity · Daml · Bitcoin Miniscript | LPS, LE |

</div>

<div class="maplink">All these languages, as well as LE and LE for LPS, share some concepts... Map of the 21 systems: <a href="https://le2.logicalcontracts.com/docs/user/integrations/systems-map.html" target="_blank" rel="noopener">le2.logicalcontracts.com/docs/user/integrations/systems-map.html ↗</a></div>

<!--
Twenty-one, counting PolicyEngine and OpenFisca as one, and s(CASP) and Prolog as one: the rows of the Migration Gallery (le2.logicalcontracts.com, Help ▸ the Migration Gallery; docs/user/integrations/gallery.md).
Public twins (the source licence allows it): LegalRuleML, s(CASP), Blawx, Epilog, L4, LOMO, RuleSpec, Catala, RUML, Drools, DMN, OIPA, one Excel workbook, Ponens, Solidity, Daml, Miniscript. Private (the licence of the source does not allow a changed copy): OpenFisca and PolicyEngine (AGPL), Oracle Intelligent Advisor projects, Socotra, Rune/DRR, six Excel workbooks. I show the private ones on slides only.
-->

---

<!-- _class: sys tight -->

# LegalRuleML <a class="doc" href="https://le2.logicalcontracts.com/docs/user/integrations/legalruleml" target="_blank" rel="noopener">Documentation ↗</a> <a class="doc src" href="https://docs.oasis-open.org/legalruleml/legalruleml-core-spec/v1.0/os/examples/normalized/ex5-section29new-normal.lrml" target="_blank" rel="noopener" title="Where the original comes from">Source ↗</a> <a class="doc src" href="https://le2.logicalcontracts.com/editor/index.html?example=migration/legalruleml/ex5_section29new/ex5_section29new" target="_blank" rel="noopener" title="Open the twin in the editor: ex5_section29new">Twin ↗</a> <a class="doc src" href="https://www.youtube.com/watch?v=oPdimQmfE4M" target="_blank" rel="noopener" title="The video about this system, on YouTube">Video ↗</a>

<div class="sub"><span class="fam">1 of 21 · Legal and academic formalisms</span> section 29 of an Australian credit act</div>

<div class="principle">An OASIS standard in XML for legal norms: rules that are strict or defeasible, with obligations, permissions and prohibitions, overrides and reparations, each tied to its source. <span class="hint">more…</span><div class="more">A LegalRuleML document wraps RuleML rules in legal statements. A defeasible rule holds unless a stronger rule overrides it (<i>lrml:Override</i>). A deontic conclusion (obligation, permission, prohibition) can be violated, and a reparation says what follows then, for example a penalty. Each statement can carry its legal source, its authority, its jurisdiction and alternative interpretations. LegalRuleML is a format, not an engine: defeasible reasoners such as SPINdle run it.</div></div>

<div class="cols twin">
<div>

### The original · statement ps1, and the Override that makes rule 2 (ps2) an exception to it

```xml
<lrml:PrescriptiveStatement key="ps1"><lrml:hasTemplate>
<ruleml:Rule key=":rule1" closure="universal">
 <lrml:hasStrength><lrml:DefeasibleStrength key="str1"
  iri="http://example.org/defeasible/vocab#defeasible1"/>
 </lrml:hasStrength>
 <ruleml:if><ruleml:Atom>
  <ruleml:op><ruleml:Rel iri=":person"/></ruleml:op>
 <ruleml:arg index="1"><ruleml:Var>X</ruleml:Var></ruleml:arg>
 </ruleml:Atom></ruleml:if>
 <ruleml:then><lrml:SuborderList><ruleml:formula index="1">
  <lrml:Prohibition><ruleml:formula><ruleml:Atom>
  <ruleml:op><ruleml:Rel iri=":engageCreditActivity"/>
  </ruleml:op>
 <ruleml:arg index="1"><ruleml:Var>X</ruleml:Var></ruleml:arg>
  </ruleml:Atom></ruleml:formula></lrml:Prohibition>
 </ruleml:formula></lrml:SuborderList></ruleml:then>
</ruleml:Rule>
</lrml:hasTemplate></lrml:PrescriptiveStatement>
<!-- rule2 A person can engage in a credit activity
     if the person hold a licence -->
<lrml:Override over="#ps2" under="#ps1"/>
```

</div>
<div>

### The twin, in Logical English

```
rule ps1:
a party is forbidden that the party engages in
        a credit activity if
    the party is a person
    and it is not the case that
        the party holds a credit licence.

rule ps2:
a party is permitted that the party engages in
        a credit activity if
    the party holds a credit licence.
```

</div>
</div>

<div class="apps"><b>Best known for</b> The DAPRECO knowledge base: the GDPR in LegalRuleML (University of Luxembourg); the examples of the OASIS specification, such as this one.</div>

<div class="checked">

**Checked against** **SPINdle**, the defeasible logic reasoner that tested the standard, on a theory written from each example: **68 of 68** answers in 7 examples · **both ways**

</div>

<!--
The condition "without a credit licence" is not in ps1: it comes from the Override of ps1 by ps2 (the permission of a licensee), elsewhere in the document. Deontic templates come from the library deontic.le: "violated", "in breach", reparations. The reparation chain is LegalRuleML's SuborderList. This twin is the one of the hands-on.
-->

---

<!-- _class: sys -->

# s(CASP) and Prolog <a class="doc" href="https://le2.logicalcontracts.com/docs/user/integrations/scasp" target="_blank" rel="noopener">Documentation ↗</a> <a class="doc src" href="https://github.com/SWI-Prolog/sCASP/blob/master/test/all_programs/birds.pl" target="_blank" rel="noopener" title="Where the original comes from">Source ↗</a> <a class="doc src" href="https://le2.logicalcontracts.com/editor/index.html?example=migration/scasp/birds/birds" target="_blank" rel="noopener" title="Open the twin in the editor: birds">Twin ↗</a> <a class="doc src" href="https://www.youtube.com/watch?v=BI6TJf6TVHk" target="_blank" rel="noopener" title="The video about this system, on YouTube">Video ↗</a>

<div class="sub"><span class="fam">2 of 21 · Legal and academic formalisms</span> birds that fly, and birds that do not</div>

<div class="principle">Answer Set Programming, run top-down from the query: negation, constraints and assumptions are allowed, and every answer comes with its justification. <span class="hint">more…</span><div class="more">s(CASP) runs normal logic programs with constraints under the stable model semantics, but goal-directed, as Prolog does, so it needs no grounding. Negation as failure and classical negation exist side by side. It can assume facts (abduction), reason about what is not known, and give each answer a justification tree in readable text. Its programs look like Prolog.</div></div>

<div class="cols twin">
<div>

### The original · an example of s(CASP)

```prolog
#pred flies(X) :: '@(X) can fly'.
% birds can fly if they are not abnormal
flies(X) :- bird(X), not ab(X).

#pred -flies(X) :: '@(X) can not fly'.
% explicit closed world assumptions
-flies(X) :- ab(X).
-flies(X) :- -bird(X).
```

</div>
<div>

### The twin, in Logical English

```
    *a thing* can fly; opposite: *a thing* can not fly.

a thing can fly if
    the thing is a bird
    and it is not the case that the thing is an ab.

a thing can not fly if
    the thing is an ab.

a thing can not fly if
    the thing is not a bird.
```

</div>
</div>

<div class="apps"><b>Best known for</b> The reasoner inside Blawx; advisors for clinical guidelines, such as heart-failure management (University of Texas at Dallas).</div>

<div class="checked">

**Checked against** **s(CASP)** itself: **21 of 21** answers, 2 more waiting · **both ways**: 93 LE examples written as s(CASP) and read again, 87 give the same program

</div>

<!--
Two negations: "not ab(X)" is negation as failure; "-flies" is classical (strong) negation, which LE writes with the "opposite" of a template. s(CASP) also gives constructive negation and abduction: Robert's conditional answers.
-->

---

<!-- _class: sys -->

# Blawx <a class="doc" href="https://le2.logicalcontracts.com/docs/user/integrations/blawx" target="_blank" rel="noopener">Documentation ↗</a> <a class="doc src" href="https://github.com/Lexpedite/blawx/blob/3de892f67854292b304c9a55c5e2cd2058d3d418/blawx/static/blawx/examples/bird.yaml" target="_blank" rel="noopener" title="Where the original comes from">Source ↗</a> <a class="doc src" href="https://le2.logicalcontracts.com/editor/index.html?example=migration/blawx/bird/bird" target="_blank" rel="noopener" title="Open the twin in the editor: bird">Twin ↗</a> <a class="doc src" href="https://www.youtube.com/watch?v=_CdWVsLthhk" target="_blank" rel="noopener" title="The video about this system, on YouTube">Video ↗</a>

<div class="sub"><span class="fam">3 of 21 · Legal and academic formalisms</span> the New Bird Act: sections that defeat each other</div>

<div class="principle">Rules as code in a web browser: paste the legislation, then encode each section with drag-and-drop blocks; s(CASP) answers questions and explains them section by section. <span class="hint">more…</span><div class="more">Blawx keeps the text of the law beside its encoding. Its blocks declare an ontology (categories, attributes, relationships), rules and exceptions, where one rule overrides another. Tests are scenarios with questions; each answer comes with an explanation that cites the sections it used. Blawx is open source, by Jason Morris (Lexpedite).</div></div>

<div class="cols twin" style="grid-template-columns: minmax(0,11fr) minmax(0,10fr)">
<div>

### The original · the s(CASP) that Blawx v1 stores for section 3 ("Despite 2, penguins do not fly, subject to 4")

```prolog
blawx_defeated(sec_2_section,flies,A) :-
    holds(sec_3_section,-flies,A).

blawx_defeated(sec_3_section,-flies,A) :-
    holds(sec_4_section,flies,A).

…

according_to(sec_3_section,-flies,A) :- penguin(A).

% BLAWX CHECK DUPLICATES
holds(sec_3_section,-flies,A) :-
    according_to(sec_3_section,-flies,A),
    not blawx_defeated(sec_3_section,-flies,A).

% BLAWX CHECK DUPLICATES
  -flies(A) :- holds(sec_3_section,-flies,A).
```

</div>
<div>

### The twin, in Logical English

```
rule section_3 with provenance the New Bird Act at section 3:
a thing cannot fly under section_3 if
    the thing is a penguin
    and it is not the case that
        the thing can fly under section_4
    and it is not the case that
        the thing can fly under section_5.

% What section 3 concludes holds.
rule section_3_conclusion with provenance
        the New Bird Act at section 3:
a thing cannot fly if
    the thing cannot fly under section_3.

rule section_2 with provenance the New Bird Act at section 2:
a thing can fly if
    the thing is a bird
    and it is not the case that
        the thing cannot fly under section_3.
```

</div>
</div>

<div class="apps"><b>Best known for</b> Rules-as-code experiments in the Canadian federal government, such as an encoding of parts of the Old Age Security Act.</div>

<div class="checked">

**Checked against** the reasoner of **Blawx v1** (its s(CASP) program, run with the s(CASP) library of SWI-Prolog): **163 of 163** answers in 15 projects

</div>

<!--
A Blawx author draws blocks; the project file keeps the s(CASP) that Blawx generates for each section, and the translator reads that. The "…" stands for 11 generated declaration lines. Defeat between sections becomes a guard in the defeated rule (section_2). The twin also uses two other sections of the project: the guard "the thing can fly under section_5" comes from section 5's encoding (blawx_defeated(sec_3_section,-flies,A) :- holds(sec_5_section,flies,A)), and section_2's "the thing is a bird" from section 2's (according_to(sec_2_section,flies,A) :- bird(A)).
-->

---

<!-- _class: sys -->

# Epilog <a class="doc" href="https://le2.logicalcontracts.com/docs/user/integrations/epilog" target="_blank" rel="noopener">Documentation ↗</a> <a class="doc src" href="http://epilog.stanford.edu/homepage/game.php?game=tictactoe" target="_blank" rel="noopener" title="Where the original comes from">Source ↗</a> <a class="doc src" href="https://lps2.logicalcontracts.com/ide?example=migration/epilog/tictactoe/tictactoe.le" target="_blank" rel="noopener" title="Open the twin in the editor: tictactoe">Twin ↗</a> <a class="doc src" href="https://www.youtube.com/watch?v=hqGWqiyA4So" target="_blank" rel="noopener" title="The video about this system, on YouTube">Video ↗</a>

<div class="sub"><span class="fam">4 of 21 · Legal and academic formalisms</span> a move of tic-tac-toe, as causal laws</div>

<div class="principle">Dynamic Logic Programming from Stanford: the data, the view rules that define relations from it, and the operation rules that say how actions change it are kept apart. <span class="hint">more…</span><div class="more">An Epilog program has a dataset of facts, view definitions (rules with no side effects) and operation definitions (<i>==></i>) that turn an action into additions and deletions of facts. This fits anything whose state changes over time: games, workflows, the legal state of a case. EpilogJS runs Epilog in a browser.</div></div>

<div class="cols twin" style="grid-template-columns: minmax(0,9fr) minmax(0,11fr)">
<div>

### The original · an operation of the Epilog Games page

```
mark(M,N) :: control(R)  ==> cell(M,N,R) & ~cell(M,N,b)
mark(M,N) :: control(x) ==> ~control(x) & control(o)
mark(M,N) :: control(o) ==> ~control(o) & control(x)
```

</div>
<div>

### The twin, in Logical English for LPS

```
when the move mark with an index and a second index is made
    and a role is a control
then the index cell the second index with the role
    and it is not the case that
        the index cell the second index with b.

when the move mark with an index and a second index is made
    and x is a control
then o is a control
    and it is not the case that x is a control.

when the move mark with an index and a second index is made
    and o is a control
then x is a control
    and it is not the case that o is a control.
```

</div>
</div>

<div class="apps"><b>Best known for</b> Stanford's course on Logic Programming; game descriptions in the style of General Game Playing, such as this tic-tac-toe.</div>

<div class="checked">

**Checked against** **EpilogJS**: **21 of 21** query answers in 6 rulesets; **71 of 75** games and 2 programs with operations end in the state of EpilogJS

</div>

<!--
Epilog, from Stanford CodeX, keeps facts, rules that derive facts, and operations that change the facts apart. Rulesets become LE; operations become causal laws of LE for LPS, run in LPS2.
-->

---

<!-- _class: sys -->

# L4 <a class="doc" href="https://le2.logicalcontracts.com/docs/user/integrations/l4" target="_blank" rel="noopener">Documentation ↗</a> <a class="doc src" href="https://github.com/smucclaw/l4-ide/blob/5e082cf1ecd9876969293edd8afff0f6577aa56e/doc/courses/foundation/eligibility-rule.l4" target="_blank" rel="noopener" title="Where the original comes from">Source ↗</a> <a class="doc src" href="https://le2.logicalcontracts.com/editor/index.html?example=migration/l4/eligibility_rule/eligibility_rule" target="_blank" rel="noopener" title="Open the twin in the editor: eligibility_rule">Twin ↗</a> <a class="doc src" href="https://www.youtube.com/watch?v=Rb0rHYy1Ys8" target="_blank" rel="noopener" title="The video about this system, on YouTube">Video ↗</a>

<div class="sub"><span class="fam">5 of 21 · Legal and academic formalisms</span> an eligibility rule, from the first tutorial of L4</div>

<div class="principle">Laws and contracts as programs: typed decision rules, and contracts in which parties MUST, MAY or SHANT act before a deadline, with what follows if they do or do not. <span class="hint">more…</span><div class="more">L4 has two halves. The constitutive half is typed records and decision functions. The regulative half says that a party MUST, MAY or SHANT do an action WITHIN a deadline, HENCE what follows, LEST what follows a breach. Its tools explain, test and model-check contracts, and serve rules as web services. L4 comes from the Centre for Computational Law of Singapore Management University; the company Legalese develops it.</div></div>

<div class="cols twin">
<div>

### The original · three rules of "Module 0: Introduction to L4"

```
GIVEN applicant IS A Applicant
GIVETH A BOOLEAN
DECIDE `the applicant is eligible` IF
  `the applicant is at least 18 years old` applicant
  AND `the applicant has shown valid identification` applicant

GIVEN applicant IS A Applicant
GIVETH A BOOLEAN
`the applicant is at least 18 years old` MEANS
    applicant's `the applicant's age` >= 18

GIVEN applicant IS A Applicant
GIVETH A BOOLEAN
`the applicant has shown valid identification` MEANS
    applicant's `the applicant has valid ID` EQUALS TRUE
```

</div>
<div>

### The twin, in Logical English

```
an applicant is eligible if
    the applicant is at least 18 years old
    and the applicant has shown valid identification.

an applicant is at least 18 years old if
    the age of the applicant >= 18.

an applicant has shown valid identification if
    the applicant has valid ID.
```

</div>
</div>

<div class="apps"><b>Best known for</b> The research programme in computational law of Singapore Management University; rules-as-code pilots of Legalese.</div>

<div class="checked">

**Checked against** the evaluator of **L4** (April 2026): **621 of 621** rule answers; contracts in LE for LPS: **87 of 95** runs end where L4 ends

</div>

<!--
L4, from Singapore Management University (Legalese), is typed and functional. Rules become LE; contracts (MUST, MAY, SHANT, HENCE, LEST) become LE for LPS. The contract twins are too long for a slide.
-->

---

<!-- _class: sys -->

# LOMO <a class="doc" href="https://le2.logicalcontracts.com/docs/user/integrations/lomo" target="_blank" rel="noopener">Documentation ↗</a> <a class="doc src" href="https://code.europa.eu/drpm/lomo/-/blob/cfe522d164a6b6a345269bb1e25624f9ccbc6967/data/other/financial-reporting-dir_2013_34-lomo-manual.ttl" target="_blank" rel="noopener" title="Where the original comes from">Source ↗</a> <a class="doc src" href="https://le2.logicalcontracts.com/editor/index.html?example=migration/lomo/other/financial_reporting_dir_2013_34_lomo_manual&amp;query=obligations" target="_blank" rel="noopener" title="Open the twin in the editor: financial_reporting_dir_2013_34_lomo_manual">Twin ↗</a> <a class="doc src" href="https://youtu.be/7vOGJLsDIlQ" target="_blank" rel="noopener" title="The video about this system, on YouTube">Video ↗</a>

<div class="sub"><span class="fam">6 of 21 · Legal and academic formalisms</span> who must transpose the EU Accounting Directive, and by when</div>

<div class="principle">An ontology of the European institutions that describes, in RDF, the obligations, permissions and prohibitions of a legal text: who bears them, about what, from which provision. <span class="hint">more…</span><div class="more">LOMO does not run rules. A description names each norm, its kind (obligation, permission, prohibition, right), who must act, the action and its object, its conditions in words, and the provision it comes from (an ELI address). It uses the W3C standards OWL, SKOS and SHACL, so that registers of obligations can be linked across the EU.</div></div>

<div class="cols twin" style="grid-template-columns: minmax(0,1fr) minmax(0,1fr)">
<div>

### The original · the description of Article 53 of Directive 2013/34/EU, in RDF (Turtle)

```turtle
:Norm_TranspositionObligation rdf:type
    lomo:ImplementationAndOversightRule ;
  rdfs:label "Obligation to Transpose Directive"@en ;
  lomo:hasDeonticModality
    <http://data.europa.eu/leg/deontic-modality/Obligation> ;
  # TODO : cannot be expressed in LOMO
  eli-lo:applies_to :Agent_MemberState ;
  lomo:produces :Step_BringInForce, :Step_CommunicateText ;
  lomo:establishedIn
    <http://data.europa.eu/eli/dir/2013/34/art_53/par_1/oj> ;
  lomo:legalText "Member States shall bring into force the
    laws, regulations and administrative provisions necessary
    to comply with this Directive by 20 July 2015."@en .
```

</div>
<div>

### The twin, in Logical English

```
norm transposition obligation is
    an implementation and oversight rule.
norm transposition obligation has the label
    "Obligation to Transpose Directive".
norm transposition obligation has the modality obligation.
norm transposition obligation has for "eli-lo:applies_to"
    the resource agent member state.
norm transposition obligation produces step bring in force.
norm transposition obligation produces
    step communicate text.
norm transposition obligation is established in
    "http://data.europa.eu/eli/dir/2013/34/art_53/par_1/oj".
norm transposition obligation has the legal text
    "Member States shall bring into force the laws,
    regulations and administrative provisions necessary
    to comply with this Directive by 20 July 2015.".
```

</div>
</div>

<div class="apps"><b>Best known for</b> Machine-readable registers of EU legal obligations, linked to EUR-Lex; listed among the EU vocabularies of the Publications Office.</div>

<div class="checked">

**Checked against** LOMO's own **7 search queries** (rdflib): the same 1,977 rows, **131 of 131** files; its validity rules (pySHACL): the same 166 results · **both ways**: 131 of 131

</div>

<!--
LOMO, new (26 November): the Legal Obligation Metadata Ontology of the European institutions. A description says who is bound, by which provision, from when, but not the conditions. The twin is a register; the conditions are written in LE beside it. 93 of LE2's 99 programs that cite provisions export as valid descriptions. The legalText string is one line in the source. One fact (the rule's own address) is left out here.
-->

---

<!-- _class: sys -->

# Axiom RuleSpec <a class="doc" href="https://le2.logicalcontracts.com/docs/user/integrations/rulespec" target="_blank" rel="noopener">Documentation ↗</a> <a class="doc src" href="https://github.com/TheAxiomFoundation/rulespec-us/blob/f468c8daeb3c0e7184b85be7fb97585475d74a1b/us/policies/usda/snap/fy-2024-cola/maximum-allotments.yaml" target="_blank" rel="noopener" title="Where the original comes from">Source ↗</a> <a class="doc src" href="https://le2.logicalcontracts.com/editor/index.html?example=migration/rulespec/snap/us_policies_usda_snap_fy_2024_cola_maximum_allotments" target="_blank" rel="noopener" title="Open the twin in the editor: snap fy_2024 maximum_allotments">Twin ↗</a> <a class="doc src" href="https://youtu.be/lEL4jQ1CThE" target="_blank" rel="noopener" title="The video about this system, on YouTube">Video ↗</a>

<div class="sub"><span class="fam">7 of 21 · Rules as Code</span> the maximum allotment of the US food stamps (SNAP)</div>

<div class="principle">United States law as small YAML programs, one per provision: values computed by formulas, parameters that change by date, and test cases, each citing its statute. <span class="hint">more…</span><div class="more">The Axiom Foundation publishes US statutes, regulations and agency policies as RuleSpec modules. A module declares its inputs, its parameters with their effective dates, and the values it computes, written as formulas over them. Modules import each other. Test cases in the same file give inputs and the expected outputs.</div></div>

<div class="cols twin">
<div>

### The original · one provision, in YAML (its proof metadata elided)

```yaml
- name: snap_maximum_allotment
  kind: derived
  entity: Household
  dtype: Money
  period: Month
  unit: USD
  source: USDA SNAP FY 2024 cost-of-living adjustments
  metadata: …
  versions:
    - effective_from: '2023-10-01'
      formula: |-
        snap_maximum_allotment_table[
          max(min(household_size, 8), 1)]
        + (max(household_size - 8, 0)
           * snap_maximum_allotment_additional_member)
```

</div>
<div>

### The twin, in Logical English

```
rule snap_maximum_allotment with provenance
    "USDA SNAP FY 2024 cost-of-living adjustments":
the snap maximum allotment of a household is an amount N if
    the calculation date is a date D
    and 2023-10-01 <= D
    and the household size of the household is a number M
    and the minimum of M and 8 is a number K
    and the maximum of K and 1 is a number P
    and the snap maximum allotment table for P is an amount Q
    and the snap maximum allotment additional member
        is an amount R
    and a number S = M - 8
    and the maximum of S and 0 is a number T
    and N = Q + T * R.
```

</div>
</div>

<div class="apps"><b>Best known for</b> The US food-assistance (SNAP) and Medicaid rules of the Axiom Foundation's library.</div>

<div class="checked">

**Checked against** the engine of **Axiom**: **788 of 788** answers in 40 programs · **both ways**: written back, 38 of 40 pass on Axiom, 2 refused with the reasons

</div>

<!--
Every value has dated versions (effective_from) and a source; the twin keeps the date as a condition on the calculation date, and each step of the arithmetic is a sentence that an explanation can show.
-->

---

<!-- _class: sys -->

# PolicyEngine and OpenFisca <a class="doc" href="https://le2.logicalcontracts.com/docs/user/integrations/openfisca" target="_blank" rel="noopener">Documentation ↗</a> <a class="doc src" href="https://github.com/openfisca/country-template/blob/9877d0f514c13a616333bbbbd9e7e2886807e985/openfisca_country_template/variables/taxes.py" target="_blank" rel="noopener" title="Where the original comes from">Source ↗</a> <a class="doc src" href="https://le2.logicalcontracts.com/editor/index.html?example=migration/catala/prestations_familiales/prestations_familiales" target="_blank" rel="noopener" title="A related public example: the Catala twin of the French family benefits (the twins of OpenFisca and PolicyEngine are private)">Related example ↗</a> <a class="doc src" href="https://www.youtube.com/watch?v=WgYGTqR1GJE" target="_blank" rel="noopener" title="The video about this system, on YouTube">Video ↗</a>

<div class="sub"><span class="fam">8 of 21 · Rules as Code</span> income tax in the country template</div>

<div class="principle">Microsimulation of taxes and benefits: Python formulas over people and households for each period, parameters that change over time, and YAML tests. <span class="hint">more…</span><div class="more">Each OpenFisca variable belongs to an entity (a person, a household), has a period, and has a formula that reads other variables. Parameters are YAML files of dated values. A reform changes parameters or formulas, and the engine computes the result for millions of households at once. OpenFisca is free software (AGPL); PolicyEngine builds on it.</div></div>

<div class="cols twin">
<div>

### The original · a variable of the OpenFisca country template, in Python

```python
class income_tax(Variable):
    value_type = float
    entity = Person
    definition_period = MONTH
    label = "Income tax"
    reference = (
        "https://law.gov.example/income_tax"
        # Always use the most official source
    )
    def formula(person, period, parameters):
        """Income tax.
        The formula to compute the income tax for a given
        person at a given period"""
        return (
            person("salary", period)
            + person("capital_returns", period)
            + person("pension", period)
        ) * parameters(period).taxes.income_tax_rate
```

</div>
<div>

### The twin, in Logical English

```
rule income_tax with provenance
    "Income tax (https://law.gov.example/income_tax)":
the income tax of a person is an amount N if
    the salary of the person is an amount M
    and the capital returns of the person is an amount K
    and the pension of the person is an amount P
    and the taxes income tax rate is a number Q
    and N = (M + K + P) * Q.
```

</div>
</div>

<div class="apps"><b>Best known for</b> The French tax and benefit system (LexImpact, the simulators of the French administration); PolicyEngine for the US and the UK.</div>

<div class="checked">

**Checked against** the engines of the models: **719 of 774** test answers in 6 programmes of 3 models (the 55 differences are in the ledgers); French income tax **2,286 of 2,302** · twins private (AGPL)

</div>

<!--
The parameter taxes.income_tax_rate becomes dated rules elsewhere in the twin. Entities (person, household) and periods (month, year) are what is characteristic of OpenFisca. Twins private: the AGPL licence of the models would apply to them.
-->

---

<!-- _class: sys tight -->

# Catala <a class="doc" href="https://le2.logicalcontracts.com/docs/user/integrations/catala" target="_blank" rel="noopener">Documentation ↗</a> <a class="doc src" href="https://github.com/CatalaLang/catala-examples/blob/e67e42414c8bcd2dca450a6a21c94db593fc909b/us_tax_code/section_132.catala_en" target="_blank" rel="noopener" title="Where the original comes from">Source ↗</a> <a class="doc src" href="https://le2.logicalcontracts.com/editor/index.html?example=migration/catala/section_132/section_132" target="_blank" rel="noopener" title="Open the twin in the editor: section_132">Twin ↗</a> <a class="doc src" href="https://www.youtube.com/watch?v=GEm6ybIKyWM" target="_blank" rel="noopener" title="The video about this system, on YouTube">Video ↗</a>

<div class="sub"><span class="fam">9 of 21 · Rules as Code</span> US tax code §132, the employee discount</div>

<div class="principle">Literate law: each article is followed by its code. A scope computes outputs from inputs, and a later article can add an exception to an earlier definition (default logic). <span class="hint">more…</span><div class="more">Catala is a functional language with prioritised default logic: a definition can have exceptions <i>under condition</i>, as statutes do. Money, dates and durations are built-in types. Programs compile to OCaml, Python, C and other languages, so the code of a law can run in production. Inria makes Catala.</div></div>

<div class="cols twin">
<div>

### The original · the scope's declaration (from the start of the file), then a paragraph of the law with its Catala beneath it

~~~
```catala-metadata
declaration scope QualifiedEmployeeDiscount:
  input customer_price content money
  input employee_price content money
  output employee_discount content money
  …
```
…
#### (3) Employee discount defined

The term “employee discount” means the amount by which—
(A) the price at which the property or services are
provided by the employer to an employee for use by such
employee, is less than
(B) the price at which such property or services are being
offered by the employer to customers.

```catala
scope QualifiedEmployeeDiscount:
  assertion customer_price >= employee_price

  definition employee_discount equals
    customer_price - employee_price
```
~~~

</div>
<div>

### The twin, in Logical English

```
the templates are:
    the customer price is *an amount*; scenario element.
    the employee discount is *an amount*.
    the employee price is *an amount*; scenario element.
…
rule employee_discount with provenance
    "(3) Employee discount defined":
the employee discount is an amount N if
    the customer price is an amount M
    and the employee price is an amount K
    and N = M - K.
```

</div>
</div>

<div class="apps"><b>Best known for</b> French family and housing benefits, with the CNAF (the French family-benefits fund); sections of the US tax code, such as this one.</div>

<div class="checked">

**Checked against** the interpreter of **Catala**: **129 of 129** in 9 programs, 15 more waiting · **both ways**: 4 programs written back, 42 of 42 tests pass, 2 refused

</div>

<!--
Catala twins also exist in Français Logique (the SMIC example of the gallery). The assertion is not translated yet: the twin does not check a program's assertions about its own values.
-->

---

<!-- _class: sys -->

# RUML <a class="doc" href="https://le2.logicalcontracts.com/docs/user/integrations/ruml" target="_blank" rel="noopener">Documentation ↗</a> <a class="doc src" href="https://github.com/Law-as-Code-Institute/ruml/blob/d2ac818f6ed87c2bcf5b69430adf2efa8ba3c6a4/spec/en/04-capabilities/4-14-ruml-expression.examples/haertefall.ruml" target="_blank" rel="noopener" title="Where the original comes from">Source ↗</a> <a class="doc src" href="https://le2.logicalcontracts.com/editor/index.html?example=migration/ruml/spec/4_14_haertefall/4_14_haertefall" target="_blank" rel="noopener" title="Open the twin in the editor: 4_14_haertefall">Twin ↗</a> <a class="doc src" href="https://youtu.be/3pDlUJKa1jI" target="_blank" rel="noopener" title="The video about this system, on YouTube">Video ↗</a>

<div class="sub"><span class="fam">10 of 21 · Rules as Code</span> a hardship rulemap of German law</div>

<div class="principle">A rulemap is a tree of yes-or-no questions about a case, taken from a law: each answer comes from the answers below it, and it can stay undefined. <span class="hint">more…</span><div class="more">RUML (the Rulemapping Logic Format, 1.0, Law as Code Institut, Berlin, November 2026) stores a rulemap as JSON: nodes labelled in the law's own words, operators (AND, OR, delegated), data points that are the inputs, and JSONata expressions. An answer is true, false or undefined. A file can carry test cases.</div></div>

<div class="cols twin">
<div>

### The original · node "2" of a rulemap, in JSON

```json
"2": {
  "id": "42d9431d-b7db-404f-bdf9-7ecdde505cce",
  "operator": "DELEGATED",
  "label": "Härtefall liegt vor",
  "children": ["3", "4", "5"],
  "capabilities": [
    {
      "id": "ruml:expression",
      "payload": {
        "description":
          "Mindestens zwei der drei Härtefallmerkmale müssen vorliegen",
        "expression":
          "$count($children[status = \"true\"]) >= 2"
      }
    }
  ]
}
```

</div>
<div>

### The twin, in Logical English

```
child 1 of Härtefall liegt vor counts for a case if
    Pflegegrad mindestens 3 holds for the case.
child 2 of Härtefall liegt vor counts for a case if
    Eigenanteil über 800 eur holds for the case.
child 3 of Härtefall liegt vor counts for a case if
    Alleinlebend holds for the case.
% Mindestens zwei der drei Härtefallmerkmale müssen vorliegen
Härtefall liegt vor holds for a case if
    Härtefall liegt vor is decided for the case
    and a number M is the count of each N such that
        child a number N of Härtefall liegt vor
            counts for the case
    and M >= 2.
Härtefall liegt vor holds for a case if
    it is not the case that
        Härtefall liegt vor is decided for the case
    and Härtefall liegt vor would hold for the case.
```

</div>
</div>

<div class="apps"><b>Best known for</b> Rulemaps of German law; Law-as-Code pilots of German administrations, by the Rulemapping Group (funded by SPRIND).</div>

<div class="checked">

**Checked against** RUML's **103 evaluation tests** and generated cases: **3,508 of 3,508** in 80 rulemaps · **both ways**: 80 of 80 rulemaps give the same results

</div>

<!--
RUML, new (24 November): the Rulemapping Logic Format of Law as Code Institut, Berlin. A rulemap is a tree of yes-or-no questions; answers are true, false or undefined. The rulemaps keep their German terms. One more rule ("is decided") is not shown. LE also evaluates a rulemap; it does not claim conformance.
-->

---

<!-- _class: sys -->

# Drools <a class="doc" href="https://lps2.logicalcontracts.com/docs/user/integrations/drools" target="_blank" rel="noopener">Documentation ↗</a> <a class="doc src" href="https://github.com/LogicalContractsOrg/lps2/blob/main/examples/migration/drools/insurance/sources/insurance.drl" target="_blank" rel="noopener" title="Where the original comes from (written by us after the system&#x27;s own examples)">Source ↗</a> <a class="doc src" href="https://lps2.logicalcontracts.com/ide?example=migration/drools/insurance/insurance.le" target="_blank" rel="noopener" title="Open the twin in the editor: insurance">Twin ↗</a> <a class="doc src" href="https://www.youtube.com/watch?v=sdb3BJdb5jE" target="_blank" rel="noopener" title="The video about this system, on YouTube">Video ↗</a>

<div class="sub"><span class="fam">11 of 21 · Decision management</span> young drivers are high risk</div>

<div class="principle">Production rules for Java: when patterns match facts in a working memory, Java actions insert, change or remove facts, and the engine chooses which rule fires next. <span class="hint">more…</span><div class="more">A Drools rule base is written in DRL. The application inserts its facts, Java objects, into the working memory. The engine matches them (Rete), puts the rules that match on an agenda, and fires them in order of salience; each firing can change the facts and so wake other rules. Drools is part of Red Hat's (now Apache KIE) business automation.</div></div>

<div class="cols twin">
<div>

### The original · a rule of the insurance example

```java
rule "young drivers are high risk"
    when
        Driver( $name : name, age == "young" )
        not Policy( driver == $name )
    then
        insert(new Policy($name, "high"));
end
```

</div>
<div>

### The twin, in Logical English for LPS

```
% Rule "young drivers are high risk"
if there is a driver called a name with age young
        and record a record
    and it is not the case that
        there is a policy for the name with band a band
then a policy starts for the name with band high.

when a policy starts for a driver with band high
then there is a policy for the driver with band high.
```

</div>
</div>

<div class="apps"><b>Best known for</b> Business rules inside Java systems of banks and insurers; the engine of Red Hat Decision Manager and Apache KIE.</div>

<div class="checked">

**Checked against** a session of **Drools 10.2**: **5 of 5** small rule bases end with the same working memory as Drools · the Java code in the rules is not translated

</div>

<!--
Drools changes a working memory. The twin changes the world: insert is an event, with a causal law. This is where LPS (Robert's goal rules) is necessary: a production rule system is reactive.
-->

---

<!-- _class: sys -->

# DMN <a class="doc" href="https://le2.logicalcontracts.com/docs/user/integrations/dmn" target="_blank" rel="noopener">Documentation ↗</a> <a class="doc src" href="https://github.com/dmn-tck/tck/blob/1e349176e5ae689d924a2a2c7a8df25c220d8b07/TestCases/compliance-level-2/0112-ruleOrder-hitpolicy-singleinoutcol/0112-ruleOrder-hitpolicy-singleinoutcol.dmn" target="_blank" rel="noopener" title="Where the original comes from">Source ↗</a> <a class="doc src" href="https://le2.logicalcontracts.com/editor/index.html?example=migration/dmn/tck/0112_ruleorder_hitpolicy_singleinoutcol/0112_ruleorder_hitpolicy_singleinoutcol" target="_blank" rel="noopener" title="Open the twin in the editor: 0112_ruleorder_hitpolicy_singleinoutcol">Twin ↗</a> <a class="doc src" href="https://www.youtube.com/watch?v=CiCwgb599Tk" target="_blank" rel="noopener" title="The video about this system, on YouTube">Video ↗</a>

<div class="sub"><span class="fam">12 of 21 · Decision management</span> a decision table with the RULE ORDER hit policy</div>

<div class="principle">An OMG standard for business decisions: a graph of decisions and inputs, each decision given by a decision table with a hit policy, or by a FEEL expression. <span class="hint">more…</span><div class="more">A DMN model is XML, with its diagram. A decision table lists rules as rows; its hit policy (unique, first, any, collect, ...) says how the rows that match combine. FEEL is a small expression language for business analysts. Many engines run the same model (Camunda, Drools/KIE, Trisotech), and the TCK checks that they agree.</div></div>

<div class="cols twin" style="grid-template-columns: minmax(0,11fr) minmax(0,9fr)">
<div>

### The original · a decision of the DMN conformance kit (TCK); ids elided

```xml
<decision name="Approval" …>
 <variable typeRef="tApproval_1" name="Approval" …/>
 <informationRequirement …><requiredInput href="#…"/>
 </informationRequirement>
 <decisionTable hitPolicy="RULE ORDER" outputLabel="Approval"
   typeRef="tApproval_1" …>
  <input …><inputExpression typeRef="number"><text>Age</text>
  </inputExpression></input>
  <output …/>
  <rule …><inputEntry …><text>&gt;=18</text></inputEntry>
   <outputEntry …><text>"Best"</text></outputEntry></rule>
  <rule …><inputEntry …><text>&gt;=12</text></inputEntry>
   <outputEntry …><text>"Standard"</text></outputEntry></rule>
  <rule …><inputEntry …><text>&lt;12</text></inputEntry>
   <outputEntry …><text>"Standard"</text></outputEntry></rule>
 </decisionTable>
</decision>
```

</div>
<div>

### The twin, in Logical English

```
the table approval is, with all matches:
    age   | value
    >= 18 | "Best"
    >= 12 | "Standard"
    < 12  | "Standard"

rule approval_1 with provenance the model
        at decision Approval:
the approval include a text if
    the approval for the age is the text under table approval.
```

</div>
</div>

<div class="apps"><b>Best known for</b> Dutch government rules (RONL, the permit checks of the Omgevingsloket); decision automation with Camunda and KIE.</div>

<div class="checked">

**Checked against** the expected results of the **DMN TCK**: **138 of 138**; Benefit Decision Toolkit 195 of 195; Dutch RONL models 399 of 399 on Camunda 7 and Drools · **both ways**: 422 of 424 TCK cases on Drools

</div>

<!--
A decision table stays a table in LE, with its hit policy ("with all matches" for RULE ORDER). LE to DMN 1.6: the 2 other TCK cases are a date that is the text "anders".
-->

---

<!-- _class: sys -->

# Oracle Intelligent Advisor <a class="doc" href="https://le2.logicalcontracts.com/docs/user/integrations/oia" target="_blank" rel="noopener">Documentation ↗</a> <a class="doc src" href="https://github.com/NixonS24/Oracle-Policy-Modeling/blob/e61728248bbcddd4d10a3b63ce2b13aa3d587453/IT_Law_Assignment_Final_Submission/GST_AT_SETTLEMENT/Rules/System/Purchaser_Liability.docx" target="_blank" rel="noopener" title="Where the original comes from">Source ↗</a> <a class="doc src" href="https://le2.logicalcontracts.com/editor/index.html?example=domains/tax/gst" target="_blank" rel="noopener" title="A related public example: who must register for the Australian GST, written in Logical English (not a twin; the OIA twins are private)">Related example ↗</a> <a class="doc src" href="https://www.youtube.com/watch?v=i4qEYqAnvUs" target="_blank" rel="noopener" title="The video about this system, on YouTube">Video ↗</a>

<div class="sub"><span class="fam">13 of 21 · Decision management</span> GST at the settlement of an Australian home sale</div>

<div class="principle">Rules written in Word and Excel in nearly ordinary English, compiled into a rulebase that interviews a person and explains each decision. <span class="hint">more…</span><div class="more">An author writes conclusions with indented conditions in Word, and rule tables in Excel. Oracle's Policy Modeling tool compiles them, with entities and reasoning over time, into a rulebase. The rulebase runs as an interview or a web service, and gives a decision report for each answer. OIA was earlier Oracle Policy Automation, and before that RuleBurst.</div></div>

<div class="cols twin" style="grid-template-columns: minmax(0,9fr) minmax(0,11fr)">
<div>

### The original · a rule document, written in Word

```
[A New Tax System (Goods and Services Tax) Act 1999]
The supply is by way of sale or long-term lease if
  The user knows that the supply is by way of sale of
    long-term lease = “More Info”
  [9-10] The transaction is defined as a supply and
  Either
    [Goods and Services Tax Ruling GSTR 2003/03 para 18]
      The supply is by way of sale or
    [s 195-1 definitions ‘long-term lease’]
      The supply is by way of long-term lease.
```

</div>
<div>

### The twin, in Logical English

```
% cites: A New Tax System (Goods and Services Tax) Act 1999;
%   9-10; Goods and Services Tax Ruling GSTR 2003/03 para 18;
%   s 195-1 definitions ‘long-term lease’
rule purchaser_liability_r2 with provenance
        "Purchaser_Liability.docx",
        confer "[A New Tax System (Goods and Services Tax)
        Act 1999] The supply is by way of sale or
        long-term lease if":
the supply is by way of sale or long term lease if
    the user knows that the supply is by way of sale
        of long term lease is "More Info"
    and the transaction is defined as a supply
    and the supply is by way of sale
        or the supply is by way of long term lease.
```

</div>
</div>

<div class="apps"><b>Best known for</b> Government eligibility rules, such as the Employment Status Indicator of HM Revenue & Customs (UK) and Australian visa and Centrelink checks.</div>

<div class="checked">

**Checked against** the **projects' own tests**: **475 of 476** in the 2 public projects with test files; the one difference is OIA's *unknown*, read as false (<a href="https://le2.logicalcontracts.com/docs/user/integrations/oia#traps" target="_blank" rel="noopener">why ↗</a>) · twins private

</div>

<!--
OIA rules are written in Word in the words of the policy; the Word levels become and/or. The private corpus of 15 projects (4 written by us) gives 953 of 953. Twins private: the projects state no licence.
-->

---

<!-- _class: sys -->

# Excel workbooks <a class="doc" href="https://le2.logicalcontracts.com/docs/user/integrations/spreadsheets" target="_blank" rel="noopener">Documentation ↗</a> <a class="doc src" href="https://www.cms.gov/files/document/2025-mlr-calculator.xlsm" target="_blank" rel="noopener" title="Where the original comes from">Source ↗</a> <a class="doc src" href="https://le2.logicalcontracts.com/editor/index.html?example=migration/spreadsheet/cms_mlr_preliminary/cms_mlr_preliminary" target="_blank" rel="noopener" title="Open the twin in the editor: the preliminary MLR of the CMS workbook (the full twin, cms_mlr, takes minutes to load)">Twin ↗</a> <a class="doc src" href="https://www.youtube.com/watch?v=cVKjigqVvlo" target="_blank" rel="noopener" title="The video about this system, on YouTube">Video ↗</a>

<div class="sub"><span class="fam">14 of 21 · Decision management</span> the US Medical Loss Ratio rebate calculator</div>

<div class="principle">A workbook is a program: input cells, formulas that compute other cells, and lookup tables. Formulas are the most widely used rule language in the world. <span class="hint">more…</span><div class="more">Rules hide in formulas (IF, VLOOKUP, SUMIFS), in named ranges and in sheets of tables, and values change when an input changes. The translator reads the cells and their formulas, turns each output cell into a rule, and takes the workbook's own values as tests.</div></div>

<div class="cols twin" style="grid-template-columns: minmax(0,9fr) minmax(0,11fr)">
<div>

### The original · one formula cell, with the labels it reads

```
Sheet "Pt 3 MLR and Rebate Calculation"
D3:  2  Health Insurance Coverage  INDIVIDUAL  PY1
B13: 1.9 MLR numerator
B17: 2.3 MLR Denominator (Lines 2.1 - 2.2)
B25: 4.1  Preliminary MLR (Lines 1.9 / 2.3)

D25: =IF(D$17<=0,"",D$13/D$17)
```

</div>
<div>

### The twin, in Logical English

```
% Pt 3 MLR and Rebate Calculation!D25:
%   =IF(D$17<=0,"",D$13/D$17)
the 2 health insurance coverage individual 1 preliminary mlr
        is a value V if
    the 2 health insurance coverage individual
        3 mlr denominator is a number N
    and N <= 0
        and V is equal to ""
        otherwise the 2 health insurance coverage individual
            9 mlr numerator is a number M
        and the 2 health insurance coverage individual
            3 mlr denominator is a number K
        and V = M / K.
```

</div>
</div>

<div class="apps"><b>Best known for</b> Official calculators, such as the Medical Loss Ratio calculator of the US Centers for Medicare & Medicaid Services (this slide); tax and benefit worksheets everywhere.</div>

<div class="checked">

**Checked against** the **values Excel saved**, and new cases calculated by Formualizer: **2,588** values in 7 workbooks agree, 484 more waiting; this published workbook **854 of 854**

</div>

<!--
The names of the twin come from the labels of the rows and columns: they read awkwardly, but each one is a place in the workbook. Six of the seven workbooks state no licence: their twins are private.
The Twin link opens cms_mlr_preliminary: the same workbook, translated only as far as the preliminary MLR (columns C and D), so that it loads in about a second. The twin of the whole workbook, cms_mlr, takes minutes to load.
-->

---

<!-- _class: sys -->

# Socotra <a class="doc" href="https://le2.logicalcontracts.com/docs/user/integrations/socotra" target="_blank" rel="noopener">Documentation ↗</a> <a class="doc src" href="https://github.com/socotra/product-library/blob/df4a7f851ac6e3a79ecf6b2c007d75bd6c22c9e8/Homeowners/policy/exposures/liability/perils/liability.premium.liquid" target="_blank" rel="noopener" title="Where the original comes from">Source ↗</a> <a class="doc src" href="https://le2.logicalcontracts.com/editor/index.html?example=migration/oipa/termlife_premium_payment/termlife_premium_payment" target="_blank" rel="noopener" title="A related public example: OIPA termlife_premium_payment (related) (this twin is private)">Related example ↗</a> <a class="doc src" href="https://www.youtube.com/watch?v=bNIW68EFP2c" target="_blank" rel="noopener" title="The video about this system, on YouTube">Video ↗</a>

<div class="sub"><span class="fam">15 of 21 · Industry, finance, compliance</span> the liability premium of a homeowners policy</div>

<div class="principle">A cloud core for insurance: a product is configured, not programmed, as policy data fields, rating tables and Liquid scripts that compute the premium. <span class="hint">more…</span><div class="more">A Socotra product configuration holds the policy's structure (JSON), its rate tables (CSV) and Liquid scripts for the calculations. The platform quotes, issues, bills and handles claims from that configuration.</div></div>

<div class="cols twin">
<div>

### The original · a pricing script of the product library, in Liquid

```liquid
{% assign exp_v =
     data.exposure_characteristics.field_values %}

{% assign cov_limit = exp_v.coverage_limit | round %}

{% assign final_premium = cov_limit | times: 0.000085 %}

{% if exp_v.personal_injury_coverage == "Yes" %}
  {% assign final_premium = final_premium | times: 1.55 %}
{% endif %}

{{ final_premium | set_year_premium }}
{{ final_premium | times: 0.8 | set_year_technical_premium }}
{{ final_premium | times: 0.05
   | add_year_commission: "Bkr_000123" }}
```

</div>
<div>

### The twin, in Logical English

```
the liability final premium for a liability is a number N if
    the coverage limit of the liability is a value V
    and the personal injury coverage of the liability is "Yes"
        and N = round(V) * 0.000085 * 1.55
        otherwise N = round(V) * 0.000085.
the yearly premium for liability on an exposure is
        the liability final premium for the exposure if
    the exposure is covered for liability.
the yearly technical premium for liability on an exposure
        is an amount N if
    the exposure is covered for liability
    and N = the liability final premium for the exposure
        * 0.8.
the yearly commission to "Bkr_000123" for liability
        on an exposure is an amount N if
    the exposure is covered for liability
    and N = the liability final premium for the exposure
        * 0.05.
```

</div>
</div>

<div class="apps"><b>Best known for</b> Carriers and insurtechs such as Hippo (home insurance) and Jetty (renters' insurance).</div>

<div class="checked">

**Checked against** the **Liquid scripts** of the products, run by a separate Liquid interpreter on generated quotes: **992 of 992**, 100 more waiting, 17 products · twins private

</div>

<!--
The provenance headers (the script and its lines) are left out here. The condition "the exposure is covered for liability" is not in the Liquid script: it comes from the place of the peril in the product (exposures/liability/perils/liability.json). Two rules are shown in a different order from the twin's. The twins were not run on the platform of Socotra. Twins private: the product library states no licence.
-->

---

<!-- _class: sys -->

# Oracle Insurance Policy Administration <a class="doc" href="https://le2.logicalcontracts.com/docs/user/integrations/oipa" target="_blank" rel="noopener">Documentation ↗</a> <a class="doc src" href="https://github.com/LogicalContractsOrg/LogicalEnglish2/blob/main/examples/migration/oipa/termlife_grace_check/sources/GraceCheck/Transaction.xml" target="_blank" rel="noopener" title="Where the original comes from (written by us after the system&#x27;s own examples)">Source ↗</a> <a class="doc src" href="https://le2.logicalcontracts.com/editor/index.html?example=migration/oipa/termlife_grace_check/termlife_grace_check" target="_blank" rel="noopener" title="Open the twin in the editor: termlife_grace_check">Twin ↗</a> <a class="doc src" href="https://www.youtube.com/watch?v=IFxy2gi_BjU" target="_blank" rel="noopener" title="The video about this system, on YouTube">Video ↗</a>

<div class="sub"><span class="fam">16 of 21 · Industry, finance, compliance</span> the grace-period check of a term life policy</div>

<div class="principle">Oracle's administration of life, annuity and health policies: a product is configured, as XML transactions and business rules in the Rules Palette. <span class="hint">more…</span><div class="more">Each transaction (issue, deposit, withdrawal, lapse) is an XML document of math variables, conditions and calls to business rules. A plan inherits rules from its product and overrides them. The Rules Palette is where a configurator edits them.</div></div>

<div class="cols twin">
<div>

### The original · a "math variable" of a transaction, in XML

```xml
<MathVariable VARIABLENAME="InGraceMV" TYPE="IIF"
    EXPRESSION="DaysPastDueMV &gt; 0 And
                DaysPastDueMV &lt;= GracePeriodDaysMV"
    DATATYPE="TEXT" LOG="Yes">YesMV,NoMV</MathVariable>
```

</div>
<div>

### The twin, in Logical English

```
rule in_grace with provenance "GraceCheck/Transaction.xml"
        at MathVariable InGraceMV:
the in grace of an activity is a value if
    the days past due of the activity is a number N
    and the grace period days of the plan is a number M
    and N > 0
        and N <= M
    and the value is equal to "Yes"
    otherwise the activity is a grace check
    and the value is equal to "No".
```

</div>
</div>

<div class="apps"><b>Best known for</b> Policy administration of life and annuity insurers, the market of Oracle's product.</div>

<div class="checked">

**Checked against** a **calculator** of the transaction formulas that we wrote from Oracle's public configuration guide (not Oracle's engine): **103 of 103** values in 6 transactions

</div>

<!--
"Rules" in industry are often configuration: XML, YAML, templates. The twin gives each rule a sentence and a provenance: the file and the element it came from. The 6 transactions are ours, not Oracle's.
-->

---

<!-- _class: sys -->

# Rune (Digital Regulatory Reporting) <a class="doc" href="https://le2.logicalcontracts.com/docs/user/integrations/rune" target="_blank" rel="noopener">Documentation ↗</a> <a class="doc src" href="https://europe-west1-maven.pkg.dev/production-208613/isda-maven/com/regnosys/drr/rosetta-source/7.14.0/rosetta-source-7.14.0.jar" target="_blank" rel="noopener" title="Where the original comes from">Source ↗</a> <a class="doc src" href="https://lps2.logicalcontracts.com/ide?example=finance/interest_rate_reset/interest_rate_reset.le" target="_blank" rel="noopener" title="A related public example: CDM interest_rate_reset (not a twin) (this twin is private)">Related example ↗</a>

<div class="sub"><span class="fam">17 of 21 · Industry, finance, compliance</span> a field of the ASIC derivatives trade report</div>

<div class="principle">A typed language for financial rules: data types, functions and reporting rules over the Common Domain Model of trades, from which Java and other code is generated. <span class="hint">more…</span><div class="more">Rune (earlier the Rosetta DSL, now at FINOS) describes trades and their life-cycle events in the Common Domain Model (CDM). A reporting rule is a function from a trade to the fields of a report. ISDA's Digital Regulatory Reporting writes the industry's agreed reading of reporting rules this way: CFTC, EMIR, ASIC and others.</div></div>

<div class="cols twin" style="grid-template-columns: minmax(0,2fr) minmax(0,3fr)">
<div>

### The original · a reporting rule of ISDA's DRR

```
reporting rule Cleared from TransactionReportInstruction:
        <"Cleared ">
    filter IsAllowableActionForASIC
    then extract
        if IsCleared(originatingWorkflowStep)
        then ClearedEnum -> Y
        else ClearedEnum -> N
```

</div>
<div>

### The twin, in Logical English

```
the cleared of a transaction report instruction is "Y" if
    the transaction report instruction is allowable action
      for ASIC
    and a list L is the list of each W such that
        the originating workflow step of the transaction
          report instruction is a workflow step W
    and the value or nothing of L is a value
    and the value is cleared.

the cleared of a transaction report instruction is "N" if
    the transaction report instruction is allowable action
      for ASIC
    and it is not the case that
        a list L is the list of each W such that
            the originating workflow step of the transaction
              report instruction is a workflow step W
        and the value or nothing of L is a value
        and the value is cleared.
```

</div>
</div>

<div class="apps"><b>Best known for</b> ISDA Digital Regulatory Reporting, adopted by banks such as JPMorgan and Natixis for trade reporting.</div>

<div class="checked">

**Checked against** the **expected reports of DRR's test pack**: **99.1%** of 103,504 fields in 28 reports · **both ways**: 2,197 of 2,249 reports identical on DRR's engine · twins private

</div>

<!--
Rune is the language of the Common Domain Model (FINOS) and of ISDA's Digital Regulatory Reporting: what a bank must report to a regulator, for each derivatives trade. Twins private: DRR may be shared only without changes.
-->

---

<!-- _class: sys -->

# Ponens <a class="doc" href="https://lps2.logicalcontracts.com/docs/user/integrations/ponens" target="_blank" rel="noopener">Documentation ↗</a> <a class="doc src" href="https://github.com/imandra-ai/ponens/blob/2f91978fc19578de2af8b06f5db4b1df935f8d36/gallery/policies/approval_before_deploy.json" target="_blank" rel="noopener" title="Where the original comes from">Source ↗</a> <a class="doc src" href="https://lps2.logicalcontracts.com/ide?example=migration/ponens/ponens_defaults/ponens_defaults.le" target="_blank" rel="noopener" title="Open the twin in the editor: ponens_defaults">Twin ↗</a>

<div class="sub"><span class="fam">18 of 21 · Industry, finance, compliance</span> "approval before deploy": a policy on what an AI agent did</div>

<div class="principle">Policies over the record of an AI coding agent's session: what must happen, and before what (an approval before a deploy), checked on the trace of what the agent did. <span class="hint">more…</span><div class="more">Ponens records a session of an AI coding agent as a trace: the actions, in order, with the files and results each one used and made. A policy states the order that actions must keep and what must hold before an action. Ponens checks a trace against its policies and reports each breach. Open source (MIT).</div></div>

<div class="cols twin">
<div>

### The original · a policy of the default pack, in JSON

```
{ "id": "approval_before_deploy",
  "name": "Approval Before Deploy",
  "category": "workflow", "severity": "error",
  "description":
    "Deployment actions require explicit user approval.",
  "formula": "G(Deploy → P UserApproval)",
  "language_level": "pure_temporal",
  "rationale": "Automated deployments by AI agents should
                always have a human gate.",
  "tags": ["deployment", "approval", "safety"],
  "examples": {
    "passes":
      "AskUser('deploy to staging?') → UserApproval → Deploy",
    "fails": "Deploy without prior user approval" },
  "domain": "general",
  "author": { "name": "Matt Bray", "github": "mattjbray" },
  "date_added": "2026-03-22", "downloads": 100 }
```

</div>
<div>

### The twin, in Logical English for LPS

```
step S1 meets "an earlier step is a UserApproval"
        at a time if
    step S2 has ended at the time
    and S2 < S1
    and step S2 was a UserApproval at the time.

% approval_before_deploy (error): G(Deploy → P UserApproval)
when step S1 ends
    and step S1 was a Deploy
    and it is not the case that step S1 meets
        "an earlier step is a UserApproval"
then the policy approval_before_deploy is broken at step S1.
```

</div>
</div>

<div class="apps"><b>Best known for</b> Checking AI coding-agent sessions against a team's rules, as in this example.</div>

<div class="checked">

**Checked against** `ponens trace check`, the evaluator of **Ponens**: **11,236 of 11,236** verdicts (212 policies × 53 traces) · **both ways**: the same 11,236

</div>

<!--
Ponens policies are temporal formulas over the trace of an agent's session: G = always, P = previously. The packs follow ESMA, NIST, IOSCO texts. A good bridge to Robert's goal rules: a policy on a trace is a constraint over time. S1 and S2 are variables: in LE a short name in capitals is a variable, so the steps (facts: step 3 was a Deploy) are numbers and the rules read like the formula.
-->

---

<!-- _class: sys -->

# Solidity <a class="doc" href="https://lps2.logicalcontracts.com/docs/user/integrations/solidity" target="_blank" rel="noopener">Documentation ↗</a> <a class="doc src" href="https://github.com/circlefin/stablecoin-evm/blob/fc85788bc7c23cefe3df1a757133048bfddadeaa/contracts/v1/FiatTokenV1.sol#L150-L156" target="_blank" rel="noopener" title="Where the original comes from">Source ↗</a> <a class="doc src" href="https://lps2.logicalcontracts.com/ide?example=migration/solidity/fiat_token/fiat_token.le" target="_blank" rel="noopener" title="Open the twin in the editor: fiat_token">Twin ↗</a> <a class="doc src" href="https://www.youtube.com/watch?v=xksKg0QvW6Y" target="_blank" rel="noopener" title="The video about this system, on YouTube">Video ↗</a>

<div class="sub"><span class="fam">19 of 21 · Ledgers and contracts</span> removing a minter from the USD Coin contract</div>

<div class="principle">The language of Ethereum smart contracts: state (numbers, addresses, mappings), functions that anyone may call, and checks (require) that undo a call that breaks them. <span class="hint">more…</span><div class="more">A Solidity contract is like a class, compiled to EVM bytecode. Events log what happened; modifiers guard functions; contracts inherit from standard ones (OpenZeppelin's Ownable, ERC-20). A failed require reverts the whole call.</div></div>

<div class="cols twin">
<div>

### The original · a function of FiatToken (USDC), and the modifier it uses

```
modifier onlyMasterMinter() {
    require(msg.sender == masterMinter,
        "FiatToken: caller is not the masterMinter");
    _;
}

function removeMinter(address minter)
        external onlyMasterMinter returns (bool) {
    minters[minter] = false;
    minterAllowed[minter] = 0;
    emit MinterRemoved(minter);
    return true;
}
```

</div>
<div>

### The twin, in Logical English for LPS

```
% removeMinter
% reverts: FiatToken: caller is not the masterMinter
it must not be true that
    a master minter removes the minter a minter
    and the master minter of the token is an account
    and the master minter is different from the account.

when a master minter removes the minter a minter
then it is not the case that the minter is a minter
        of the token.

when a master minter removes the minter a minter
then the minting allowance of the minter that is an amount
        becomes 0.
```

</div>
</div>

<div class="apps"><b>Best known for</b> Most contracts on Ethereum: stablecoins such as USDC, exchanges such as Uniswap.</div>

<div class="checked">

**Checked against** the **Ethereum main network**: 822 logged USDC transfers, mints and burns replayed as calls, **849 of 849** values agree · **both ways**: back via the Solidity compiler and an EVM

</div>

<!--
A revert becomes a constraint (it must not be true that…); each write becomes a causal law. LPS2 can also deploy an LPS program as Solidity (open source now).
-->

---

<!-- _class: sys -->

# Daml <a class="doc" href="https://lps2.logicalcontracts.com/docs/user/integrations/daml" target="_blank" rel="noopener">Documentation ↗</a> <a class="doc src" href="https://github.com/digital-asset/daml/blob/release/3.5.x/sdk/docs/source/sdk/tutorials/smart-contracts/daml/daml-intro-choices/daml/SimpleIou.daml" target="_blank" rel="noopener" title="Where the original comes from">Source ↗</a> <a class="doc src" href="https://lps2.logicalcontracts.com/ide?example=migration/daml/simple_iou/simple_iou.le" target="_blank" rel="noopener" title="Open the twin in the editor: simple_iou">Twin ↗</a> <a class="doc src" href="https://www.youtube.com/watch?v=9Svirhcghb4" target="_blank" rel="noopener" title="The video about this system, on YouTube">Video ↗</a>

<div class="sub"><span class="fam">20 of 21 · Ledgers and contracts</span> an IOU that its owner can transfer</div>

<div class="principle">Smart contracts as templates with signatories and choices: only the parties who sign create a contract, and exercising a choice archives it and creates others. <span class="hint">more…</span><div class="more">Daml is a Haskell-like language. Its contracts live on a Canton ledger with privacy: each party sees only the contracts it is party to. A choice says who may exercise it and what it creates. Daml Script runs scenarios as tests.</div></div>

<div class="cols twin" style="grid-template-columns: minmax(0,2fr) minmax(0,3fr)">
<div>

### The original · a template of the Daml examples

```
template SimpleIou
  with
    issuer : Party
    owner : Party
    cash : Cash
  where
    signatory issuer
    observer owner

    choice Transfer
      : ContractId SimpleIou
      with
        newOwner : Party
      controller owner
      do
        create this with owner = newOwner
```

</div>
<div>

### The twin, in Logical English for LPS

```
when a party exercises transfer on the simple iou a simple
        iou with new owner an owner creating a second
        simple iou
    and the simple iou is a simple iou with issuer an
        issuer, owner a second owner, cash currency a cash
        currency and cash amount a cash amount
then the second simple iou is a simple iou with issuer the
        issuer, owner the owner, cash currency the cash
        currency and cash amount the cash amount
    and it is not the case that the simple iou is a simple
        iou with issuer the issuer, owner the second owner,
        cash currency the cash currency and cash amount the
        cash amount.

it must not be true that
    a party exercises transfer on the simple iou a simple
        iou with new owner an owner creating a second
        simple iou
    and the simple iou is a simple iou with issuer an
        issuer, owner a second owner, cash currency a cash
        currency and cash amount a cash amount
    and the party is different from the second owner.
```

</div>
</div>

<div class="apps"><b>Best known for</b> The Canton Network; Broadridge's Distributed Ledger Repo platform.</div>

<div class="checked">

**Checked against** a **Canton sandbox**: **18 of 22** scripts end with exactly Daml's active contracts (the guide explains the other 4) · **both ways**: 22 of 22 exported

</div>

<!--
signatory, observer, controller: who signs, who sees, who may act. The controller becomes a constraint; the choice becomes a causal law that creates a new contract and archives the old one.
-->

---

<!-- _class: sys -->

# Bitcoin Miniscript <a class="doc" href="https://le2.logicalcontracts.com/docs/user/integrations/miniscript" target="_blank" rel="noopener">Documentation ↗</a> <a class="doc src" href="https://github.com/wizardsardine/liana#about" target="_blank" rel="noopener" title="The wallet the policy describes (its README)">Source ↗</a> <a class="doc src" href="https://le2.logicalcontracts.com/editor/index.html?example=migration/miniscript/liana_inheritance/liana_inheritance" target="_blank" rel="noopener" title="Open the twin in the editor: liana_inheritance">Twin ↗</a> <a class="doc src" href="https://www.youtube.com/watch?v=04Vbk13G7K4" target="_blank" rel="noopener" title="The video about this system, on YouTube">Video ↗</a>

<div class="sub"><span class="fam">21 of 21 · Ledgers and contracts</span> an inheritance wallet (Liana)</div>

<div class="principle">A structured subset of Bitcoin Script: spending policies made of keys, time locks, hashes, AND, OR and thresholds, which tools can analyse and compile. <span class="hint">more…</span><div class="more">A policy such as or(pk(A), and(pk(B), older(144))) is compiled to Miniscript and then to Bitcoin Script. Its cost, its correctness and the ways to spend a coin can be checked. Miniscript is BIP 379.</div></div>

<div class="cols twin" style="grid-template-columns: minmax(0,2fr) minmax(0,3fr)">
<div>

### The original · a spending policy

```
or(99@pk(manager),
   or(9@and(thresh(2,pk(spouse),pk(first_child),
                     pk(second_child)),
            older(52560)),
      and(pk(third_party),older(65535))))
```

</div>
<div>

### The twin, in Logical English

```
the coin can be spent if
    the witness contains a signature by the wallet manager.

the coin can be spent if
    a number N is the count of each K such that
        a key K is in [the spouse, the elder child,
                       the younger child]
        and the witness contains a signature by K
    and N >= 2
    and the coin has been confirmed for a number M blocks
    and M >= 52560.

the coin can be spent if
    the witness contains a signature by the third party
    and the coin has been confirmed for a number N blocks
    and N >= 65535.
```

</div>
</div>

<div class="apps"><b>Best known for</b> Bitcoin Core's wallet descriptors; the Liana wallet, for inheritance and recovery.</div>

<div class="checked">

**Checked against** an evaluator written from the specification (BIP 379), and a **Bitcoin test chain**: **361 of 361**; of 90 spends sent, the node accepted 16 and refused 74, as the twins say · **both ways**

</div>

<!--
52560 blocks is about one year. Miniscript is a condition (a belief rule, LE); Solidity and Daml are state and transitions (LPS).
-->

---

<!-- _class: demo -->

# Demo · A twin, live

1. **LE2**: **File ▸ Open…** the LegalRuleML file of section 29: the translator writes the twin, now
2. Scenario `unlicensed_trader`, query `obligations`: Alice's two penalties, and **why**
3. Scenario `licensed_trader`, query `prohibitions`: no answer, and **why not**
4. **LPS2**: **File ▸ Open…** Daml's `SimpleIou.daml`: its test script is the twin's scenario; **Run**, the **Timeline**

<span class="small">Script: demos/tour_demo.md · backup: the video demos/videos/demo1_tour.mp4, and the published twins</span>

<!--
Time: 0:40. Three minutes, no more. Steps 1 to 3 are exercise 1 of the hands-on, step 4 is exercise 3: the room sees them once, then does them, so go fast. Both originals are opened as they are, and translated on the spot: nothing is prepared in Logical English. Sign in to both editors before the talk (the translators are for signed-in visitors).
-->

---

# What the tour shows

<div class="big">

- The **same few ideas** come back in every family: conditions, exceptions, amounts, tables, obligations, events
- One readable language can carry all of them, **with the source beside it**
- A twin is **checked** against the source system's engine. A difference is a finding, about the twin or about the source
- Many twins go **both ways**: RuleSpec, Catala, RUML, LOMO, DMN, Rune, Ponens, Daml, Miniscript, LegalRuleML, and Solidity from LPS

</div>

<!--
Time: 0:42. Thirty seconds: this is Robert's second claim, the lingua franca, made concrete. First slide to cut if late.
-->

---

<!-- _class: divider -->

# 2 · Writing rules from ordinary language

A language model proposes, the engine checks, the scenarios decide

<!--
Time: 0:43. This part ends at 0:50.
Robert's third claim: LLMs can help to write LE. Here is how, without trusting the model.
-->

---

# Three steps, and who is responsible for each

<div class="cols">
<div class="box soft compact">

### 1 · The model proposes
A large language model reads the text and writes Logical English: templates, rules, a scenario.

### 2 · The engine checks
The LE **verifier** reads the draft and reports each problem, for example a sentence that matches no template. The model must correct each problem.

### 3 · The scenarios decide
You write the cases, with the answers that the text gives. The program must give those answers.

</div>
<div>

- The model **never gives the answer**. The program gives it, each time the same
- A good scenario comes from **the text and from a person**, not from the model that wrote the rules
- Each answer has an **explanation**: the rules and facts that make it true

> A language model is good at language. A logic program is a good place to keep rules.

</div>
</div>

<!--
The verifier is deterministic: it parses and checks. The model loops until the verifier is quiet, then the scenarios run.
If the scenarios fail, the person decides: was the draft wrong, or was my reading of the text wrong? That decision is the work of a legal knowledge engineer.
The tools in LE2: the LE Assistant (bottom panel), Write it in English (Scenario and Query Editors), the Contract Assistant (whole contracts and regulations). Models: Misc ▸ API Keys & Assistant Settings… (OpenAI, Anthropic, Google and others). The Contract Assistant now writes Prolog first and then Logical English; it needs a licence on the public server.
-->

---

<!-- _class: demo -->

# Demo · From a regulation to a tested program

<div class="copyable"><strong>EU Regulation 261/2004, Article 7(1)</strong>: compensation for a cancelled flight <span class="hint">⧉ copy</span><div class="more"><div class="more-head"><span>The request and the article, ready to paste into the LE Assistant</span><button type="button" class="copy-btn">Copy</button></div><pre class="copy-text">Write Logical English for this article. Use the templates "the distance of a flight is a number km", "a flight is intra-Community" and "a passenger is entitled to compensation of an amount for a flight". Add one scenario for each of the bands (a), (b) and (c), and one for an intra-Community flight of 4 000 km, with the answers the article gives.&#10;&#10;Regulation (EC) No 261/2004 of the European Parliament and of the Council of 11 February 2004, Article 7 (Right to compensation), paragraph 1.&#10;&#10;1. Where reference is made to this Article, passengers shall receive compensation amounting to:&#10;(a) EUR 250 for all flights of 1 500 kilometres or less;&#10;(b) EUR 400 for all intra-Community flights of more than 1 500 kilometres, and for all other flights between 1 500 and 3 500 kilometres;&#10;(c) EUR 600 for all flights not falling under (a) or (b).</pre></div></div>

1. Paste the article into the **LE Assistant**: *write the rules, and one scenario for each band*
2. Read the draft; the verifier's messages; the model's corrections
3. **Misc ▸ Run the Program's Tests…** — then change 1 500 km to 1 501 km in a scenario
4. The same article **in French**, drafted this morning, in **Français Logique**

<span class="small">Script and texts: demos/writing_demo.md · compare with the example `regulatory/eu261_integration` · <a href="demos/videos/demo2_writing.mp4" target="_blank" rel="noopener" title="The silent backup video of this demo">backup video</a></span>

<script>
/* The Copy button of the hidden panel (hover the line of the regulation): the request and the
   article, ready to paste into the LE Assistant. The clipboard API needs a secure context;
   a page opened from a file may not be one, so the older copy command is the fallback. */
(function () {
  if (window.__jurixCopy) return; window.__jurixCopy = true;
  document.addEventListener('click', function (ev) {
    var b = ev.target.closest && ev.target.closest('.copy-btn');
    if (!b) return;
    ev.preventDefault(); ev.stopPropagation();
    var text = b.closest('.more').querySelector('.copy-text').textContent;
    var done = function () { b.textContent = 'Copied ✓'; setTimeout(function () { b.textContent = 'Copy'; }, 1800); };
    var fallback = function () {
      var t = document.createElement('textarea'); t.value = text; t.style.position = 'fixed'; t.style.opacity = '0';
      document.body.appendChild(t); t.select();
      try { document.execCommand('copy'); done(); } catch (e) { b.textContent = 'Select the text and copy it'; }
      document.body.removeChild(t);
    };
    if (navigator.clipboard && window.isSecureContext) navigator.clipboard.writeText(text).then(done, fallback);
    else fallback();
  }, true);
})();
</script>

<!--
Time: 0:44. Four minutes. Step 4 is not live: open demos/eu261_drafted_fr.le, show the first sentence and run its tests (30 seconds).
If the network or the model is slow: open demos/eu261_drafted.le and show steps 2 and 3 on it.
-->

---

# The keywords are translated, not only the words

<div class="cols twin">
<div>

```
a person acquires British citizenship on a date
if the person is born in the UK on the date
    and the date is after commencement …
```

```
une personne acquiert la citoyenneté britannique à une date
si la personne naît au Royaume-Uni à la date
    et la date est postérieure à l'entrée en vigueur …
```

```
Eine Person erwirbt an einem Datum die britische Staatsangehörigkeit,
wenn die Person an dem Datum im Vereinigten Königreich geboren wurde
    und das Datum nach dem Inkrafttreten liegt …
```

</div>
<div>

- **Six languages**, one engine: English, French, German, Portuguese, Spanish, Italian
- **New: German**, with German word order (the verb at the end of a *wenn* clause)
- The first sentence says the language: `Die Zielsprache ist: prolog.`
- Answers and explanations come in the language of the program, in LE2 and LPS2

</div>
</div>

<!--
Time: 0:48. One minute.
Examples: moreExamples/citizenship, fr/citoyennete, de/staatsangehoerigkeit, pt/cidadania, es/ciudadania, it/cittadinanza. The guide: docs/user/guide/languages.md. English is complete, Portuguese a pilot, the others drafts.
The keywords, the system's templates, the messages and the editor's menus are all in CSV dictionaries; a new language is a new column. German needed more: after wenn, falls and dass the verb goes to the end of the clause, so a template is written as a main clause and read in the other word order too.
-->

---

<!-- _class: divider -->

# 3 · Hands-on

Fifteen minutes. We walk around the room: raise a hand

<!--
Time: 0:50. Ends at 1:05. Robert and Miguel walk around. Keep the next slide on the screen during the whole exercise.
At 0:57, say: "if you have not started exercise 2, start it now".
-->

---

# The exercises

<div class="cols wide-left">
<div>

1. **A LegalRuleML twin** · 6 minutes
   Open the original: the twin is written on the spot; ask *why* and *why not*
2. **Break a rule** · 8 minutes
   Remove one condition from section 29, run the tests, and explain which scenarios fail
3. **If you have time: a Daml twin** in LPS2
   Open the IOU contract, run its test script, then let the wrong party transfer it

**First:** sign in, with Google or GitHub · **More:** the same rule in French or German · ask the LE Assistant

</div>
<div class="center">

<img class="qr" src="images/qr-lab.svg" alt="QR code of the lab page">
<div class="qr-caption">the lab page: steps, links, answers</div>

<img class="qr" src="images/qr-le2.svg" alt="QR code of le2.logicalcontracts.com">
<div class="qr-caption">le2.logicalcontracts.com</div>

</div>
</div>

<!--
Common problems to watch for while walking:
- The query box is empty: choose the query from the list beside Query, not type it.
- "No answers": that is the point of why not; click "Why not".
- Exercise 2: the student deletes the line "and it is not the case that the party holds a credit licence" from rule ps1 (and puts the full stop after "a person"). Misc ▸ Run the Program's Tests… then shows 5 failures, all in scenario licensed_trader: Bob is forbidden, owes the penalties, and is in breach. The other 3 scenarios still pass. Good question for the student: Bob is now both permitted (ps2) and forbidden (ps1) — which rule should win? That is what LegalRuleML's defeasibility (overriding) is for. (Checked again on 1 December 2026 with runTestsFor.)
- "bob is in breach" appears several times in the failure list: one per violated norm.
- Exercise 3, in LPS2: the timeline is below the program; scroll. The refused transfer has a cross.
- Opening the original (File ▸ Open…): the translators are free, but the hosted editors ask the visitor to sign in with Google or GitHub first. A student who cannot sign in, or whose download fails, opens the published twin with the backup link of the lab page.
-->

---

<!-- _class: compact -->

# Limitations, and what you can do next

<div class="cols">
<div>

### What does not translate

- Code in the host language: Java in Drools, Python in OpenFisca, Liquid in Socotra. It stays as **TODO**, with its text
- Large real models are **preliminary**: Catala, OpenFisca
- Different defaults: Oracle Intelligent Advisor's *unknown* is read as *false* (<a href="https://le2.logicalcontracts.com/docs/user/integrations/oia#traps" target="_blank" rel="noopener">why, and what changes ↗</a>)
- Some twins cannot be published: licensing

</div>
<div>

### Next steps

- **Open your own rules**: File ▸ Open, in either editor, of a file of any of the 21 systems
- **Add the cases the twin has not met**: scenarios with expected answers, as in exercise 2
- **A twin is wrong?** Send us the file (a GitHub issue): we repair the translator, not the twin
- **Your system is missing?** The translators are open source: <a href="https://github.com/LogicalContractsOrg/LogicalEnglish2/tree/main/migration" target="_blank" rel="noopener">migration/ ↗</a> says what a new one needs

</div>
</div>

<!--
Time: 1:05. Two minutes, then the last slide, then the discussion.
-->

---

# Conclusion

<div class="cols wide-left">
<div>

- **Twenty-one systems of five families**, one readable language between them
- Each twin is **checked** against the source system engine, and keeps the source text provenance
- Language model **assistants** for drafting and validating LE.
- Can also run in a browser; **open source**, Apache 2.0 - **translators included**

</div>
<div class="center">

<img class="qr" src="images/qr-github.svg" alt="QR code of the GitHub organisation">
<div class="qr-caption">the source code</div>

</div>
</div>

<div class="small footnote-wide">

le2.logicalcontracts.com · lps2.logicalcontracts.com · github.com/LogicalContractsOrg

Special thanks to Jacinto Dávila, Fariba Sadri, Galileo Sartor, Andrew Noble, Bruce Mennell, Akber Datoo, John Cummins. [History](https://le2.logicalcontracts.com/docs/user/history).

</div>

<!--
Time: 1:07. Then the discussion, with Robert, until 1:20. 1:20 to 1:30 is slack.
-->
