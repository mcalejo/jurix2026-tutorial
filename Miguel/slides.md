---
marp: true
theme: jurix-practical
paginate: true
html: true
size: 16:9
title: The practical part — a tour, writing rules, hands-on
author: Miguel Calejo, Logical Contracts
footer: 'Logical English as a Lingua Franca · JURIX 2026 tutorial · Toulouse, 8 December 2026'
---

<!-- _class: title -->
<!-- _paginate: false -->
<!-- _footer: '' -->

<img class="logo" src="images/lc-logo.png" alt="Logical Contracts">

# Twenty-one rule systems, one readable language
## A tour, writing rules from ordinary language, and hands-on

Miguel Calejo · Logical Contracts
JURIX 2026 tutorial · Toulouse · 8 December 2026

<!--
The clock is the tutorial's clock: Robert's part is 0:00 to 0:30. Mine is 38 minutes:
- 0:30 Title and the lab page (1 minute).
- 0:31 The tour of twenty-one systems (12 minutes, with a 3-minute live demo).
- 0:43 Writing rules from ordinary language (7 minutes, a 4-minute live demo).
- 0:50 Hands-on (15 minutes). Robert and I walk around the room.
- 1:05 Limitations, and what to take home (3 minutes).
- 1:08 Discussion, until 1:20. 1:20 to 1:30 is slack: do not plan anything for it.
If Robert runs late, cut in this order: the "What the tour shows" slide, the languages slide, then exercise 3 of the hands-on (it is optional already). Never cut the hands-on below 12 minutes.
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

# 1 · A tour of twenty-one rule systems, in five families

For each system: a real program, its Logical English twin, and how we checked the twin

<!--
Time: 0:31. This part ends at 0:43.
The proposal said sixteen. Since then, five more: LOMO (EU law), RUML (German rulemaps), Excel workbooks, Ponens (policies for AI agents), and DMN counted on its own.
The pace is fast on purpose. The slides stay online, and the Migration Gallery has every number: nobody must read every line now.
-->

---

# How to read the tour

<div class="big">

A **twin** is the translation of a program of another system into Logical English (LE), or into LE for LPS when the program changes a state over time.

</div>

- A **translator** writes each twin: a program, not a language model. The same input gives the same twin
- What it cannot translate stays in the twin as a **TODO** comment, with the source text
- The twin carries **scenarios** with the answers of the **source system's own engine**. A scenario is a set of facts; its expected answers make it a test
- **File ▸ Show the Original…** shows the source beside the twin
- **New:** the translators are **open source** (Apache 2.0) since November

<!--
The key word is "checked". We do not claim that a twin is right because it reads well. We claim that it gives the same answers as the source system, on the cases we could run, and we say how many.
A twin and its ledger: the ledger lists what was translated, what was not, and why.
Open source: the folder migration/ of LogicalEnglish2 (and Deploy as Solidity, the Drools front end in LPS2). On the hosted editors, File ▸ Open of another system's file is free after signing in with Google or GitHub.
-->

---

# Five families, twenty-one systems

<div class="dense">

| Family | Systems | Twin in | Checked against |
|---|---|---|---|
| **Legal and academic formalisms** | LegalRuleML · s(CASP) and Prolog · Blawx · Epilog · L4 · LOMO | LE (L4 contracts, Epilog games: LPS) | SPINdle · s(CASP) · Blawx · EpilogJS · L4's evaluator · LOMO's own queries |
| **Rules as Code** for statutes, taxes, benefits | Axiom RuleSpec · PolicyEngine and OpenFisca · Catala · RUML | LE | each project's own engine, interpreter or tests |
| **Decision management** | Drools · DMN · Oracle Intelligent Advisor · Excel workbooks | LPS, LE | Drools · DMN's test kit · the projects' tests · Excel's saved values |
| **Industry configurations, finance, compliance** | Socotra · Oracle Insurance Policy Administration · Rune (Digital Regulatory Reporting) · Ponens | LE, LPS | reference runs · the reports DRR expects · Ponens' evaluator |
| **Ledgers and contracts** | Solidity · Daml · Bitcoin Miniscript | LPS, LE | the Ethereum record · a Canton sandbox · a Bitcoin test chain |

</div>

