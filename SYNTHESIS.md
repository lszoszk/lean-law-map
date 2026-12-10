# Lean & law – synthesis

State after run 1 and a wider GitHub sweep (9 December 2026, late evening). 85 entries from 27 countries in [LOG.md](LOG.md). This file is rewritten, not appended, at each run; the date above says when.

## Short answer

Mostly one approach, copied fast, but sitting on top of three older and genuinely different routes.

Between 5 and 9 December 2026 Lexifina's "US federal law in Lean" went viral, and within 72 hours at least 15 projects copied its design for other jurisdictions (Canada, Ontario, Quebec, Montréal, Macau, Japan ×2, Hungary, Brazil ×2, Wales, China, Poland, UNFCCC decisions). A wider sweep of GitHub the same evening found 49 more, nearly all created on 8–9 December and almost none announced on X: Germany, Switzerland, Sweden, Norway, Spain, Georgia, the UK, France, Russia, Mexico, El Salvador, Chile, Argentina, Australia, Turkey, India, Korea, Vietnam, more from Brazil, China and Japan, and three Canadian cities. The [Legalese list](https://github.com/legalese/legal-formalization-resources) tracks the same field and was the best single source for them. Several READMEs say so outright ("Modelled on lexifina/lean-us-law", "Method credit"), and some reuse Lexifina's sentence almost word for word: the law "written in Lean 4, so that a proof checker can check what the text says about itself and find where it fails".

The other routes predate the wave and do something else. Executable rule models (tax, benefits, food law) prove properties for all inputs. Legal-reasoning frameworks build deontic modality, defeasibility and open texture into Lean's types. A few people formalise deontic logic itself. The routes are layers on one ladder rather than rival schools.

## The ladder ([Bommarito, 7 Dec 2026](https://michaelbommarito.com/blog/compiling-the-law/))

| Level | What a computer can check | Who is here |
|---|---|---|
| L0 official text and provenance | which text is the law, and on which date | Lexifina global-law (law as git history), pinned sources with SHA-256 in most repos |
| L1 outline and cross-references | sections exist, are in force, references resolve | **Route A**: Lexifina US, Canada (two projects), Ontario, Quebec, Macau, Japan, Hungary, Wales, Brazil, Poland (Sobczak), UNFCCC (Dao), Germany, Switzerland, Sweden, Norway, Australia, Mexico, El Salvador, India, Georgia, Toronto, London (Ont.), UK social security |
| L2 typed quantities, dates, definitions | thresholds, comparators, units | Quebec (59 boundary faults), parts of China, Brazil criminal |
| L3 executable rules and solver checks | compute outcomes, prove properties for all inputs | **Route B**: Lexifina tax models, Pramaana (India), Indonesia, US food law, IRC §351, tax and benefit models for the US, California, the UK, France, Russia, Argentina, China, Korea and India. **Route C**: Austria, LegalLean, PolishLawLean, Japan tax, Hungary's Fundamental Law, Spain's Constitution, Chile, Vietnam, the AI Act × GDPR readings. Non-Lean reference points: Catala, Axeyum (SMT) |
| L4 facts, judgment, legal weight | nothing | where courts decide. Matthan's "A Lean for Law" aims here |

## The routes

**A. Structural reference layer (the Lexifina template).** A Python generator turns official XML/JSON into Lean values (sections, subdivisions as strings, reference triples). Theorems, checked by `decide` or `native_decide`, prove for each list that every reference resolves, and prove the failures. They use core Lean without Mathlib, and some add CI on GitHub Actions. What Lean proves here is real, but narrow: existence, numbering, in-force status, bilingual alignment.
- The headline "logic errors" are not proved. The most-shared figure, 2,365, came from an LLM reading confirmed by a second reading. The current results file lists 1,516 logic faults; per Bommarito, 1,514 of them are tagged "reading" and none "proved". Lexifina also withdrew several hundred findings after parsing bugs.
- Michal Sobczak, who did all 1,176 Polish acts, says plainly that static Python had found the same 585 broken links. What Lean adds is a certificate that anyone can re-check, not discovery.

**B. Executable rule models.** These cover bounded, mostly numeric domains: tax, benefits, food safety, penalties. Rules are decidable functions over typed records, and theorems quantify over all inputs. Examples: Pramaana's proof that Indian income tax is not monotonic, and its fix proved monotonic. Indonesia, Japan tax and China mark missing facts as explicit `Unknown`.
- This is the old rules-as-code agenda (Catala, OpenFisca) moved into Lean.

