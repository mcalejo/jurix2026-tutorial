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

| Family | Systems | Twin in |
|---|---|---|
| **Legal and academic formalisms** | LegalRuleML · s(CASP) and Prolog · Blawx · Epilog · L4 · LOMO | LE (L4 contracts, Epilog games: LPS) |
| **Rules as Code** for statutes, taxes, benefits | Axiom RuleSpec · PolicyEngine and OpenFisca · Catala · RUML | LE |
| **Decision management** | Drools · DMN · Oracle Intelligent Advisor · Excel workbooks | LPS, LE |
| **Industry configurations, finance, compliance** | Socotra · Oracle Insurance Policy Administration · Rune (Digital Regulatory Reporting) · Ponens | LE, LPS |
| **Ledgers and contracts** | Solidity · Daml · Bitcoin Miniscript | LPS, LE |

</div>

<div class="maplink">The ideas that the 21 systems share, as a map: <a href="https://le2.logicalcontracts.com/docs/user/integrations/systems-map.html">le2.logicalcontracts.com/docs/user/integrations/systems-map.html ↗</a></div>

<!--
Twenty-one, counting PolicyEngine and OpenFisca as one, and s(CASP) and Prolog as one: the rows of the Migration Gallery (le2.logicalcontracts.com, Help ▸ the Migration Gallery; docs/user/integrations/gallery.md).
Public twins (the source licence allows it): LegalRuleML, s(CASP), Blawx, Epilog, L4, LOMO, RuleSpec, Catala, RUML, Drools, DMN, OIPA, one Excel workbook, Ponens, Solidity, Daml, Miniscript. Private (the licence of the source does not allow a changed copy): OpenFisca and PolicyEngine (AGPL), Oracle Intelligent Advisor projects, Socotra, Rune/DRR, six Excel workbooks. I show the private ones on slides only.
-->

---

<!-- _class: sys -->

# LegalRuleML <a class="doc" href="https://le2.logicalcontracts.com/docs/user/integrations/legalruleml">guide ↗</a>

<div class="sub"><span class="fam">1 of 21 · Legal and academic formalisms</span> section 29 of an Australian credit act</div>

<div class="cols twin">
<div>

### The original · the OASIS standard, in XML: prescriptive statement ps1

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

rule reparation_1_1:
a party is obliged that the party pays 200 penalty units if
    the prohibition of the party that the party engages
        in a credit activity is violated.