<!--
Twenty-one, counting PolicyEngine and OpenFisca as one, and s(CASP) and Prolog as one: the rows of the Migration Gallery (le2.logicalcontracts.com, Help ▸ the Migration Gallery; docs/user/integrations/gallery.md).
Public twins (the source licence allows it): LegalRuleML, s(CASP), Blawx, Epilog, L4, LOMO, RuleSpec, Catala, RUML, Drools, DMN, OIPA, one Excel workbook, Ponens, Solidity, Daml, Miniscript. Private (the licence of the source does not allow a changed copy): OpenFisca and PolicyEngine (AGPL), Oracle Intelligent Advisor projects, Socotra, Rune/DRR, six Excel workbooks. I show the private ones on slides only.
-->

---

# Legal and academic formalisms <span class="fam">1 of 5</span>

<div class="cols twin">
<div>

### LegalRuleML (OASIS standard), section 29 of an Australian credit act

```xml
<lrml:PrescriptiveStatement key="ps1">
 <ruleml:Rule key=":rule1" closure="universal">
  <ruleml:if> … <ruleml:Rel iri=":person"/> …
  <ruleml:then> … <lrml:Prohibition> …
     <ruleml:Rel iri=":engageCreditActivity"/> …
```

### The twin, in Logical English

```
rule ps1:
a party is forbidden that the party engages in a credit activity if
    the party is a person
    and it is not the case that the party holds a credit licence.
```

</div>
<div class="mid">

| System | Checked |
|---|---|
| LegalRuleML | SPINdle, 68 of 68 |
| s(CASP), Prolog | s(CASP), 21 of 21; round trip, 87 of 93 the same |
| Blawx | Blawx, 163 of 163 in 15 projects |
| Epilog | EpilogJS, 21 of 21; games 71 of 75 |
| L4 | L4's evaluator, 621 of 621 |
| **LOMO** | LOMO's 7 queries, 131 of 131 files; written back, 131 of 131 |

</div>
</div>