**C. Legal-reasoning frameworks.** Lean types carry legal theory:
- `Deontic` (permitted / prohibited / obligatory);
- rules with defeaters;
- `FormalisationBoundary` (Hart's open texture as a type), in LegalLean;
- vague terms as explicit parameters (Austria; Poland's `VaguePL`);
- four-valued verdicts where unknown is not false (Japan tax);
- "reserved zones" the machine must not decide (China).

These projects are small, partly hand-written and partly LLM-written. They say what the law means for a limited set of provisions. Austria is the largest: about 10,500 theorems on about 3,500 provisions, with supreme-court rulings cited per rule.

The sweep added constitutional and interpretive models to this route:
- Hungary's Fundamental Law as decision rules (who decides, by what majority, within what deadline), tied by theorems to an index of the text;
- Spain's Constitution with 26 interpretive criteria as parameters, and Korea's Constitution with articles marked provable, structural or open;
- the EU AI Act Art. 26(6) against GDPR Art. 17(1) across 16 readings, proving which interpretive question decides the collision;
- Vietnam's alcohol-harm law as 77 deontic norms, and Tollens, which checks the form of arguments (including court reasoning) with negative controls.

**D. Deontic logic metatheory.** Kjos-Hanssen's Lean/Mathlib classification for contrary-to-duty obligations, which DeepMind also formalised. It is about the logic, not any statute. It is the only "deontic logic embedded in Lean" found with real proofs.

## Where they converge, where they diverge

Converge:
- core Lean, no Mathlib, for large corpora (only the C-frameworks and the deontic logic pull in Mathlib);
- generated data plus a small hand-written kernel;
- audits for `sorry` and axioms;
- CI on GitHub so readers need not install Lean;
- pinned official sources with hashes;
- "bill lint" as the policy pitch;
- LLM agents doing most of the writing (Schilly: "Claude delivered 10,500 proved theorems").

Diverge:
- **Trust base:** Japan uses `native_decide`, which trusts the compiler. Lexifina, Austria and Indonesia forbid it.
- **Structure or meaning:** route A stores rule content as strings, which Lean never checks. Route C encodes conditions as propositions.
- **Open texture:** hidden inside strings (A), made a type or parameter (C), or returned as `Unknown` (B).
- **Lean versions:** anywhere from 4.12 to 4.37-rc1 (and a floating `stable`), with no shared library at all. Each jurisdiction reinvents `Section`/`Ref`. Nothing like Mathlib for law exists yet; that is exactly what Bommarito and Matthan call for.
- **Licences:** mostly CC0/MIT/Apache, but Quebec, the China atlas and the deontic repo have none.

Good practices worth copying whatever the route:
- **Negative controls** (Wales): false claims the kernel must reject.
- **A "what Lean proves" note** (Montréal).
- **"Law or implementation?"**: re-checking each fault against the enacted text (Brazil civil).
- **Explicit `Unknown`** (Indonesia, Japan tax).
- **Pre-registered evaluation** (Bommarito's Title 3 benchmark). There, compiled rules matched the answer key less often (68%) than a direct LLM reading (93%): faithfulness of the encoding, not the proof, is the bottleneck.

## Gap

No human-rights treaty, UN treaty-body document or regional human-rights court decision has been formalised in Lean among the reviewed projects. One repository not yet reviewed (SeldenLean, in the Spotted list) says it replays ECtHR Article 6 cases. The nearest are David Dao's 953 UNFCCC decisions (route A, no code published) and, for EU law, one small model of a collision between the AI Act and the GDPR. That niche is open.

## What is reusable for international and human-rights law

1. **A Lean certificate for a citation audit of treaty-body documents (route A, L1). Feasible now, modest value.**
   - Generate Lean data from a corpus of general comments: each as paragraphs plus citations (treaty article, paragraph, document symbol). Prove per document that every cited target exists, and prove the failures.
   - Copy the design of `richardsondx/lean-canadian-law` (MIT, short `CaLaw/Basic.lean`, CI green) or Lexifina (CC0). Add Wales-style negative controls and a Montréal-style "what Lean proves" note.
   - Run Lean in GitHub Actions; no local install is needed.
   - Caveat: the typical errors in such audits are content errors (wrong paragraph, wrong document, misquotation). Lean would certify only that targets exist. The gain is a publishable, independently re-checkable artefact, not new findings: plain scripts already find them, as Sobczak says.
2. **Watch David Dao's UNFCCC decisions.** Same problem shape (decisions of treaty bodies citing each other), and the only international-law corpus so far.
3. **A small semantic pilot (route C) would be the research contribution.** For example: admissibility time limits, or a limitation clause with "necessary in a democratic society" as an explicit parameter. Use LegalLean's `Deontic` and `FormalisationBoundary` types (MIT) and Austria's pattern of discretion as a parameter with case law per rule (Apache-2.0). PolishLawLean shows how to build on LegalLean and already has Polish names for vague concepts.
4. **Readings as parameters (AI Act × GDPR, Spain).** Model contested interpretations of two provisions as explicit choices and prove which choice decides the outcome, instead of deciding it. This fits limitation clauses and conflicts of rights, and the AI Act × GDPR repository is one MIT file that is easy to adapt.
5. **Language versions (Switzerland).** Its parity checks between German, French and Italian texts carry over to treaties with several authentic languages (VCLT art. 33).
6. **Bommarito's ladder (L0–L4) as an analytic frame** for writing and teaching about AI and law. **Matthan's "UDHR as root axiom" (Mint, 9 Dec)** is a claim that international human-rights law scholarship is well placed to answer: indivisibility, limitations and the margin of appreciation are not axiomatic.
7. **Do not** copy lexifina/lean-us-law wholesale (about 30 GB of memory to build). Do not present LLM-found "contradictions" as proved: verify each against the source text first.

## Watch list for next runs

- repos for Dao (UNFCCC), Anno (Japan), Seferu (Brazil); Sobczak's Polish repository was found in the sweep;
- the Legalese list, for projects this log has not yet seen;
- Schilly's aixiv paper 2612.02726;
- the Bommarito/Katz/Hartung/Riehl drafts ("Formalizing Law", "Is Law a Verifiable Domain for AI?", "Verifiable Law");
- any EU, ECHR, UN or human-rights corpus;
- whether a shared Lean library for law (a "Mathlib for law") starts.