```

</div>
</div>

<div class="checked">

**Checked against** **SPINdle**, the defeasible logic reasoner that tested the standard, on a theory written from each example: **68 of 68** answers in 7 examples · **both ways**

</div>

<!--
The condition "without a credit licence" is not in ps1: it comes from the Override of ps1 by ps2 (the permission of a licensee), elsewhere in the document. Deontic templates come from the library deontic.le: "violated", "in breach", reparations. The reparation chain is LegalRuleML's SuborderList. This twin is the one of the hands-on.
-->

---

<!-- _class: sys -->

# s(CASP) and Prolog <a class="doc" href="https://le2.logicalcontracts.com/docs/user/integrations/scasp">guide ↗</a>

<div class="sub"><span class="fam">2 of 21 · Legal and academic formalisms</span> birds that fly, and birds that do not</div>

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

<div class="checked">

**Checked against** **s(CASP)** itself: **21 of 21** answers, 2 more waiting · **both ways**: 93 LE examples written as s(CASP) and read again, 87 give the same program

</div>

<!--
Two negations: "not ab(X)" is negation as failure; "-flies" is classical (strong) negation, which LE writes with the "opposite" of a template. s(CASP) also gives constructive negation and abduction: Robert's conditional answers.
-->

---

<!-- _class: sys -->

# Blawx <a class="doc" href="https://le2.logicalcontracts.com/docs/user/integrations/blawx">guide ↗</a>

<div class="sub"><span class="fam">3 of 21 · Legal and academic formalisms</span> the New Bird Act: sections that defeat each other</div>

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

<div class="checked">

**Checked against** the reasoner of **Blawx v1** (its s(CASP) program, run with the s(CASP) library of SWI-Prolog): **163 of 163** answers in 15 projects

</div>

<!--
A Blawx author draws blocks; the project file keeps the s(CASP) that Blawx generates for each section, and the translator reads that. The "…" stands for 11 generated declaration lines. Defeat between sections becomes a guard in the defeated rule (section_2).
-->

---

<!-- _class: sys -->

# Epilog <a class="doc" href="https://le2.logicalcontracts.com/docs/user/integrations/epilog">guide ↗</a>

<div class="sub"><span class="fam">4 of 21 · Legal and academic formalisms</span> a move of tic-tac-toe, as causal laws</div>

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

<div class="checked">

**Checked against** **EpilogJS**: **21 of 21** query answers in 6 rulesets; **71 of 75** games and 2 programs with operations end in the state of EpilogJS

</div>

<!--
Epilog, from Stanford CodeX, keeps facts, rules that derive facts, and operations that change the facts apart. Rulesets become LE; operations become causal laws of LE for LPS, run in LPS2.
-->

---

<!-- _class: sys -->

# L4 <a class="doc" href="https://le2.logicalcontracts.com/docs/user/integrations/l4">guide ↗</a>

<div class="sub"><span class="fam">5 of 21 · Legal and academic formalisms</span> an eligibility rule, from the first tutorial of L4</div>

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

<div class="checked">

**Checked against** the evaluator of **L4** (April 2026): **621 of 621** rule answers; contracts in LE for LPS: **87 of 95** runs end where L4 ends

</div>

<!--
L4, from Singapore Management University (Legalese), is typed and functional. Rules become LE; contracts (MUST, MAY, SHANT, HENCE, LEST) become LE for LPS. The contract twins are too long for a slide.
-->

---

<!-- _class: sys -->

# LOMO <a class="doc" href="https://le2.logicalcontracts.com/docs/user/integrations/lomo">guide ↗</a>

<div class="sub"><span class="fam">6 of 21 · Legal and academic formalisms</span> who must transpose the EU Accounting Directive, and by when</div>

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

<div class="checked">

**Checked against** LOMO's own **7 search queries** (rdflib): the same 1,977 rows, **131 of 131** files; its validity rules (pySHACL): the same 166 results · **both ways**: 131 of 131

</div>

<!--
LOMO, new (26 November): the Legal Obligation Metadata Ontology of the European institutions. A description says who is bound, by which provision, from when, but not the conditions. The twin is a register; the conditions are written in LE beside it. 93 of LE2's 99 programs that cite provisions export as valid descriptions. The legalText string is one line in the source. One fact (the rule's own address) is left out here.
-->

---

<!-- _class: sys -->

# Axiom RuleSpec <a class="doc" href="https://le2.logicalcontracts.com/docs/user/integrations/rulespec">guide ↗</a>

<div class="sub"><span class="fam">7 of 21 · Rules as Code</span> the maximum allotment of the US food stamps (SNAP)</div>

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

<div class="checked">

**Checked against** the engine of **Axiom**: **788 of 788** answers in 40 programs · **both ways**: written back, 38 of 40 pass on Axiom, 2 refused with the reasons

</div>

<!--
Every value has dated versions (effective_from) and a source; the twin keeps the date as a condition on the calculation date, and each step of the arithmetic is a sentence that an explanation can show.
-->

---

<!-- _class: sys -->

# PolicyEngine and OpenFisca <a class="doc" href="https://le2.logicalcontracts.com/docs/user/integrations/openfisca">guide ↗</a>

<div class="sub"><span class="fam">8 of 21 · Rules as Code</span> income tax in the country template</div>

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

<div class="checked">

**Checked against** the engines of the models: **719 of 774** test answers in 6 programmes of 3 models (the 55 differences are in the ledgers); French income tax **2,286 of 2,302** · twins private (AGPL)

</div>

<!--
The parameter taxes.income_tax_rate becomes dated rules elsewhere in the twin. Entities (person, household) and periods (month, year) are what is characteristic of OpenFisca. Twins private: the AGPL licence of the models would apply to them.
-->

---

<!-- _class: sys -->

# Catala <a class="doc" href="https://le2.logicalcontracts.com/docs/user/integrations/catala">guide ↗</a>

<div class="sub"><span class="fam">9 of 21 · Rules as Code</span> US tax code §132, the employee discount</div>

<div class="cols twin">
<div>

### The original · a paragraph of the law, and its Catala beneath it (literate programming)

~~~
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
rule employee_discount with provenance
    "(3) Employee discount defined":
the employee discount is an amount N if
    the customer price is an amount M
    and the employee price is an amount K
    and N = M - K.
```

</div>
</div>

<div class="checked">

**Checked against** the interpreter of **Catala**: **129 of 129** in 9 programs, 15 more waiting · **both ways**: 4 programs written back, 42 of 42 tests pass, 2 refused

</div>

