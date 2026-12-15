# Lean & law – synthesis

State after run 15 (15 December 2026, afternoon). 294 entries in [LOG.md](LOG.md). This file is rewritten, not appended, at each run; the date above says when.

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

Run 2 added three reasoning projects of a different kind: SeldenLean formalises Horty's factor model of precedent and replays an ECtHR Article 6 cutoff from existing annotations; a canon-law project combines a citation graph, Z3 checks, contrary-to-duty logic and a benchmark of 36 decided tribunal cases; H-KM3 types Hohfeldian relations with three-valued answers (its CI is failing).

**D. Deontic logic metatheory.** Kjos-Hanssen's Lean/Mathlib classification for contrary-to-duty obligations, which DeepMind also formalised. It is about the logic, not any statute. Since 13 December a second project has such proofs: Brazil's constitutional library characterises seriality by axiom D and proves a finite consistency test sound and complete, and the Civil and Criminal Code projects of the same author import it.

**What run 2 (10 Dec) changed.** The copying wave continued: about 50 more law repositories appeared on GitHub on 9–10 December, 15 were reviewed and the rest wait in the queue. New jurisdictions include Italy (1,658 faults, each confirmed on the official text), the Netherlands (1,079 dangling links among 581,242 officially tagged ones), Malaysia, Taiwan, Denmark, Czechia, New Zealand, Alberta and British Columbia, and Lexifina added six African countries. Three things are new rather than more of the same:
- references now cross legal orders: Denmark resolves links into EU acts, Czechia adds checks against EU law and treaties, Brazil checks ordinary law against its Constitution;
- deterministic, LLM-free pipelines (Korea's klaw-lean4, the Netherlands using only tagged links) answer the criticism that the wave is "LLM reads";
- critiques got sharper on X: the same word means different things in different articles, so a clean Lean proof can certify a wrong reading.
Licensing of sources became an issue: the Quebec government's terms require authorisation and royalties to process its law with AI, which stopped one project.

**What run 3 (10 Dec, evening) changed.** About 60 more law repositories were created on 10 December alone; 16 were reviewed (cap 15 plus one added on request) and the rest are queued. Three shifts:
- **international law arrived**: the UN Treaty Series (16,206 treaties, 8 dangling references proved), the ICCPR (structure in five authentic texts, an Article 4 derogation register), a USMCA rule model, and three EU projects at very different scales (a 47,957-act reference graph with 18,452 references to repealed acts; two executable-rule projects on 35 and about 180 acts);
- **claim discipline is spreading**: several new READMEs split proved from read findings (Chile: 2 of 15 contradictions proved; India advocu: 1 of 50 findings graded proved; Portugal: 22 of 32 candidates verified), and Hungary (Szilágyi) and Switzerland (johnb8005) warn against reading unresolved counts as errors;
- **route C gained a conflict-tolerant framework** (lean-lex: four-valued truth, two time axes, contrary-to-duty chains), and a Russian project formalises a doctrinal textbook rather than a code.

Criticism on X grew louder after an Indian constitution post passed 500,000 views: the 2,955 "errors" in that launch were synthetic mutations used to test the checker, and critics said the faults came from scripts and language models. The project then graded each fault by how it is known: 35 of its 142 faults, covering 1,198 of 2,321 places, are stated by Lean theorems. Others ask for a function from legal facts to legal consequences before calling anything "formalised". In the other direction, Sweden's Ministry of Finance confirmed two income-tax formula kinks reported from a Lean project within 18 hours.

**What run 4 (11 Dec) changed.** About 40 more law repositories appeared on 10–11 December; 13 were added and the rest are queued. What is new rather than more of the same:
- **constitution replay** became a pattern of its own: Russia (157 edits by 20 laws), Kazakhstan (nine redactions, two languages), France (370 edits across 25 revision laws) and South Africa (with a shared kernel reused for Botswana) rebuild today's official text from the original plus dated edits, and each quotation compiles only if the text says it on that day; Kazakhstan's project also proves that an "unchangeable" clause is not itself protected;
- **the UK got a namespace trick**: Lean's own name resolution reads a relative citation such as "paragraph (a)" the way a reader would, so unknown, deprecated and duplicate names stand for missing, repealed and duplicated provisions;
- **small executable models spread beyond tax**: a Jewish marriage contract (ketubah), New York apartment rules (the worst legal apartment, with a city-versus-state conflict), Cameroonian payroll proved against two language editions, Czech self-employed taxes with quotes checked against the official open data.
Pakistan (962 statutes plus a constitutional state-machine layer with interpretive regimes and court postures) and Peru (with a live Congress bill monitor) show structural projects growing extra layers. Critique on X kept its shape: ambiguity, "Lean can prove anything", and the question whether anything beyond cross-references is formalised.

**What run 6 (12 Dec) changed.** About 30 more law repositories appeared on 11–12 December; 15 were added and the rest are queued. What is new rather than more of the same:
- **a first shared library**: lean-law-core merges the foundations that the US, Canadian and Texas projects had each built (reference certificates with soundness theorems, deontic force with clash rules, exact amounts, computable dates, consistency and gap definitions), and lean-caselaw uses it to check Texas court hierarchy and citations between 635,896 cases and to statutes. Its author has asked other projects to adopt it; whether they do is open;
- **the largest corpus so far**: Italy (lean-italian-law) judges 893,682 references across state law since 1861 and all regional law, and proves 36,855 point to repealed or absent text, reporting redirect-clause cases apart;
- **read first, Lean second** is now said openly: Poland (Kardaś) uses a multi-model agent pipeline to read every statute and puts only selected findings into Lean; Ireland tags each finding as found by Lean, by script, or already known from courts;
- **constitutions as timelines**: Taiwan models which constitutional articles apply, are modified or suspended on a given date, including a court ruling that voided an amendment; Pakistan's Constitution checks 168 quotations letter for letter against the official edition.
Austria's technical paper is now available in English. Critique on X stays on semantic fidelity: who checks that an autoformalised statement says what the provision says.

**Spotted queue triage (run 6b, 12 Dec).** Clearing the remaining 24 repositories in the GitHub spotted queue added 11 projects (bringing Paraguay and Northern Cyprus onto the map, and archiving darwin/lean-czech-law under Czech taxes). Notable technical steps:
- **kernel-proved "not found" without strings**: France (loi_francaise_lean, 119,861 LEGI texts, 754,170 refs, CI green) encodes every identifier and article number as `Nat` and has the kernel search well-formed sorted indexes (`Texte.wf`) directly with zero axioms, plus a 6,355-row SQL spot-check;
- **silent renumbering & retraction logs**: China (mammut001/lean-law-cn, 1,713 national texts, CI green) replays 13 Criminal Law editions (1997–2024) to catch 248 still-resolving references that now point verbatim at a different article and an unmerged 2024 amendment; Korea (KrLaw, 54★) pairs 164 kernel proofs with double-blind reading, third-reader adjudication and a public `retracted.json`; Korea (kr-law-atlas) runs two independent LLM families per article to catch misreadings;
- **explicit conflict & format alignment**: Paraguay (lean-py-law) proves an intestate-succession clash between the Civil Code and Law 1/92 and resolves it via a `Reading` parameter plus `unspecified` on gaps; India (prajwalsouza) aligns Akoma Ntoso, LegalRuleML and Lean 4 side by side; lean-corpus-template packages lean-canadian-law into an MIT reusable template (CI green).

**What run 7 (12 Dec, morning) changed.** About 15 more law repositories appeared on 11–12 December; 7 were added. New jurisdictions are Ukraine (2,477 acts, 38,045 references, with hand-written theorems for individual drafting errors) and Hong Kong (every listed XML edition rebuilt in Lean and matched by hash, English and Chinese lookups paired). Two trends:
- **second and third projects per country now differ in method, not only in author**: a Swiss project goes deep on financial-market rules (calculators tested against Lean-generated vectors, mutation tests, dated future versions) beside the whole-statute Swiss audits; an Israeli one proves properties of four 2026 calculators; two Chinese ones add typed rule records for local regulations and a state machine for administrative-penalty procedure;
- **headline counts keep being restated**: Taiwan now says Lean proves all 868 faults confirmed by an AI second reading (no lawyer reviewed them), and Peru states 122 certified inconsistencies.
On X, the L4 project (Legalese) announced an independent re-test of the substantive findings in its own DSL, to separate the method from "Lean plus LLMs"; its report is pending.

**Backlog review (run 7b, 12 Dec).** The queue of older candidates (50 lines, 9–12 December) was cleared: 29 projects added, 1 attached, 3 rejected (an abstract "structural flow" kernel, IT-security controls, and contract economics without legal rules), and 14 skipped as empty, deleted or without Lean files. New on the map: Bulgaria, Bangladesh and Croatia's second index, plus second or third projects for France (two on the labour code), Australia, Austria, Denmark, Russia (election law, Constitution), Sweden (agency regulations), Korea, India, Pakistan, Mexico, the Philippines and the US (tax code, Constitution, parole). Two patterns stand out:
- **agency and sub-statutory layers**: Swedish agency regulations (406 references to repealed law, each matched to the printed text) and a Swiss audit of 846,244 federal and cantonal articles, which publishes a 160-item precision check alongside its 666 findings;
- **version diffs as an object**: a Chinese framework (LawDiff) compares two versions of a rule set, and India's GST project replays 176 dated amendments.

**What run 10 (13 Dec, evening) changed.** Three projects were added. A Nigerian repository models section 134 of the Constitution with its contested words as parameters (how to count two-thirds, the FCT, the meaning of "majority" for a run-off) and proves what each reading would have meant in the elections from 1979 to 2023 for which State figures were found; a Spanish route A run over 8,878 national laws is so far known only from X, with no repository. A Korean repository codes seven Constitutional Court impeachment decisions as yes/no aggravating factors and asks what every rule consistent with them says about the pending motion against the Chief Justice (reject on the confirmed facts, undecided once the open facts are allowed). Like SeldenLean, the Korean project starts from precedent rather than from statute text, and its README says the factors were coded with the outcomes already known. Two projects turned to new uses: Mexico's checked the General Law on Artificial Intelligence bill before the vote (a reference to a replaced law, an entry-into-force clause that ignores a needed constitutional reform), and Taiwan's project added a tax lab of threshold cliffs. Two audits went down after the projects cleaned their own data: the Swiss audit (mancap) from 666 to 540 findings after filtering out false positives in cantonal amendment schedules, and Israel's open law book from 1,346 to 1,287 references that point nowhere.

**What run 11 (13 Dec, late evening) changed.** Three projects were added. A second Romanian project applies the Swiss route A method to 3,369 acts from the Ministry of Justice portal: Lean proves 1,623 findings against the extracted model, and every finding then had two AI readings, the second blind to the first, with the agreement rate reported (85%) and 1,370 findings kept as confirmed, 51 of them substantive. A California project turns statute sections into small Bool rules with the official text in each file and about 41,000 known answers as build checks (1.8% of sections so far; no theorems over all inputs). An Indian project encodes five Supreme Court filing-scrutiny rules twice, in Catala and in Lean, with an axiom audit in CI: the first repository in the log that puts the two tools side by side on the same rules. The three Brazilian projects of one author were joined into a single Lean package with joint checks.

**What run 12 (14 Dec) changed.** Ten entries were added. New on the map are Egypt (constitutional, labour, tax and social-insurance provisions as Lean functions beside hash-pinned official copies, theorems over all inputs, a payslip that chains the rules) and US immigration law (the national-interest waiver as typed findings where an undetermined input blocks a result, compared with appeal decisions). Oregon builds city and state housing rules on a pinned copy of the US federal corpus, a first case of one project vendoring another as its base layer; a US Constitution project models procedures (veto clock, Article V, electors) and replays historical events against them. Religious law grew into a small cluster of executable models: inheritance shares of the Quran and the Torah, proved to divide the estate exactly, and Mishnah Kinnim with Mathlib (route B). Spain and Ukraine got further route A projects (BOE state norms; the Tax Code's internal references). A blog post sorted what the mapped projects check into 25 types with one Lean-proved finding each, and showed a "duplicate" section that was only a struck-out copy the scraper missed. On X, a Kazakh launch headlined a USD 2.68 billion budget gap; a reader traced it to one extra digit between the Russian and Kazakh texts, and the author agreed it looks like a typo: a language-version discrepancy, not a missing sum. Five projects now count as Checked after their CI was judged (the three Brazilian codes, Poland, Japan's hourei). Reported figures moved in six audits: the Swiss cantonal audit to 564 proved findings (sample 168 of 184 correct), the federal Swiss one to 391 confirmed, the Philippines to 93 proved and 87 read, Sweden to 921, Northern Cyprus to 5 confirmed of 178 candidates, and Australia now reports 737 definition hazards.

**What run 13 (14 Dec, evening) changed.** Seven entries were added, all from GitHub (X was not searched in this run). Bosnia and Herzegovina's unattended contradiction search now has results: 10 conflicts proved in Lean, each counted only after a second formalisation, written without seeing the first, proves it too (22 candidates, 37 rejected). Two route C projects work on reasoning rather than corpora: lawn evaluates structured legal arguments (ASPIC+ under grounded semantics) and lists every premise and authority a conclusion rests on; a Colorado atlas proves general criteria for when two scoped rules apply together and conflict, and audits the axioms of every theorem. Ontario's Residential Tenancies Act family and a Commonwealth/NSW project on editions and commencement add route A+B work; an Israeli pension and tax model and a French project (mostly an LLM screening of codes, with one Lean file on numeric gaps) add small route B layers. Korea's atlas restated its figures as review-pending candidates in three layers, and Spain's BOE project updated its counts.

**What run 14 (15 Dec, morning) changed.** Three entries were added, all from GitHub (X was not searched in this run). The CPR project for England and Wales writes all 89 Parts of the Civil Procedure Rules as checked definitions (2,192 theorems, about 500 readings marked as modelling choices) and sends its 268 findings to whoever can act on them: the rule committee, the publisher of legislation.gov.uk, or the ministry's website. Its findings came from writing the rules out, and a Lean definition is named only where the model shows the point. A second Portuguese project (pt_lean) works article by article on rates, deadlines and penalty frames in integer arithmetic. Its README says the citation linter layer proves only what Python already looked up, and an independent review has confirmed 19 issues so far, against 129 that depend on the reading. Ecuador (Intelemi) adds route A over 420 laws in force, with Lean and Z3 proofs for 187 findings, of which 64 have been checked against official sources. On X (searched later the same morning), the Canadian project launched a public website with an audit page, an interactive rule library and Semantica for testing how a change of wording changes outcomes before a vote; the Texas project explained that it compiles the facts of decided cases into Lean and checks that they yield the court's outcome. Critique stayed on familiar ground: an ordinary type system would do, and writing the definitions is the hard part.

**What run 15 (15 Dec, afternoon) changed.** Three entries were added, all from GitHub. A Czech project checks all 15,082 acts in force against the links e-Sbírka itself publishes (275,084 references) rather than parsing citations, drops deliberate references to repealed law, and asks for each of its 383 findings whether a bill or later amendment already fixes it; a generated Lean theorem certifies each finding about a repealed act or a missing provision, and the README says this shows the finding follows from the data, not that it is an error. Its control sample shows how much the same rule depends on the kind of act: references to repealed law were real errors in 9 of 10 decrees but in only 2 of 10 statutes. Lean4Terms (from the LEAN-CHINA-LAW community) is the first project in the log on rules written by companies rather than legislators: terms of service, licences and platform rules in China and the US, with Z3 searching for counterexamples and Lean proving the argument. Its reports are marked as drafts awaiting review. A third project (elazarg/law) is a controlled rule language in Lean that runs one rule on several accounts of disputed facts and finds sets of rules that cannot all be obeyed. On X, the Canadian author reported eight provinces and territories done and three blocked by licensing terms, and a reply argued that other formal languages already encode deontic logic.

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
- **Lean versions:** anywhere from 4.12 to 4.37-rc1 (and a floating `stable`), and until run 6 with no shared library: each jurisdiction reinvented `Section`/`Ref`. lean-law-core (Dec 11) is the first attempt at a common core; nothing like Mathlib for law exists yet, which is what Bommarito and Matthan call for.
- **Answering "proof is not meaning":** most projects answer inside Lean (propositions, open-texture types). The author of the Canadian corpus answers outside it, with a separate checker of semantic claims (Semantica, Python) tested against government guidance on four provisions.
- **Licences:** mostly CC0/MIT/Apache, but Quebec, the China atlas and the deontic repo have none.

Good practices worth copying whatever the route:
- **Negative controls** (Wales): false claims the kernel must reject.
- **A "what Lean proves" note** (Montréal).
- **"Law or implementation?"**: re-checking each fault against the enacted text (Brazil civil).
- **Explicit `Unknown`** (Indonesia, Japan tax).
- **A silent rule kept as a parameter** (PARISIMAN, India's 2026 delimitation): the Acts give no rounding rule, so every rounding is computed side by side instead of picking one.
- **A dated recheck of dead references** (Netherlands, with VLRS): of 1,079 dangling references, 499 worked when written and broke later, 236 were broken from the start, and 48 were errors in the register's own tags.
- **Two blind specifications proved equivalent** (Romania's coerent): the same tax engine is written twice from the statute, and Lean proves where the two agree or gives a counterexample.
- **Findings sorted by who can fix them** (England and Wales CPR): the rule committee, the official publisher, or a ministry page that differs from the official text.
- **Two blind formalisations before a conflict counts** (Bosnia and Herzegovina): a finding is certified only when an independent second encoding also proves it.
- **A blind second reading with its agreement rate** (Romania's lean-ro-law): every finding read twice by AI reviewers who could not see the first verdict; 85% agreement is reported and disagreements are logged.
- **Pre-registered evaluation** (Bommarito's Title 3 benchmark). There, compiled rules matched the answer key less often (68%) than a direct LLM reading (93%): faithfulness of the encoding, not the proof, is the bottleneck.

## Gap

Human-rights and international law are no longer absent, but coverage is thin and structural: one human-rights treaty (the ICCPR: references, non-derogable list, derogation notices), the UN Treaty Series as a reference graph, and a trade treaty as rules. Treaty-body output (general comments, views, concluding observations) has not been formalised as rules in any reviewed project; the Turkish lean-tr-law checks the cross-references of three Human Rights Committee general comments and the ICCPR and ECHR texts against the official PDFs, which is structure only. Regional human-rights law is limited to SeldenLean's ECtHR Article 6 replay and lean-echr (the Convention and Rules of Court with defeasible readings, added 12 Dec). EU law now has three projects; the Charter sits inside one corpus but is not modelled. The first cross-jurisdiction reuse appeared on 12 Dec: the Mexican team ran a Mexican AI bill and the EU AI Act through one Lean program, using eu-law-lean. David Dao's UNFCCC decisions still have no public code.

## Watch list for next runs

- repos for Dao (UNFCCC) and Seferu (Brazil); Anno's repository (team-mirai/jp-law-lean) was found in run 2;
- the run 2–3 backlog is cleared; still without Lean files on 13 Dec: Honduras and a second Lithuania repo (Guatemala was filled and added in run 9); Slovenia's repo waits for its full corpus;
- santiberis's lean-latam-law and godel-americas; opencompliance-foundation/lean4-controls (the only public code found using LegalLean's FormalisationBoundary);
- a Lexifina page on formalising US case law, cited on X but not yet read;
- the Legalese list, for projects this log has not yet seen;
- Schilly's aixiv paper 2612.02726 (now in English);
- the Bommarito/Katz/Hartung/Riehl drafts ("Formalizing Law", "Is Law a Verifiable Domain for AI?", "Verifiable Law");
- any EU, ECHR, UN or human-rights corpus;
- whether other projects adopt lean-law-core, the first shared Lean library for law;
- Open World Laws (lefttocodify), another world map of law in Lean;
- the Legalese L4 re-test of the substantive findings (announced 12 Dec);
- mancap314/swiss-law-audit, named in a Swiss README, not yet reviewed;
- a repository for the Indian Income-tax Act 2025 model shared only as a web-editor link (Somala);
- Semantica and its planned library of formal interpretations, as a test of whether meaning can be checked outside Lean;
- religious and customary law: a Hanbali kernel on a deontic algebra (13 Dec) joins the ketubah model; inheritance models for the Quran and the Torah and Mishnah Kinnim added 14 Dec;
- one project's corpus used as another's base layer (Oregon on the US federal corpus): whether vendoring spreads;
- an Australian repository with one provision (web3jenks) and the Hungarian citation resolver (citation-kane, no findings on real law yet);
- a Canadian monorepo (leancanada) with a plan but no Lean projects yet; Ecuador's 123 findings still awaiting an official check.
