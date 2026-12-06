# Logical English as a Lingua Franca for Representing and Reasoning with Legal and Business Rules

<a href="https://mcalejo.github.io/jurix2026-tutorial/"><img src="qr.svg" alt="QR code linking to https://mcalejo.github.io/jurix2026-tutorial/" width="160"></a>

**You may want to use this link: [https://mcalejo.github.io/jurix2026-tutorial/](https://mcalejo.github.io/jurix2026-tutorial/)**

A 90-minute spotlight tutorial at [JURIX 2026](https://www.irit.fr/jurix2026/), the 39th International Conference on Legal Knowledge and Information Systems.

| | |
|---|---|
| **When** | Tuesday 8 December 2026, the workshop and tutorial day of JURIX 2026: 15:50 to 17:25 (the fourth session). |
| **Where** | Toulouse, France, in person, room ME302. |
| **Length** | 90 minutes |
| **Registration** | Through the [JURIX 2026 conference registration](https://www.irit.fr/jurix2026/). |

## Presented by
Robert Kowalski (Imperial College London) and Miguel Calejo (AINexus and Logical Contracts)

## Abstract

Legal rules and business rules can be written in many different computer-executable rule languages. Most of these languages employ a mathematical syntax, which makes them convenient for computer implementation, but makes it hard for stakeholders without technical training to understand. It also makes it hard to compare the same application written in different languages, and to understand whether the differences come from the different notations or from some deeper conceptual level.

This tutorial presents Logical English  (LE) and Logic Production System (LPS), as a uniform, human-oriented, computer-executable language, in which the features of many other rule languages are included and combined. The tutorial will present LE and LPS, and show how rules and programs written in sixteen different rule languages can be translated into and executed in LE and LPS.

## Why this tutorial

Different communities working in computational law and related fields use different rule languages: The standards community uses LegalRuleML. Logic programmers use s(CASP) and Prolog. The Rules as Code community uses Blawx, and Stanford CodeX uses Epilog. Decision management uses Drools rule files and decision tables, and industry uses Oracle Intelligent Advisor and insurance product configurations. The blockchain world uses Solidity, Daml and Bitcoin Miniscript. Etc. Each of these language is suitable for its own field, but together they make comparing, reusing, migrating and scrutinising rules very difficult.

Logical English (LE) incorporates the knowledge representation and problem solving features of other rule languages, while employing a controlled natural language syntax that can be read and understood without any technical training. LE represents knowledge at a level of abstraction above other rule languages, so it can serve as a common language for interchanging knowledge between them. Logic Production Systems (LPS) extends Logical English with events and actions that change the state of the world over time.

The tutorial shows translations into LE or LPS of example programs from sixteen rule languages. Each of the translations was checked and validated against the source system's own inference engine or against an independent reference. 

By showing how different rule languages can be translated into a common controlled natural language, the tutorial will give a comparative overview of different rule systems that would be otherwise hard to compare. 

## What you will learn

1. To read and write Logical English, and Logical English for LPS.
2. To recognise the main features of the rule languages of the tour, twenty-one systems in five families.
3. How a controlled natural language can serve as a common language between different rule languages.
4. To run the examples yourself, with open tools in your browser, translators included.

## Preliminary Programme...

| Topic |
|---|
|**Rule languages.** Two kinds of rules: rules that state beliefs, written as logic programs, and rules that produce behaviour, written as reactive rules (or integrity constraints).|
|**Controlled natural language and Logical English.** Templates and sentences; facts, rules and questions; scenarios that include the answers they expect, and so serve as tests; explanations of why an answer holds and why an answer does not hold; citations of the source text; conditional answers.|
|**Logic Production Systems.** Events, fluents (facts that change over time), causal laws, constraints, and the timeline. |
|**A tour of  sixteen rule languages, in  five families**, live. *Legal and academic formalisms:* LegalRuleML, s(CASP) and Prolog, Blawx, Epilog, L4. *Rules as Code for statutes, taxes and benefits:* Axiom RuleSpec, PolicyEngine and OpenFisca, Catala. *Decision management and business rules:* Drools rule files and their decision tables, Oracle Intelligent Advisor. *Industry configurations and financial regulation:* Socotra, Oracle Insurance Policy Administration, and Rune, the language of the derivatives industry's Digital Regulatory Reporting rules. *Ledgers and contracts:* Solidity, Daml, Bitcoin Miniscript. For each language: an example in the language and a translation of the example into LE, together with documentation about how the translation was checked.|
|**Writing rules from ordinary language.** Drafting LE and LPS from English or French text with a language model assistant: a three step procedure during which the language model proposes, the engine checks, and the scenarios decide. Variants of LE in four other natural languages, French, Portuguese, Spanish and Italian.|
|**Hands-on.**  During which attendees open a LegalRuleML file in the browser editor, run the translation, ask *why* and *why not*, and change a rule until a scenario fails; then, if there is time, run a Daml contract as events in time in the LPS editor.|
|**Limitations**, what does not translate, open questions, and discussion.|

## ...and the Actual Programme

| Time | Part | Who | Materials |
|---|---|---|---|
| 0:00 | **Logical English as a lingua franca for goals and beliefs.** Belief rules (logic programs) and goal rules (Logic Production Systems); the London Underground emergency notice in LE and in LPS, live; abductive logic programming and conditional answers; three kinds of goals | Robert Kowalski | [Slides](https://docs.google.com/presentation/d/1SAB8fGQM-WktzDI32dR6UQO2j7laS7O-BPNvtB1gfCQ/edit?usp=sharing); [Powerpoint](Bob/LEandLPS.pptx) (handcrafted) |
| 0:30 | **A tour of twenty-one rule systems, in five families**, with a live demonstration | Miguel Calejo | [slides](Miguel/slides.html) (with Claude Code) |
| 0:43 | **Writing rules from ordinary language**, live; Logical English in six languages | Miguel Calejo | |
| 0:50 | **Hands-on**, 15 minutes | both, in the room | [the lab page](Miguel/lab/index.html) |
| 1:05 | **Limitations, and what you can do next** | Miguel Calejo | |
| 1:08 | **Discussion** | both | |
| 1:20 | Ten minutes of slack | | |

Since the proposal, the number of systems has grown from sixteen to twenty-one:
LOMO (the Legal Obligation Metadata Ontology of the European institutions),
RUML (rulemaps of German law), Excel workbooks and Ponens (policies on what an AI
agent did) have joined, and DMN is now counted on its own. The translators
have also become open source. The
[Migration Gallery](https://le2.logicalcontracts.com/docs/user/integrations/gallery)
lists every system, what its twins were checked against, and the result.

## Who should attend

Researchers in artificial intelligence and law, legal knowledge engineers, Rules as Code practitioners in government, standards makers, logic programmers, and people in industry who look after large sets of rules. Lawyers and policy makers who do not program.

**Prerequisites.** None, beyond a proficiency in English. Some knowledge of logic programming or of a rule engine might be useful, but is not assumed. No knowledge of Logical English, LPS or any of the other rule languages is needed.

**What to bring.** For the hands-on part, a laptop with a web browser. Nothing needs to be installed. Demo recording will be shown for anyone without a laptop.

## Tools and materials

- **Logical English**: the language, its inference engine, its explanations and a web editor. Open source under the Apache 2.0 licence, at [github.com/LogicalContractsOrg/LogicalEnglish2](https://github.com/LogicalContractsOrg/LogicalEnglish2), and free to use online at [le2.logicalcontracts.com](https://le2.logicalcontracts.com).
- **Logic Production Systems**: events, fluents, causal laws and a timeline, with its own web editor. Open source under the Apache 2.0 licence, at [github.com/LogicalContractsOrg/lps2](https://github.com/LogicalContractsOrg/lps2), and free to use online at [lps2.logicalcontracts.com](https://lps2.logicalcontracts.com).
- **The public examples**: the translated programs whose sources may be shared, among them LegalRuleML, s(CASP) and Prolog, Blawx, Epilog, L4, LOMO, Axiom RuleSpec, Catala, RUML, DMN, Drools, Oracle Insurance Policy Administration, Ponens, Solidity, Daml and Bitcoin Miniscript. Each comes with its original text, scenarios and expected answers. They are among the examples supplied with the two editors. The twins of sources whose licence does not allow a changed copy to be published (OpenFisca and PolicyEngine, Oracle Intelligent Advisor projects, Socotra, the Digital Regulatory Reporting rules) are shown on the slides only.
- **The translators**: open source since November 2026, under the Apache 2.0 licence, in the folder `migration/` of Logical English 2 (and in LPS2 for Solidity and Drools). On the two websites they are free for anyone who signs in with a Google or GitHub account: attendees can open a file of any of the twenty-one systems, during and after the session.
- **Slides and exercise sheet**: [Robert Kowalski's slides](https://docs.google.com/presentation/d/1SAB8fGQM-WktzDI32dR6UQO2j7laS7O-BPNvtB1gfCQ/edit?usp=sharing); [Powerpoint version](Bob/LEandLPS.pptx); [Miguel Calejo's slides](Miguel/slides.html), and [the lab page](Miguel/lab/index.html), with the exercises and their answers.

## Reading list

- R. Kowalski, A. Datoo. *Logical English meets legal English for swaps and derivatives.* Artificial Intelligence and Law 30(2), 2022.
- R. Kowalski, J. Dávila, G. Sartor, M. Calejo. *Logical English for Law and Education.* In *Prolog: The Next 50 Years*, LNCS 13900, Springer, 2023.
- R. Kowalski, F. Sadri. *Reactive Computing as Model Generation.* New Generation Computing 33(1), 2015.
- R. Kowalski. *Two Kinds of Rules: Goal Rules and Belief Rules.* International Joint Conference on Rules and Reasoning, Springer, 2025.
- T. Athan, H. Boley, G. Governatori, M. Palmirani, A. Paschke, A. Wyner. *LegalRuleML Core Specification v1.0.* OASIS Standard, 2021.
- J. Arias, M. Carro, E. Salazar, K. Marple, G. Gupta. *Constraint Answer Set Programming without Grounding.* Theory and Practice of Logic Programming 18(3–4), 2018.
- J. Morris. *Blawx: Rules as Code demonstration*; and OECD Observatory of Public Sector Innovation, *Cracking the Code*, 2020.
- M. Genesereth. *Computable Contracts*, and the Epilog documentation, Stanford CodeX.
- Object Management Group, *Decision Model and Notation 1.5*; the Drools documentation for its rule language.
- P. Wuille, A. Poelstra et al. *Miniscript*; Bitcoin Improvement Proposal 379.
- D. Merigoux, N. Chataing, J. Protzenko. *Catala: a programming language for the law.* ICFP 2021.

## Organisers

- **Robert Kowalski**, Professor Emeritus, Department of Computing, Imperial College London — [r.kowalski@imperial.ac.uk](mailto:r.kowalski@imperial.ac.uk)
- **Miguel Calejo**, Chief Technology Officer, Logical Contracts, Portugal — [mc@logicalcontracts.com](mailto:mc@logicalcontracts.com)

Questions about the tutorial are welcome at either address.