<!--
Catala twins also exist in Français Logique (the SMIC example of the gallery). The assertion is not translated yet: the twin does not check a program's assertions about its own values.
-->

---

<!-- _class: sys -->

# RUML <a class="doc" href="https://le2.logicalcontracts.com/docs/user/integrations/ruml">guide ↗</a>

<div class="sub"><span class="fam">10 of 21 · Rules as Code</span> a hardship rulemap of German law</div>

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

<div class="checked">

**Checked against** RUML's **103 evaluation tests** and generated cases: **3,508 of 3,508** in 80 rulemaps · **both ways**: 80 of 80 rulemaps give the same results

</div>

<!--
RUML, new (24 November): the Rulemapping Logic Format of Law as Code Institut, Berlin. A rulemap is a tree of yes-or-no questions; answers are true, false or undefined. The rulemaps keep their German terms. One more rule ("is decided") is not shown. LE also evaluates a rulemap; it does not claim conformance.
-->

---

<!-- _class: sys -->

# Drools <a class="doc" href="https://lps2.logicalcontracts.com/docs/user/integrations/drools">guide ↗</a>

<div class="sub"><span class="fam">11 of 21 · Decision management</span> young drivers are high risk</div>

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

<div class="checked">

**Checked against** a session of **Drools 10.2**: **5 of 5** small rule bases end with the same working memory as Drools · the Java code in the rules is not translated

</div>

<!--
Drools changes a working memory. The twin changes the world: insert is an event, with a causal law. This is where LPS (Robert's goal rules) is necessary: a production rule system is reactive.
-->

---

<!-- _class: sys -->

# DMN <a class="doc" href="https://le2.logicalcontracts.com/docs/user/integrations/dmn">guide ↗</a>

<div class="sub"><span class="fam">12 of 21 · Decision management</span> a decision table with the RULE ORDER hit policy</div>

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

<div class="checked">

**Checked against** the expected results of the **DMN TCK**: **138 of 138**; Benefit Decision Toolkit 195 of 195; Dutch RONL models 399 of 399 on Camunda 7 and Drools · **both ways**: 422 of 424 TCK cases on Drools

</div>

<!--
A decision table stays a table in LE, with its hit policy ("with all matches" for RULE ORDER). LE to DMN 1.6: the 2 other TCK cases are a date that is the text "anders".
-->

---

<!-- _class: sys -->

# Oracle Intelligent Advisor <a class="doc" href="https://le2.logicalcontracts.com/docs/user/integrations/oia">guide ↗</a>

<div class="sub"><span class="fam">13 of 21 · Decision management</span> GST at the settlement of an Australian home sale</div>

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

<div class="checked">

**Checked against** the **projects' own tests**: **475 of 476** in the 2 public projects with test files; the one difference is OIA's *unknown*, read as false · twins private

</div>

<!--
OIA rules are written in Word in the words of the policy; the Word levels become and/or. The private corpus of 15 projects (4 written by us) gives 953 of 953. Twins private: the projects state no licence.
-->

---

<!-- _class: sys -->

# Excel workbooks <a class="doc" href="https://le2.logicalcontracts.com/docs/user/integrations/spreadsheets">guide ↗</a>

<div class="sub"><span class="fam">14 of 21 · Decision management</span> the US Medical Loss Ratio rebate calculator</div>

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

<div class="checked">

**Checked against** the **values Excel saved**, and new cases calculated by Formualizer: **2,588** values in 7 workbooks agree, 484 more waiting; this published workbook **854 of 854**

</div>

<!--
The names of the twin come from the labels of the rows and columns: they read awkwardly, but each one is a place in the workbook. Six of the seven workbooks state no licence: their twins are private.
-->

---

<!-- _class: sys -->

# Socotra <a class="doc" href="https://le2.logicalcontracts.com/docs/user/integrations/socotra">guide ↗</a>

<div class="sub"><span class="fam">15 of 21 · Industry, finance, compliance</span> the liability premium of a homeowners policy</div>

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

<div class="checked">

**Checked against** the **Liquid scripts** of the products, run by a separate Liquid interpreter on generated quotes: **992 of 992**, 100 more waiting, 17 products · twins private

</div>

<!--
The provenance headers (the script and its lines) are left out here. The twins were not run on the platform of Socotra. Twins private: the product library states no licence.
-->

---

<!-- _class: sys -->

# Oracle Insurance Policy Administration <a class="doc" href="https://le2.logicalcontracts.com/docs/user/integrations/oipa">guide ↗</a>

<div class="sub"><span class="fam">16 of 21 · Industry, finance, compliance</span> the grace-period check of a term life policy</div>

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

<div class="checked">

**Checked against** a **calculator** of the transaction formulas that we wrote from Oracle's public configuration guide (not Oracle's engine): **103 of 103** values in 6 transactions