<!--
LegalRuleML: deontic (obligations, permissions, prohibitions) and defeasible rules. The deontic library of LE (deontic.le) gives "violated", "in breach" and reparations. This twin is the one of the hands-on.
s(CASP): constructive negation and abduction (Robert's conditional answers). Blawx: a visual Rules as Code tool on top of s(CASP). Epilog: Stanford CodeX's logic programs; the games become LPS. L4: rules into LE, contracts into LPS (87 of 95 contract runs).
LOMO, new (26 November): the European institutions' Legal Obligation Metadata Ontology. A LOMO description says who is bound by which provision of EU law, from when, but not the conditions. The twin is a register in LE; the conditions are written in LE beside it; and 93 of LE2's 99 programs that cite provisions export as valid LOMO descriptions. Relevant to this audience: ask afterwards.
Numbers: the Migration Gallery, status 24 November 2026.
-->

---

# Rules as Code for statutes, taxes and benefits <span class="fam">2 of 5</span>

<div class="cols twin">
<div>

### Axiom RuleSpec, the US food stamps (SNAP) maximum allotment

```yaml
formula: |-
  snap_maximum_allotment_table[max(min(household_size, 8), 1)]
  + (max(household_size - 8, 0) * snap_maximum_allotment_additional_member)
```

### The twin

```
the snap maximum allotment of a household is an amount N if
    … and the minimum of M and 8 is a number K
    and the maximum of K and 1 is a number P
    and the snap maximum allotment table for P is an amount Q …
    and N = Q + T * R.
```

</div>
<div class="mid">

| System | Checked |
|---|---|
| Axiom RuleSpec | Axiom's engine, 788 of 788; written back, 38 of 40, 2 refused |
| PolicyEngine, OpenFisca | the models' engines, 719 of 774; French income tax 2,286 of 2,302 |
| Catala | Catala's interpreter, 129 of 129; written back, 42 of 42 |
| **RUML** | RUML's tests and generated cases, 3,508 of 3,508; written back, 80 of 80 |

<span class="small">Catala twins also exist in **Français Logique**, the French variant of LE; RUML's rulemaps of German law keep their German terms (<code>the Pflegegrad of a case</code>).</span>

</div>
</div>

<!--
These systems compute amounts and eligibility: taxes and benefits. The twin keeps the arithmetic, and each step of the arithmetic is a sentence that an explanation can show.
"Written back": LE to RuleSpec, to Catala, to RUML exist. A twin that cannot be written back faithfully is refused, not approximated.
OpenFisca and PolicyEngine: 6 programmes of 3 models; the 55 differences are listed in each twin's ledger. Twins private (AGPL).
RUML, new (24 November): the Rulemapping Logic Format of Law as Code Institut, Berlin: rulemaps of German law. 80 rulemaps, from the specification's examples and RUML's conformance tests. LE also evaluates a rulemap; it does not claim conformance.
-->

---

# Decision management and business rules <span class="fam">3 of 5</span>

<div class="cols twin">
<div>

### Drools, a rule of its insurance example

```java
rule "young drivers are high risk"
  when Driver( $name : name, age == "young" )
       not Policy( driver == $name )
  then insert(new Policy($name, "high"));
```

### The twin, in Logical English for LPS

```
if there is a driver called a name with age young and record a record
    and it is not the case that
        there is a policy for the name with band a band
then a policy starts for the name with band high.
```

</div>
<div class="mid">

- Drools changes a **working memory**. The twin changes **the world**: `insert` is an event, with a causal law
- **DMN** decision tables stay tables in LE, with their hit policy

| System | Checked |
|---|---|
| Drools | a Drools session, same final memory 5 of 5 |
| DMN | its test kit, 138 of 138; written back, 422 of 424 |
| Oracle Intelligent Advisor | the projects' tests, 475 of 476 |
| **Excel workbooks** | the values Excel saved, 2,588 in 7 workbooks |

</div>
</div>

<!--
This is where LPS (Robert's goal rules) is necessary: a production rule system is reactive, so its twin is reactive rules in LPS. When the rules only insert facts, the translator also writes a decision with no time.
DMN: TCK level 2 138/138, Benefit Decision Toolkit 195/195, Dutch RONL models 399/399; generated cases on Camunda 7 and Drools. LE → DMN 1.6: 422 of 424 TCK cases on Drools (the 2 others: a date that is the text "anders").
Oracle Intelligent Advisor: 475 of 476 in the 2 public projects with test files. The one difference is OIA's "unknown": LE reads a missing answer as false. The private corpus of 15 projects (4 of them written by us) gives 953 of 953. Twins private.
Excel, new: a workbook's formulas become rules; one public workbook (the US Medical Loss Ratio calculator) is a published twin.
-->

---

# Industry configurations, finance and compliance <span class="fam">4 of 5</span>

<div class="cols twin">
<div>

### Oracle Insurance Policy Administration, a "math variable"

```xml
<MathVariable VARIABLENAME="InGraceMV" TYPE="IIF"
  EXPRESSION="DaysPastDueMV > 0 And DaysPastDueMV <= GracePeriodDaysMV">
  YesMV,NoMV
```

### The twin

```
rule in_grace with provenance "GraceCheck/Transaction.xml"
                         at MathVariable InGraceMV:
the in grace of an activity is a value if
    the days past due of the activity is a number N
    and the grace period days of the plan is a number M
    and N > 0 and N <= M and the value is equal to "Yes"
    otherwise … the value is equal to "No".
```

</div>
<div class="mid">

| System | Checked |
|---|---|
| Socotra | a reference run of its scripts, 992 of 992 |
| OIPA | an independent calculator, 103 of 103 |
| Rune (DRR) | the reports DRR expects: 99.1% of 103,504 fields; written back, 2,197 of 2,249 reports identical |
| **Ponens** | Ponens' evaluator, 11,236 of 11,236 verdicts; written back, the same |

<span class="small">**Rune**: what a bank must report to a regulator, for each derivatives trade. **Ponens**: policies (from ESMA, NIST, IOSCO texts…) that check what an AI agent did in a session.</span>

</div>
</div>

<!--
"Rules" in industry are often configuration: XML, YAML, templates. The twin gives each rule a sentence and a provenance: the file and the element it came from.
Socotra and Rune twins are private (licences). OIPA twins are public; the calculator is ours, from Oracle's public guide: the twins were not run on OIPA.
Ponens: 212 of 213 policies, each on 53 traces; the twins are LE for LPS, in LPS2. A good bridge to Robert's goal rules: a policy on an agent's trace is a constraint over time.
-->

---

# Ledgers and contracts <span class="fam">5 of 5</span>

<div class="cols twin">
<div>

### Bitcoin Miniscript, an inheritance wallet (Liana)

```
or(99@pk(manager),
   or(9@and(thresh(2,pk(spouse),pk(first_child),pk(second_child)),
            older(52560)),
      and(pk(third_party),older(65535))))
```

### The twin

```
the coin can be spent if
    a number N is the count of each K such that
        a key K is in [the spouse, the elder child, the younger child]
        and the witness contains a signature by K
    and N >= 2
    and the coin has been confirmed for a number M blocks
    and M >= 52560.
```

</div>
<div class="mid">

| System | Twin | Checked |
|---|---|---|
| Solidity | LPS | the Ethereum record, a USD Coin history, 849 of 849 |
| Daml | LPS | a Canton sandbox, 18 of 22 scripts; written back |
| Miniscript | LE | a Bitcoin test chain and the specification, 361 of 361 |

- **Refusal is a feature**: when the way back cannot keep the meaning, the exporter says no, and says why

</div>
</div>

<!--
52560 blocks is about one year. The family shows Robert's two kinds of rules: Miniscript is a condition (a belief rule, LE); Solidity and Daml are state and transitions (goal rules and causal laws, LPS, with constraints such as "it must not be true that a party other than the owner pauses the token").
Daml: the other 4 scripts are explained in the guide. LPS2 can also deploy an LPS program as Solidity (open source now, in LPS2).
-->

---

<!-- _class: demo -->

# Demo · A twin, live

1. **LE2**: the LegalRuleML twin of section 29; **File ▸ Show the Original…**
2. Scenario `unlicensed_trader`, query `obligations`: Alice's two penalties, and **why**
3. Scenario `licensed_trader`, query `prohibitions`: no answer, and **why not**
4. **LPS2**: the Drools fire alarm, **Run**, the **Timeline**

<span class="small">Script: demos/tour_demo.md · backup: the screenshots in demos/shots/</span>

<!--
Time: 0:40. Three minutes, no more. Steps 1 to 3 are exercise 1 of the hands-on: the room sees them once, then does them, so go fast.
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

**EU Regulation 261/2004, Article 7(1)**: compensation for a cancelled flight

1. Paste the article into the **LE Assistant**: *write the rules, and one scenario for each band*
2. Read the draft; the verifier's messages; the model's corrections
3. **Misc ▸ Run the Program's Tests…** — then change 1 500 km to 1 501 km in a scenario
4. The same article **in French**, drafted this morning, in **Français Logique**

<span class="small">Script and texts: demos/writing_demo.md · compare with the example `regulatory/eu261_integration`</span>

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
   Open it, read the original, ask *why* and *why not*
2. **Break a rule** · 8 minutes
   Remove one condition from section 29, run the tests, and explain which scenarios fail
3. **If you have time: a Drools twin** in LPS2
   Run the fire alarm, read the timeline, ask which rule made the alarm go on

**More:** sign in, and open a LegalRuleML or Drools file yourself · the same rule in French or German · ask the LE Assistant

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
- Exercise 3, in LPS2: the timeline is below the program; scroll.
- Opening one's own file (File ▸ Open…, Import from Another System…): the translators are free, but the hosted editor asks the visitor to sign in with Google or GitHub first.
-->

---

# Limitations, and open questions

<div class="cols">
<div>

### What does not translate

- Code in the host language: Java in Drools, Python in OpenFisca, Liquid in Socotra. It stays as **TODO**, with its text
- Large real models are **preliminary**: Catala, OpenFisca
- Different defaults: Oracle Intelligent Advisor's *unknown* is read as *false*
- Some twins cannot be published: the source's licence

</div>
<div>

### Open questions

- A twin agrees **on the cases we could run**. Who writes the other cases?
- Is Logical English readable for lawyers who do not program? Robert's first claim, still to measure
- Conflicts between rules (exercise 2): defeasibility, in LE itself or in each source
- A lingua franca needs **other people's** translators too

</div>
</div>

<!--
Time: 1:05. Two minutes, then the last slide, then the discussion.
-->

---

# What to take home

<div class="cols wide-left">
<div>

- **Twenty-one systems, five families**, one readable language between them
- Each twin is **checked** against the source system, and keeps the source beside it
- A language model **drafts**; the engine and **your scenarios** decide
- All of it runs in a browser, **open source** under the Apache 2.0 licence, **translators included**

<span class="small">le2.logicalcontracts.com · lps2.logicalcontracts.com · github.com/LogicalContractsOrg · the Migration Gallery: Help menu of LE2</span>

</div>
<div class="center">

<img class="qr" src="images/qr-github.svg" alt="QR code of the GitHub organisation">
<div class="qr-caption">the source code</div>

</div>
</div>

<!--
Time: 1:07. Then the discussion, with Robert, until 1:20. 1:20 to 1:30 is slack.
-->
