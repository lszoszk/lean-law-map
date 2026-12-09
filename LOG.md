# Lean & law watch – log

Updated 2026-12-09. 36 entries. Generated from `log.json`. Synthesis: [SYNTHESIS.md](SYNTHESIS.md).

Levels follow Bommarito: L0 source text, L1 outline and cross-references, L2 typed quantities and definitions, L3 executable rules and solver checks, L4 judgment and legal weight.

| Entry | Jurisdiction | Route | Level proved | Repo | Licence | Lean | Builds |
|---|---|---|---|---|---|---|---|
| [Lexifina: US federal (and state) law in Lean 4](#lexifina-us-law) | United States (federal; state law being  | A | L1 proved; L2–L3 claimed through LLM rea | [repo](https://github.com/lexifina/lean-us-law) | CC0-1.0 | v4.35.0 | No CI on GitHub. Authors state the full build wants about 30 |
| [Lexifina global-law: the world's law in git (with Lean proof](#lexifina-global-law) | Global (one repository per country, stat | A | L0 (source text and provenance) with som | [repo](https://github.com/lexifina/global-law) | CC0-1.0 for tools and structure; law text under each country repo's own terms | per sub-project (lean-proofs/) | GitHub Actions 'monitor' workflow failing in the last three  |
| [Lexifina lean-tax-models: 202 tax systems in Lean 4](#lexifina-tax-models) | 202 countries and territories | B | L3 | [repo](https://github.com/lexifina/lean-tax-models) | CC0-1.0 | v4.35.0 per project | no CI runs on GitHub |
| [Lean Canadian Law (federal Acts and regulations, EN/FR)](#canada-federal) | Canada (federal) | A | L1 | [repo](https://github.com/richardsondx/lean-canadian-law) | MIT | v4.23.0 | GitHub Actions 'lean' workflow: success (last two completed  |
| [Lean Ontario Law](#ontario) | Canada – Ontario | A | L1 | [repo](https://github.com/richardsondx/lean-ontario-law) | MIT | v4.23.0 | CI 'lean': success |
| [lean-qc-law: Quebec law in force (French text as basis)](#quebec) | Canada – Quebec | A | L1 proved (645 kernel-proved errors), L2 | [repo](https://github.com/andrewkoumoudjian/lean-qc-law) | none (no LICENSE file: not reusable without permission) | v4.35.0 | no CI |
| [Reading Montréal's bylaws (lean-montreal-law)](#montreal) | Canada – Montréal (municipal) | A | L1 (Python) + L3 for selected rules | [repo](https://github.com/hristovassilev/lean-montreal-law) | MIT | v4.33.1 | CI 'Verify': success |
| [Lean Macau Law (Chinese/Portuguese)](#macau) | Macau SAR | A | L1 + a few L3 case models | [repo](https://github.com/Witmanyin/lean-macau-law) | MIT | v4.12.0 | CI 'Lean 4 Kernel Verification': success |
| [LEAN-CHINA-LAW (lean-cn-law)](#china-lean-cn-law) | People's Republic of China | A+B | L1 + L3 (boundary rules) | [repo](https://github.com/YinkaiYu/lean-cn-law) | Apache-2.0 | v4.36.0 | CI 'Verify Lean 4 Formalization & Corpus Sync': success |
| [China law Lean atlas (3D graph + condition compatibility)](#china-law-lean-atlas) | People's Republic of China | B | L3 | [repo](https://github.com/ai-yang/china-law-lean-atlas) | none | Lean 4.20.0 (per README; no le | no CI |
| [Lean Brazilian Criminal Code (+ white-collar laws)](#brazil-criminal) | Brazil (federal) | A+B | L1 + L3 (penalties) | [repo](https://github.com/renoirvieir4/lean-brazilian-criminal-code) | MIT | v4.23.0 | only GitHub Pages CI |
| [Lean Brazilian Civil Code](#brazil-civil) | Brazil (federal) | A | L1 + typed rules by reading | [repo](https://github.com/renoirvieir4/lean-brazilian-civil-code) | MIT | v4.23.0 | only GitHub Pages CI |
| [Seferu: Brazilian law cites articles that do not exist](#brazil-seferu) | Brazil | A | L1 (probably) | none found |  | unknown | n/a |
| [Hukum Indonesia Lean](#indonesia) | Indonesia | B | L3 | [repo](https://github.com/thoriqakbar0/hukum-id-lean) | MIT | v4.19.0 | CI 'Lean checks': success |
| [austrian-law-lean: Austrian law with supreme-court case law](#austria) | Austria | C | L3 (semantic rules and properties) | [repo](https://github.com/haraldschilly/austrian-law-lean) | Apache-2.0 | v4.37.0-rc1 | CI 'Lean build': success |
| [jp-law-lean: reference checks over nearly all Japanese statu](#japan-jp-law-lean) | Japan | A | L1 | [repo](https://github.com/eightman999/jp-law-lean) | Apache-2.0 | v4.33.1 per README (no lean-to | no CI |
| [law-jp-lean: Japanese statutes, reading faults and normative](#japan-law-jp-lean) | Japan | A | L1 | [repo](https://github.com/JUCK-Kurohasu/law-jp-lean) | MIT | v4.36.0 | CI 'build': success |
| [Takahiro Anno: Japanese statutes in Lean (experiment)](#japan-anno) | Japan | A | L1 (probably) | none found |  | unknown | n/a |
| [Japan Tax Law in Lean 4 (residency determination)](#japan-tax) | Japan | C | L3 | [repo](https://github.com/Unjuno/japan-tax-law-lean) | MIT | v4.35.0 | CI 'Lean & Audit verification': last two completed runs FAIL |
| [Michal Sobczak: complete Polish law (1,176 acts) in Lean](#poland-sobczak) | Poland | A | L1 | none found |  | unknown | n/a |
| [PolishLawLean (built on LegalLean)](#poland-polishlawlean) | Poland | C | L3 | [repo](https://github.com/marekkowalczyk/polish-law-lean) | MIT | v4.29.1 | CI 'PolishLawLean CI': success |
| [LegalLean: Verified Legal Reasoning in Lean 4](#legallean) | Case studies: US (IRC §163(h), O-1 visa) | C | L3 | [repo](https://github.com/edu-ap/legal-lean) | MIT | v4.29.1 | CI: last run 'action_required' (awaiting approval), previous |
| [Welsh primary legislation in Lean 4](#wales) | Wales | A+B | L1 + one L3 result | [repo](https://github.com/PrinceOfWales-1/welsh-law-lean) | MIT | Lean 4.36.0 (pinned in lean/le | no CI |
| [lean-hu-law: Hungarian Acts as Lean data](#hungary) | Hungary | A | L1 + LLM reading layers | [repo](https://github.com/tomzorz/lean-hu-law) | CC0-1.0 | v4.35.0 | no CI |
| [food-law-lean: 21 CFR Parts 113, 114, 117](#us-food-law) | United States (FDA) | B | L3 | [repo](https://github.com/bryanquocle/food-law-lean) | MIT | v4.36.0 | no CI |
| [us-tax-lean: IRC § 351 (corporate formations)](#us-tax-351) | United States (federal tax) | B | L3 | [repo](https://github.com/nlaanait/us-tax-lean) | CC0-1.0 | v4.35.0 | CI: success |
| [Pramaana Labs: Indian income-tax (ITR-2) logic in Lean](#india-pramaana) | India | B | L3 | none found |  | not stated | n/a |
| [David Dao: 953 UNFCCC decisions (COP/CMP/CMA) in Lean](#unfccc-decisions) | International (UN climate regime) | A | L1 | none found |  | unknown | n/a |
| [Deontic logic: classification for contrary-to-duty obligatio](#deontic-kjos-hanssen) | n/a (logic) | D | n/a (logic, not law) | [repo](https://github.com/bjoernkjoshanssen/deontic) | none (no LICENSE file) | v4.27.0-rc1 | CI 'Compile blueprint': success |
| [MATH 157 final project: contract law in Lean vs Z3](#contract-law-student) | Common-law contract doctrine (generic) | C | L3 (toy) | [repo](https://github.com/samarthg123/math157-finalproject-law-lean) | none | not pinned | no CI |
| [Catala (not Lean): DSL for law with formal semantics](#catala) | France (tax code, used in production), o | E | L3 | [repo](https://github.com/CatalaLang/catala) | Apache-2.0 | n/a (OCaml) | active |
| [Axeyum (not Lean): SMT solver stack for compiled statutes](#axeyum-bommarito) | United States (CFAA 18 U.S.C. § 1030; Ti | E | L3 | none found |  | n/a (Rust; includes a small Le | n/a |
| [Bommarito: five levels of 'compiling the law' (L0–L4)](#commentary-bommarito-levels) | n/a | V | n/a | — |  |  |  |
| [Maaz: the Lean law 'formalizations' are slop and hype](#commentary-maaz) | n/a | V | n/a | — |  |  |  |
| [Rahul Matthan: 'A Lean for Law' (Mint, Ex Machina 506)](#commentary-matthan) | India (examples) | V | aims at L4 | — |  |  |  |
| [Other signals: deontic logics, institutional grammar, Lean m](#commentary-other) | n/a | V | n/a | — |  |  |  |

## A. Structural reference layer (the Lexifina template)

<a id="lexifina-us-law"></a>
### Lexifina: US federal (and state) law in Lean 4

- **Who:** Lexifina (Alan Yahya)
- **Jurisdiction / domain:** United States (federal; state law being added) – Whole body of federal law in force: Constitution, US Code, CFR, statutes outside the Code, presidential instruments
- **Corpus:** Official XML of the US Code (release point 119-149, 23 Nov 2026), eCFR (to 3 Dec 2026), Constitution (House Doc. 110-50), statutory notes, public laws of the 119th Congress, presidential instruments. Size: 302,443 sections; 2.6M subdivisions; README counts 757,554 USC provisions and 2,104,096 CFR provisions in force; 1,214,903 references pass; 2,175,207 typed rules. Official source: yes for USC and Constitution; eCFR is an unofficial editorial compilation (Bommarito's L0 point).
- **Repository:** https://github.com/lexifina/lean-us-law – licence CC0-1.0, created 2026-12-05, last commit 2026-12-08, 97 commits, 279 stars
- **Replication:** Lean leanprover/lean4:v4.35.0; Mathlib: no (core Lean only). Build: lake build; tools/audit.sh (no sorry, no native_decide, no axiom declarations). REPRODUCE.md explains regenerating the data layers.. Status: No CI on GitHub. Authors state the full build wants about 30 GB of memory with ten workers. 65,296 .lean files (~2.5 GB of Lean source): heavy to reproduce on a laptop.. Verdict: reproducible in principle (pinned toolchain, generators in tools/), but only on a large machine.
- **Approach (A, L1 proved; L2–L3 claimed through LLM readings, not proofs):** Sections, subdivisions and cross-references are generated as Lean values; per-list theorems prove that every reference names a provision that exists and is in force, and failures are proved (26,186 structural faults). Each section is also turned into typed 'Norm' records (duty, permission, definition, penalty) whose actor, action, conditions and amounts are plain strings, so Lean does not check their meaning. The 2,365 headline 'logic errors' come from an LLM reading confirmed by a second reading (Bommarito: 1,514 of 1,516 rows in results/logical.csv tagged 'reading', none 'proved'). A separate 'Godel' module hand-models the semantics of constitutional amendment (Article V) under three readings and searches for loopholes. Some findings were withdrawn after parsing bugs.
- **Copied by:** canada-federal, ontario, quebec, montreal, macau, japan-law-jp-lean, hungary, brazil-civil, brazil-criminal, us-tax-351, poland-sobczak, unfccc-decisions
- **Reuse for Łukasz:** Template for a 'reference layer' over UN treaty-body documents (does every cited article/paragraph exist?). CC0, so code can be copied freely. Too big to run; copy the design, not the repo.
- Source: [Formally detecting logical errors in US law (5 Dec 2026)](https://lexifina.com/blog/logical-errors-in-us-law)
- Post: [@lexifinadotcom, 2026-12-07](https://x.com/lexifinadotcom/status/2129733723381706938) – Launch post: 302,443 sections, 1.2M cross-references, 2.2M rules; bill lint demo. Viral (≈1.5M views per a Chinese analysis).
- Post: [@lexifinadotcom, 2026-11-16](https://x.com/lexifinadotcom/status/2122288651128152303) – Earlier: 'rolling out formalism across every jurisdiction' (global-law).
- Post: [@KentLangley, 2026-12-08](https://x.com/KentLangley/status/2130098300888158389) – Bill lint of H.R. 930: seven errors, revised bill clean.
- Post: [@RyanYanBuilds, 2026-12-08](https://x.com/RyanYanBuilds/status/2130339122674008226) – Summary thread with repo and blog links.
- First seen 2026-12-09, last checked 2026-12-09.

<a id="lexifina-global-law"></a>
### Lexifina global-law: the world's law in git (with Lean proofs folder)

- **Who:** Lexifina
- **Jurisdiction / domain:** Global (one repository per country, state, city or court, as submodules) – Statutes and case law of many jurisdictions as dated git histories
- **Corpus:** Every commit is one law taking effect (or one decision on its date); manifest.json gives coverage per court. Size: 348,393 commits; dozens of country case-law repos created 6–8 Dec 2026. Official source: varies by country; manifest records history type.
- **Repository:** https://github.com/lexifina/global-law – licence CC0-1.0 for tools and structure; law text under each country repo's own terms, created 2026-10-28, last commit 2026-12-07, 348393 commits, 2480 stars
- **Replication:** Lean per sub-project (lean-proofs/); Mathlib: no. Build: cd lean-proofs && lake build. Status: GitHub Actions 'monitor' workflow failing in the last three runs (monitoring job, not the Lean build). Verdict: infrastructure (L0); point-in-time law is the reusable part.
- **Approach (A, L0 (source text and provenance) with some L1/L3 proofs):** Law as version history: each commit is a law taking effect, so tools can return the law of any country on any date. Lean proofs of 'vulnerabilities' sit in lean-proofs/.
- **Copied by:** us-tax-351
- **Reuse for Łukasz:** The 'law as git history, one commit per instrument on its date' idea fits UN-HRDB versioning (e.g., general comments, reporting guidelines) better than Lean does.
- Post: [@GodIsVoluntary, 2026-12-09](https://x.com/GodIsVoluntary/status/2130742964100194310) – Points to the open repos.
- First seen 2026-12-09, last checked 2026-12-09.

<a id="canada-federal"></a>
### Lean Canadian Law (federal Acts and regulations, EN/FR)

- **Who:** Richardson Dackam (@RichardsonDx)
- **Jurisdiction / domain:** Canada (federal) – All consolidated federal Acts and regulations, Constitution Acts 1867/1982, Charter
- **Corpus:** Justice Laws LIMS XML (consolidated Acts and regulations), English and French. Size: 266,332 sections; 987,199 subdivisions; 207,638 references checked (321,426 more in progress). Official source: yes (consolidations).
- **Repository:** https://github.com/richardsondx/lean-canadian-law – licence MIT, created 2026-12-08, last commit 2026-12-09, 35 commits, 206 stars
- **Replication:** Lean leanprover/lean4:v4.23.0; Mathlib: no (core only). Build: REPRODUCE.md, VERIFICATION.md; generated shards in Gen/. Status: GitHub Actions 'lean' workflow: success (last two completed runs). Verdict: reproducible; CI green; clearest small template of route A.
- **Approach (A, L1):** Explicit copy of Lexifina's method ('Method credit'). Each instrument is a Lean structure of sections (label, subdivisions as 'kind:label' strings) and reference triples (site, target, precomputed position); the kernel checks each reference with one list lookup and one string comparison, proving resolution or failure. A small Rules/ layer (Canada Workers Benefit) and a bill (C-43) sit on top.
- **Copied by:** ontario, macau
- **Reuse for Łukasz:** Best readable template for a Lean reference layer: CaLaw/Basic.lean is short and documented; MIT; CI shows how to run Lean in GitHub Actions without a local install. The 'precomputed position' trick avoids memory blow-ups on large corpora.
- Post: [@RichardsonDx, 2026-12-08](https://x.com/RichardsonDx/status/2130363393156739131) – 266,332 sections EN/FR; 987,199 subdivisions; 207,638 cross-references checked by the kernel; 2,854 failing references.
- Post: [@RichardsonDx, 2026-12-08](https://x.com/RichardsonDx/status/2130415946640621990) – List of his Lean projects (law, physics, astronomy).
- Post: [@RichardsonDx, 2026-12-08](https://x.com/RichardsonDx/status/2130383752190693644) – No loopholes yet: 'needs the ability to combine rules'; definitions next.
- Post: [@lizkenyon07, 2026-12-09](https://x.com/lizkenyon07/status/2130495152007336010) – Built the Canada Child Benefit on top; PR makes each Act an importable Lean module.
- Post: [@_ground_truth, 2026-12-08](https://x.com/_ground_truth/status/2130385801867653587) – Build scripts: a failed Lean shard can still exit 0.
- Post: [@AtaeiMe, 2026-12-09](https://x.com/AtaeiMe/status/2130707311291175082) – Critique: section numbers and references stored as strings, no legal text or meaning; ~35k theorems are decide lookups on data a Python script computed.
- First seen 2026-12-09, last checked 2026-12-09.

<a id="ontario"></a>
### Lean Ontario Law

- **Who:** Richardson Dackam (@RichardsonDx)
- **Jurisdiction / domain:** Canada – Ontario – Consolidated Ontario statutes and regulations, EN/FR
- **Corpus:** Ontario e-Laws consolidated statutes and regulations, EN/FR. Size: 136,170 sections; 778,742 subdivisions; 193,502 references. Official source: yes (consolidations).
- **Repository:** https://github.com/richardsondx/lean-ontario-law – licence MIT, created 2026-12-09, last commit 2026-12-09, 6 commits, 8 stars
- **Replication:** Lean leanprover/lean4:v4.23.0; Mathlib: no. Build: REPRODUCE.md; each file checks with about 6 GB of memory. Status: CI 'lean': success. Verdict: reproducible.
- **Approach (A, L1):** Same design as canada-federal.
- **Reuse for Łukasz:** Same as canada-federal.
- Post: [@RichardsonDx, 2026-12-09](https://x.com/RichardsonDx/status/2130705469819777323) – 136,170 sections; 778,742 subdivisions; 193,502 cross-references checked; agent found 12,178 internal references pointing nowhere.
- Post: [@TechFollowrazzi, 2026-12-09](https://x.com/TechFollowrazzi/status/2130735702245847114) – Notes that @tobi (Shopify CEO) followed the author.
- First seen 2026-12-09, last checked 2026-12-09.

<a id="quebec"></a>
### lean-qc-law: Quebec law in force (French text as basis)

- **Who:** Andrew Koumoudjian (@andrewkoum)
- **Jurisdiction / domain:** Canada – Quebec – Quebec law in force; French version prevails, English compared
- **Corpus:** Quebec legislation in force (LégisQuébec), French as reference text. Size: ~210k articles; 357,192 in-force subdivisions; 77,601 typed quantities lifted. Official source: yes.
- **Repository:** https://github.com/andrewkoumoudjian/lean-qc-law – licence none (no LICENSE file: not reusable without permission), created 2026-12-08, last commit 2026-12-09, 14 commits, 9 stars
- **Replication:** Lean leanprover/lean4:v4.35.0; Mathlib: no. Build: docs/PLAN.md; 12,275 .lean files. Status: no CI. Verdict: unclear; large.
- **Approach (A, L1 proved (645 kernel-proved errors), L2 by reading):** Modelled on lexifina/lean-us-law. Uses Bommarito's levels in its own report: 2,811 'L1' errors (645 kernel-proved, 1,706 from the official record, 460 confirmed by two blind readings) and 59 'L2' boundary/comparator faults over 77,601 typed quantities. Bill lint of six bills. Contains 23 .catala_en files, i.e. mixes in Catala for some rules.
- **Reuse for Łukasz:** Interesting mix of Lean (references) and Catala (rules); no licence, so read only.
- Post: [@andrewkoum, 2026-12-08](https://x.com/andrewkoum/status/2130377261173834164) – ~210k articles, ~180k citations; 2,811 errors incl. 634 reference faults and 367 temporal faults.
- Post: [@andrewkoum, 2026-12-08](https://x.com/andrewkoum/status/2130403768420217098) – Repo link.
- First seen 2026-12-09, last checked 2026-12-09.

<a id="montreal"></a>
### Reading Montréal's bylaws (lean-montreal-law)

- **Who:** Hristo Vassilev (@hristo_vassilev)
- **Jurisdiction / domain:** Canada – Montréal (municipal) – Municipal bylaw catalogue; traffic, idling, housing subsidies
- **Corpus:** City of Montréal bylaw catalogue export of 7 Dec 2026. Size: ~30,000 catalogue entries; Lean for selected provisions in nine subjects. Official source: yes (city open data).
- **Repository:** https://github.com/hristovassilev/lean-montreal-law – licence MIT, created 2026-12-08, last commit 2026-12-09, 54 commits, 7 stars
- **Replication:** Lean leanprover/lean4:v4.33.1; Mathlib: no. Build: lake build; tools/CheckAxioms.lean; tools/check_public_axioms.py. Status: CI 'Verify': success. Verdict: reproducible, small.
- **Approach (A, L1 (Python) + L3 for selected rules):** Python checks every record and link; Lean encodes selected provisions (e.g., two fine ranges for the same motorcycle offence). Honest scope statement: no case found where obeying one binding rule forces breaking another. Has a 'what Lean proves' note.
- **Reuse for Łukasz:** Good model of honest reporting: notes/proof-coverage.md says exactly what Lean proves and what Python found.
- Post: [@hristo_vassilev, 2026-12-08](https://x.com/hristo_vassilev/status/2130389291452776791) – ~30k records in the city's bylaw catalogue; minor contradictions; will email representatives.
- First seen 2026-12-09, last checked 2026-12-09.

<a id="macau"></a>
### Lean Macau Law (Chinese/Portuguese)

- **Who:** Weiwen Yin (@weiwenyin)
- **Jurisdiction / domain:** Macau SAR – Post-1976 local enactments, 16 codes, Basic Law; bilingual comparison
- **Corpus:** Census of 3,481 local instruments (441 laws, 917 administrative regulations, 340 pre-handover laws, 1,783 decree-laws), Basic Law, 16 codes; 2,653 in both languages, 828 Portuguese only; some OCR. Size: 129,913 articles; 73,490 cross-references. Official source: yes (with OCR for some).
- **Repository:** https://github.com/Witmanyin/lean-macau-law – licence MIT, created 2026-12-09, last commit 2026-12-09, 5 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.12.0; Mathlib: no. Build: REPRODUCE.md (Python 3.11 + pinned Lean). Status: CI 'Lean 4 Kernel Verification': success. Verdict: reproducible.
- **Approach (A, L1 + a few L3 case models):** Reference and numbering checks across both language versions, then Lean case models for specific legal readings (e.g., a recycling subsidy).
- **Reuse for Łukasz:** Bilingual comparison is analogous to comparing UN language versions (EN/FR/ES) of treaty-body texts.
- Post: [@weiwenyin, 2026-12-09](https://x.com/weiwenyin/status/2130530147568890308) – 3,481 enactments; 129,913 articles; 73,490 cross-references; 30,043 kernel theorems, 0 sorry.
- Post: [@weiwenyin, 2026-12-09](https://x.com/weiwenyin/status/2130530374791139352) – 'Inspired by lean-canadian-law'.
- First seen 2026-12-09, last checked 2026-12-09.

<a id="brazil-civil"></a>
### Lean Brazilian Civil Code

- **Who:** renoirvieir4 (same author as brazil-criminal)
- **Jurisdiction / domain:** Brazil (federal) – Civil Code (Lei 10.406/2002)
- **Corpus:** Code as published in the Diário Oficial (2002) and amending laws. Size: 85 .lean files; 44 inconsistencies reported. Official source: yes.
- **Repository:** https://github.com/renoirvieir4/lean-brazilian-civil-code – licence MIT, created 2026-12-09, last commit 2026-12-09, 4 commits, 68 stars
- **Replication:** Lean leanprover/lean4:v4.23.0; Mathlib: no. Build: lake build BrLaw; tools/no_sorry.py; tools/axioms.lean. Status: only GitHub Pages CI. Verdict: light.
- **Approach (A, L1 + typed rules by reading):** Same template; typed rules (duties, prohibitions, permissions, definitions, invalidities) by two readers; each fault checked against the enacted text.
- **Reuse for Łukasz:** 'Law or implementation?' section: each fault verified against the enacted text, which matches his citation-audit practice.
- First seen 2026-12-09, last checked 2026-12-09.

<a id="brazil-seferu"></a>
### Seferu: Brazilian law cites articles that do not exist

- **Who:** Seferu (@SeferuLabs)
- **Jurisdiction / domain:** Brazil – Cross-references in Brazilian legislation
- **Corpus:** unknown. Size: unknown. Official source: unknown.
- **Repository:** none found
- **Replication:** Lean unknown; Mathlib: unknown. Build: no public repo found. Status: n/a. Verdict: not replicable.
- **Approach (A, L1 (probably)):** Dangling-reference audit; details to read.
- **Reuse for Łukasz:** Low.
- **To do:** Read the seferu.com write-up; check for a repo.
- Source: [A lei brasileira cita artigos que não existem (seferu.com) – not yet read](https://t.co/0IzigfxYhQ)
- Post: [@SeferuLabs, 2026-12-08](https://x.com/SeferuLabs/status/2130409029428293673) – Links to research write-up on seferu.com.
- First seen 2026-12-09, last checked 2026-12-09.

<a id="japan-jp-law-lean"></a>
### jp-law-lean: reference checks over nearly all Japanese statutes

- **Who:** eightman999 (GitHub)
- **Jurisdiction / domain:** Japan – Laws, cabinet orders, ministerial ordinances from e-Gov
- **Corpus:** e-Gov law API v2 JSON. Size: 9,582 instruments (almost all in force); 1,202,757 references settled in Lean. Official source: yes.
- **Repository:** https://github.com/eightman999/jp-law-lean – licence Apache-2.0, created 2026-12-08, last commit 2026-12-09, 21 commits, 1 stars
- **Replication:** Lean v4.33.1 per README (no lean-toolchain at root); Mathlib: no. Build: Python generator (src/jp_law_lean); elan run leanprover/lean4:v4.33.1 lean <file>. Status: no CI; author reports all files compiled. Verdict: reproducible with effort.
- **Approach (A, L1):** Python extracts explicit, range and relative references (前条, 同項...) and generates Lean files whose Bool checker is evaluated by native_decide (so the trusted base includes the compiler).
- **Reuse for Łukasz:** Resolution of relative references ('the preceding paragraph') is the hard part of reference extraction; the parser is worth reading.
- First seen 2026-12-09, last checked 2026-12-09.

<a id="japan-law-jp-lean"></a>
### law-jp-lean: Japanese statutes, reading faults and normative conflicts

- **Who:** JUCK-Kurohasu (GitHub)
- **Jurisdiction / domain:** Japan – 44 statutes incl. tax and civil law
- **Corpus:** e-Gov law API v2, snapshot 2026-12-09, version IDs per law. Size: 44 laws; 12,383 main articles; 13,416 supplementary; 148,134 cross-references. Official source: yes.
- **Repository:** https://github.com/JUCK-Kurohasu/law-jp-lean – licence MIT, created 2026-12-09, last commit 2026-12-09, 14 commits, 3 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build, about 14 minutes on 4 cores. Status: CI 'build': success. Verdict: reproducible.
- **Approach (A, L1):** 'Same idea as lexifina (data generated, kernel hand-written)'; proves mismatches in deemed-reading clauses (読み替え) with native_decide.
- **Reuse for Łukasz:** Low.
- First seen 2026-12-09, last checked 2026-12-09.

<a id="japan-anno"></a>
### Takahiro Anno: Japanese statutes in Lean (experiment)

- **Who:** Takahiro Anno (@takahiroanno), member of the Japanese Diet (Team Mirai)
- **Jurisdiction / domain:** Japan – Current Japanese statutes
- **Corpus:** unknown for the Lean experiment. Size: unknown. Official source: unknown.
- **Repository:** none found
- **Replication:** Lean unknown; Mathlib: unknown. Build: no Lean repo found. Status: n/a. Verdict: not replicable yet.
- **Approach (A, L1 (probably)):** Copy of the US experiment; notable because the author is a legislator.
- **Reuse for Łukasz:** Signal that legislators take this up; watch for a repo.
- **To do:** Check for a public Lean repo.
- Source: [Earlier (Sept 2026) LLM-only refactoring of 2,100 laws / 96,780 articles (no Lean)](https://github.com/takahiroanno/ai-law-refactoring)
- Post: [@takahiroanno, 2026-12-09](https://x.com/takahiroanno/status/2130527865645195349) – Tried the US experiment on Japanese law; preliminary errors found.
- First seen 2026-12-09, last checked 2026-12-09.

<a id="poland-sobczak"></a>
### Michal Sobczak: complete Polish law (1,176 acts) in Lean

- **Who:** Michal Sobczak (@MichalXSobczak)
- **Jurisdiction / domain:** Poland – Polish statutes (1,176 acts)
- **Corpus:** probably ISAP/ELI consolidated texts (not stated). Size: 1,176 acts; 585 invalid links. Official source: unknown.
- **Repository:** none found
- **Replication:** Lean unknown; Mathlib: unknown. Build: no public repo found (GitHub search on 9.12). Status: n/a. Verdict: not replicable.
- **Approach (A, L1):** Lexifina-style structural layer; the author himself says Python finds the same thing.
- **Reuse for Łukasz:** Direct relevance (Polish law); his own admission that Lean added nothing over Python is the key data point. Possible contact.
- **To do:** Watch for a repo.
- Post: [@MichalXSobczak, 2026-12-09](https://x.com/MichalXSobczak/status/2130549477786198461) – Reply to the Maaz critique: 'only a mere structurizing, not actually formalizing'; earlier static Python gave the same results; 585 invalid links.
- First seen 2026-12-09, last checked 2026-12-09.

<a id="hungary"></a>
### lean-hu-law: Hungarian Acts as Lean data

- **Who:** tomzorz (GitHub)
- **Jurisdiction / domain:** Hungary – All Acts (törvények) in the Nemzeti Jogszabálytár
- **Corpus:** njt.hu consolidated texts served on 2026-12-08. Size: 5,470 Acts (2,339 repealed); 907,510 top-level units; 487,233 subdivisions. Official source: yes (consolidated).
- **Repository:** https://github.com/tomzorz/lean-hu-law – licence CC0-1.0, created 2026-12-09, last commit 2026-12-09, 4 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.35.0; Mathlib: no. Build: Git LFS needed for results; see README. Status: no CI. Verdict: large (10,335 .lean files, ~145 MB).
- **Approach (A, L1 + LLM reading layers):** Modelled on lexifina/lean-us-law 'without its Gödel part'; LLM read layers for logic and wording faults in twelve core Acts.
- **Reuse for Łukasz:** Low.
- First seen 2026-12-09, last checked 2026-12-09.

<a id="unfccc-decisions"></a>
### David Dao: 953 UNFCCC decisions (COP/CMP/CMA) in Lean

- **Who:** David Dao (@dwddao)
- **Jurisdiction / domain:** International (UN climate regime) – All adopted COP, CMP and CMA decisions since 1995
- **Corpus:** UNFCCC decisions converted to XML. Size: 953 decisions. Official source: UNFCCC decision texts (presumably).
- **Repository:** none found
- **Replication:** Lean unknown; Mathlib: unknown. Build: no public repo found (GitHub user daviddao has none on this). Status: n/a. Verdict: not replicable yet.
- **Approach (A, L1):** Reference layer over decisions of treaty bodies (COP/CMP/CMA).
- **Reuse for Łukasz:** HIGH: the only international-law corpus seen so far, and structurally the same problem as his citation audit of treaty-body general comments. Worth contacting or watching for code.
- **To do:** Watch for a repo; check his later posts.
- Post: [@dwddao, 2026-12-09](https://x.com/dwddao/status/2130652289471758531) – After COP31 (Türkiye): 953 decisions converted to XML, Lean found 12 slips and wrong references.
- First seen 2026-12-09, last checked 2026-12-09.

## A+B. Reference layer plus some executable rules

<a id="china-lean-cn-law"></a>
### LEAN-CHINA-LAW (lean-cn-law)

- **Who:** YinkaiYu (GitHub)
- **Jurisdiction / domain:** People's Republic of China – Labour Contract Law, Individual Income Tax Law, Civil Code (succession), related regulations and judicial interpretations
- **Corpus:** National laws and regulations database text, SHA-256 fingerprinted. Size: pilot: 6 texts, 284 articles, 90 internal cross-references; later 6 + 26 judicial interpretations. Official source: yes.
- **Repository:** https://github.com/YinkaiYu/lean-cn-law – licence Apache-2.0, created 2026-12-08, last commit 2026-12-09, 62 commits, 10 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: see README. Status: CI 'Verify Lean 4 Formalization & Corpus Sync': success. Verdict: reproducible, small.
- **Approach (A+B, L1 + L3 (boundary rules)):** Four layers: tamper-evident corpus, normative skeleton (numbering and references proved), typed rules for thresholds and ordering (finds 'cliffs' such as one yuan more salary), and explicit reserved zones for open-texture terms ('serious circumstances', 'reasonable period') that the machine must not decide.
- **Reuse for Łukasz:** Explicit 'reserved for human judgment' zones are a pattern worth copying.
- Source: [Online portal and phase-1 report](https://www.yykspace.com/lean-cn-law/)
- First seen 2026-12-09, last checked 2026-12-09.

<a id="brazil-criminal"></a>
### Lean Brazilian Criminal Code (+ white-collar laws)

- **Who:** Renoir Vieira (@renoirvieira)
- **Jurisdiction / domain:** Brazil (federal) – Criminal Code (DL 2.848/1940) and white-collar, financial and money-laundering crime
- **Corpus:** Planalto official compilation. Size: 52 .lean files; every article and unit incl. penalty lines. Official source: official compilation.
- **Repository:** https://github.com/renoirvieir4/lean-brazilian-criminal-code – licence MIT, created 2026-12-09, last commit 2026-12-09, 1 commits, 13 stars
- **Replication:** Lean leanprover/lean4:v4.23.0; Mathlib: no. Build: REPRODUCE.md; about half a minute and 3.3 GB memory. Status: only GitHub Pages CI. Verdict: light; single commit.
- **Approach (A+B, L1 + L3 (penalties)):** Lexifina-style reference layer; in addition the kernel reads each penalty from the words and computes consequences (prescription, small-claims court, suspension of proceedings, non-prosecution agreement, pre-trial detention). Rules typed by one reader and checked by a second.
- **Reuse for Łukasz:** Penalty-to-consequence computation shows how a route-A corpus can grow a small route-B layer.
- Post: [@renoirvieira, 2026-12-09](https://x.com/renoirvieira/status/2130590776182686152) – Launch; repo link.
- First seen 2026-12-09, last checked 2026-12-09.

<a id="wales"></a>
### Welsh primary legislation in Lean 4

- **Who:** O. J. Dutfield (GitHub PrinceOfWales-1)
- **Jurisdiction / domain:** Wales – All 100 Acts and Measures of the Senedd (EN/CY); Renting Homes (Wales) Act 2016
- **Corpus:** Acts and Measures as at 9 Dec 2026, English and Welsh. Size: 100 instruments; 9,410 cross-reference targets; 11 faults; 10 EN/CY contradictions. Official source: yes.
- **Repository:** https://github.com/PrinceOfWales-1/welsh-law-lean – licence MIT, created 2026-12-09, last commit 2026-12-09, 5 commits, 0 stars
- **Replication:** Lean Lean 4.36.0 (pinned in lean/lean-toolchain); Mathlib: no. Build: cd lean && lake build (346 theorems, about three minutes); lake env lean tests/NegativeControls.lean (six false claims the kernel must reject). Status: no CI. Verdict: small and quick to reproduce.
- **Approach (A+B, L1 + one L3 result):** Reference layer, bilingual contradictions proved from both enacted texts, and one rule-level theorem (a landlord's break clause cannot end an ordinary contract before term, except for tenancies starting 30/31 August). Includes negative controls: false claims that must fail.
- **Reuse for Łukasz:** Negative controls are the single best practice to copy: they show the checker can say no.
- Source: [Paper 'Dangling references in the statute law of Wales' (Dutfield, Dec 2026), from the author](https://github.com/PrinceOfWales-1/welsh-law-lean)
- First seen 2026-12-09, last checked 2026-12-09.

## B. Executable rule models with property proofs

<a id="lexifina-tax-models"></a>
### Lexifina lean-tax-models: 202 tax systems in Lean 4

- **Who:** Lexifina
- **Jurisdiction / domain:** 202 countries and territories – Tax law (income and other taxes) as executable models with a shared kernel
- **Corpus:** Tax rules of 202 systems; French income tax 2020–2025 checked against the DGFiP's own program. Size: 5,873 .lean files; '62 billion search runs' claimed. Official source: per country.
- **Repository:** https://github.com/lexifina/lean-tax-models – licence CC0-1.0, created 2026-11-26, last commit 2026-12-06, 1842 commits, 12 stars
- **Replication:** Lean leanprover/lean4:v4.35.0 per project; Mathlib: no. Build: lake build (about half a minute on first build, per README). Status: no CI runs on GitHub. Verdict: light to reproduce per country.
- **Approach (B, L3):** Executable tax models with a composer that chains entities, payments and years across countries; search for loopholes, drafting faults and mistakes in official tax calculators.
- **Reuse for Łukasz:** Low: human-rights law is rarely arithmetic.
- Source: [README](https://github.com/lexifina/lean-tax-models)
- First seen 2026-12-09, last checked 2026-12-09.

<a id="china-law-lean-atlas"></a>
### China law Lean atlas (3D graph + condition compatibility)

- **Who:** ai-yang (GitHub)
- **Jurisdiction / domain:** People's Republic of China – Civil Code, Individual Income Tax Law, VAT Law, Enterprise Income Tax Law
- **Corpus:** Official text snapshot fixed on 26 Nov 2026, each article split into rule branches by conditions. Size: 4 laws; 58 .lean files. Official source: yes, with checksums.
- **Repository:** https://github.com/ai-yang/china-law-lean-atlas – licence none, created 2026-11-27, last commit 2026-11-27, 1 commits, 1 stars
- **Replication:** Lean Lean 4.20.0 (per README; no lean-toolchain at root); Mathlib: no. Build: Python 3.9+, Bash, elan toolchain install v4.20.0. Status: no CI. Verdict: single commit; unclear.
- **Approach (B, L3):** Pre-wave project. Choose any two articles and Lean checks whether their conditions imply, exclude or can co-occur; local website shows links between articles.
- **Reuse for Łukasz:** Pairwise 'can both apply?' checks resemble overlap questions between treaty obligations; no licence.
- First seen 2026-12-09, last checked 2026-12-09.

<a id="indonesia"></a>
### Hukum Indonesia Lean

- **Who:** Thoriq Akbar (@isninkhamiss)
- **Jurisdiction / domain:** Indonesia – Indexed legislation; executable income-tax rules (PPh), labour law next
- **Corpus:** Official promulgated sources (enactment PDFs, JDIH), pinned and versioned. Size: 23 .lean files; tax rules for 2022. Official source: yes, with notes on drift in editorial consolidations.
- **Repository:** https://github.com/thoriqakbar0/hukum-id-lean – licence MIT, created 2026-12-09, last commit 2026-12-09, 26 commits, 6 stars
- **Replication:** Lean leanprover/lean4:v4.19.0; Mathlib: no. Build: lake exe pph17 / pphbalance / kup3 ... ; scripts/check_corpus.py rejects sorry, admit, axiom, native_decide. Status: CI 'Lean checks': success. Verdict: reproducible, small.
- **Approach (B, L3):** Bounded, deterministic rules anchored to promulgated sources, tested on boundary cases, returning explicit Unknown when facts, scope or readings are missing. Cites Bommarito's levels; also holds .l4 files (L4 legal DSL).
- **Reuse for Łukasz:** Design principles (pin official sources; 'a green build is not legal authority'; explicit Unknown) are directly reusable in his own tools.
- Post: [@isninkhamiss, 2026-12-09](https://x.com/isninkhamiss/status/2130579237870649582) – 'Formalized subset of Indonesian legal code'; labour law next.
- First seen 2026-12-09, last checked 2026-12-09.

<a id="us-food-law"></a>
### food-law-lean: 21 CFR Parts 113, 114, 117

- **Who:** bryanquocle (GitHub)
- **Jurisdiction / domain:** United States (FDA) – Food-processing regulation: low-acid and acidified foods, CGMP and preventive controls
- **Corpus:** eCFR versioner snapshot of 2026-12-03 for selected sections, SHA-256 hashes. Size: 11 .lean files; 13 boundary cases. Official source: eCFR (unofficial compilation).
- **Repository:** https://github.com/bryanquocle/food-law-lean – licence MIT, created 2026-12-08, last commit 2026-12-08, 1 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build; lake exe foodlaw selftest. Status: no CI. Verdict: small.
- **Approach (B, L3):** Every rule is a decidable Lean function over typed records (pH and water activity as scaled integers); the same functions back a JSON CLI and the proofs.
- **Reuse for Łukasz:** Low.
- First seen 2026-12-09, last checked 2026-12-09.

<a id="us-tax-351"></a>
### us-tax-lean: IRC § 351 (corporate formations)

- **Who:** nlaanait (GitHub)
- **Jurisdiction / domain:** United States (federal tax) – IRC § 351 and related provisions
- **Corpus:** Extracted from lexifina/global-law. Size: 273 .lean files. Official source: via Lexifina.
- **Repository:** https://github.com/nlaanait/us-tax-lean – licence CC0-1.0, created 2026-12-06, last commit 2026-12-06, 1 commits, 1 stars
- **Replication:** Lean leanprover/lean4:v4.35.0; Mathlib: no. Build: lake build +LegalProofs.USTax corp351 CorporateTaxTests; ProofAudit.lean. Status: CI: success. Verdict: reproducible.
- **Approach (B, L3):** Clause-by-clause executable model with a CLI evaluator and mutation tests; proposes a submodule architecture for global-law.
- **Reuse for Łukasz:** Low.
- First seen 2026-12-09, last checked 2026-12-09.

<a id="india-pramaana"></a>
### Pramaana Labs: Indian income-tax (ITR-2) logic in Lean

- **Who:** Pramaana Labs (Manoj)
- **Jurisdiction / domain:** India – Personal income tax computation (ITR-2), marginal relief and cess
- **Corpus:** ITR-2 form computations. Size: not stated. Official source: tax form logic.
- **Repository:** none found
- **Replication:** Lean not stated; Mathlib: not stated. Build: no public repo (commercial beta platform). Status: n/a. Verdict: not replicable.
- **Approach (B, L3):** Pre-wave. Proved that Indian tax is not monotonic (at 51 lakh, take-home pay is Rs 4,000 lower than at 50 lakh; up to Rs 36,416 near 2 crore) because marginal relief excludes cess; proved monotonicity after the fix.
- **Reuse for Łukasz:** Clean example of what a Lean proof adds over testing: a property (monotonicity, fairness) proved for all inputs.
- Source: [When Math Meets Policy: Formalizing Indian Tax Logic (17 Jun 2026)](https://pramaanalabs.ai/blog/when-math-meets-policy-formalizing-indian-tax-logic)
- Post: [@sanjaygsub, 2026-12-09](https://x.com/sanjaygsub/status/2130538560193462572) – Links the Pramaana post while clarifying what is actually in Lexifina's Lean.
- First seen 2026-12-09, last checked 2026-12-09.

## C. Legal-reasoning frameworks and semantic rule models

<a id="austria"></a>
### austrian-law-lean: Austrian law with supreme-court case law

- **Who:** Harald Schilly (@Ha_Sch)
- **Jurisdiction / domain:** Austria – Civil law (ABGB: inheritance, property, adoption, adult protection), criminal law (StGB), deadlines, amounts, legal consequences, OGH/VfGH/VwGH case law
- **Corpus:** RIS (Rechtsinformationssystem) text in force on 4 Dec 2026, with RIS document numbers per provision; OGH legal-rule numbers (RS...). Size: ~3,500 provisions; ~10,500 theorems; 1,116 .lean files. Official source: yes (RIS), cited per provision.
- **Repository:** https://github.com/haraldschilly/austrian-law-lean – licence Apache-2.0, created 2026-12-03, last commit 2026-12-09, 387 commits, 2 stars
- **Replication:** Lean leanprover/lean4:v4.37.0-rc1; Mathlib: no. Build: lake build AustrianLawLean --wfail; lake env lean verify/Axioms.lean (only propext, Classical.choice, Quot.sound). Status: CI 'Lean build': success. Verdict: reproducible; no sorry, no axiom, no native_decide.
- **Approach (C, L3 (semantic rules and properties)):** Hand/LLM-written semantic models per topic: predicates for conditions (e.g., unworthiness to inherit under §§ 539–542 ABGB) and theorems about properties ('a non-owner cannot transfer ownership except under § 367 ABGB'). Discretion and court interpretation are parameters, not decided. Models deliberately simplified, with a strong disclaimer. Started 3 Dec, before the Lexifina wave.
- **Reuse for Łukasz:** Closest to what a human-rights lawyer would call formalisation: rules with conditions and exceptions, case law cited per rule, discretion as parameter. Apache-2.0. Good model for encoding, e.g., limitation clauses with 'necessary in a democratic society' as a parameter.
- Source: [Österreichisches Recht in Lean 4 (aixiv) – not yet read](https://aixiv.online/abs/2612.02726)
- Post: [@Ha_Sch, 2026-12-09](https://x.com/Ha_Sch/status/2130720260542046312) – Hobby project; Claude delivered 10,500 proved theorems on 3,500 provisions, incl. case law of the highest courts.
- Post: [@Ha_Sch, 2026-12-09](https://x.com/Ha_Sch/status/2130720910378422350) – Technical details: aixiv.online/abs/2612.02726; PDF in repo.
- First seen 2026-12-09, last checked 2026-12-09.

<a id="japan-tax"></a>
### Japan Tax Law in Lean 4 (residency determination)

- **Who:** Unjuno (GitHub)
- **Jurisdiction / domain:** Japan – Income Tax Act art. 2(1)(iii),(v), art. 3; Enforcement Order arts. 13–15 (residency)
- **Corpus:** Pinned versions in force on 2026-11-15. Size: 3,224 .lean files (incl. generated audits). Official source: yes.
- **Repository:** https://github.com/Unjuno/japan-tax-law-lean – licence MIT, created 2026-11-14, last commit 2026-12-09, 2484 commits, 2 stars
- **Replication:** Lean leanprover/lean4:v4.35.0; Mathlib: no. Build: see README. Status: CI 'Lean & Audit verification': last two completed runs FAILED. Verdict: currently broken in CI.
- **Approach (C, L3):** Pre-wave PoC. Residency as a four-valued Verdict (established / unknown / contradiction / ...); unknown is never treated as false. An implementation and an independent formal spec, with soundness and consistency theorems. Explicit disclaimer that Lean proves only propositions inside the model.
- **Reuse for Łukasz:** The many-valued verdict (unknown ≠ false) and spec-vs-implementation split are good patterns for any legal checker.
- First seen 2026-12-09, last checked 2026-12-09.

<a id="poland-polishlawlean"></a>
### PolishLawLean (built on LegalLean)

- **Who:** Marek Kowalczyk (GitHub marekkowalczyk)
- **Jurisdiction / domain:** Poland – Civil procedure (k.p.c. art. 598^15 and related case law), planned k.c., k.r.o., administrative and tax law
- **Corpus:** Selected k.p.c. provisions and published case law (orzecznictwo); hypothetical parties. Size: 5 .lean files. Official source: statute text.
- **Repository:** https://github.com/marekkowalczyk/polish-law-lean – licence MIT, created 2026-11-13, last commit 2026-11-13, 2 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.29.1; Mathlib: yes, v4.29.1 (via a fork of LegalLean on a 'cursor/fix-lake-build-and-ci' branch). Build: lake exe cache get; lake build; scripts/check_axioms.sh. Status: CI 'PolishLawLean CI': success. Verdict: reproducible but depends on an unmerged fork branch.
- **Approach (C, L3):** Pre-wave. Decidable formal prerequisites (enforceable title, standing, deadlines such as the 6-month rule in art. 598^20 k.p.c.) as Bool predicates; vague concepts (pojęcia nieostre, VaguePL) and judicial discretion marked as explicit open texture; zero sorry, standard axioms only.
- **Reuse for Łukasz:** Only Polish project with real semantic encoding and a Polish vocabulary for open texture. Small; a possible Polish collaborator.
- First seen 2026-12-09, last checked 2026-12-09.

<a id="legallean"></a>
### LegalLean: Verified Legal Reasoning in Lean 4

- **Who:** edu-ap (GitHub)
- **Jurisdiction / domain:** Case studies: US (IRC §163(h), O-1 visa), Australia (TCP Code), compliance controls – General framework for legal rules with deontic modality, defeasibility and evidence
- **Corpus:** Hand-built case studies; accompanying monograph 'Verified Legal Reasoning: From Natural Language to Formal Proof'. Size: 18 .lean files. Official source: n/a.
- **Repository:** https://github.com/edu-ap/legal-lean – licence MIT, created 2026-03-24, last commit 2026-06-11, 12 commits, 8 stars
- **Replication:** Lean leanprover/lean4:v4.29.1; Mathlib: yes, v4.29.1. Build: lake build (Mathlib cache); Dockerfile provided; VERIFICATION.md. Status: CI: last run 'action_required' (awaiting approval), previous success. Verdict: reproducible with Mathlib download; small.
- **Approach (C, L3):** Three layers: Lean types and proofs, a JSON claim-evidence graph with defeat relations, and prose. Core types: Deontic (permitted/prohibited/obligatory), LegalRule with defeasibility metadata, EvidenceFor (propositions as types), FormalisationBoundary (Hart's open texture as a type). LLMs fill 'sorry' stubs (Perplexity, Aristotle); Lean checks.
- **Copied by:** poland-polishlawlean
- **Reuse for Łukasz:** Most reusable conceptual vocabulary for human-rights law: obligations (respect/protect/fulfil) as Deontic, limitation clauses as defeaters, vague standards as FormalisationBoundary. MIT.
- First seen 2026-12-09, last checked 2026-12-09.

<a id="contract-law-student"></a>
### MATH 157 final project: contract law in Lean vs Z3

- **Who:** Samarth Ghodke (GitHub samarthg123)
- **Jurisdiction / domain:** Common-law contract doctrine (generic) – Contract validity, capacity, duress, statute of frauds, breach
- **Corpus:** Textbook doctrine. Size: 6 .lean files. Official source: n/a.
- **Repository:** https://github.com/samarthg123/math157-finalproject-law-lean – licence none, created 2026-04-29, last commit 2026-06-06, 40 commits, 1 stars
- **Replication:** Lean not pinned; Mathlib: no. Build: not documented. Status: no CI. Verdict: teaching toy.
- **Approach (C, L3 (toy)):** Hand-encoded doctrine as types and theorems, compared with Z3 in Python.
- **Reuse for Łukasz:** Teaching example (Lean vs SMT on the same rule).
- First seen 2026-12-09, last checked 2026-12-09.

## D. Logic metatheory (deontic logic)

<a id="deontic-kjos-hanssen"></a>
### Deontic logic: classification for contrary-to-duty obligations (Lean + Mathlib)

- **Who:** Bjørn Kjos-Hanssen (@kjoshanssen)
- **Jurisdiction / domain:** n/a (logic) – Deontic logic metatheory (Carmo–Jones 1997 conditions, explosion for contrary-to-duty obligations)
- **Corpus:** Mathematical results, with a blueprint. Size: 13 .lean files. Official source: n/a.
- **Repository:** https://github.com/bjoernkjoshanssen/deontic – licence none (no LICENSE file), created 2025-02-14, last commit 2026-06-07, 52 commits, 2 stars
- **Replication:** Lean leanprover/lean4:v4.27.0-rc1; Mathlib: yes (master at the pinned manifest). Build: lake build; blueprint. Status: CI 'Compile blueprint': success. Verdict: reproducible.
- **Approach (D, n/a (logic, not law)):** Proves properties of a deontic logic itself, not of any statute. The only 'deontic logic embedded in Lean' found so far with real proofs.
- **Reuse for Łukasz:** If he wants to reason about obligations (e.g., conflicting state obligations), this is the formal base; no licence, so cite rather than copy.
- Post: [@kjoshanssen, 2026-12-06](https://x.com/kjoshanssen/status/2129637242125894056) – Google DeepMind also formalised his classification result for deontic logic, which he had formalised in Lean himself.
- First seen 2026-12-09, last checked 2026-12-09.

## E. Non-Lean comparators

<a id="catala"></a>
### Catala (not Lean): DSL for law with formal semantics

- **Who:** Inria / Denis Merigoux and team
- **Jurisdiction / domain:** France (tax code, used in production), others – Tax and benefit rules (literate programming next to statute text)
- **Corpus:** French tax code and others. Size: n/a. Official source: yes.
- **Repository:** https://github.com/CatalaLang/catala – licence Apache-2.0, created 2020-04-17, last commit 2026-12-09, 5898 commits, 2477 stars
- **Replication:** Lean n/a (OCaml); Mathlib: n/a. Build: opam/OCaml. Status: active; one DEB packaging job failed. Verdict: mature.
- **Approach (E, L3):** Default logic built into the language (exceptions override general rules), code interleaved with the statute text; the established 'rules as code' route that the Lean wave mostly ignores. lean-qc-law mixes in .catala_en files.
- **Reuse for Łukasz:** If he ever needs executable rules, Catala's default-logic model of exceptions is more mature than any Lean project here.
- Source: [Catala website](https://catala-lang.org)
- Post: [@ant_poels, 2026-12-09](https://x.com/ant_poels/status/2130706846503842073) – Reply to Maaz: the French tried another approach 6 years ago with Catala; FAQ mentions LLMs.
- Post: [@ejgallego, 2026-11-16](https://x.com/ejgallego/status/2122111958237262328) – Points to Catala's work on the French tax code.
- First seen 2026-12-09, last checked 2026-12-09.

<a id="axeyum-bommarito"></a>
### Axeyum (not Lean): SMT solver stack for compiled statutes

- **Who:** Michael Bommarito (@mjbommar)
- **Jurisdiction / domain:** United States (CFAA 18 U.S.C. § 1030; Titles 1–5 pilot) – Executable statutory rules checked by SAT/SMT (QF_BV)
- **Corpus:** CFAA hand-coded; LLM-assisted pilot over US Code Titles 1–5 (~3% of the Code). Size: Title 3 benchmark: 319 cases over 58 sections. Official source: yes.
- **Repository:** none found
- **Replication:** Lean n/a (Rust; includes a small Lean-core kernel); Mathlib: n/a. Build: browser WASM demos on axeyum.com. Status: n/a. Verdict: demos public; code status not checked.
- **Approach (E, L3):** Rules as solver constraints: sat/unsat/unknown, with replay of models. Reports negative results honestly: a $3,000 vs $300,000 unit bug that passed LLM review and formal checks; compiled rules matched the answer key less often (68.3%) than a direct LLM reading (93.1%) on the Title 3 pilot.
- **Reuse for Łukasz:** His five-level ladder is the best frame for the synthesis and for teaching; the pre-registered benchmark is a model for evaluating any formalisation.
- Source: [what it would mean to compile the law (7 Dec 2026)](https://michaelbommarito.com/blog/compiling-the-law/)
- First seen 2026-12-09, last checked 2026-12-09.

## V. Vision and critique

<a id="commentary-bommarito-levels"></a>
### Bommarito: five levels of 'compiling the law' (L0–L4)

- **Who:** Michael Bommarito
- **Jurisdiction / domain:** n/a – Method
- **Replication:** Lean None; Mathlib: None. Build: None. Status: None. Verdict: None.
- **Approach (V, n/a):** L0 official text and provenance; L1 outline and cross-reference graph (Lexifina's proved core); L2 typed quantities, dates, definitions; L3 executable rules and solver checks (Catala, French tax compiler); L4 facts, judgment and legal weight (no compiler). Four targets to align on: official versioned sources; open lawyer-reviewed rule libraries with boundary tests; honest 'unknown'; rules for contestability and the weight of machine output. Drafts with Riehl, Katz, Hartung: 'Formalizing Law', 'Is Law a Verifiable Domain for AI?', 'Verifiable Law'.
- **Reuse for Łukasz:** Adopt as the classification frame (used in this log).
- Source: [what it would mean to compile the law](https://michaelbommarito.com/blog/compiling-the-law/)
- Post: [@mjbommar, 2026-12-08](https://x.com/mjbommar/status/2130314561999749456) – Blog link.
- First seen 2026-12-09, last checked 2026-12-09.

<a id="commentary-maaz"></a>
### Maaz: the Lean law 'formalizations' are slop and hype

- **Who:** @mmaaz_98
- **Jurisdiction / domain:** n/a – Critique
- **Replication:** Lean None; Mathlib: None. Build: None. Status: None. Verdict: None.
- **Approach (V, n/a):** Mainstream technical critique of route A; consistent with what the code shows (CaLaw/Basic.lean, Lexifina's Norm strings).
- **Reuse for Łukasz:** Use as the counter-position when presenting the topic.
- Post: [@mmaaz_98, 2026-12-09](https://x.com/mmaaz_98/status/2130481716825579639) – They store laws as structs of strings; only structural checks are proved; contradictions were found by LLMs, not Lean.
- Post: [@thebrownmale, 2026-12-09](https://x.com/thebrownmale/status/2130609540274246046) – Agrees: anyone who knows Lean would be sceptical.
- Post: [@joaoli13, 2026-12-09](https://x.com/joaoli13/status/2130611949876531466) – Agrees.
- Post: [@nimbus0207, 2026-12-09](https://x.com/nimbus0207/status/2130664642930176226) – Chinese analysis: of 1,516 logic errors Lean proved none; most-shared 2,365 'errors' came from text reading; repo later reclassified.
- Post: [@HatchSystem, 2026-12-08](https://x.com/HatchSystem/status/2130311655661965455) – Japanese article: how far Lean 4 can decide law; only structural issues are machine-provable.
- Post: [@gregojaca, 2026-12-08](https://x.com/gregojaca/status/2130319781169381633) – No axioms or real proofs about what the law does; title is clickbait.
- First seen 2026-12-09, last checked 2026-12-09.

<a id="commentary-matthan"></a>
### Rahul Matthan: 'A Lean for Law' (Mint, Ex Machina 506)

- **Who:** Rahul Matthan (@matthan)
- **Jurisdiction / domain:** India (examples) – Vision: law as an axiomatic system
- **Replication:** Lean None; Mathlib: None. Build: None. Status: None. Verdict: None.
- **Approach (V, aims at L4):** Proposes the UDHR as the root axiom, constitutional rights as derived axioms, and every statute and judgment checked for consistency; a public, Mathlib-style library built by volunteers with AI doing most formalising; example: M.P. Sharma / Kharak Singh vs later privacy cases before Puttaswamy.
- **Reuse for Łukasz:** Directly in his field: a human-rights-as-axioms claim that an IHRL scholar can test or critique (indivisibility, limitation clauses, margin of appreciation are not axiomatic).
- Source: [A Lean for Law (9 Dec 2026)](https://rahulmatthan.com/ex-machina/2026/506.-a-lean-for-law/)
- Post: [@matthan, 2026-12-09](https://x.com/matthan/status/2130620033667895336) – 'We can build this out in the open, like Mathlib did for maths.'
- First seen 2026-12-09, last checked 2026-12-09.

<a id="commentary-other"></a>
### Other signals: deontic logics, institutional grammar, Lean meetups, clinical guidelines

- **Who:** various
- **Jurisdiction / domain:** n/a – Method and context
- **Replication:** Lean None; Mathlib: None. Build: None. Status: None. Verdict: None.
- **Approach (V, n/a):** Pointers to alternatives the Lean wave mostly ignores: deontic/paraconsistent logics, institutional grammar, L4, Catala.
- **Reuse for Łukasz:** Institutional Grammar (who may/must do what under which conditions) fits treaty obligations and could be a lighter alternative to Lean.
- Post: [@CityBureaucrat, 2026-12-04](https://x.com/CityBureaucrat/status/2128640389104156804) – Lean has no built-in conditional deontic or paraconsistent logic, which a statute corpus would need.
- Post: [@Vicnent, 2026-12-09](https://x.com/Vicnent/status/2130678059942531123) – Points to Catala/Inria and Institutional Grammar (Crawford & Ostrom; IG 2.0).
- Post: [@dcbuilder, 2026-12-08](https://x.com/dcbuilder/status/2130198936090779747) – An SF Lean 4 meetup had legal codes as one of the main talks.
- Post: [@chrischarts8, 2026-12-09](https://x.com/chrischarts8/status/2130730295674724642) – Formalised thousands of clinical practice guidelines; Lean is only a narrow part of the solution.
- Post: [@BenSovocool, 2026-12-08](https://x.com/BenSovocool/status/2130340608560746990) – Did similar work; 'formalizing' is marginal as a term, but useful to find errors from interacting provisions.
- Post: [@mengwong, 2026-12-09](https://x.com/mengwong/status/2130574189178568770) – Meng Weng Wong (L4 legal DSL) parodies the wave: Canadian law translated into Shakespeare and 'verified in Lean'.
- First seen 2026-12-09, last checked 2026-12-09.