</div>

<!--
"Rules" in industry are often configuration: XML, YAML, templates. The twin gives each rule a sentence and a provenance: the file and the element it came from. The 6 transactions are ours, not Oracle's.
-->

---

<!-- _class: sys -->

# Rune (Digital Regulatory Reporting) <a class="doc" href="https://le2.logicalcontracts.com/docs/user/integrations/rune">guide ↗</a>

<div class="sub"><span class="fam">17 of 21 · Industry, finance, compliance</span> a field of the ASIC derivatives trade report</div>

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

<div class="checked">

**Checked against** the **expected reports of DRR's test pack**: **99.1%** of 103,504 fields in 28 reports · **both ways**: 2,197 of 2,249 reports identical on DRR's engine · twins private

</div>

<!--
Rune is the language of the Common Domain Model (FINOS) and of ISDA's Digital Regulatory Reporting: what a bank must report to a regulator, for each derivatives trade. Twins private: DRR may be shared only without changes.
-->

---

<!-- _class: sys -->

# Ponens <a class="doc" href="https://lps2.logicalcontracts.com/docs/user/integrations/ponens">guide ↗</a>

<div class="sub"><span class="fam">18 of 21 · Industry, finance, compliance</span> "approval before deploy": a policy on what an AI agent did</div>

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
step a step meets "an earlier step is a UserApproval"
        at a time if
    step a second step has ended at the time
    and the second step < the step
    and step the second step was a UserApproval at the time.

% approval_before_deploy (error): G(Deploy → P UserApproval)
when step a step ends
    and step the step was a Deploy
    and it is not the case that step the step meets
        "an earlier step is a UserApproval"
then the policy approval_before_deploy is broken at step
        the step.
```

</div>
</div>

<div class="checked">

**Checked against** `ponens trace check`, the evaluator of **Ponens**: **11,236 of 11,236** verdicts (212 policies × 53 traces) · **both ways**: the same 11,236

</div>

<!--
Ponens policies are temporal formulas over the trace of an agent's session: G = always, P = previously. The packs follow ESMA, NIST, IOSCO texts. A good bridge to Robert's goal rules: a policy on a trace is a constraint over time.
-->

---

<!-- _class: sys -->

# Solidity <a class="doc" href="https://lps2.logicalcontracts.com/docs/user/integrations/solidity">guide ↗</a>

<div class="sub"><span class="fam">19 of 21 · Ledgers and contracts</span> removing a minter from the USD Coin contract</div>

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

<div class="checked">

**Checked against** the **Ethereum main network**: 822 logged USDC transfers, mints and burns replayed as calls, **849 of 849** values agree · **both ways**: back via the Solidity compiler and an EVM

</div>

<!--
A revert becomes a constraint (it must not be true that…); each write becomes a causal law. LPS2 can also deploy an LPS program as Solidity (open source now).
-->

---

<!-- _class: sys -->

# Daml <a class="doc" href="https://lps2.logicalcontracts.com/docs/user/integrations/daml">guide ↗</a>

<div class="sub"><span class="fam">20 of 21 · Ledgers and contracts</span> an IOU that its owner can transfer</div>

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

<div class="checked">

**Checked against** a **Canton sandbox**: **18 of 22** scripts end with exactly Daml's active contracts (the guide explains the other 4) · **both ways**: 22 of 22 exported

</div>

<!--
signatory, observer, controller: who signs, who sees, who may act. The controller becomes a constraint; the choice becomes a causal law that creates a new contract and archives the old one.
-->

---

<!-- _class: sys -->

# Bitcoin Miniscript <a class="doc" href="https://le2.logicalcontracts.com/docs/user/integrations/miniscript">guide ↗</a>

<div class="sub"><span class="fam">21 of 21 · Ledgers and contracts</span> an inheritance wallet (Liana)</div>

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

<div class="checked">

**Checked against** an evaluator written from the specification (BIP 379), and a **Bitcoin test chain**: **361 of 361**; of 90 spends sent, the node accepted 16 and refused 74, as the twins say · **both ways**

</div>

<!--
52560 blocks is about one year. Miniscript is a condition (a belief rule, LE); Solidity and Daml are state and transitions (LPS).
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
