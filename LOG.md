# Lean & law watch – log

Updated 2026-12-29. 351 entries. Generated from `log.json`. Synthesis: [SYNTHESIS.md](SYNTHESIS.md).

Levels follow Bommarito: L0 source text, L1 outline and cross-references, L2 typed quantities and definitions, L3 executable rules and solver checks, L4 judgment and legal weight.

| Entry | Jurisdiction | Route | Level proved | Repo | Licence | Lean | Builds |
|---|---|---|---|---|---|---|---|
| [Lexifina: US federal (and state) law in Lean 4](#lexifina-us-law) | United States (federal; state law being  | A | L1 proved; L2–L3 claimed through LLM rea | [repo](https://github.com/lexifina/lean-us-law) | CC0-1.0 | v4.35.0 | No CI on GitHub. Authors state the full build wants about 30 |
| [Lexifina global-law: the world's law in git (with Lean proof](#lexifina-global-law) | Global (one repository per country, stat | A | L0 (source text and provenance) with som | [repo](https://github.com/lexifina/global-law) | CC0-1.0 for tools and structure; law text under each country repo's own terms | per sub-project (lean-proofs/) | GitHub Actions 'monitor' workflow failing in the last three  |
| [Lexifina lean-tax-models: 202 tax systems in Lean 4](#lexifina-tax-models) | 202 countries and territories | B | L3 | [repo](https://github.com/lexifina/lean-tax-models) | CC0-1.0 | v4.35.0 per project | no CI runs on GitHub |
| [Lean Canadian Law (federal Acts and regulations, EN/FR)](#canada-federal) | Canada (federal) | A | L1 | [repo](https://github.com/richardsondx/lean-canadian-law) | MIT | v4.23.0 | Workflow 'lean' (lean.yml), push to main + pull_request, run |
| [Lean Ontario Law](#ontario) | Canada – Ontario | A | L1 | [repo](https://github.com/richardsondx/lean-ontario-law) | MIT | v4.23.0 | CI 'lean': success |
| [lean-qc-law: Quebec law in force (French text as basis)](#quebec) | Canada – Quebec | A | L1 proved (645 kernel-proved errors), L2 | [repo](https://github.com/andrewkoumoudjian/lean-qc-law) | none (no LICENSE file: not reusable without permission) | v4.35.0 | no CI |
| [Reading Montréal's bylaws (lean-montreal-law)](#montreal) | Canada – Montréal (municipal) | A | L1 (Python) + L3 for selected rules | [repo](https://github.com/hristovassilev/lean-montreal-law) | MIT | v4.33.1 | CI 'Verify': success |
| [Lean Macau Law (Chinese/Portuguese)](#macau) | China, Macao Special Administrative Regi | A | L1 + a few L3 case models | [repo](https://github.com/Witmanyin/lean-macau-law) | MIT | v4.12.0 | CI 'Lean 4 Kernel Verification': success |
| [LEAN-CHINA-LAW (lean-cn-law)](#china-lean-cn-law) | People's Republic of China | A+B | L1 + L3 (boundary rules) | [repo](https://github.com/lean-cn-law/lean-cn-law) | Apache-2.0 | v4.36.0 | Workflow 'Verify Lean 4 Formalization & Corpus Sync' (ci.yml |
| [China law Lean atlas (3D graph + condition compatibility)](#china-law-lean-atlas) | People's Republic of China | B | L3 | [repo](https://github.com/ai-yang/china-law-lean-atlas) | none | Lean 4.20.0 (per README; no le | no CI |
| [Lean Brazilian Criminal Code (+ white-collar laws)](#brazil-criminal) | Brazil (federal) | A+B+C | L3 (selected rules), L1–L2 (corpus) | [repo](https://github.com/renoirvieir4/lean-brazilian-criminal-code) | MIT | v4.23.0 | Workflow 'Lean CI' (lean.yml) runs on push and pull_request, |
| [Lean Brazilian Civil Code](#brazil-civil) | Brazil (federal) | A+B+C | L3 (selected rules), L1–L2 (corpus) | [repo](https://github.com/renoirvieir4/lean-brazilian-civil-code) | MIT | v4.23.0 | Workflow 'Lean CI' (lean.yml) runs on push and pull_request, |
| [Seferu: Brazilian law cites articles that do not exist](#brazil-seferu) | Brazil | A | L1 (probably) | none found |  | unknown | n/a |
| [Hukum Indonesia Lean](#indonesia) | Indonesia | B | L3 | [repo](https://github.com/thoriqakbar0/hukum-id-lean) | MIT | v4.19.0 | Workflow 'Lean checks' (lean.yml) is workflow_dispatch only |
| [austrian-law-lean: Austrian law with supreme-court case law](#austria) | Austria | C | L3 (semantic rules and properties) | [repo](https://github.com/haraldschilly/austrian-law-lean) | Apache-2.0 | v4.37.0-rc1 | CI 'Lean build': success |
| [jp-law-lean: reference checks over nearly all Japanese statu](#japan-jp-law-lean) | Japan | A | L1 | [repo](https://github.com/eightman999/jp-law-lean) | Apache-2.0 | v4.33.1 per README (no lean-to | no CI |
| [law-jp-lean: Japanese statutes, reading faults and normative](#japan-law-jp-lean) | Japan | A | L1 | [repo](https://github.com/JUCK-Kurohasu/law-jp-lean) | MIT | v4.36.0 | CI 'build': success |
| [Takahiro Anno: Japanese statutes in Lean (experiment)](#japan-anno) | Japan | A | L1 + LLM reading | [repo](https://github.com/team-mirai/jp-law-lean) | AGPL-3.0 | v4.36.0 | only CodeQL in Actions |
| [Japan Tax Law in Lean 4 (tax-law inventory, structural audit](#japan-tax) | Japan | C | L3 | [repo](https://github.com/Unjuno/japan-tax-law-lean) | MIT | v4.35.0 | GitHub Actions on the default branch: Lean & Audit verificat |
| [Michal Sobczak: complete Polish law (1,176 acts) in Lean](#poland-sobczak) | Poland | A | L1 | [repo](https://github.com/michalasobczak/nomystria-polskie-prawo-lean) | MIT | v4.36.0 | Workflow 'Lean' (lean.yml) runs on push to main and pull_req |
| [PolishLawLean (built on LegalLean)](#poland-polishlawlean) | Poland | C | L3 | [repo](https://github.com/marekkowalczyk/polish-law-lean) | MIT | v4.29.1 | CI 'PolishLawLean CI': success |
| [LegalLean: Verified Legal Reasoning in Lean 4](#legallean) | Case studies: US (IRC §163(h), O-1 visa) | C | L3 | [repo](https://github.com/edu-ap/legal-lean) | MIT | v4.29.1 | CI: last run 'action_required' (awaiting approval), previous |
| [Welsh primary legislation in Lean 4](#wales) | Wales | A+B | L1 + one L3 result | [repo](https://github.com/mischasigtermans/welsh-law-lean) | MIT | Lean 4.36.0 (pinned in lean/le | no CI |
| [lean-hu-law: Hungarian Acts as Lean data](#hungary) | Hungary | A | L1 + LLM reading layers | [repo](https://github.com/tomzorz/lean-hu-law) | CC0-1.0 | v4.35.0 | no CI |
| [food-law-lean: 21 CFR Parts 113, 114, 117](#us-food-law) | United States (FDA) | B | L3 | [repo](https://github.com/bryanquocle/food-law-lean) | MIT | v4.36.0 | no CI |
| [us-tax-lean: IRC § 351 (corporate formations)](#us-tax-351) | United States (federal tax) | B | L3 | [repo](https://github.com/nlaanait/us-tax-lean) | CC0-1.0 | v4.35.0 | CI: success |
| [Pramaana Labs: Indian income-tax (ITR-2) logic in Lean](#india-pramaana) | India | B | L3 | none found |  | not stated | n/a |
| [David Dao: 953 UNFCCC decisions (COP/CMP/CMA) in Lean](#unfccc-decisions) | International (UN climate regime) | A | L1 | none found |  | unknown | n/a |
| [Deontic logic: classification for contrary-to-duty obligatio](#deontic-kjos-hanssen) | n/a (logic) | D | n/a (logic, not law) | [repo](https://github.com/bjoernkjoshanssen/deontic) | none (no LICENSE file) | v4.27.0-rc1 | CI 'Compile blueprint': success |
| [MATH 157 final project: contract law in Lean vs Z3](#contract-law-student) | Common-law contract doctrine (generic) | C | L3 (toy) | [repo](https://github.com/samarthg123/math157-finalproject-law-lean) | none | not pinned | no CI |
| [Catala: a programming language for law, with formal semantic](#catala) | France (tax code, used in production), o | E | L3 | [repo](https://github.com/CatalaLang/catala) | Apache-2.0 | n/a (OCaml) | active |
| [Axeyum: an SMT solver stack for compiled statutes](#axeyum-bommarito) | United States (CFAA 18 U.S.C. § 1030; Ti | E | L3 | [repo](https://github.com/mjbommar/axeyum) | Apache-2.0 | n/a (Rust; includes a small Le | Rust repository (not a Lean build) |
| [Bommarito: five levels of 'compiling the law' (L0–L4)](#commentary-bommarito-levels) | n/a | V | n/a | — |  |  |  |
| [Maaz: the Lean law 'formalizations' are slop and hype](#commentary-maaz) | n/a | V | n/a | — |  |  |  |
| [Rahul Matthan: 'A Lean for Law' (Mint, Ex Machina 506)](#commentary-matthan) | India (examples) | V | aims at L4 | — |  |  |  |
| [Other signals: deontic logics, institutional grammar, Lean m](#commentary-other) | n/a | V | n/a | — |  |  |  |
| [lean-ge-law: Georgian Law Lint, reference and numbering faul](#georgia-lint) | Georgia | A | L1 | [repo](https://github.com/arazorda/lean-ge-law) |  | v4.34.1 | Repository returns HTTP 404 since 10 Dec 2026. On 9 Dec the  |
| [lawean: legal IR and amendment compiler for Japanese law](#japan-lawean) | Japan | A+B | L1 + L3 pilot (8 articles) | [repo](https://github.com/bokuweb/lawean) | PolyForm-Noncommercial-1.0.0 | v4.15.0 | CI 'ci': latest run success (an earlier run failed on 4 Oct) |
| [law-dsl: executable drafting language, Delaware AI Companies](#law-dsl-delaware) | Delaware (US state), draft bill | B+C | L3 | [repo](https://github.com/Coeternal-LLC/law-dsl) |  | v4.36.0 | no CI |
| [uk-tax-lean: UK tax and benefit system for one household, 20](#uk-tax-household) | United Kingdom (England, Scotland, Wales | B | L3 | [repo](https://github.com/devitltduk/uk-tax-lean) |  | v4.36.0 | CI 'CI': latest runs success |
| [LeanDRO: auditable formalisation of Brazilian law](#brazil-leandro) | Brazil | C | L2 | [repo](https://github.com/franklinbaldo/leandro) | MIT | v4.34.0 | no CI |
| [korea-constitution-lean: Constitution of the Republic of Kor](#korea-constitution) | Republic of Korea | A+C | L2 | [repo](https://github.com/kuil09/korea-constitution-lean) |  | v4.36.0 | CI 'CI': latest runs success |
| [lean-halifax-law: Halifax Regional Municipality by-laws and ](#halifax) | Halifax, Nova Scotia, Canada (municipal) | A+B | L2 | [repo](https://github.com/meetr1912/lean-halifax-law) | MIT | v4.33.1 | CI 'Verify': latest runs success |
| [lean-london-ont-law: London (Ontario) penalty by-law citatio](#municipal-london-ont) | London, Ontario, Canada (municipal) | A | L1 | [repo](https://github.com/oldsnakenewtrik/lean-london-ont-law) | MIT | v4.33.1 | CI 'Verify': latest runs success |
| [BNS-Lean-Check: Bharatiya Nyaya Sanhita 2023 in Lean 4](#india-bns) | India | A+B | L2 | [repo](https://github.com/pragyaangaur/BNS-Lean-Check) | MIT | v4.35.0 | no CI |
| [lean-law-ext: what Lean can check in Korean labour rules](#korea-labour-ext) | Republic of Korea (labour standards; tre | C | L2 | [repo](https://github.com/seungmiyoon/lean-law-ext) |  | v4.33.1 | no CI |
| [charter: institutional specification and verification langua](#charter-institutions) | General (constitutions, governance proto | C | L3 | [repo](https://github.com/thecharter/charter) | MIT | v4.24.0 | CI 'Differential Target Verification': latest runs success |
| [lean-german-law: German federal law, cross-references checke](#germany-federal) | Germany (federal) | A | L1 | [repo](https://github.com/0hEve/lean-german-law) | MIT | v4.23.0 | no CI |
| [lean-mexican-law: Mexican federal and state laws as a Lean r](#mexico) | Mexico (federal and 125 state codes) | A+B | L1 (corpus); L3 in about 8 small rule mo | [repo](https://github.com/CoyStan/lean-mexican-law) | MIT (code), CC0-1.0 (data) | v4.36.0 | GitHub Actions: Lean 4 Formal Modules & Site CI = success (b |
| [lean-swedish-law: Swedish statutes (SFS) as Lean data with p](#sweden) | Sweden | A+B | L1; L3 for one act (Semesterlagen, 13 th | [repo](https://github.com/GustavFredrikson/lean-swedish-law) | CC0-1.0 | v4.35.0 | CI: success (recent runs) |
| [lean-norway-law: Norwegian laws and regulations checked with](#norway) | Norway | A | L1 | [repo](https://github.com/olebird/lean-norway-law) | CC0-1.0 | v4.35.0 | GitHub Actions on the default branch: CI=success (2026-12-12 |
| [lean-ch-law: Swiss federal law with trilingual parity proofs](#switzerland-federal) | Switzerland (federal) | A | L1 | [repo](https://github.com/swissspidy/lean-ch-law) | Apache-2.0 | v4.36.0 | CI: success (recent runs) |
| [lean-us-ca-tax: Federal and California tax law and calculato](#us-ca-tax-trinkle) | United States (federal) and California | A+B | L3 (partial) | [repo](https://github.com/Trinkle23897/lean-us-ca-tax) | CC0-1.0 | v4.35.0 | no CI |
| [ustax: US federal income tax calculator with Catala rules an](#ustax-2024) | United States (federal) | B | L3 | [repo](https://github.com/arniber21/ustax) | MIT | v4.35.0 (lean/lean-toolchain) | CI: latest run success |
| [leis-formais: Brazilian Constitution with proved procedure r](#brazil-leis-formais) | Brazil (federal) | A+B | L1 for the full text; L3 for selected pr | [repo](https://github.com/brenorb/leis-formais) | MIT | v4.36.0 | CI 'Verificação formal': success (recent runs) |
| [ley-chilena-lean: Chilean legislation, deadline calculators ](#chile) | Chile | B+C | L3 (selected articles) | [repo](https://github.com/elcomparemaquito/chilean-law-in-lean) | MIT | v4.14.0 | Lean CI: success |
| [china-criminal-law-formalization: archive of a PRC Criminal ](#china-criminal-formalization) | China (PRC) | V | none proved (Lean file is a candidate an | [repo](https://github.com/liyiliuxingyu/china-criminal-law-formalization) |  | n/a | no CI |
| [legalean: conflict and preemption checks between statutes](#legalean-preemption) | United States (federal vs. state immigra | C | L2 (thin) | [repo](https://github.com/mehdievaltimes/legalean) | MIT | stable (floating) | CI: success (recent runs) |
| [LexProof: logical consistency check of a Vietnamese law](#vietnam-lexproof) | Viet Nam | C | L3 (one law, 77 norms) | [repo](https://github.com/muahahaha55/LexProof) |  | v4.35.0 | Repository returned 404 on 25 Dec 2026 |
| [cotisations-sociales-et-patronales: French payroll contribut](#france-cotisations) | France | B | L3 | [repo](https://github.com/s5gw2wc849-lang/cotisations-sociales-et-patronales) |  | v4.34.1 | no CI |
| [uk-law-as-lean: UK social security legislation, structure pl](#uk-social-security) | United Kingdom (England and Wales, Great | A | L1 | [repo](https://github.com/alecgard/uk-law-as-lean) | none (no LICENSE file) | v4.36.0 | no Lean CI (only GitHub Pages deployment, success) |
| [ar-law-proofs: Argentine national tax law, executable models](#argentina-tax) | Argentina (national) | B | L3 | [repo](https://github.com/augusto-rehfeldt/ar-law-proofs) | none (no LICENSE file) | v4.36.0 | no CI |
| [lean-br-law: Brazilian federal, state and municipal law with](#brazil-br-law) | Brazil (Union, 26 states and the Federal | A | L1 (norm layer extracted, not outcome pr | [repo](https://github.com/bruno-lambreht/lean-br-law) | CC0-1.0 | v4.36.0 | no Lean CI (only GitHub Pages deployment, success) |
| [Lean-Law: Canadian federal law, structural audit and legisla](#canada-federal-lean-law) | Canada (federal, English and French) | A | L1 (the semantic v2 kernel is a small ab | [repo](https://github.com/Fink692/Lean-Law) | none (README: no licence chosen yet) | v4.19.0 | no CI |
| [CraneQ engine: US federal tax provisions as Lean definitions](#us-tax-craneq) | United States (federal) | B | L3 | [repo](https://github.com/craneq-io/engine) | Apache-2.0 | v4.35.0 | no CI |
| [FormalizeLaw-KR: Korean tax and capital-markets statutes, fo](#korea-formalizelaw-kr) | Republic of Korea | A+B | L3 | [repo](https://github.com/hermesheekon-ctrl/FormalizeLaw-KR) | MIT | v4.36.0 | no CI |
| [konflikt-lesarten: AI Act Art. 26(6) against GDPR Art. 17(1)](#eu-ai-act-gdpr) | European Union | C | L3 | [repo](https://github.com/MaCeeeee/konflikt-lesarten) | MIT | v4.12.0 | CI 'Lean-Beweis': success |
| [lean-turkish-law: Turkish legislation, citation graph and de](#turkey-lean-turkish-law) | Türkiye | A+B | L3 (seven bounded calculators) | [repo](https://github.com/mfurkanakinci/lean-turkish-law) | Apache-2.0 | v4.36.0 | GitHub Actions: Lean 4 & Differential CI = success (axiom au |
| [el-salvador-laws: El Salvador statutes, structure and fault ](#el-salvador) | El Salvador | A | L1 (a few small Hohfeldian and arithmeti | [repo](https://github.com/nicolasburtey/el-salvador-laws) | none (no LICENSE file) | v4.35.0 (per README; no lean-t | no Lean CI (only GitHub Pages deployment, success) |
| [lean-ley-espanola: the Spanish Constitution as executable ru](#spain-constitution) | Spain | B+C | L3 | [repo](https://github.com/PabloPC05/lean-ley-espanola) | Apache-2.0 | v4.36.0 | CI: success |
| [lean-indian-law: Indian Constitution, Acts and a theory of c](#india-lean-indian-law) | India (Union, 36 states and UTs, regulat | A+C | L1 (L3 for the amendment-route model) | [repo](https://github.com/saientropy/lean-indian-law) | Apache-2.0 (code); data CC BY 4.0 per README | v4.35.0 | no Lean CI (only GitHub Pages deployment, success) |
| [jp-law-verification-: Japanese law archive analysis with Lea](#japan-jp-law-verification) | Japan | A | L1 (certificates for chosen claims; a sm | [repo](https://github.com/takanotaiga/jp-law-verification-) | none (no LICENSE file) | v4.19.0 | Repository returns HTTP 404 (observed 16 Dec 2026). Earlier  |
| [uk-tax-rules-checker: test cases and Lean models for three U](#uk-tax-rules-checker) | United Kingdom | B | L3 | [repo](https://github.com/williamsinitiativesltd/uk-tax-rules-checker) | MIT (code); Open Government Licence (rule data and cases) | v4.36.0 | no CI |
| [lean-toronto-law: Toronto Municipal Code as Lean data and a ](#toronto) | Toronto, Canada (municipal) | A | L1 (text and clause structure as data);  | [repo](https://github.com/CyrusNuevoDia/lean-toronto-law) | none (NOTICE.md: maintainer states permission to publish City text; City copyright applies) | v4.33.1 | no CI |
| [boe2lean: Spanish Estatuto de los Trabajadores formalised by](#spain-et) | Spain | C | L3 (per-article executable models with t | [repo](https://github.com/alektebel/boe2lean) | none (no LICENSE file) | v4.36.0 (README badge; no lean | no CI |
| [impots-lean: French tax law (CGI) with calculators, cliff pr](#france-impots) | France | A+B | L3 claimed (cliff theorems for several t | [repo](https://github.com/benfavre/impots-lean) | MIT | v4.33.1 | CI: both workflows failed on the latest runs checked (09 Dec |
| [australia-lean: Commonwealth of Australia law in Lean, with ](#australia-federal) | Australia (Commonwealth) | A | L1 (structure and cross-references with  | [repo](https://github.com/chaitanyarahalkar/australia-lean) | CC0-1.0 | v4.35.0 | no CI |
| [deontic: defeasible deontic logic reasoner with abduction](#deontic-flecart) | none (general framework) | C | L3 (executable defeasible-deontic engine | [repo](https://github.com/Flecart/deontic) | none (no LICENSE file) | v4.30.0 | no CI |
| [rflaw: Russian law, tax mechanism design and a 'Citizen Shie](#russia-rflaw) | Russian Federation | B | L3 claimed (cliff and temporal-validity  | [repo](https://github.com/MicaelZaretsky/rflaw) | MIT | v4.24.0 | CI: all recent runs failed (27 Nov) |
| [china-tax-lean: Chinese mainland tax system as parameterised](#china-tax) | China (mainland) | B | L2 (typed amounts, rule windows, income  | [repo](https://github.com/hrf666666/china-tax-lean) | MIT | v4.36.0 | no CI |
| [Tollens: arguments from ethics, philosophy and law checked i](#tollens) | none (multi-topic; includes Italian cons | C | L3 for argument form (validity, counterm | [repo](https://github.com/marcodelpin/tollens) | MIT (code) + CC BY 4.0 (texts, LICENSE-CONTENT); GitHub shows NOASSERTION | v4.36.0 | CI 'Lean Action CI': success on recent runs |
| [pllex: Lean layer on Lexifina's Polish law corpus, Kodeks pr](#poland-pllex) | Poland | C | L1 (rules and citations as Lean data); n | [repo](https://github.com/ok-co/pllex) | none (no LICENSE file) | v4.36.0 (per README; no lean-t | Repository returns HTTP 404 (observed 24 Dec 2026). Before t |
| [retirement-tax-proofs: US federal marginal-rate cliffs for r](#us-retirement-cliffs) | United States (federal) | B | L3 (executable tax engine with universal | [repo](https://github.com/peyton-thalman/retirement-tax-proofs) | Apache-2.0 | v4.36.0 | no CI |
| [dhaal: Indian income tax rebate and cess cliff](#india-dhaal) | India | B | L3 (executable rules with general and sp | [repo](https://github.com/sayyadirfanali/dhaal) | MIT | v4.36.0-rc2 | Workflow 'Lean Action CI' (lean_action_ci.yml), push/PR, lat |
| [formal-fundamental-law: Hungary's Fundamental Law as a Lean ](#hungary-fundamental-law) | Hungary | A+B | L3 (decision rules, thresholds and proce | [repo](https://github.com/tgergo1/formal-fundamental-law) | none (no LICENSE file) | v4.25.0 | no CI |
| [DVNS Law: Italian state and regional law in Lean 4](#italy-dvns) | Italy | A | L1 | [repo](https://github.com/domgag96/dvns-law) | AGPL-3.0 with additional terms (code), commercial licence offered; data terms in the README | v4.36.0 | GitHub Actions Lean workflow on the default branch: success  |
| [lean-dutch-law: every Dutch national regeling in force](#netherlands-dutch-law) | Netherlands | A | L1 | [repo](https://github.com/degrootruben/lean-dutch-law) | MIT | v4.36.0 | GitHub Actions Lean workflow: success (latest run 12 Dec 202 |
| [VLRS: Verified Legal Reference Standard (Checkable Law)](#vlrs-checkablelaw) | Netherlands (Annex NL); trial runs for C | E | L1 | [repo](https://github.com/checkablelaw/vlrs) | CC BY 4.0 (standard; Checkable CLI and vcrs-php under Apache-2.0) | n/a (Python checker; Rust CLI) | no CI runs on GitHub |
| [Malaysian federal law in Lean 4 (Constitution and six Acts)](#malaysia) | Malaysia | A | L1 | [repo](https://github.com/shinnc/malaysia-law-lean) | MIT | v4.31.0 | check.yml (lean-action build plus Lean audits) on push to ma |
| [klaw-lean4: deterministic compiler and Lean verifier for Kor](#korea-klaw) | Republic of Korea | A | L2 | [repo](https://github.com/klaw-lean4/klaw-lean4) | Apache-2.0 | v4.35.0 | GitHub Actions 'check' workflow on main: success (last six r |
| [SeldenLean: Horty's precedential constraint in Lean 4, with ](#selden-precedent) | General (case-law reasoning); empirical  | C | L3 (within the model) | [repo](https://github.com/vinicius-pi/SeldenLean) | Apache-2.0 | v4.35.0 | GitHub Actions on the default branch: SeldenLean proof and p |
| [H-KM3 Calculus: Hohfeldian legal relations as a type system](#hkm3-hohfeld) | General | D | n/a (logic) | [repo](https://github.com/titusng0110/Hohfeld-McCarthy-Calculus) | MIT | not stated | GitHub Actions Lean Action CI: failure (last three runs) |
| [Code of Canon Law (1983) and Eastern Code (1990) in Lean 4 a](#canon-law) | Catholic Church (canon law) | C | L3 | [repo](https://github.com/bcmccarty/canon-law-lean) | none stated (no LICENSE file) | v4.35.0 | GitHub Actions Lean 4 & Z3 workflow: latest run success, two |
| [Brazilian Federal Constitution of 1988, ADCT and all amendme](#brazil-constitution) | Brazil | A+B+C+D | L3 (selected rules), L1–L2 (corpus) | [repo](https://github.com/renoirvieir4/lean-brazilian-federal-constitution) | MIT | v4.23.0 | Workflow 'Lean CI' (lean.yml) runs on push and pull_request, |
| [Lean Alberta Law](#alberta) | Alberta (Canada) | A | L1 | [repo](https://github.com/richardsondx/lean-alberta-law) | MIT | v4.23.0 | GitHub Actions lean workflow: success |
| [Lean British Columbia Law](#british-columbia) | British Columbia (Canada) | A | L1 | [repo](https://github.com/richardsondx/lean-british-columbia-law) | MIT | v4.23.0 | GitHub Actions on the default branch: lean=success (2026-12- |
| [lean-cz-law: Czech statutes in force (starter corpus)](#czech-cz-law) | Czechia | A | L1 | [repo](https://github.com/thewulf7/lean-cz-law) | none stated (no LICENSE file) | v4.35.0 | no Lean CI (Pages deployment failing) |
| [lean-danish-law: Danish legislation with EU acts](#denmark) | Denmark | A | L1 + small L3 | [repo](https://github.com/UALNT/lean-danish-law) | none stated (no LICENSE file) | v4.36.0 | GitHub Actions CI: success (last three runs) |
| [lean-tw-law: laws in force in Taiwan Province of China](#taiwan) | Taiwan Province of China | A | L1 | [repo](https://github.com/yu2001-s/lean-tw-law) | MITNC-1.0 (custom: MIT terms plus a no-Claude clause; GitHub reports NOASSERTION) | v4.19.0 | GitHub Actions Verify Lean 4 Proofs: success |
| [Codes-FR: French codified law with Datalog, Prolog and Lean](#france-codes-fr) | France | B | L3 | [repo](https://github.com/lulgabc/codes-fr) | MIT | not stated | GitHub Actions on the default branch: Codes-FR Verification  |
| [nz-law-lean: New Zealand employment legislation](#new-zealand-employment) | New Zealand | A | L1 | [repo](https://github.com/djcopp/nz-law-lean) | none stated (no LICENSE file) | v4.35.0 | no CI runs |
| [Dylan Bourgeois: French codes with CamemBERT, Z3 and Lean 4](#france-bourgeois) | France | B | L3 | [repo](https://github.com/dtsbourg/fr-law-formal) | MIT (code), Licence Ouverte 2.0 (data) | 4.36.0 (lean/lean-toolchain) | no CI runs on GitHub |
| [Leanvidhan: the Constitution of India and every amendment si](#india-leanvidhan) | India (Union) | A+B | L1 (L3 for bill checks and timing models | [repo](https://github.com/Kuberwastaken/leanvidhan) | Apache-2.0 | v4.36.0 | GitHub Actions build: success (observed via API, not built l |
| [sLean Law: a parody of the wave ("the law of 194 jurisdictio](#commentary-slean-parody) | n/a | V | n/a (parody) | [repo](https://github.com/13point5/slean-law) |  | v4.36.0 | no CI |
| [eu-law-lean: EU regulations and directives as executable rul](#eu-law-lean) | European Union | A+B | L3 | [repo](https://github.com/ValentinStrach/eu-law-lean) | Apache-2.0 | v4.36.0 | GitHub Actions 'Lean Action CI': success |
| [Offenes Recht: Austrian federal law with crowd-sourced Lean ](#austria-offenes-recht) | Austria (federal law) | A+B | unknown | none found |  | unknown | no public repository |
| [belgian-law-lean: Vlaamse Codex, Justel, Gallilex and Lex It](#belgium-sigmadelta) | Belgium | A | L1 | [repo](https://github.com/sigmadeltasoftware/belgian-law-lean) | MIT | v4.36.0 | no GitHub Actions workflow |
| [German law in Lean: 16 errors in 8 laws (Simon, @ItsSyy)](#germany-simon) | Germany (federal) | A | unknown | none found |  | unknown | no public repository found |
| [Lean Treaty Law: the UN Treaty Series in Lean 4](#un-treaty-series) | International (UN Treaty Series) | A | L1 | [repo](https://github.com/aperswal/lean-treaty-law) | Apache-2.0 | v4.23.0 | no CI runs on GitHub |
| [lean-usmca: USMCA / T-MEC trade rules as executable Lean mod](#usmca-santiberis) | International (USMCA: US, Mexico, Canada | B | L3 | [repo](https://github.com/santiberis/lean-usmca) | MIT | v4.36.0 | lean_action_ci.yml (leanprover/lean-action) on push and pull |
| [lean-lex: paraconsistent, bitemporal, defeasible legal DSL i](#lean-lex) | n/a (examples from Mexican tax, penal an | C | L3 | [repo](https://github.com/santiberis/lean-lex) | MIT | v4.36.0 | lean_action_ci.yml (leanprover/lean-action) on push and pull |
| [lean-pl-konstytucja: the Polish Constitution of 1997 in Lean](#poland-konstytucja) | Poland | A+C | L1 | [repo](https://github.com/tajo48/lean-pl-konstytucja) | CC0-1.0 | v4.35.0 | Workflow 'CI' (ci.yml) on push and pull_request runs leanpro |
| [portugalean: Portuguese Constitution and eight codes in Lean](#portugal-portugalean) | Portugal | A | L1 | [repo](https://github.com/microchipgnu/portugalean) | MIT | v4.36.0 | GitHub Actions ci: success |
| [lean-indian-constitution: structural audit of the Constituti](#india-advocu-constitution) | India (Union) | A | L1 | [repo](https://github.com/advocu/lean-indian-constitution) | MIT | v4.33.0 | no CI runs on GitHub |
| [Obligations law in Lean, following a Russian doctrinal textb](#russia-obligations) | Russian Federation | C | L3 | [repo](https://github.com/Patsantre/obligations-lean) |  | v4.8.0 | no CI runs on GitHub |
| [lean-hungarian-law: structure of the Hungarian statute book ](#hungary-szilagyi) | Hungary | A+B | L3 | [repo](https://github.com/szilagyipal/lean-hungarian-law) | MIT | v4.23.0 | Workflow 'Lean build' (lean-build.yml), on push to main and  |
| [Croatian bylaws checked against their laws, the Constitution](#croatia-bylaws) | Croatia | B+V | L3 | [repo](https://github.com/DorianSternVukotic/hr-tax-formal) | MIT | not pinned at the root (Lean m | no CI runs on GitHub |
| [eu-law-lean (Zauner): EU law as definitions and kernel-check](#eu-law-pzauner) | European Union | B | L3 | [repo](https://github.com/pzauner/eu-law-lean) | MIT | v4.36.0 | GitHub Actions Lean build: success |
| [lean-eu-law (Fredrikson): cross-references across all EUR-Le](#eu-lean-eu-law) | European Union | A | L1 | [repo](https://github.com/GustavFredrikson/lean-eu-law) | CC0-1.0 | v4.35.0 | GitHub Actions CI: success |
| [lean-swiss-law (johnb8005): Swiss federal law in German, Fre](#switzerland-johnb) | Switzerland | A | L1 | [repo](https://github.com/johnb8005/lean-swiss-law) | MIT | v4.23.0 | GitHub Actions Verify and publish: success |
| [uk-law-lean (OdeenChang): all UK statutes and SIs audited in](#uk-odeenchang) | United Kingdom | A | L1 | [repo](https://github.com/OdeenChang/uk-law-lean) | MIT | not pinned at the root (badge  | GitHub Actions Verify UK Law Lean Proofs: success |
| [chiLEAN: the Constitution of Chile 1980–2026 replayed in Lea](#chile-chilean) | Chile | A | L1 | [repo](https://github.com/maria-rcks/chiLEAN) | Apache-2.0 | v4.36.0 | no CI runs on GitHub |
| [Derecho argentino en Lean (lucasputer): references across In](#argentina-lucasputer) | Argentina | A | L1 | [repo](https://github.com/lucasputer/derecho-argentino-en-lean) |  | v4.36.0 (release of 9 Dec used | no CI runs on GitHub |
| [iccpr-lean: ICCPR structure, five-text concordance and Artic](#iccpr-lean) | International (UN human rights treaty) | A | L1 | [repo](https://github.com/lszoszk/iccpr-lean) | Apache-2.0 | v4.23.0 | GitHub Actions Verify Lean 4 Proofs & Provenance: success |
| [lean-on-law: AI-run citation audit of Ontario law with a Lea](#ontario-lean-on-law) | Ontario (Canada) | A | L1 | [repo](https://github.com/jaxson/lean-on-law) | MIT | v4.35.0 | no CI runs on GitHub |
| [CoK2010inLean4: the Constitution of Kenya, 2010, as checkabl](#kenya-constitution) | Kenya | A+B | L1 (L3 for computed majorities and deadl | [repo](https://github.com/DarthDanAmesh/CoK2010inLean4) | none stated | v4.36.0 | no Lean CI (only Pages deployment) |
| [zakonlean: the Constitution of the Russian Federation replay](#russia-zakonlean) | Russian Federation | A | L1 | [repo](https://github.com/aidxhxr/zakonlean) | Apache-2.0 | v4.36.0 | no CI runs on GitHub |
| [atazanlean: Kazakhstan's 1995 Constitution in nine redaction](#kazakhstan-atazanlean) | Kazakhstan | A | L1 | [repo](https://github.com/aidxhxr/atazanlean) | none stated | v4.36.0 | no CI runs on GitHub |
| [lean-ketubah: the Jewish marriage contract in Lean 4](#ketubah-matanya) | Jewish law (halakha), not tied to a stat | B | L3 | [repo](https://github.com/matanyall/lean-ketubah) | Apache-2.0 | v4.36.0 | GitHub Actions CI: success |
| [uk-lean-formalation: every UK Act on legislation.gov.uk chec](#uk-modikalch) | United Kingdom | A | L1 | [repo](https://github.com/modikalch42-oss/uk-lean-formalation) | none stated | v4.36.0 (README; no lean-toolc | no CI runs on GitHub |
| [frLEAN: the French Constitution of 1958 replayed through 25 ](#france-frlean) | France | A | L1 | [repo](https://github.com/paul-cch/frLEAN) | Apache-2.0 | v4.36.0 | GitHub Actions on the default branch: CI=success (2026-12-11 |
| [leyes-pe: Peruvian legislation in Lean 4 with a live Congres](#peru-leyes-pe) | Peru | A | L1 | [repo](https://github.com/crafter-research/leyes-pe) | MIT | not pinned in lean-toolchain ( | GitHub Actions on the default branch: verify=success (2026-1 |
| [rsa-lean: the Constitution of South Africa (and Botswana) on](#south-africa-rsa-lean) | South Africa; Botswana | A | L2 | [repo](https://github.com/Zaangazowanie/rsa-lean) | MIT | v4.36.0 | GitHub Actions build: success (3 runs) |
| [lean-venezuelan-law: the Official Gazette index and constitu](#venezuela-lean) | Venezuela (Bolivarian Republic of) | A | L1 | [repo](https://github.com/igBerroteran/lean-venezuelan-law) | MIT | v4.36.0 | GitHub Actions Lean 4 Kernel Check: success |
| [nyc-apartment-law-lean: the worst legal apartment in New Yor](#nyc-apartment-law) | New York City and State, USA | B | L3 | [repo](https://github.com/jkuncheria/nyc-apartment-law-lean) | MIT | v4.37.0-rc2 | GitHub Actions Check the proof: success |
| [lean_law: Cameroonian payroll rules proved for every salary](#cameroon-payroll) | Cameroon | B | L3 | [repo](https://github.com/slj1618/lean_law) | CC0-1.0 | v4.35.0 | no CI runs on GitHub |
| [lean-cz-taxes (Alenka): Czech taxes and insurance contributi](#czech-taxes-darwin) | Czechia | B | L3 | [repo](https://github.com/darwin/lean-cz-taxes) | MIT | v4.36.0 | Workflow 'Kontrola modelu' (check.yml) on push and pull_requ |
| [Lean Pakistani Law: federal statutes, the 1973 Constitution ](#pakistan-lean) | Pakistan | A | L1 | [repo](https://github.com/BuildIndus/PakistanLawFormalized) | MIT | v4.23.0 | no CI runs on GitHub |
| [lean-tr-law (pCwOrM): Turkish statutes as executable rules, ](#turkey-pcworm) | Türkiye | B | L3 | [repo](https://github.com/pCwOrM/lean-tr-law) | Apache-2.0 (README: an enterprise runtime is under a separate BSL 1.1 licence) | v4.21.0 | GitHub Actions Lean 4 and Python CI: success |
| [lean-colombian-law: Colombian statutes](#colombia-cgarciae) | Colombia | A | L1 + L3 (claimed) | [repo](https://github.com/cgarciae/lean-colombian-law) | MIT | v4.36.0 | GitHub Actions CI: success |
| [lean-israeli-law: Israel's Open Law Book](#israel-open-law-book) | Israel | A | L1 | [repo](https://github.com/kaminskypavel/lean-israeli-law) | Apache-2.0 | v4.23.0 | GitHub Actions CI: success |
| [lean-china-law: central PRC statutes (ctf714)](#china-ctf714) | China | A | L1 + L2 (claimed) | [repo](https://github.com/ctf714/lean-china-law) | MIT (code) / CC0-1.0 (data) | v4.36.0 | GitHub Actions CI: success |
| [lean-slovak-law: Zbierka zákonov SR](#slovakia-mikusat) | Slovakia | A | L1 + L3 pilot | [repo](https://github.com/MartinMikusat/lean-slovak-law) | None | v4.23.0 | GitHub Actions CI: success |
| [lean-saskatchewan-law](#saskatchewan-richardsondx) | Saskatchewan (Canada) | A | L1 | [repo](https://github.com/richardsondx/lean-saskatchewan-law) | MIT | v4.23.0 | GitHub Actions CI: success |
| [lean-manitoba-law (C.C.S.M.)](#manitoba-richardsondx) | Manitoba (Canada) | A | L1 | [repo](https://github.com/richardsondx/lean-manitoba-law) | MIT | v4.23.0 | GitHub Actions CI: success |
| [lean-icelandic-law: Lagasafn 158a](#iceland-legalcode) | Iceland | A | L1 | [repo](https://github.com/legalcode-md/lean-icelandic-law) | CC BY-NC 4.0 | v4.36.0 | GitHub Actions CI: success |
| [finnishlawlean: Finlex consolidated legislation](#finland-docceri) | Finland | A | L1 | [repo](https://github.com/docceri/finnishlawlean) | None | v4.19.0 | Workflow 'Finlexin kuukausipäivitys' (monthly cron + manual) |
| [LtLaw: nine Lithuanian codes](#lithuania-friebay) | Lithuania | A | L1 | [repo](https://github.com/Friebay/lt-law) | MIT | v4.36.0 | no CI runs |
| [lean-danish-law (Ainders)](#denmark-ainders) | Denmark | A | L1 | [repo](https://github.com/joangorting/lean-danish-law) | MIT | v4.33.1 | GitHub Actions 'Verify Lean Core, Source Audit & Tamper Cont |
| [lean-croatian-law: dated statute index](#croatia-sime443) | Croatia | A | L1 | [repo](https://github.com/sime443/lean-croatian-law) | None | v4.8.0 | GitHub Actions CI: success |
| [Sambidhancheck: Constitution of Nepal 2072](#nepal-sambidhancheck) | Nepal | A | L0 | [repo](https://github.com/pratikkuikel/sambidhancheck) | Apache-2.0 | v4.36.0 | GitHub Actions: only pages build and deployment |
| [calculemus_lean_it: errors in Italian law](#italy-calculemus) | Italy | A | L1 | [repo](https://github.com/MorkMindy74/calculemus_lean_it) | MIT | v4.35.0 | no CI runs |
| [lean-german-law (JuliBD)](#germany-julibd) | Germany | A | L1 | [repo](https://github.com/JuliBD/lean-german-law) | MIT | v4.36.0 | no CI runs |
| [gesetz-lean: German law as definitions and theorems](#germany-kreh) | Germany | B | L3 (small) | [repo](https://github.com/KarstenKreh/gesetz-lean) | Apache-2.0 | v4.36.0 | Workflow 'CI' (ci.yml) on push, pull_request and schedule ru |
| [polish-law-lean: agent reading of all Polish statutes in for](#poland-kardas) | Poland | A | L1 | [repo](https://github.com/mateuszkardas/polish-law-lean) | MIT | not stated | no CI runs |
| [Irish law in Lean: whole statute book parsed, six areas by h](#ireland-kirwan) | Ireland | C | L3 (small) | [repo](https://github.com/miopiodio/irish-law) | Apache-2.0 | v4.36.0 | GitHub Actions: ci=success |
| [The Constitution of Pakistan in Lean 4: checked quotations a](#pakistan-constitution-rafay) | Pakistan | C | L3 (small) | [repo](https://github.com/rafaym1/pakistan-constitution) | Apache-2.0 | v4.36.0 | GitHub Actions: check=success, check=success, check=success |
| [lean-italian-law: Constitution, codes, all state and regiona](#italy-lorenzo) | Italy | A | L1 | [repo](https://github.com/ls-lorenzo97/lean-italian-law) | MIT | v4.36.0 | Workflow 'checks' (checks.yml) on push to main and pull_requ |
| [ph-law-lean: the Revised Penal Code of the Philippines as a ](#philippines-rpc) | Philippines | B | L3 | [repo](https://github.com/lxsmnsyc/ph-law-lean) | MIT | v4.36.0 | no CI runs |
| [Suri Batas: Philippine law checked against itself in Lean](#philippines-suri-batas) | Philippines | A | L1 | [repo](https://github.com/marrielserinas/lean-saligang-batas) | none stated | v4.36.0 | GitHub Actions on the default branch: build=success (2026-12 |
| [texas-law-lean: Texas Constitution and codes, with lean-law-](#texas-cole) | United States (Texas) | A | L3 | [repo](https://github.com/neopunisher/texas-law-lean) | MIT | v4.36.0 | GitHub Actions lake build: success |
| [Pramana: Indian Constitution and central Acts in Lean (Lexif](#india-pramana-satyam) | India | A | L2 (partial) | [repo](https://github.com/sk1122/pramana) | CC0-1.0 | v4.36.0 | no CI runs |
| [direito-em-lean: Brazilian federal law checked in Lean, plus](#brazil-direito-em-lean) | Brazil | A | L3 (tax part) | [repo](https://github.com/gdavidss/direito-em-lean) | MIT | v4.35.0 | no CI runs |
| [Lean San Francisco Law: audit of municipal code sources and ](#us-san-francisco) | United States (San Francisco) | B | L3 (small) | [repo](https://github.com/CyrusNuevoDia/lean-san-francisco-law) | none stated | v4.33.1 | no CI runs |
| [NormVM: German federal statutes, Lean proofs and Rust evalua](#germany-normvm) | Germany | B | L3 (selected domains) | [repo](https://github.com/KhalilouKarl/normvm) | EUPL-1.2 (code), CC-BY-4.0 (data) | not stated | Workflow 'NormVM Public CI' (ci.yml), push to main, run 2026 |
| [LexKernel: Korean statutes as one normative IR with Lean, TL](#korea-lexkernel) | Republic of Korea | C | L3 (small) | [repo](https://github.com/world-autoformalization-project/korean-law) | none stated | not stated | GitHub Actions on the default branch: LexKernel Formal Verif |
| [Constitution in force in Taiwan Province of China, in Lean 4](#taiwan-constitution-hsiao) | Taiwan Province of China | C | L2 | [repo](https://github.com/madeyexz/taiwan-law-lean) | Unlicense (LICENSE file) | v4.36.0 | no CI runs |
| [kz-law-lean: Kazakh legislation (Tax and Labour Codes) in Le](#kazakhstan-kz-law-lean) | Kazakhstan | A | L1 | [repo](https://github.com/IgorBlink/kz-law-lean) | none stated | v4.35.0 | no CI runs |
| [lean-law-core: shared Lean definitions for formalising law](#lean-law-core) | General | C | L2 | [repo](https://github.com/CarterCole/lean-law-core) | MIT | v4.36.0 | GitHub Actions on the default branch: lake build=success (20 |
| [lean-latam-law: 341 statutes from five Latin American countr](#latam-santiberis) | Latin America (Colombia, Uruguay, Argent | A+B | L1 corpus; L3 small modules | [repo](https://github.com/santiberis/lean-latam-law) | MIT | v4.36.0 | lean_action_ci.yml (leanprover/lean-action) on push and pull |
| [Montecristi.lean: Ecuador's 2008 Constitution as executable ](#ecuador-montecristi) | Ecuador | B | L3 | [repo](https://github.com/dsanchezp18/montecristi-lean) | MIT | v4.36.0 | GitHub Actions: Build = success |
| [KrLaw: South Korean statutes audit and formalised logic chec](#korea-krlaw) | Republic of Korea | A+B | L1 corpus; L3 selected logic faults (41  | [repo](https://github.com/CodeBBakGoSu/krlaw) | MIT | v4.36.0 | GitHub Pages deployment only |
| [loi_francaise_lean: French LEGI law in force (119,861 texts)](#france-loi-francaise) | France | A | L1 | [repo](https://github.com/EytanRozenblum/loi_francaise_lean) | MIT (code; LEGI open data separate) | v4.36.0 | GitHub Actions Lean workflow: success |
| [lean-kktc-law: Turkish Cypriot legislation in Lean 4 + L4 pi](#cyprus-north-kktc) | Cyprus (northern part) | A | L1 (Lean); L3 pilot in L4 | [repo](https://github.com/RYucel/lean-kktc-law) | MIT | v4.23.0 | GitHub Actions build workflow: success |
| [Lupo (ItalianLaw): Italian Constitution, Civil Code Book I a](#italy-lupo) | Italy | A | L1–L2 | [repo](https://github.com/VKappaKV/Lupo) | MIT | v4.36.0 | Repository returns HTTP 404 since 23 Dec 2026 at the latest. |
| [hungarian-law: Hungarian Civil, Criminal and Civil Procedure](#hungary-aranyi) | Hungary | A | L1 | [repo](https://github.com/attila-aranyi/hungarian-law) | MIT (code; law texts excluded) | v4.36.0 | GitHub Actions Lean workflow: success |
| [Lean-Madison-Law: Madison, Wisconsin General Ordinances audi](#us-madison-law) | United States – Madison, Wisconsin (muni | A+B | L1–L3 (four hand-written models) | [repo](https://github.com/kayarabettu-gif/Lean-Madison-Law) | MIT | v4.33.1 | GitHub Actions Verify workflow: failure |
| [lean-law-cn: All 1,713 PRC national-level laws, version hist](#china-mammut-law) | People's Republic of China | A+B | L1–L3 | [repo](https://github.com/mammut001/lean-law-cn) | none (no LICENSE file) | v4.36.0 | GitHub Actions Lean workflow: success |
| [lean-corpus-template: Reusable Lean 4 template for legal and](#template-lean-corpus) | General (examples: Canada Privacy Act, N | A | L1–L2 | [repo](https://github.com/pascalandy/lean-corpus-template) | MIT | v4.23.0 | GitHub Actions check workflow: success |
| [Indian Laws in Lean: Constitution & RTE Act in Akoma Ntoso, ](#india-evidence-explorer) | India | B | L3 | [repo](https://github.com/prajwalsouza/indian-laws-in-lean) | none (no LICENSE file) | v4.19.0 | GitHub Pages deployment only |
| [kr-law-atlas: Korean Capital Markets Act 3-tier graph & dual](#korea-kr-law-atlas) | Republic of Korea | B | L3 | [repo](https://github.com/rnlwpql0928-ui/kr-law-atlas) | MIT (code) / CC0-1.0 (Lean files and data) | v4.35.0 | no GitHub Actions workflow |
| [lean-py-law: Paraguayan Civil Code Book V (intestate success](#paraguay-civil-code) | Paraguay | C | L3 | [repo](https://github.com/walter-bd/lean-py-law) | Apache-2.0 | v4.36.0 | no GitHub Actions workflow |
| [ua-law: Ukrainian law in force, reference-checked, with hand](#ukraine-vladknysh) | Ukraine | A | L3 | [repo](https://github.com/vladknysh/ua-law) | MIT | v4.36.0 | no CI workflow |
| [lean-israel-law: Israeli legislation citation checks and fou](#israel-matanpaul) | Israel | B | L3 | [repo](https://github.com/matanpaul/lean-israel-law) | MIT | v4.23.0 | CI: success on latest runs (earlier failure the same morning |
| [Hong Kong SAR law in Lean (reowszer): bilingual e-legislatio](#hong-kong-reowszer) | China, Hong Kong Special Administrative  | A | L2 | [repo](https://github.com/reowszer/hong-kong-law-lean) | none stated | v4.36.0 | workflow exists, no runs seen |
| [China-Local-Law-in-Lean: provincial local regulations of 31 ](#china-local-reaganm99) | China (31 provincial-level regions; Suzh | C | L2 | [repo](https://github.com/reaganm99/China-Local-Law-in-Lean) | MIT | v4.24.0 | one workflow (import of first edition) succeeded |
| [lean-russia-law (OlegVAkulov): Russian law in force on the L](#russia-akulov) | Russian Federation | A | L1 | [repo](https://github.com/OlegVAkulov/lean-russia-law) | CC0-1.0 | v4.35.0 | no CI |
| [china-law-lean (Yezilong11): Chinese statutes as linter with](#china-yezilong) | China | B | L2 | [repo](https://github.com/Yezilong11/china-law-lean) | MIT | v4.35.0 | no CI runs |
| [SwissLaw: Swiss federal law in Lean, deep on financial-marke](#switzerland-finma-jyrki) | Switzerland (federal) | B | L3 | [repo](https://github.com/jyrkialakuijala/swiss-law-lean) | Apache-2.0 | v4.36.0 | Workflow 'CI' (ci.yml), push and pull_request, runs lake bui |
| [krlaw-verify: Korean Framework Act on National Taxes (with d](#korea-ntfa-krlaw-verify) | Republic of Korea | B | L3 | [repo](https://github.com/hediwg13/krlaw-verify) | none stated | v4.36.0 | only a GitHub Pages workflow runs |
| [lean-indian-constitution: Constitution of India (10 Sept 202](#india-syedazeez-constitution) | India (Union) | A | L3 | [repo](https://github.com/syedazeez337/lean-indian-constitution) | MIT | v4.36.0 | GitHub Actions 'Verify Lean 4 Proofs' succeeded |
| [U.S. tax code in Lean: structure and 97,020 citation lookups](#us-irc-platonicsocrates) | United States (federal tax) | A | L3 | [repo](https://github.com/platonicsocrates/lean-us-tax-code) | none stated | v4.19.0 | no CI |
| [br-tax-lean: formal audit of Brazilian federal tax law, star](#brazil-tax-reform-kalbornoz) | Brazil (federal) | B | L3 | [repo](https://github.com/kalbornoz-vibe/br-tax-lean) | MIT | v4.16.0 | Workflow 'ci' (ci.yml) on push and pull_request runs lake bu |
| [Legislación tributaria de El Salvador en Lean 4: Tax Code, I](#el-salvador-tax-jnmarti) | El Salvador | B | L3 | [repo](https://github.com/jnmarti/lean-tax-sv) | none stated | v4.36.0 | GitHub Actions 'Lean tax audit' succeeded and compares outpu |
| [When is a parole decisionmaker independent? A Lean 4 study o](#us-parole-independence-darshan) | United States (federal due process; New  | C | L3 | [repo](https://github.com/tdarshan0917-hub/ConstitutionalParoleFormalization-Public) | MIT | v4.35.0 | GitHub Actions 'Verify formalization' succeeded |
| [sweden-agency-regulations: Swedish agency regulations checke](#sweden-agency-regulations-sirmacke) | Sweden | A | L1 | [repo](https://github.com/SirMacke/sweden-agency-regulations) | MIT | v4.35.0 | GitHub Actions 'Lean' succeeded |
| [lean-ph-law: Philippine law in Lean 4 on the Lexifina kernel](#philippines-lexifina-layer-aaronher) | Philippines | A | L1 | [repo](https://github.com/aaronher1030-glitch/lean-ph-law) | CC0-1.0 | v4.35.0 | no CI |
| [Japanese law inspection: e-Gov references, pairwise rule con](#japan-atlassupport-jp-law-lint) | Japan | B | L3 | [repo](https://github.com/andoseiryu-atlassupport/jp-law-lean) | none stated | v4.19.0 | only a Pages workflow rendering the report |
| [Intensional.Law: concepts, dated readings and court opinions](#japan-intensional-law) | Japan | C | L2 | [repo](https://github.com/anosatsuk124/intensional-law) | Apache-2.0 | v4.33.1 | one GitHub Actions workflow, last run failed at the check st |
| [lean-aus-law: all in-force Commonwealth acts and instruments](#australia-l0cka) | Australia (Commonwealth) | A | L1 | [repo](https://github.com/l0cka/lean-aus-law) | MIT | v4.16.0 | CI workflow with a lean-kernel job passed on the last five r |
| [Open World Audits: corpus audits of a whole country's legisl](#spain-open-world-audits) | Spain (launch country; framework for oth | A | L1 | [repo](https://github.com/lefttocodify/open-world-audits) | Apache-2.0 (code); CC BY 4.0 (data) | v4.36.0 | CI and Publish workflows passed |
| [lean-pakistan-constitution: every Article as data, fault lis](#pakistan-bharara) | Pakistan | A | L3 | [repo](https://github.com/bharara/lean-pakistan-constitution) | Apache-2.0 (code); CC0 (derived data) | v4.36.0 | build workflow passed on both runs |
| [StateMachineBD: the Constitution of Bangladesh as a two-trac](#bangladesh-statemachinebd) | Bangladesh | B | L3 | [repo](https://github.com/Faustus-Faber/StateMachineBD) | Apache-2.0 (LICENSE file; GitHub shows NOASSERTION) | v4.36.0 | no CI runs |
| [Koi go napisa (Where does the law lead?): every cross-refere](#bulgaria-alethia) | Bulgaria | A | L1 | [repo](https://github.com/bobikenobi12/koigonapisa) | mixed: Apache-2.0 (kernel, pipeline), AGPL-3.0-only (web app), CC0-1.0 (data, docs) | v4.36.0 | Workflow 'kernel' (kernel.yml), push to main (path filtered) |
| [Danmarks Riges Grundlov in Lean 4: all 89 sections of the 19](#denmark-sbf-grundloven) | Denmark | C | L3 | [repo](https://github.com/sbf-developer/Danish-Constitution-Grundloven-LEAN) | none stated | v4.19.0 | no CI runs |
| [Renvois casses dans le Code du travail: broken cross-referen](#france-dakotatexas-renvois) | France | A | L1 | [repo](https://github.com/DakotaTexas/code-du-travail-renvois) | MIT (code); Licence Ouverte 2.0 (data) | v4.36.0 | Lean workflow passed |
| [lean-code-du-travail: 16,449 article references checked agai](#france-ragbase-code-du-travail) | France | A | L1 | [repo](https://github.com/ragbase/lean-code-du-travail) | MIT | v4.36.0 | no CI runs |
| [AustrianLegalLean: public procurement thresholds of BVergG 2](#austria-devskale-bvergg) | Austria (federal) | B | L3 | [repo](https://github.com/devskale/lean4austrianlaw) | Apache-2.0 | v4.19.0 | Pages workflow runs the full verify script and passed on the |
| [LeanGST: the CGST Act, 2017 with dated amendment histories, ](#india-leangst) | India | A | L3 | [repo](https://github.com/allthingssecurity/leangst) | Apache-2.0 | v4.36.0 | no CI runs |
| [Fiscalisto: Mexican tax and labour law formulas and a corpus](#mexico-fiscalisto) | Mexico (federal and the 32 states) | B | L3 | [repo](https://github.com/fiscalisto/leyes-mexico-lean) | MIT | v4.36.0 | CI green: Lean build plus a script rejecting sorry, native_d |
| [The U.S. Constitution as queryable Lean 4 rules (Preamble, s](#usa-constitution-godeloop) | United States (federal constitution) | C | L3 | [repo](https://github.com/Godeloop/us-constitution-lean) |  | v4.36.0 | no CI runs |
| [RF Election Law Lean: federal and Tver election and referend](#russia-election-law-ovodilen) | Russian Federation (federal law; Tver Re | C | L2 | [repo](https://github.com/ovodilen/RF-Election-Law-Lean) | MIT | v4.19.0 | Workflow 'CI' (ci.yml, job Lean build), push/PR, run 2026-12 |
| [LawDiff: semantic diff of two versions of a calculable rule ](#lawdiff-hhr2449) | China (income tax cases) and France (dis | B | L3 | [repo](https://github.com/hhr2449/LawDiff) |  | v4.24.0 | no CI runs |
| [PRCLaw: PRC Legislation Law hierarchy and Civil Code movable](#china-prclaw-ke) | People's Republic of China (with compara | C | L3 | [repo](https://github.com/vespertinewater/PRCLaw) | MIT | v4.36.0 | Repository returns HTTP 404 (observed 24 Dec 2026). Before t |
| [lean-kr-law: citation checks on the Korean Constitution, Civ](#korea-lean-kr-law-yyw) | Republic of Korea | A | L3 | [repo](https://github.com/yyw0220-rgb/lean-kr-law) | none stated (new code unlicensed; reused kernel CC0) | v4.35.0 | no CI runs |
| [leanlaw: Croatian legislation to 10 December 2026, with cita](#croatia-srpnt-leanlaw) | Croatia | A | L2 | [repo](https://github.com/srpnt/leanlaw) |  | v4.36.0 (lean/lean-toolchain) | CI green: Check Lean project, 4 recent runs |
| [Constitution of the Russian Federation in Lean 4, with expli](#russia-constitution-festy23) | Russian Federation | C | L3 | [repo](https://github.com/festy23/lean-russian-laws) |  | v4.19.0 | no CI runs |
| [Swiss Law Audit: 572 reference, multilingual and date findin](#switzerland-swiss-law-audit-mancap) | Switzerland (federal law and all 26 cant | A+B+C | L3 (four statutory engines + constitutio | [repo](https://github.com/mancap314/swiss-law-audit) | MIT | stable (floating stable in roo | Workflow 'Verify Lean 4 Proofs' (lean-verify.yml), push to m |
| [lean-swiss-law (jessems): Swiss federal and cantonal law, th](#switzerland-jessems) | Switzerland (federal and cantonal) | A | L1 | [repo](https://github.com/jessems/lean-swiss-law) | MIT (LICENSE file; GitHub reports NOASSERTION) | v4.36.0 | GitHub Actions verify workflow: success |
| [lean-slovenian-law: all 2,079 Slovenian acts in force with e](#slovenia-kokelj) | Slovenia | A | L1 (structure and references); small exe | [repo](https://github.com/zkokelj/lean-slovenian-law) | Apache-2.0 | v4.36.0 | Workflow 'CI' (ci.yml), added 27 Dec 2026, on push to main a |
| [Ley Probada: Spanish law in Lean 4 (32 laws, references, fau](#spain-leyprobada) | Spain | A+B | L1 for the corpus; L3 for the IRPF calcu | [repo](https://github.com/mejiasd3v/spanish-law-lean) | Apache-2.0 | v4.36.0 | Workflow 'CI' (ci.yml, job lean), push to master + pull_requ |
| [Korean_Law_Lean: 87 Korean statutes with per-article Lean de](#korea-kds5601) | Republic of Korea | A | L2 (typed definitions of articles); L3 o | [repo](https://github.com/KDS5601/Korean_Law_Lean) | Apache-2.0 | v4.36.0 | No GitHub Actions workflow in the repository (CI judge, 12 D |
| [lean-spanish-law: every in-force consolidated BOE norm, stat](#spain-ivanpayan) | Spain | A | L1 (structure and references, with an eq | [repo](https://github.com/IvanPayan/lean-spanish-law) | MIT | v4.36.0 | Workflow 'lean' (lean.yml), push and pull_request, runs lake |
| [lean-echr: the European Convention on Human Rights and Rules](#echr-mfurkanakinci) | Council of Europe (European Convention o | C | L3 (executable defeasible rules, deadlin | [repo](https://github.com/mfurkanakinci/lean-echr) | Apache-2.0 | v4.36.0 | Workflow 'Lean 4 ECHR CI' (ci.yml), push to main and pull_re |
| [canadian-tax-lean: Income Tax Act sections, a drafting-fault](#canada-evengrey-tax) | Canada (federal) | A+B | L3 (tax computation, T1 line evaluation, | [repo](https://github.com/evengrey/canadian-tax-lean) | Apache-2.0 | v4.36.0 | Workflow 'Lean Action CI' (lean_action_ci.yml) on push and p |
| [thai-law-lean: Thai Civil and Commercial Code and Penal Code](#thailand-phisite) | Thailand | A+B | L1 for corpus and reference faults; L3 f | [repo](https://github.com/phisite/thai-law-lean) | CC0-1.0 | v4.36.0 | Workflow 'CI' (ci.yml), push and pull_request, run 12 Dec 20 |
| [macau-law-lean: Macao Gazette catalogue, Basic Law rules and](#macau-kingsley1116) | China, Macao Special Administrative Regi | A+B | L1 for catalogue and references; L3 for  | [repo](https://github.com/Kingsley1116/macau-law-lean) | none (no LICENSE file) | v4.36.0 | Workflow 'Check Macau Law' (check.yml), push and pull_reques |
| [LeanITA: the Income-tax Act 2025 against the 1961 Act, with ](#india-leanita) | India | B | L3 | [repo](https://github.com/allthingssecurity/leanita) | Apache-2.0 | v4.36.0 | No GitHub Actions workflow in the repository (CI judge, 12 D |
| [LEANstitución Mexicana: the Constitution of Mexico 1917–2026](#mexico-leanstitucion) | Mexico | A | L2 (typed dates, counts and edit histori | [repo](https://github.com/AlejoReyna/LEANstitucion_Mexicana) | Apache-2.0 | v4.36.0 | Workflow 'CI' (ci.yml, jobs lean and datos), push + pull_req |
| [Nepaleansambidhan: the Constitution of Nepal with two amendm](#nepal-nepaleansambidhan) | Nepal | A | L1 (structure, amendment history as chec | [repo](https://github.com/scuba3198/nepaleansambidhan) | Apache-2.0 | v4.36.0 | Workflow 'site' (site.yml), push to main, calls 'build' (bui |
| [lean-german-law (Sy-D): German statutory arithmetic in Lean ](#germany-sy-d-arithmetic) | Germany | B | L3 (executable tariff, fee and fine-cap  | [repo](https://github.com/Sy-D/lean-german-law) | none (no LICENSE file in the repository) | v4.36.0 | No GitHub Actions workflow in the repository (CI judge, 12 D |
| [canadian-law-lean: the Canadian constitutional documents in ](#canada-constitution-blair) | Canada | A | L1 (structure, status and cross-referenc | [repo](https://github.com/derekblair/canadian-law-lean) | none (no LICENSE file in the repository) | v4.35.0 | No GitHub Actions workflow in the repository (CI judge, 12 D |
| [Lawlean: Korean statutes as a reference graph, rule-based an](#korea-lawlean-kwon) | Republic of Korea | A+C | L1 for the reference and defined-term gr | [repo](https://github.com/Isaac-Kwon/lawlean) | Apache-2.0 | v4.36.0 | Workflow 'build' (build.yml) on push to main and pull_reques |
| [hourei: the Japanese Banking Act in Lean article by article,](#japan-hourei-baxter) | Japan | B | L3 (executable article-level rules check | [repo](https://github.com/andrewbaxter/hourei) | 0BSD | v4.35.0 | Workflow 'ci' (ci.yml) runs on push to main and pull_request |
| [ritsulint: a linter for Japanese statutes, with its reading ](#japan-ritsulint-conao3) | Japan | B | L3 for the reading semantics (kernel-che | [repo](https://github.com/conao3/rust-ritsulint) | Apache-2.0 | v4.37.1 | Workflow 'CI' (ci.yml), push to master + pull_request, run 2 |
| [pl-law-verify: Polish acts in force as Lean 4 modules, with ](#poland-mati0x-pl-law-verify) | Poland | A+C | L1 (structure and references); typed Civ | [repo](https://github.com/Mati46p/pl-law-verify) | MIT (code); CC BY 4.0 (data, LICENSE-DATA) | v4.36.0 | Workflow 'CI' (ci.yml) on push and pull_request failed on 16 |
| [Hourei.lean: 9,000 Japanese laws in force checked for faults](#japan-activetk-hourei-lean) | Japan | A | L1 (structure, references and wording fa | [repo](https://github.com/ActiveTK/hourei-lean) | none (no LICENSE file in the repository) | v4.36.0 | No GitHub Actions workflow in the repository (read 12 Dec 20 |
| [LEGAL·MATH / JurisLean: Chinese-law deontic, evidence and ar](#china-laupinco-legal-math) | China (with Hong Kong SAR of China and U | C | L3 for bounded models (breach, admission | [repo](https://github.com/laubeing-droid/legal-math-modeling) | CC-BY-4.0 (LICENSE file; GitHub detection says NOASSERTION) | v4.30.0 | Workflow 'Lean Authority + Formal Release Pipeline' (lean-bu |
| [OpenLaw / drug-reg-lean: 469 Chinese drug-regulation documen](#china-futuremeng-openlaw-drug-reg) | China | A | L1 (structure and cross-references) | [repo](https://github.com/futuremeng/OpenLaw) | Apache-2.0 | v4.36.0 | Workflow 'ci' (ci.yml) runs Go vet, tests and desktop builds |
| [CompilaLei: 170 Brazilian federal norms with references, rev](#brazil-compilalei) | Brazil | A | L1 (structure, status and references) | [repo](https://github.com/themrzmaster/compilalei) | MIT | v4.36.0 | Workflow 'CI' (ci.yml), push to main + pull_request |
| [lean-ritsuryo: Japanese period, age, holiday and tax computa](#japan-conao3-lean-ritsuryo) | Japan | B | L3 (executable rules with proved propert | [repo](https://github.com/conao3/lean-ritsuryo) | Apache-2.0 | v4.35.0 | Workflow 'CI' (ci.yml), push to master + pull_request, run 2 |
| [lean-lei-br: the Brazilian Constitution of 1988, its amendme](#brazil-lei-br-schneider) | Brazil | A | L1 (structure and cross-references); han | [repo](https://github.com/VictorGSchneider/lean-lei-br) | CC0-1.0 | v4.36.0 | No GitHub Actions workflow in the repository (CI judge, 12 D |
| [Constituição Federal de 1988 em Lean 4 (Cendar Lab): definit](#brazil-cendar-lab-cf88) | Brazil | B | L2 to L3 (typed definitions and executab | [repo](https://github.com/Cendar-Lab/constituicao-1988-lean) | MIT | v4.36.0 | No GitHub Actions workflow in the repository |
| [Erros lógicos na Constituição de 1988: automated audit of th](#brazil-erros-logicos-cf88) | Brazil | A | L1 for structure, references and numeral | [repo](https://github.com/simiao-cavalcante/erros-logicos-cf88) | MIT | v4.36.0 | Workflow 'Provas em Lean' (lean.yml), push and pull_request, |
| [CONSTITUTION.EC: formal verification of the Constitution of ](#ecuador-constitution-ec-kaijin7) | Ecuador | A+B | L1 for provenance, versions and referenc | [repo](https://github.com/kaijin7/constitution-ec) |  | v4.36.0 | Workflow 'Verificación' (check.yml), push and pull_request,  |
| [venLEAN: the Constitution of Venezuela as a Lean 4 program, ](#venezuela-venlean) | Venezuela | A | L1 (structure, references, edition chain | [repo](https://github.com/nochinxx/venLEAN) | MIT | v4.36.0 | Workflow 'Lean Action CI' (lean_action_ci.yml), push and pul |
| [lean-rmf-sat-mx: SAT Resolución Miscelánea Fiscal 2026 again](#mexico-rmf-sat-santiberis) | Mexico | B | L3 | [repo](https://github.com/santiberis/lean-rmf-sat-mx) | MIT | v4.36.0 | lean_action_ci.yml (leanprover/lean-action) on push and pull |
| [leanrecht.de: date-based verification of German federal law ](#germany-leanrecht-graeber) | Germany | A+B | L1 for the reference checks and certific | [repo](https://github.com/FelixGraeber/leanrecht) | none stated (no LICENSE file) | v4.36.0 | Workflow 'ci-pages' (ci-pages.yml), job 'Lean (lake build, a |
| [Verified core of the Philippine tax code in Lean 4: income t](#philippines-nirc-certificate-aaronher) | Philippines | B | L3 (executable rules with proved propert | [repo](https://github.com/aaronher1030-glitch/Lean-Formalization-Tax-code-of-the-Philippines) | MIT (ph-tax-code-lean/LICENSE; no LICENSE file at the repository root) | v4.35.0 | No GitHub Actions workflow in the repository, no workflow ru |
| [Bangladesher Songbidhan: a Lean 4 checker for the Constituti](#bangladesh-songbidhan-dhrupo) | Bangladesh | A | L1 (structure, footnotes and amendment h | [repo](https://github.com/dhrupo/bangladesher-songbidhan) | none stated (no LICENSE file) | v4.36.0 | No Lean workflow in the repository |
| [lean-slovenian-law: structural reference checks for Slovenia](#slovenia-kkris0) | Slovenia | A | L1 | [repo](https://github.com/kkris0/lean-slovenian-law) | none (no LICENSE file) | v4.23.0 | no CI runs |
| [tw-law-lean: reference checks over all laws and orders in Ta](#taiwan-tw-law-lean-yanadsl) | Taiwan Province of China | A | L1 | [repo](https://github.com/yanadsl/tw-law-lean) | Apache-2.0 | v4.27.0 | Repository returns HTTP 404 since 23 Dec 2026 at the latest. |
| [jp-constitution-loophole-lean: legal paths to dictatorship u](#japan-constitution-loophole-itaru) | Japan | C | L2 | [repo](https://github.com/Itaru372/jp-constitution-loophole-lean) | MIT | v4.36.0 | no CI runs |
| [PARISIMAN: India's 2026 delimitation laws in Lean 4, with se](#india-parisiman) | India | B | L3 | [repo](https://github.com/williamtheconqueror48-art/parisiman) | MIT (geometry CC BY-SA 2.5 India) | v4.36.0 | no CI runs |
| [lean-law: neuro-symbolic legal reasoning framework with a Le](#korea-lean-law-yeonwoo) | Republic of Korea (examples); described  | C | L2 | [repo](https://github.com/YeonwooSung/lean-law) | none (no LICENSE file) | v4.36.0 | no CI runs |
| [Individual-tax core of India's Income-tax Act, 2025 with the](#india-ita2025-somala) | India | B | L3 | none found |  | 4.36.0 (author's statement) | no repository |
| [criminal-sanctions: imprisonment terms and fines of the Ukra](#ukraine-criminal-sanctions-formalized-ua-law) | Ukraine | A | L2 | [repo](https://github.com/Formalized-UA-Law/criminal-sanctions) | none (no LICENSE file) | v4.36.0 | no workflows |
| [SinoLex: Lean 4 formalisation and multi-step loophole search](#china-sinolex-fuyh314) | People's Republic of China (mainland) | B | L3 | [repo](https://github.com/Fuyh314/SinoLex) | Apache-2.0 | v4.36.0 | Lean 4 Formal Verification CI (lean_action_ci.yml): push and |
| [coerent: the Romanian Fiscal Code in Lean 4, with checked ta](#romania-coerent-coerent-ro) | Romania | B | L3 | [repo](https://github.com/coerent-ro/coerent-lean) | Apache-2.0 | v4.36.0 | 'Check' (check.yml) on push to main and pull_request runs la |
| [kr-ip-law-lean: citation errors and logic issues in Korean i](#korea-kr-ip-law-lean-jyjung) | Republic of Korea; PCT and treaty rules  | B | L3 | [repo](https://github.com/jyjung-pineipfirm/kr-ip-law-lean) | none (no LICENSE file) | v4.24.0 | no workflows |
| [korean-law-lean: Constitutional Court impeachment standards ](#korea-impeachment-miyosep) | Republic of Korea | C | L3 | [repo](https://github.com/miyosep/korean-law-lean) | MIT | v4.8.0 | no CI runs on GitHub |
| [hanbali-formal-kernel: source-aware finite scaffolding for H](#hanbali-formal-kernel-larsbx) | Hanbali school of Islamic law (not tied  | C | L3 | [repo](https://github.com/larsbx/hanbali-formal-kernel) | none (no LICENSE file) | v4.34.1 | Workflow 'Lean checks' (lean.yml) on push and pull_request r |
| [leanformalization-constitution-78: five Lean 4 amendment che](#spain-constitution-78-checkers-aureliusf) | Spain | B | L3 | [repo](https://github.com/Aureliusf/leanformalization-constitution-78) | none (no LICENSE file) | v4.36.0 | Lean Action CI (lean_action_ci.yml): push and pull_request,  |
| [Spanish national law: references to articles that no longer ](#spain-hgongra) | Spain | A | L1 | none found |  |  | no public repository |
| [lean-brlaw: Lean 4 audits of municipal legislation in Paraná](#brazil-brlaw-caarlos0) | Brazil: municipal law of seven municipal | A | L2 | [repo](https://github.com/caarlos0/lean-brlaw) | MIT | v4.36.0 | CI workflow (ci.yml): push to main and pull_request |
| [lean-guatemalan-law: 89 Guatemalan legal texts as Lean 4 dat](#guatemala-lean-guatemalan-law-esnorki2008) | Guatemala | A | L2 | [repo](https://github.com/esnorki2008/lean-guatemalan-law) | none (no LICENSE file) | v4.36.0 | no workflows |
| [Section 134 of Nigeria's Constitution: the presidential win ](#nigeria-s134) | Nigeria | B+C | L3 | [repo](https://github.com/ridwan-sharomi/lean-nigeria-s134) | CC0-1.0 | v4.36.0 | Workflow 'build' (build.yml) on push and pull_request: regen |
| [lean-california-law: California statutes as small executable](#us-california-doomdag) | United States (California) | B | L3 (executable rules checked on worked e | [repo](https://github.com/doomdagadiggiedahdah/lean-california-law) | MIT | v4.36.0 | Workflow 'check' (check.yml), on push and pull_request, grep |
| [filing-scrutiny-formalisation: five Supreme Court of India f](#india-sc-filing-scrutiny-yogkshem) | India | B | L3 | [repo](https://github.com/yogkshem-technology/filing-scrutiny-formalisation) | Apache-2.0 | v4.36.0 (lean_slice/lean-toolc | Workflow 'CI' (ci.yml), on push, runs leanprover/lean-action |
| [lean-ro-law: broken and stale citations in 3,369 Romanian ac](#romania-lean-ro-law-raduuuuu) | Romania | A | L1 | [repo](https://github.com/raduuuuu/lean-ro-law) | Apache-2.0 | v4.36.0 | Workflow 'CI' (ci.yml), on push and pull_request, runs leanp |
| [lean-egyptian-law: Egyptian constitution, income tax, labour](#egypt-essamgouda97) | Egypt | B | L3 | [repo](https://github.com/essamgouda97/lean-egyptian-law) | MIT | v4.36.0 | Workflow 'check' (lake build, then grep for sorry, axiom, na |
| [We the Provers: the United States Constitution in Lean 4, wi](#usa-constitution-hamley241) | United States | A+B | L3 | [repo](https://github.com/hamley241/we-the-provers) | Apache-2.0 | v4.36.0 | Workflow 'check' on push runs tools/reproduce.sh, which runs |
| [tax-references: internal references of the Tax Code of Ukrai](#ukraine-tax-code-references-formalized-ua-law) | Ukraine | A | L1 | [repo](https://github.com/Formalized-UA-Law/tax-references) | none (no LICENSE file) | v4.36.0 | no workflows |
| [quran-in-lean: Qur'anic inheritance shares (4:11, 4:12, 4:17](#islamic-law-quran-inheritance-solarity-ai) | Islamic law (Qur'an; Hanafi, Maliki, Sha | B | L3 | [repo](https://github.com/Solarity-AI/quran-in-lean) | Solarity AI Use License (proprietary: free use, no redistribution or modified versions) | v4.35.0 | Workflow 'Lean proofs' (lean-action): the only run on main w |
| [torah-in-lean: Torah inheritance law (Numbers 27:8-11, 36:6-](#jewish-law-torah-inheritance-solarity-ai) | Biblical and rabbinic law, not tied to a | B | L3 | [repo](https://github.com/Solarity-AI/torah-in-lean) | Solarity AI Use License (proprietary: free use, no redistribution or modified versions) | v4.35.0 | Workflow 'Lean proofs' (lean-action): only a manual run on m |
| [lean-us-immigration: EB-2 national interest waivers in Lean ](#usa-immigration-niw-tingrubato) | United States | C | L2 | [repo](https://github.com/TingRubato/lean-us-immigration) | MIT | v4.36.0 | Workflow 'Verify' (scripts/verify_all.py runs lake build and |
| [lean-derecho-espanol: cross-reference integrity of 8,878 BOE](#spain-boe-references-quiquealfa) | Spain | A | L1 | [repo](https://github.com/QuiqueAlfa/lean-derecho-es) | PolyForm Noncommercial 1.0.0 | v4.36.0 | no workflows |
| [Oregon Lean: Oregon statutes, rules and local codes with exe](#us-oregon-lean) | United States (Oregon) | A | L3 | [repo](https://github.com/browniefed/oregon-lean) | MIT (software); bundled LOCUS data CC BY-NC 4.0, other sources keep their own terms | v4.36.0 | Workflow 'Check Oregon snapshot' (lean-action build, Lean ch |
| [Kinnim in Lean: Mishnah Kinnim (Jewish law on bird offerings](#jewish-law-kinin) | Jewish law (Mishnah) | B | L3 | [repo](https://github.com/ashebson/kinin-lean) | MIT | v4.33.0 | Workflow 'Lean' (leanprover/lean-action, build: true) on pus |
| [What do "law in Lean" projects actually catch? A typology of](#commentary-jessems-check-types) | n/a | V | n/a (commentary) | — |  | n/a | n/a (commentary) |
| [Ontario Residential Tenancies Act 2006, its 8 regulations an](#ontario-rta-simistern) | Ontario, Canada | A+B | L3 | [repo](https://github.com/simistern/lean-ontario-rta) | MIT | v4.23.0 | Workflow 'Lean 4 Verification' (lean.yml) on push and pull_r |
| [Colorado Law Atlas: state, municipal and association rules c](#colorado-law-atlas-sandsowkd) | Colorado, USA | B+C | L3 | [repo](https://github.com/sandsowkd/lean-colorado-laws) | none | v4.19.0 | no CI runs (inspect_repo, 14 Dec 2026) |
| [Israeli pension and retirement tax law in Lean, with a retir](#israel-pension-assafch) | Israel | B | L3 | [repo](https://github.com/assafch/lean-israel-pension) | MIT | v4.23.0 | only Pages, sitemap-check and daily-growth-bot workflows |
| [lawn: machine-checked legal arguments in Lean (ASPIC+ with g](#lawn-leonagel) | none (framework; examples from US law) | C | L3 | [repo](https://github.com/leonagel/lawn) | none | v4.36.0 | no CI runs (inspect_repo, 14 Dec 2026) |
| [Legi-Milei V3: French codes screened for simplification, wit](#france-legi-milei-v3) | France | B | L3 | [repo](https://github.com/anonyme2704/legi-milei-V3) | MIT | not pinned (no lean-toolchain  | only GitHub Pages deployments |
| [Bosnia and Herzegovina: automated contradiction search acros](#bosnia-bih-law-lean-herdic) | Bosnia and Herzegovina | C | L3 | [repo](https://github.com/mirzaherdic/bih-law-lean) | MIT | v4.15.0 | Workflow 'CI' (ci.yml) on push and pull_request runs lake bu |
| [Lean Australian Law: Commonwealth and NSW sources, commencem](#australia-45ck) | Australia (Commonwealth and New South Wa | A+B | L3 | [repo](https://github.com/45ck/lean-australian-law) | none | v4.35.0 | no CI runs (inspect_repo, 14 Dec 2026) |
| [leyes-ec: Ecuador's 420 laws in force with a Lean 4 and Z3 a](#ecuador-leyes-ec-intelemi) | Ecuador | A | L1 | [repo](https://github.com/intelemi/ecuador-lean) | Apache-2.0 | Lean 4.36.0 (stated in README  | GitHub Actions ci.yml on push/PR runs scripts/validar.sh, wh |
| [cpr-lean: the Civil Procedure Rules 1998 (England and Wales)](#uk-cpr-lean-hughbe) | United Kingdom (England and Wales) | B | L3 | [repo](https://github.com/hughbe/cpr-lean) | none (no LICENSE file) | v4.37.0 | GitHub Actions 'Build and check' on push/PR with leanprover/ |
| [pt_lean: Portuguese legislation formalised article by articl](#portugal-pt-lean-todobom) | Portugal | B | L3 | [repo](https://github.com/luistodobom/pt_lean) | MIT | v4.23.0 | no GitHub Actions workflow |
| [Kontrola konzistence českého práva: Czech Collection of Laws](#czech-kudrna-esbirka) | Czechia | A | L1 | [repo](https://github.com/pavelkudrna83/lean-czech-law) | MIT | pinned in lean/lean-toolchain | no GitHub Actions workflow |
| [Law: an experimental controlled language for legal rules in ](#lawbook-elazarg) | none (examples from Israel and England a | C | L3 | [repo](https://github.com/formal-law/hereby) | none (no LICENSE file) | v4.36.0 | no GitHub Actions workflow |
| [Lean4Terms: terms of service, licences and platform rules in](#lean4terms-cn-law) | China (mainland) and United States | B | L3 | [repo](https://github.com/lean-cn-law/lean4terms) | Apache-2.0 | v4.36.0 | GitHub Actions ci.yml on push and PR with lean-action |
| [finnish-law-lean: core Finnish statutes as executable rules ](#finland-alakuijala) | Finland | B | L3 | [repo](https://github.com/jyrkialakuijala/finnish-law-lean) | Apache-2.0 | v4.37.0 | no CI |
| [lean4-au-law: source-pinned Commonwealth provisions as revie](#australia-liubosdzl33) | Australia (Commonwealth; small South Aus | B | L3 | [repo](https://github.com/liubosdzl33/lean4-au-law) | none | v4.36.0 | Workflow 'Lean and Python checks' (lean-checks.yml) on push  |
| [ph-compliance-lean: bounded Philippine digital-business comp](#philippines-ph-compliance-raphaelmans) | Philippines | B | L3 | [repo](https://github.com/raphaelmans/ph-compliance-lean) | Apache-2.0 | v4.37.0 | no CI |
| [ProvenGMP: FDA good manufacturing practice requirements as m](#us-fda-gmp-provengmp) | United States (federal regulations) | C | L3 | [repo](https://github.com/provengmp/rules) | Apache-2.0 | v4.36.0 | no CI |
| [lean-irish-law: Irish Constitution, 2026 tax and selected Ac](#ireland-seanc818) | Ireland | B | L3 | [repo](https://github.com/SeanC818/lean-irish-law) | MIT | v4.36.0 | verify.yml on push/PR to main: lake build and axiom check, r |
| [AI Act Art. 5 against the Platform Work Directive: emotion r](#eu-ai-act-platform-apolmig) | European Union | C | L3 (claimed, two rules) | none found |  | not published | no repository |
| [Stone: a language for laws and contracts checked with Z3 (no](#stone-lang-remorses) | Several (examples) | E | L3 | [repo](https://github.com/remorses/stone-lang) | MIT | none (Rust, Z3) | not Lean |
| [Uruguay: all laws since 1826 as Lean 4 tables (Lexigrafo for](#uruguay-lexigrafo-ventura) | Uruguay | A+B | L2 | none found |  | not stated | not observable |
| [Belgian law and accounting in Lean 4 (belgian-law-formal): b](#belgium-guustgoossens) | Belgium | A+B | L3 | [repo](https://github.com/guustgoossens/belgian-law-formal) | MIT | Lean 4.36.0 (lean/lean-toolcha | only a Pages deploy workflow for the dashboard |
| [Lean4HK_Law: Hong Kong education and privacy legislation, bi](#hong-kong-salvaluslaw-education) | China, Hong Kong Special Administrative  | A+B | L3 | [repo](https://github.com/salvaluslaw/lean4hk-law) | MIT | v4.36.0 | CI green: lean.yml on push (path filter) and pull_request, l |
| [Shulchan Aruch Lab: the Shulchan Aruch in Lean 4 with compet](#jewish-law-shulchan-aruch-matanpaul) | Jewish law (religious legal code, not a  | A+C | L3 | [repo](https://github.com/matanpaul/lean-shulchan-aruch) | MIT | v4.23.0 | only a Pages workflow |
| [CGI Lean: drafting faults in the French General Tax Code pro](#france-cgi-lean-seryn33) | France | A | L1 | [repo](https://github.com/seryn33/cgi-lean) | Apache-2.0 | v4.35.0 | no GitHub Actions runs |
| [lean-br-law: Brazilian federal law linted in Python, with se](#brazil-lean-br-law-leolca) | Brazil | A+B | L3 | [repo](https://github.com/leolca/lean-br-law) | none | Lean 4.36.0 (per README; no le | a lean-action workflow sits under lean/.github, which GitHub |
| [uk-law-lean (Calcutatator): UK statute book audit of citatio](#uk-calcutatator) | United Kingdom (UK, England and Wales, S | A | L1–L2 (citations, in-force dates, territ | [repo](https://github.com/Calcutatator/uk-law-lean) | Apache-2.0 | v4.33.1 | no GitHub Actions workflow |
| [TaxLean: India's Income-tax Act, 2025 and Rules, 2026 in Lea](#india-taxlean-akhil) | India (Union) | B | L3 (executable tax engine with universal | [repo](https://github.com/akhil-619/taxlean) | Apache-2.0 | v4.37.0 | build.yml on push and pull_request runs tools/audit.sh (lake |
| [Normative metatheory (elazarg): preference, permission and p](#normative-metatheory-elazarg) | none (theory; worked examples are fictio | D | n/a (theory of normative systems, not a  | [repo](https://github.com/formal-law/normative-metatheory) | none (no LICENSE file) | v4.37.1 | 'Check the proofs' (check.yml) on push to main and pull_requ |
| [Japan Law as Code (条文ラボ): 36 rule models from 24 Japanese st](#japan-lawascode-muratataturo) | Japan | B | L3 for the arithmetic specifications (un | [repo](https://github.com/muratataturo/japan-law-as-code) | none | v4.37.0 | verify.yml on push and pull_request has a job 'Lean proofs a |
| [nn-ingest: Narodne novine crawler with a Lean, Catala and L4](#croatia-nn-ingest-nibzard) | Croatia | B | L3 (universal theorems on the tax tables | [repo](https://github.com/nibzard/nn-ingest) | none | v4.36.0 | no CI |
| [legal-za-uniform-rules-of-court: the South African High Cour](#south-africa-uniform-rules-zharia) | South Africa | B | L2–L3 (deadlines and procedural requirem | [repo](https://github.com/zharia/legal-za-uniform-rules-of-court) | none | stable | lean.yml (Lean formalisation) on push/pull_request runs lake |
| [Leancharta: UK constitutional Acts (Parliament Acts 1911 and](#uk-leancharta) | United Kingdom | A | L0–L1 (text as in force on a date, word  | [repo](https://github.com/vishakhaytwork-beep/leancharta) | Apache-2.0 | v4.36.0 | build.yml on push/pull_request runs lake build |
| [Multi-Jurisdictional Formal Legal Reasoning: constitutional ](#comparative-five-jurisdictions-renjie) | Comparative: Germany, France, China, Uni | B | L2–L3 (vote thresholds, ages, elements a | [repo](https://github.com/renjie22122-maker/Multi_Jurisdictional_Formal_Legal_Reasoning) | Apache-2.0 | v4.24.0 | no GitHub Actions workflow |
| [legal-za-domestic-violence-act: South Africa's Domestic Viol](#south-africa-dva-zharia) | South Africa | B | L2–L3 (thresholds, deadlines and offence | [repo](https://github.com/zharia/legal-za-domestic-violence-act) | none | v4.19.0 | lean.yml (Lean formalisation) on push/pull_request touching  |
| [Kerala Police Manual Lean 4 audit seed: superseded citations](#india-kerala-police-manual-rkever) | India (Kerala) | B | L1–L2 (citation status and one custody d | [repo](https://github.com/rkever2000/kerala-police-manual-lean) | MIT | v4.36.0 | ci.yml (CI) on push/pull_request runs lake build, lake exe k |
| [Bill C-22 in short: a sourced brief on Canada's Lawful Acces](#canada-bill-c22-mikechong) | Canada | B | L2–L3 (commencement and order duration;  | [repo](https://github.com/MikeChongCan/lean-bill-c22) | none | v4.37.0 | lean.yml (Lean) on push/pull_request uses leanprover/lean-ac |
| [Licitei leis: Brazilian federal, state and municipal laws in](#brazil-licitei-leis) | Brazil | A | L1 for the corpus checks (not Lean); L2– | [repo](https://github.com/Licitei/leis) | MIT | v4.36.0 (scripts/formal/lean) | formal-lean.yml runs lake build, leanchecker and comparator  |
| [Lawlib: a small layered library of Danish law in Lean 4 (Cri](#denmark-simo-lawlib) | Denmark | B | L3 (a few decidable rules) | [repo](https://github.com/simo899t/legal_lean) | none stated | v4.35.0 | lean_action_ci.yml (lean-action) on push and pull_request |
| [deodeflog: defeasible deontic logic (Governatori et al.) in ](#deontic-deodeflog-emberian) | none (logic) | D | L4 (metatheory of the logic) with L3 exa | [repo](https://github.com/emberian/deodeflog) | AGPL-3.0 | v4.37.0-rc2 | no CI |
| [Osservatorio Spesa Pubblica: Italian municipal accounts chec](#italy-osservatorio-spesa) | Italy | B | L1 (arithmetic identities on reported fi | [repo](https://github.com/Jacoposchenetti/osservatorio-spesa-pubblica) | none stated | v4.24.0 (README) | only GitHub Pages deployment runs |
| [Massachusetts Law in Lean: Constitution, General Laws and CM](#usa-massachusetts-reaganm99) | United States (Massachusetts) | B | L3 (selected provisions) | [repo](https://github.com/reaganm99/Massachusetts-Law-in-Lean) | none stated | v4.24.0 | no GitHub Actions runs |
| [nl-tax-lean: Dutch income tax 2026 and toeslagen as a Lean m](#netherlands-nl-tax-evgastap) | Netherlands | B | L3 | [repo](https://github.com/Evgastap/nl-tax-lean) | MIT | v4.37.1 | no GitHub Actions runs |
| [lean-electoral-count-reform-act: the US Electoral Count Refo](#usa-ecra-juanaroig) | United States (federal) | B | L3 | [repo](https://github.com/JuanARoig/lean-electoral-count-reform-act) | MITNC-1.0 (custom: MIT terms plus a no-Claude clause; GitHub reports NOASSERTION) | v4.37.1 | CI judged by hand: ci.yml on push/pull_request runs verify.s |
| [australia-lean (Mekhail): conditional conflicts between duti](#australia-conflicts-matteomekhail) | Australia | C | L3 (conditional, under stated readings) | [repo](https://github.com/matteomekhail/australia-lean) | MIT (upstream parts CC0 1.0 and MIT, see NOTICE) | v4.35.0 (per study) | no GitHub Actions runs |
| [lean-nz-law: structural checks of New Zealand's in-force Act](#new-zealand-djbooth) | New Zealand | A | L1 | [repo](https://github.com/dj-booth/lean-nz-law) | none stated | v4.23.0 | CI judged by hand: ci.yml (lean-action) on push/pull_request |
| [leyes-chile-lean (Transmigrado): Chilean Labour Code and oth](#chile-transmigrado) | Chile | B | L3 | [repo](https://github.com/Transmigrado/leyes-chile-lean) | none stated (no LICENSE file) | v4.15.0 | Judged by hand: ci.yml 'Verificación Lean' runs lake build a |
| [Hereby: a finite relational language and evaluator for legal](#hereby-elazarg) | none (framework); examples include a sha | C | L3 | [repo](https://github.com/formal-law/hereby) | none stated (no LICENSE file) | v4.37.1 | Judged by hand: stability.yml runs lake build law on push an |
| [The Rules About Rules (Alkindus Labs): audit of the errors r](#rules-about-rules-alkindus) | United States, Canada, Italy (audited pr | V | n/a | [repo](https://github.com/alkindus-labs/rules-about-rules) | MIT | n/a | no Lean |
| [singapore-law-lean: Singapore's Constitution and 551 other l](#singapore-pinchen) | Singapore | A+B | L3 | [repo](https://github.com/pinchen147/singapore-law-lean) | MIT (code, proofs, notes); statute text is Government of Singapore copyright | v4.37.1 | Judged by hand: lean.yml 'Lean build' on push to main and pu |
| [canada-merger-control-lean: Canadian merger notification and](#canada-merger-control-mohitsethi) | Canada | B | L3 | [repo](https://github.com/mohitsethi1/canada-merger-control-lean) | MIT (code); statute text under the Reproduction of Federal Law Order | v4.23.0 | Workflow 'build' (build.yml), on push and pull_request, runs |
| [Formalizing the Babylonian Talmud: two-layer Lean check of t](#jewish-law-talmud-aceituno) | Jewish law (Babylonian Talmud) | A+C | L3 | none found |  | Lean 4.36.0 (per the paper) | no public repository found (23 Dec 2026) |
| [LexVerify-PE: 29 Peruvian laws and resolutions modelled in L](#peru-lexverify-pinedo) | Peru | B | L3 | [repo](https://github.com/AlejandroPinedo/lexverify-pe) | none stated (no LICENSE file) | v4.37.0 | Judged by hand: ci.yml 'LexVerify-PE CI' runs lake build and |
| [Pramaana Labs: 100 tasks of Harvey's Legal Agent Benchmark f](#harvey-lab-audit-pramaana) | none (benchmark of simulated client matt | B | L3 | [repo](https://github.com/pramaana-labs/harvey-lab-contradictions) | MIT | not stated | no .lean files and no GitHub Actions workflow (24 Dec 2026) |
| [lawbook-israel: Israeli statutes as rule files in Hereby, a ](#israel-lawbook-hereby) | Israel | C | L3 | [repo](https://github.com/formal-law/lawbook-israel) | none stated (no LICENSE file) | through formal-law/hereby (v4. | no GitHub Actions workflow |
| [UyLaw (lean-uruguayan-law): citations of 4,807 Uruguayan nor](#uruguay-uylaw-cambre) | Uruguay | A+B | L3 | [repo](https://github.com/pcambre/lean-uruguayan-law) | MIT (LICENSE file; IMPO texts under the Uruguayan open data licence) | v4.36.0 | Workflow 'Lean' (lean.yml), on push and pull_request, regene |
| [indonesia-law-lean: Indonesia's new Criminal Code (KUHP) in ](#indonesia-kuhp-pasalid) | Indonesia | A+B | L3 | [repo](https://github.com/Aturio/indonesia-law-lean) | MIT | v4.36.0 | Workflow 'Lean 4.36.0 Build' (verify.yml), on push to main a |
| [taiwan-traffic-law-lean: road traffic rules in Taiwan Provin](#taiwan-traffic-xunhaoz) | Taiwan Province of China | B | L3 | [repo](https://github.com/Xunhaoz/taiwan-traffic-law-lean) | none stated (no LICENSE file) | v4.37.1 | no Lean workflow |
| [lean-ihl: customary humanitarian law mapped to the war crime](#ihl-rome-statute-orfali) | International (humanitarian law, Interna | B+C | L3 | [repo](https://github.com/kaloorfali/lean-ihl) | MIT | v4.23.0 | Workflow 'CI' (ci.yml) on push to main and pull_request uses |
| [GovLean: Delaware General Corporation Law as 355 checks that](#delaware-dgcl-govlean) | Delaware (US state) | B | L3 | [repo](https://github.com/goodvernance/govlean) | Apache-2.0 | v4.37.1 | Workflow 'Tests' (tests.yml) on push to main and pull_reques |
| [Sizhi: a workbench that tests legal arguments of AI agents a](#china-sizhi-king-ty) | China | B | L3 | [repo](https://github.com/King-ty/sizhi) | MITNC-1.1 (source available; excludes some parties) | v4.36.0 | Workflow 'CI' (ci.yml) on push to main succeeded on 26 Dec 2 |
| [ecu_lean-law: Ecuador's Labour Code article by article, with](#ecuador-codigo-trabajo-aguiar) | Ecuador | B | L3 | [repo](https://github.com/vaguiarl/ecu_lean-law) | MIT | v4.37.1 | Workflow 'Lean 4 Verification CI' (lean_ci.yml) on push to m |
| [Luba: Cuba's Constitution and Penal Code (and the Communist ](#cuba-luba-reyneill) | Cuba | B | L3 | [repo](https://github.com/ReyNeill/Luba) | MIT | v4.37.1 | No GitHub Actions workflow in the repository (29 Dec 2026) |
| [Eagle: a programming language for US law, with answers certi](#us-eagle-naturalintell) | United States (federal and states) | B | L3 | [repo](https://github.com/naturalintell/eagle) | none stated (no LICENSE file) | v4.35.0 | Workflow 'build' (release.yml) on pull_request and push to m |
| [Ghana's 1992 Constitution: checked text, references, amendme](#ghana-constitution-dotaziz) | Ghana | A+B | L3 | [repo](https://github.com/dotaziz/lean-ghana-constitution) | MIT (code); text of the Constitution under CC BY-NC 3.0 (Constitute Project) | v4.36.0 | Workflow 'Verify' (verify.yml) on push to main and pull_requ |
| [lean-dret-andorra: internal cross-references of the law of A](#andorra-ivanpayan) | Andorra | A | L1 | [repo](https://github.com/IvanPayan/lean-dret-andorra) | MIT (code), CC BY 4.0 (data) | v4.36.0 | Workflow 'lean' (lean.yml) on push and pull_request runs lak |
| [lean-ad: rule models, references between acts and dated amen](#andorra-l3wi) | Andorra | B | L3 | [repo](https://github.com/l3wi/lean-ad) | none for the project's own additions (Provenance.md); reused parts under MIT and CC BY 4.0 | v4.36.0 | No GitHub Actions workflow in the repository (29 Dec 2026) |
| [us-constitution-lean: hierarchy of norms, competing interpre](#usa-constitution-danome) | United States | C | L3 | [repo](https://github.com/danome/us-constitution-lean) | MIT | v4.37.1 | Workflow 'Lean 4 CI' (lean_ci.yml) on push to main and pull_ |
| [MevzuatLean: references to repealed articles in Turkish stat](#turkey-mevzuatlean-hasanimer) | Turkey | A | L1 | [repo](https://github.com/hasanimer/mevzuatlean) | MIT (code), CC BY 4.0 (data) | v4.36.0 | Workflow 'Lean' (lean.yml) on push to main and pull_request  |
| [italian-law-lean: selected rules of Italian law, tested blin](#italy-jyrki) | Italy (national) | B | L3 | [repo](https://github.com/jyrkialakuijala/italian-law-lean) | Apache-2.0 | v4.37.0 | No GitHub Actions workflow in the repository (29 Dec 2026) |
| [spanish-law-lean: selected rules of Spanish law, tested blin](#spain-jyrki) | Spain (state) | B | L3 | [repo](https://github.com/jyrkialakuijala/spanish-law-lean) | Apache-2.0 | v4.37.0 | No GitHub Actions workflow in the repository (29 Dec 2026) |

## A. Structural reference layer (the Lexifina template)

<a id="lexifina-us-law"></a>
### Lexifina: US federal (and state) law in Lean 4

- **Who:** Lexifina (Alan Yahya)
- **Jurisdiction / domain:** United States (federal; state law being added) – Whole body of federal law in force: Constitution, US Code, CFR, statutes outside the Code, presidential instruments, Supreme Court holdings since 2007, agency guidance
- **Corpus:** Official XML of the US Code (release point 119-149, 23 Nov 2026), eCFR (to 3 Dec 2026), Constitution (House Doc. 110-50), statutory notes, public laws of the 119th Congress, presidential instruments, Supreme Court holdings (United States Reports vol. 552 on and slip opinions), agency guidance (interpretive rules and policy statements, Federal Register 1994 on). Size: 302,443 sections; 2.6M subdivisions; README counts 3,235,128 provisions in force, incl. 757,554 USC, 2,104,096 CFR, 6,557 Supreme Court holdings and 127,240 agency guidance documents; 1,214,903 references pass; 2,175,207 typed rules. Official source: yes for USC and Constitution; eCFR is an unofficial editorial compilation (Bommarito's L0 point).
- **Repository:** https://github.com/lexifina/lean-us-law – licence CC0-1.0, created 2026-12-05, last commit 2026-12-19, 99 commits, 421 stars
- **Replication:** Lean leanprover/lean4:v4.35.0; Mathlib: no (core Lean only). Build: lake build; tools/audit.sh (no sorry, no native_decide, no axiom declarations). REPRODUCE.md explains regenerating the data layers.. Status: No CI on GitHub. Authors state the full build wants about 30 GB of memory with ten workers. 65,296 .lean files (~2.5 GB of Lean source): heavy to reproduce on a laptop.. Verdict: reproducible in principle (pinned toolchain, generators in tools/), but only on a large machine.
- **Corpus and faults (as reported):** 3,235,128 provisions; n/a references checked; 26,188 faults proved in Lean; n/a confirmed genuine; 31,507 found by reading. Basis: README results table of 2026-12-12. Refs total not stated. 7,538 mechanical faults excluded. Read count includes wording faults; 1,516 are logic (the launch posts cited 2,365, from a reading).
- **Techniques:** ref-resolve (Kernel-proved theorems that cited sections exist in title indexes); in-force (Repealed and not-in-force provisions flagged; references to them proved failing); deontic-types (Generated Rules layer: typed Norm (duty, prohibition, permission...)); proved-vs-read (Faults labelled proved, mechanical or reading; second reading noted not a proof); llm-extraction (Reading-found faults quote the words they rest on)
- **Approach (A, L1 proved; L2–L3 claimed through LLM readings, not proofs):** Sections, subdivisions and cross-references are generated as Lean values; per-list theorems prove that every reference names a provision that exists and is in force, and failures are proved (26,188 in the README of 12 December). Each section is also turned into typed 'Norm' records (duty, permission, definition, penalty) whose actor, action, conditions and amounts are plain strings, so Lean does not check their meaning. The 2,365 headline 'logic errors' come from an LLM reading confirmed by a second reading (Bommarito: 1,514 of 1,516 rows in results/logical.csv tagged 'reading', none 'proved'). A separate 'Godel' module hand-models the semantics of constitutional amendment (Article V) under three readings and searches for loopholes. Some findings were withdrawn after parsing bugs.
- **Copied by:** canada-federal, ontario, quebec, montreal, macau, japan-law-jp-lean, hungary, brazil-civil, brazil-criminal, us-tax-351, poland-sobczak, unfccc-decisions, italy-lupo, korea-kr-law-atlas, thailand-phisite, poland-mati0x-pl-law-verify, china-futuremeng-openlaw-drug-reg, brazil-lei-br-schneider
- **To do:** A Lexifina page "Formalizing all US case law in Lean" is cited on X (10 Dec); read it.
- Source: [Formally detecting logical errors in US law (5 Dec 2026)](https://lexifina.com/blog/logical-errors-in-us-law)
- Source: [Zero-server browser search and fault atlas over lexifina/lean-us-law (Go indexer, TreeDB WASM, site law.treedb.dev); repeats upstream fault counts; not independently checked](https://github.com/tree-db/lean-us-law-index)
- Post: [@lexifinadotcom, 2026-12-07](https://x.com/lexifinadotcom/status/2129733723381706938) – Launch post: 302,443 sections, 1.2M cross-references, 2.2M rules; bill lint demo. Viral (≈1.5M views per a Chinese analysis).
- Post: [@lexifinadotcom, 2026-11-16](https://x.com/lexifinadotcom/status/2122288651128152303) – Earlier: 'rolling out formalism across every jurisdiction' (global-law).
- Post: [@KentLangley, 2026-12-08](https://x.com/KentLangley/status/2130098300888158389) – Bill lint of H.R. 930: seven errors, revised bill clean.
- Post: [@RyanYanBuilds, 2026-12-08](https://x.com/RyanYanBuilds/status/2130339122674008226) – Summary thread with repo and blog links.
- Post: [@mlemoglie, 2026-12-16](https://x.com/mlemoglie/status/2133193276245053459) – Economist's newsletter post presents the project as checking whether law contradicts itself and cites 65,000+ faults.
- Post: [@mjbommar, 2026-12-16](https://x.com/mjbommar/status/2133226022338253115) – Reply: the project checks that citations resolve; it does not implement the law in Lean. Links his essay on compiling the law.
- Post: [@tobi, 2026-12-08](https://x.com/tobi/status/2130152925787734173) – Shopify CEO calls the US federal law project a brilliant idea.
- Post: [@WillRinehart, 2026-12-07](https://x.com/WillRinehart/status/2130056948133544276) – Policy analyst: putting the CFR into Lean is a first step to cleaning up and rationalising the code.
- Post: [@ats, 2026-12-08](https://x.com/ats/status/2130241291304734762) – Japanese explainer of the US project and its roughly 65,000 reported errors.
- Post: [@YavarB, 2026-12-08](https://x.com/YavarB/status/2130094993960317249) – Lawyer: statutes are indeterminate and so are the decisions interpreting them; the project misunderstands common law.
- Post: [@zanyfen, 2026-12-08](https://x.com/zanyfen/status/2130285414007066995) – Defends a tool that catches typos and inconsistencies against the flexibility objection.
- Post: [@matthew_d_white, 2026-12-08](https://x.com/matthew_d_white/status/2130146758823129379) – A formal representation can be deterministic; that does not make law deterministic once interpretive terms are abstracted.
- Post: [@krismicinski, 2026-12-08](https://x.com/krismicinski/status/2130368230195634347) – Finds it notable that the inconsistencies found seem already known rather than new loopholes.
- Post: [@moarbugs, 2026-12-08](https://x.com/moarbugs/status/2130377285555360249) – Earlier work on tax law with property-based testing found that taxable income can be negative.
- Post: [@MBarczentewicz, 2026-12-08](https://x.com/MBarczentewicz/status/2130246978240221523) – Some will overstate it, but checks for manifest logical errors should be table stakes for legislators.
- Post: [@mjbommar, 2026-12-08](https://x.com/mjbommar/status/2130338942054510915) – Only a small subset of what verifying law needs; Lean cannot express law as it is executed.
- Post: [@DavidBaum, 2026-12-17](https://x.com/DavidBaum/status/2133576211632627895) – Newsletter item repeating a figure of over 65,000 structural conflicts (figure as stated in the post, not checked).
- First seen 2026-12-09, last checked 2026-12-19.

<a id="lexifina-global-law"></a>
### Lexifina global-law: the world's law in git (with Lean proofs folder)

- **Who:** Lexifina
- **Jurisdiction / domain:** Global (one repository per country, state, city or court, as submodules) – Statutes and case law of many jurisdictions as dated git histories
- **Corpus:** Every commit is one law taking effect (or one decision on its date); manifest.json gives coverage per court. Size: 348,393 commits; dozens of country case-law repos created 6–8 Dec 2026. Official source: varies by country; manifest records history type.
- **Repository:** https://github.com/lexifina/global-law – licence CC0-1.0 for tools and structure; law text under each country repo's own terms, created 2026-10-28, last commit 2026-12-29, 348697 commits, 2590 stars
- **Replication:** Lean per sub-project (lean-proofs/); Mathlib: no. Build: cd lean-proofs && lake build. Status: GitHub Actions 'monitor' workflow failing in the last three runs (monitoring job, not the Lean build). Verdict: infrastructure (L0); point-in-time law is the reusable part.
- **Techniques:** in-force (tools read In-force date of every commit); versions (each commit is a law taking effect; law returned for any date)
- **Approach (A, L0 (source text and provenance) with some L1/L3 proofs):** Law as version history: each commit is a law taking effect, so tools can return the law of any country on any date. Lean proofs of 'vulnerabilities' sit in lean-proofs/.
- **Copied by:** us-tax-351
- Source: [lean-africa-law (10 Dec 2026): 6 countries, 12,034 instruments, 209,807 references proved, 1,136 faults (917 proved)](https://github.com/lexifina/lean-africa-law)
- Source: [lean-brazil-law (6 Dec 2026)](https://github.com/lexifina/lean-brazil-law)
- Source: [lean-romania-law (6 Dec 2026)](https://github.com/lexifina/lean-romania-law)
- Source: [global-law-compiler (20 Dec 2026): one legal syntax tree for legislation and decisions, detectors, Z3 and Lean layers (about 840 Lean files), errors ledger; README states 52,974 counted errors outside tax acts on 19 Dec, downloadable under CC0](https://github.com/lexifina/global-law-compiler)
- Post: [@GodIsVoluntary, 2026-12-09](https://x.com/GodIsVoluntary/status/2130742964100194310) – Points to the open repos.
- Post: [@lexifinadotcom, 2026-11-16](https://x.com/lexifinadotcom/status/2122117535315402797) – Lexifina says it is rolling out formalisation across every jurisdiction, linking global-law.
- First seen 2026-12-09, last checked 2026-12-20.

<a id="canada-federal"></a>
### Lean Canadian Law (federal Acts and regulations, EN/FR)

- **Who:** Richardson Dackam (@RichardsonDx)
- **Jurisdiction / domain:** Canada (federal) – All consolidated federal Acts and regulations, Constitution Acts 1867/1982, Charter
- **Corpus:** Justice Laws LIMS XML (consolidated Acts and regulations), English and French. Size: 11,748 instruments (English and French); 269,084 sections; 972,401 subdivisions; 186,888 references checked; 366,678 citations found in untagged text (figures corrected by the author on 8 Dec 2026). Official source: yes (consolidations).
- **Repository:** https://github.com/richardsondx/lean-canadian-law – licence MIT, created 2026-12-08, last commit 2026-12-28, 3844 commits, 294 stars
- **Replication:** Lean leanprover/lean4:v4.23.0; Mathlib: no (core only). Build: REPRODUCE.md, VERIFICATION.md; generated shards in Gen/. Status: Workflow 'lean' (lean.yml), push to main + pull_request, run 2026-12-12: success (readme-status.yml failing is a different workflow) (CI judge, 12 Dec 2026). Verdict: reproducible; CI green; clearest small template of route A.
- **Corpus and faults (as reported):** 269,084 sections; 186,888 references checked; 5,763 faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-12 (commit 1233ae0), corrected figures of 8 Dec 2026. Proved = 132 dangling refs + 5,631 undefined-term refs (local scope). Duplicates and divergences are executable only.
- **Techniques:** ref-resolve (Per-instrument theorems prove exact lists of unresolved references by decide); proved-vs-read (README labels checks done in code, not Lean, apart from proofs)
- **Approach (A, L1):** Explicit copy of Lexifina's method ('Method credit'). Each instrument is a Lean structure of sections (label, subdivisions as 'kind:label' strings) and reference triples (site, target, precomputed position); the kernel checks each reference with one list lookup and one string comparison, proving resolution or failure. On top sit a rules layer (a 63-rule pilot on the Criminal Code and Income Tax Act; the Canada Workers Benefit, 42 rules, drafted by machine and fully re-read; the README roadmap now says 36 of 53 rules blocks are done, with non-refundable credits as 194 rules) and a bill (C-43, Part 1) checked before it passes. The README says the rules are not proof of the law's meaning and the full-Act decision is the author's. Same author on this map: Lean Ontario Law; Lean Alberta Law; Lean British Columbia Law; lean-saskatchewan-law; lean-manitoba-law.
- **Copied by:** ontario, macau, cyprus-north-kktc, template-lean-corpus
- Source: [Same author, territories: New Brunswick, Northwest Territories, Nunavut, Yukon (11 Dec)](https://github.com/richardsondx/lean-new-brunswick-law)
- Source: [Same author, territories: New Brunswick, Northwest Territories, Nunavut, Yukon (11 Dec)](https://github.com/richardsondx/lean-northwest-territories-law)
- Source: [Same author, territories: New Brunswick, Northwest Territories, Nunavut, Yukon (11 Dec)](https://github.com/richardsondx/lean-nunavut-law)
- Source: [Same author, territories: New Brunswick, Northwest Territories, Nunavut, Yukon (11 Dec)](https://github.com/richardsondx/lean-yukon-law)
- Source: [Nova Scotia statutes-only pilot (MIT, CI green), adapted from the Saskatchewan build.](https://github.com/gmann14/lean-nova-scotia-law)
- Source: [Outside recheck by VLRS (Checkable Law), trial run under no annex, not reviewed: the 149 references resolving only to a repealed section and the 132 dangling ones (11 Dec 2026): 95 resolved at another date, 101 dangling, 54 undetermined, 31 at act level](https://github.com/checkablelaw/vlrs/blob/main/runs/ca/REPORT.md)
- Source: [Semantica (same author, Python, not Lean): checks whether a formal reading matches the meaning of a provision; tested on four Canadian provisions (12 Dec 2026)](https://github.com/richardsondx/semantica)
- Source: [Fork by ShreeshaJay (13 Dec 2026): adds bilingual-alignment and reference-cycle proofs on Lean 4.23, release v1.0.0](https://github.com/ShreeshaJay/lean-canadian-law)
- Source: [Same author, Nova Scotia (15 Dec 2026): repository created with a README only, no Lean files yet](https://github.com/richardsondx/lean-nova-scotia-law)
- Source: [Same author: Toronto municipal by-laws pilot (Chapter 813, s. 813-12 F), created 18 Dec 2026; no Lean files yet](https://github.com/richardsondx/lean-toronto-law)
- Source: [HTTP and MCP access to the rule checks (23 Dec 2026)](https://github.com/richardsondx/lean-canadian-law-api)
- Post: [@RichardsonDx, 2026-12-08](https://x.com/RichardsonDx/status/2130363393156739131) – 266,332 sections EN/FR; 987,199 subdivisions; 207,638 cross-references checked by the kernel; 2,854 failing references.
- Post: [@RichardsonDx, 2026-12-08](https://x.com/RichardsonDx/status/2130415946640621990) – List of his Lean projects (law, physics, astronomy).
- Post: [@RichardsonDx, 2026-12-08](https://x.com/RichardsonDx/status/2130383752190693644) – No loopholes yet: 'needs the ability to combine rules'; definitions next.
- Post: [@lizkenyon07, 2026-12-09](https://x.com/lizkenyon07/status/2130495152007336010) – Built the Canada Child Benefit on top; PR makes each Act an importable Lean module.
- Post: [@_ground_truth, 2026-12-08](https://x.com/_ground_truth/status/2130385801867653587) – Build scripts: a failed Lean shard can still exit 0.
- Post: [@AtaeiMe, 2026-12-09](https://x.com/AtaeiMe/status/2130707311291175082) – Critique: section numbers and references stored as strings, no legal text or meaning; ~35k theorems are decide lookups on data a Python script computed.
- Post: [@RichardsonDx, 2026-12-09](https://x.com/RichardsonDx/status/2130785268227858897) – Website launch; says one AI agent coordinates 70+ agents to build and maintain the project.
- Post: [@RichardsonDx, 2026-12-10](https://x.com/RichardsonDx/status/2130921923550892357) – Contributors fixing Income Tax Act rules and writing benefit blocks (GST/HST credit, GIS).
- Post: [@RichardsonDx, 2026-12-10](https://x.com/RichardsonDx/status/2131057603845198326) – Rules layer: 14 of 50 blocks of federal law done, 954 rules each read by a second agent; outside contributors via law.nshipyard.com.
- Post: [@RichardsonDx, 2026-12-10](https://x.com/RichardsonDx/status/2131181959510425915) – Answers 'what is the point' with a sneak peek of practical uses, starting with an interactive rule evaluator.
- Post: [@RichardsonDx, 2026-12-10](https://x.com/RichardsonDx/status/2131163438978089044) – Progress post: 32 of 50 blocks of core federal rules written and checked (64%).
- Post: [@RichardsonDx, 2026-12-11](https://x.com/RichardsonDx/status/2131246823243170078) – Reply: once several jurisdictions are formalised, laws could be compared systematically on identical scenarios.
- Post: [@Nickles1234, 2026-12-11](https://x.com/Nickles1234/status/2131494236109283603) – Estimates about 30,000 euros in token costs to do all Luxembourg legislation the same way.
- Post: [@RichardsonDx, 2026-12-12](https://x.com/RichardsonDx/status/2131833901609816303) – Answers the objection that a correct proof does not show the code captures the law: announces Semantica, a separate open-source checker of semantic claims (Python, with a community library of formal interpretations). Reports 1,000 synthetic problems and 418 scenarios on four Canadian provisions matching government guidance; says broad interpretive accuracy is unproven.
- Post: [@ShreeshaJay, 2026-12-13](https://x.com/ShreeshaJay/status/2132225536877633999) – Explainer thread on a fork: separates structural reference checks from rule-level formalisation.
- Post: [@ShreeshaJay, 2026-12-13](https://x.com/ShreeshaJay/status/2132226076961358285) – Fork release v1.0.0 with added bilingual and reference-cycle proofs; credits this repo and Justice Canada XML.
- Post: [@RichardsonDx, 2026-12-14](https://x.com/RichardsonDx/status/2132527524920123859) – Launches the Lean Canadian Law website: findings audit page, interactive rule library, contributor and sponsor pages.
- Post: [@RichardsonDx, 2026-12-14](https://x.com/RichardsonDx/status/2132527534961213884) – Same thread: Semantica integrated to test how a change in wording changes outcomes before a vote.
- Post: [@RichardsonDx, 2026-12-14](https://x.com/RichardsonDx/status/2132534545912336386) – Progress on provinces and territories: eight done, Yukon in progress, Nova Scotia next; Quebec, Newfoundland and Labrador and PEI need permission.
- Post: [@RichardsonDx, 2026-12-14](https://x.com/RichardsonDx/status/2132530792882671783) – Semantica integrated into the site to show how a provision's meaning is coded and when readings diverge.
- Post: [@RichardsonDx, 2026-12-16](https://x.com/RichardsonDx/status/2133075528483475569) – Canada Labour Code termination scenario checked through Semantica, which now covers nine reasoning families (deontic, defeasible, temporal and others) via LawLib.
- Post: [@RichardsonDx, 2026-12-15](https://x.com/RichardsonDx/status/2132910410265399785) – Correction after a reader report: a provision flagged in the audit had been repealed in 2005; repeal checks added and a public corrections record started.
- Post: [@RichardsonDx, 2026-12-16](https://x.com/RichardsonDx/status/2133288713090441508) – Bills added to the site: users test scenarios against Bill C-22 to see which provisions apply.
- Post: [@RichardsonDx, 2026-12-16](https://x.com/RichardsonDx/status/2133273618104594829) – Layer 4 (Meaning) opened to contributors: a checker tests whether code matches a stated interpretation of Canadian law.
- Post: [@harleyf, 2026-12-09](https://x.com/harleyf/status/2130641133063840215) – Shopify president praises finding thousands of long-standing errors in Canadian federal law with Lean.
- Post: [@allanmacgregor, 2026-12-09](https://x.com/allanmacgregor/status/2130658088692719757) – Reply: the idea may be legitimate but the repository is unvalidated AI output built in a day (23 commits).
- Post: [@RichardsonDx, 2026-12-08](https://x.com/RichardsonDx/status/2130387056509726827) – Author: purely structural for now (sections and pointers); meaning to come later, starting with the Criminal Code and income tax.
- Post: [@RichardsonDx, 2026-12-17](https://x.com/RichardsonDx/status/2133602115507691611) – Semantica Diff: browser playground to test rules, find counterexamples and prove properties in Lean; bring your own rules.
- Post: [@RichardsonDx, 2026-12-11](https://x.com/RichardsonDx/status/2131373686099963942) – Build Canada announced as a supporter of the project.
- Post: [@RichardsonDx, 2026-12-18](https://x.com/RichardsonDx/status/2134020282432037351) – Announces expansion to 7 provinces and 6 cities, framed as checking building plans against local law; sponsored by Build Canada.
- Post: [@JayCooperBell, 2026-12-23](https://x.com/JayCooperBell/status/2135882347207889364) – A volunteer offers model tokens to check a municipality and links a pull request that registers rule tasks for Kamloops, British Columbia.
- First seen 2026-12-09, last checked 2026-12-29.

<a id="ontario"></a>
### Lean Ontario Law

- **Who:** Richardson Dackam (@RichardsonDx)
- **Jurisdiction / domain:** Canada – Ontario – Consolidated Ontario statutes and regulations, EN/FR
- **Corpus:** Ontario e-Laws consolidated statutes and regulations, EN/FR. Size: 137,426 sections; 779,210 subdivisions; 211,224 references. Official source: yes (consolidations).
- **Repository:** https://github.com/richardsondx/lean-ontario-law – licence MIT, created 2026-12-09, last commit 2026-12-23, 83 commits, 18 stars
- **Replication:** Lean leanprover/lean4:v4.23.0; Mathlib: no. Build: REPRODUCE.md; each file checks with about 6 GB of memory. Status: CI 'lean': success. Verdict: reproducible.
- **Corpus and faults (as reported):** 137,426 sections; 211,224 references checked; 26,293 faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README, fix run of 2026-12-09 (commit 560dff1). Proved = 8,756 internal + 16,405 external unresolved + 1,132 definition references; README: mostly extraction artefacts. A 200-row sample of the internal list read by the project puts genuine dangling references at about 2% (roughly 175 rows): an estimate, not a confirmed count.
- **Techniques:** ref-resolve (193,502 extracted references checked; unresolved ones proved as faults); in-force (references to repealed Acts and not-yet-in-force blocks flagged); numbering (duplicate section designations listed per instrument); multilingual (English and French structure and references compared; divergences listed); proved-vs-read (Lean-proved fault lists kept apart from hand-judged extraction precision)
- **Approach (A, L1):** Same design as canada-federal. Same author on this map: Lean Canadian Law; Lean Alberta Law; Lean British Columbia Law; lean-saskatchewan-law; lean-manitoba-law.
- Post: [@RichardsonDx, 2026-12-09](https://x.com/RichardsonDx/status/2130705469819777323) – 136,170 sections; 778,742 subdivisions; 193,502 cross-references checked; agent found 12,178 internal references pointing nowhere.
- Post: [@TechFollowrazzi, 2026-12-09](https://x.com/TechFollowrazzi/status/2130735702245847114) – Notes that @tobi (Shopify CEO) followed the author.
- First seen 2026-12-09, last checked 2026-12-23.

<a id="quebec"></a>
### lean-qc-law: Quebec law in force (French text as basis)

- **Who:** Andrew Koumoudjian (@andrewkoum)
- **Jurisdiction / domain:** Canada – Quebec – Quebec law in force; French version prevails, English compared
- **Corpus:** Quebec legislation in force (LégisQuébec), French as reference text. Size: ~210k articles; 357,192 in-force subdivisions; 77,601 typed quantities lifted. Official source: yes.
- **Repository:** https://github.com/andrewkoumoudjian/lean-qc-law – licence none (no LICENSE file: not reusable without permission), created 2026-12-08, last commit 2026-12-09, 14 commits, 12 stars
- **Replication:** Lean leanprover/lean4:v4.35.0; Mathlib: no. Build: docs/PLAN.md; 12,275 .lean files. Status: no CI. Verdict: unclear; large.
- **Corpus and faults (as reported):** 210,421 articles (117,372 statutes + 93,049 regulations); 181,034 references checked; 645 faults proved in Lean; n/a confirmed genuine; 519 found by reading. Basis: README and REPORT headline figures. Found by reading = 460 L1 (two blind readings) + 59 L2; a further 1,706 L1 come from the official record, in neither field.
- **Techniques:** ref-resolve (Kernel-proved L1 errors cover cross-reference faults, bills linted); in-force (Repealed and never-in-force references and spent deadlines flagged); multilingual (French text basis; English version compared, 1,752 bilingual discrepancies); three-valued (Rule kernel has first-class unknown abstention); proved-vs-read (Separates kernel-proved, official-record and blind-read errors)
- **Approach (A, L1 proved (645 kernel-proved errors), L2 by reading):** Modelled on lexifina/lean-us-law. Uses Bommarito's levels in its own report: 2,811 'L1' errors (645 kernel-proved, 1,706 from the official record, 460 confirmed by two blind readings) and 59 'L2' boundary/comparator faults over 77,601 typed quantities. Bill lint of six bills. Contains 23 .catala_en files, i.e. mixes in Catala for some rules.
- Post: [@andrewkoum, 2026-12-08](https://x.com/andrewkoum/status/2130377261173834164) – ~210k articles, ~180k citations; 2,811 errors incl. 634 reference faults and 367 temporal faults.
- Post: [@andrewkoum, 2026-12-08](https://x.com/andrewkoum/status/2130403768420217098) – Repo link.
- Post: [@ianoscarvasquez, 2026-12-11](https://x.com/ianoscarvasquez/status/2131464877390929954) – A Catala R&D tax-credit calculator for Quebec businesses, checked against the Lean Quebec model (intenseandnoble/qc-credits).
- First seen 2026-12-09, last checked 2026-12-12.

<a id="montreal"></a>
### Reading Montréal's bylaws (lean-montreal-law)

- **Who:** Hristo Vassilev (@hristo_vassilev)
- **Jurisdiction / domain:** Canada – Montréal (municipal) – Municipal bylaw catalogue; traffic, idling, housing subsidies
- **Corpus:** City of Montréal bylaw catalogue export of 7 Dec 2026. Size: ~30,000 catalogue entries; Lean for selected provisions in nine subjects. Official source: yes (city open data).
- **Repository:** https://github.com/hristovassilev/lean-montreal-law – licence MIT, created 2026-12-08, last commit 2026-12-09, 54 commits, 7 stars
- **Replication:** Lean leanprover/lean4:v4.33.1; Mathlib: no. Build: lake build; tools/CheckAxioms.lean; tools/check_public_axioms.py. Status: CI 'Verify': success. Verdict: reproducible, small.
- **Corpus and faults (as reported):** 29,962 catalogue records; n/a references checked; n/a faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README, catalogue export of 7 Dec 2026. Python checks 35,122 links between catalogue records: 130 point to IDs missing from the export and 315 to records with a later adoption date. These are catalogue links, not cross-references in the bylaw texts, and are not proved in Lean. Lean covers selected provisions only.
- **Techniques:** ref-resolve (Kernel inventories of article references in housing, traffic, water bylaws); procedure (Council voting model: two-thirds of members versus votes cast); open-texture (Watering model compares alternative readings of an article); conflicts (Proves no fine amount satisfies both overlapping penalty clauses)
- **Approach (A, L1 (Python) + L3 for selected rules):** Python checks every record and link; Lean encodes selected provisions (e.g., two fine ranges for the same motorcycle offence). Honest scope statement: no case found where obeying one binding rule forces breaking another. Has a 'what Lean proves' note.
- **Copied by:** us-madison-law
- Post: [@hristo_vassilev, 2026-12-08](https://x.com/hristo_vassilev/status/2130389291452776791) – ~30k records in the city's bylaw catalogue; minor contradictions; will email representatives.
- First seen 2026-12-09, last checked 2026-12-12.

<a id="macau"></a>
### Lean Macau Law (Chinese/Portuguese)

- **Who:** Weiwen Yin (@weiwenyin)
- **Jurisdiction / domain:** China, Macao Special Administrative Region – Post-1976 local enactments, 16 codes, Basic Law; bilingual comparison
- **Corpus:** Census of 3,481 local instruments (441 laws, 917 administrative regulations, 340 pre-handover laws, 1,783 decree-laws), Basic Law, 16 codes; 2,653 in both languages, 828 Portuguese only; some OCR. Size: 130,462 articles; 73,556 cross-references. Official source: yes (with OCR for some).
- **Repository:** https://github.com/Witmanyin/lean-macau-law – licence MIT, created 2026-12-09, last commit 2026-12-09, 5 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.12.0; Mathlib: no. Build: REPRODUCE.md (Python 3.11 + pinned Lean). Status: CI 'Lean 4 Kernel Verification': success. Verdict: reproducible.
- **Corpus and faults (as reported):** 130,462 articles; 73,556 references checked; 210 faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README and results/counts.json. Proved = 210 bilingual cross-reference mismatch locations; counts.json also lists 1,707 dangling internal refs.
- **Techniques:** ref-resolve (cross-reference checks over 3,481 instruments); numbering (article numbering compared across language versions); multilingual (Chinese and Portuguese records compared; 210 differing reference locations); open-texture (literal readings of subsidy article modelled; outcome depends on language)
- **Approach (A, L1 + a few L3 case models):** Reference and numbering checks across both language versions, then Lean case models for specific legal readings (e.g., a recycling subsidy).
- Post: [@weiwenyin, 2026-12-09](https://x.com/weiwenyin/status/2130530147568890308) – 3,481 enactments; 129,913 articles; 73,490 cross-references; 30,043 kernel theorems, 0 sorry.
- Post: [@weiwenyin, 2026-12-09](https://x.com/weiwenyin/status/2130530374791139352) – 'Inspired by lean-canadian-law'.
- First seen 2026-12-09, last checked 2026-12-10.

<a id="brazil-seferu"></a>
### Seferu: Brazilian law cites articles that do not exist

- **Who:** Seferu (@SeferuLabs, now @SeferuTrust)
- **Jurisdiction / domain:** Brazil – Cross-references in Brazilian legislation
- **Corpus:** unknown. Size: unknown. Official source: unknown.
- **Repository:** none found
- **Replication:** Lean unknown; Mathlib: unknown. Build: no public repo found; the site is back online, but the project page now redirects to a general research index without it (29 Dec 2026). Status: n/a. Verdict: not replicable.
- **Techniques:** ref-resolve (Dangling-reference audit (summary only, no repo))
- **Approach (A, L1 (probably)):** Dangling-reference audit; details to read.
- **To do:** The page on Brazilian law in Lean is gone from the site (29 Dec 2026); look for a repository or a new address.
- Source: [A lei brasileira cita artigos que não existem (research page; site offline on 23 Dec 2026, not read)](https://seferu.com/research/brazilian-law-in-lean/)
- Post: [@SeferuLabs, 2026-12-08](https://x.com/SeferuLabs/status/2130409029428293673) – Links to research write-up on seferu.com.
- First seen 2026-12-09, last checked 2026-12-29.

<a id="japan-jp-law-lean"></a>
### jp-law-lean: reference checks over nearly all Japanese statutes

- **Who:** eightman999 (GitHub)
- **Jurisdiction / domain:** Japan – Laws, cabinet orders, ministerial ordinances from e-Gov
- **Corpus:** e-Gov law API v2 JSON. Size: 9,582 instruments (almost all in force); 1,202,757 references settled in Lean. Official source: yes.
- **Repository:** https://github.com/eightman999/jp-law-lean – licence Apache-2.0, created 2026-12-08, last commit 2026-12-10, 23 commits, 19 stars
- **Replication:** Lean v4.33.1 per README (no lean-toolchain at root); Mathlib: no. Build: Python generator (src/jp_law_lean); elan run leanprover/lean4:v4.33.1 lean <file>. Status: no CI; author reports all files compiled. Verdict: reproducible with effort.
- **Corpus and faults (as reported):** 9,582 instruments; 1,202,757 references checked; 63,524 faults proved in Lean; 231 confirmed genuine; n/a found by reading. Basis: README, run of 2026-12-10. 63,524 dangling references are extraction candidates; 231 confirmed real by two AI readings. Proof uses native_decide.
- **Techniques:** ref-resolve (Generated Lean Bool checker via native_decide for article, paragraph, item references)
- **Approach (A, L1):** Python extracts explicit, range and relative references (前条, 同項...) and generates Lean files whose Bool checker is evaluated by native_decide (so the trusted base includes the compiler).
- Post: [@eightma19109156, 2026-12-09](https://x.com/eightma19109156/status/2130767386953310476) – Work log: all 9,582 laws compiled and kernel-checked; 1,198-case audit with zero wrong calls.
- Post: [@eightman999, 2026-12-10](https://x.com/eightman999/status/2130881032375451675) – Links the repo: e-Gov statutes, reference extraction, Lean.
- First seen 2026-12-09, last checked 2026-12-10.

<a id="japan-law-jp-lean"></a>
### law-jp-lean: Japanese statutes, reading faults and normative conflicts

- **Who:** JUCK-Kurohasu (GitHub)
- **Jurisdiction / domain:** Japan – 52 statutes incl. tax and civil law
- **Corpus:** e-Gov law API v2, snapshot 2026-12-09 (8 laws added 2026-12-10), version IDs per law. Size: 52 laws; 12,728 main articles; 14,057 supplementary; 152,159 cross-references. Official source: yes.
- **Repository:** https://github.com/JUCK-Kurohasu/law-jp-lean – licence MIT, created 2026-12-09, last commit 2026-12-10, 16 commits, 4 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build, about 12 minutes on 4 cores. Status: CI 'build': success. Verdict: reproducible.
- **Corpus and faults (as reported):** 26,785 articles; 152,159 references checked; 17 faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-12 (commit f59f54f), snapshot 2026-12-09 plus 8 laws of 2026-12-10. Units = 12,728 main + 14,057 supplementary articles. Proved = 12 deemed-reading mismatches + 3 hand-modelled norm contradictions + 2 missing refs (the README's fourth 'contradiction' is the same pair of missing refs in the Code of Criminal Procedure, counted once). The README also records one claim from a source document that did not reproduce; 21,475 raw parser flags (including false positives) are not counted as faults.
- **Techniques:** ref-resolve (deemed-reading quoted phrases proved absent from cited article); versions (Proves mismatches in deemed-reading (yomikae) substitution clauses)
- **Approach (A, L1):** 'Same idea as lexifina (data generated, kernel hand-written)'; proves mismatches in deemed-reading clauses (読み替え) with native_decide.
- First seen 2026-12-09, last checked 2026-12-12.

<a id="japan-anno"></a>
### Takahiro Anno: Japanese statutes in Lean (experiment)

- **Who:** Takahiro Anno (@takahiroanno), member of the Japanese Diet (Team Mirai)
- **Jurisdiction / domain:** Japan – Current Japanese statutes
- **Corpus:** e-Gov law data, laws in force on 8 Dec 2026. Size: 8,999 laws. Official source: yes.
- **Repository:** https://github.com/team-mirai/jp-law-lean – licence AGPL-3.0, created 2026-12-08, last commit 2026-12-10, 83 commits, 3 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build (48 reference modules in about 3 minutes, 29 evidence modules in 1 to 1.5 minutes, on the author's 16-core 48 GB machine); REPORT.md, docs/LEAN4.md, docs/full/RUNBOOK.md. Status: only CodeQL in Actions; no Lean CI. Verdict: replicable in principle; large (about 105 MB of Lean); axioms of all 45,051 theorems audited, none from native_decide.
- **Corpus and faults (as reported):** 8,999 laws in force; 557,667 references checked; 609 faults proved in Lean; n/a confirmed genuine; 3,414 found by reading. Basis: README of 2026-12-12 (commit 6ccc542, pushed 2026-12-10); docs/FULL.md, docs/LEAN4.md. 4,239 confirmed inconsistencies in 1,665 laws (3,414 errors in current text, 825 left in spent provisions); 3,197 after removing suspected e-Gov update lags; sampled precision 97.9% on 246 checks. By how they were found: 609 proved by Lean (target absent or deleted), 216 found by mechanical checks, 3,414 found by reading; the README says all judgments are by LLMs, not legal opinions. 557,667 references were proved to exist. Six outside issues are open (23 Dec 2026): one reports seven confirmed findings already corrected by enacted amendments not yet in force, others question single findings or evidence positions. No commit since 10 Dec.
- **Techniques:** ref-resolve (557,667 reference-existence proofs as kernel-checked theorems (decide +kernel)); llm-extraction (several models judge failed references and wording); proved-vs-read (each fault labelled proved, mechanical or reading; spot-check of 246 verdicts reports precision); source-fidelity (quotes of all confirmed faults found verbatim in the source text)
- **Approach (A, L1 + LLM reading):** Team Mirai repo: references extracted into Lean values and checked to exist; failed references and wording candidates judged by several LLMs, and the README says all judgments are by LLMs. Since phase 4, all 557,667 reference-existence proofs are kernel-checked theorems (decide +kernel, no native_decide), and each of the 4,239 confirmed inconsistencies carries a Lean evidence value; for 779 of them Lean checks a mechanical fact against the source text and tree, for the rest it checks that the quoted place and words match the source (not a proof of the error).
- **To do:** Check whether the open outside issues change the confirmed count.
- Source: [Earlier (Sept 2026) LLM-only refactoring of 2,100 laws / 96,780 articles (no Lean)](https://github.com/takahiroanno/ai-law-refactoring)
- Source: [Showcase pull requests on a fork (16 Dec 2026): resolver changes that keep the Lean check green (critique of the trusted Python step)](https://github.com/pandaman64/jp-law-lean/pull/1)
- Source: [Article of 18 Dec 2026 (Japanese): AI review of outdated rules; repeats that the Lean work covers references, not meaning, and doubts that Lean adds much over the model's reading](https://note.com/takahiroanno/n/n0da28954c536)
- Source: [Outside check against e-Gov: seven confirmed findings are already corrected by enacted amendments not yet in force (10 Dec 2026)](https://github.com/team-mirai/jp-law-lean/issues/9)
- Source: [Outside note: a provision the Supreme Court held unconstitutional in 2023 is still printed, which a text-only check cannot see (10 Dec 2026)](https://github.com/team-mirai/jp-law-lean/issues/10)
- Post: [@takahiroanno, 2026-12-09](https://x.com/takahiroanno/status/2130527865645195349) – Tried the US experiment on Japanese law; preliminary errors found.
- Post: [@__pandaman64__, 2026-12-17](https://x.com/__pandaman64__/status/2133557281778495598) – Showcase pull request on a fork: five lines in the Python resolver redirect every broken reference to one consumer-law provision, and the Lean check still passes with zero failures.
- Post: [@__pandaman64__, 2026-12-17](https://x.com/__pandaman64__/status/2133557342637793756) – Second showcase: shifting every cited article number makes Lean prove that all references fail. Point made: Lean only checks what the trusted Python step hands it.
- First seen 2026-12-09, last checked 2026-12-23.

<a id="poland-sobczak"></a>
### Michal Sobczak: complete Polish law (1,176 acts) in Lean

- **Who:** Michal Sobczak (@MichalXSobczak)
- **Jurisdiction / domain:** Poland – Polish statutes (1,176 acts)
- **Corpus:** ISAP / ELI API of the Sejm, state of 2026-11-05; the README says it is not an official source. Size: 1,176 acts plus the Constitution; ~577k units; ~394k references; 585 dead references. Official source: yes (ISAP), as copied.
- **Repository:** https://github.com/michalasobczak/nomystria-polskie-prawo-lean – licence MIT, created 2026-12-08, last commit 2026-12-23, 1535 commits, 22 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build in lean/ (README: checks 393,659 references at once). Status: Workflow 'Lean' (lean.yml) runs on push to main and pull_request when lean/ changes (plus weekly), lean-action lake build in lean/; latest run 2026-12-13 success. Verdict: large (2,283 .lean files, ~80 MB); generated from Markdown by a script.
- **Corpus and faults (as reported):** 576,885 units; 393,659 references checked; 585 faults proved in Lean; 515 confirmed genuine; n/a found by reading. Basis: README of 2026-12-23. 585 dead-reference targets flagged by Lean; a second AI (GPT) confirmed 515 of them in 204 statutes. The README says these are not 515 proven legislative defects; Lean checks structure only. Separately, AI analysis of the acts (no lawyer review) gives 2,990 assessed problems, of which a cross-check by a second model confirmed 2,876. A final AI control of all 986 acts with problems rates 1,474 as worth considering, 1,381 as minor, 59 as needing sources outside the corpus and 76 as rejected.
- **Techniques:** ref-resolve (each cross-reference becomes theorem; 585 dead references listed); in-force (acts carry status; references to repealed targets reported); proved-vs-read (AI findings flagged unreviewed, kept apart from Lean results); llm-extraction (Claude analyses acts with quote checking against source)
- **Approach (A, L1):** Constitution and 1,176 acts as Markdown (ISAP, state of 2026-11-05) and as generated Lean constants with status; each cross-reference becomes a theorem about its target, and 585 dead references in 232 acts are listed. A separate AI analysis (Claude), run act by act about every minute with quote checking, looks for process gaps; a second model (Gemini) checks its findings blind. The README says Lean checks structure only, not the content of provisions. Lean files are generated, not hand-written.
- **To do:** Counts are the author's; not re-run. AI-analysis totals change hourly.
- Post: [@MichalXSobczak, 2026-12-09](https://x.com/MichalXSobczak/status/2130549477786198461) – Reply to the Maaz critique: 'only a mere structurizing, not actually formalizing'; earlier static Python gave the same results; 585 invalid links.
- Post: [@MichalXSobczak, 2026-12-08](https://x.com/MichalXSobczak/status/2130436744281551010) – Launch thread: 1,176 Acts, 576,885 provisions, 393,659 references, 585 dangling.
- Post: [@MichalXSobczak, 2026-12-09](https://x.com/MichalXSobczak/status/2130668972030779414) – Publishes the analysis prompt; LLM deep reading gives on average 3.4 potential defects per Act.
- Post: [@MichalXSobczak, 2026-12-09](https://x.com/MichalXSobczak/status/2130772388245561745) – Same result with an intermediate-representation method; Lean was faster.
- Post: [@MichalXSobczak, 2026-12-12](https://x.com/MichalXSobczak/status/2131778637401596084) – Author on quality: Lean was used for structure only, findings were then double-checked one by one, and work now goes into the language of the acts; asks how such verifications should be measured (peer review, cross-checks).
- Post: [@MichalXSobczak, 2026-12-15](https://x.com/MichalXSobczak/status/2132895262951526789) – In Polish: 1,870 potential defects found in 694 acts checked so far.
- Post: [@MichalXSobczak, 2026-12-16](https://x.com/MichalXSobczak/status/2133183037236040033) – Answer to a critic: Lean is used only for the structural part; the deeper analysis is done by an LLM with a cross-check; a language map for classifying regulations is in progress.
- Post: [@MichalXSobczak, 2026-12-16](https://x.com/MichalXSobczak/status/2133271466959376832) – Reply pointing to the Polish repo: over 2,000 potential issues.
- Post: [@MichalXSobczak, 2026-12-20](https://x.com/MichalXSobczak/status/2134770725374271575) – Close to 1,000 acts analysed; over 2,500 potential faults and over 500 dead references so far; considers sending them as one petition.
- Post: [@MichalXSobczak, 2026-12-20](https://x.com/MichalXSobczak/status/2134773270285340989) – Reply explaining the split: Lean checks structure (cited provision exists and is in force, unit numbers do not repeat) across the whole set; the deeper analysis is a separate AI reading.
- Post: [@MichalXSobczak, 2026-12-22](https://x.com/MichalXSobczak/status/2135264717723607362) – Progress (in Polish): more than 500 faulty cross-references in statutes and almost 3,000 problems confirmed by a second round of analysis; notes the objection that case law already resolves them.
- Post: [@MichalXSobczak, 2026-12-22](https://x.com/MichalXSobczak/status/2135308684750123348) – Reply to Meng Wong: the aim is to improve quality checks of new regulation, since formal drafting requirements are not precise enough.
- First seen 2026-12-09, last checked 2026-12-23.

<a id="hungary"></a>
### lean-hu-law: Hungarian Acts as Lean data

- **Who:** tomzorz (GitHub)
- **Jurisdiction / domain:** Hungary – All Acts (törvények) in the Nemzeti Jogszabálytár
- **Corpus:** njt.hu consolidated texts served on 2026-12-08. Size: 5,470 Acts (2,339 repealed); 907,510 top-level units; 487,233 subdivisions. Official source: yes (consolidated).
- **Repository:** https://github.com/tomzorz/lean-hu-law – licence CC0-1.0, created 2026-12-09, last commit 2026-12-15, 5 commits, 6 stars
- **Replication:** Lean leanprover/lean4:v4.35.0; Mathlib: no. Build: Git LFS needed for results; see README. Status: no CI. Verdict: large (10,335 .lean files, ~145 MB).
- **Corpus and faults (as reported):** 907,510 top-level units (§, cikk, annexes, headings) in 5,470 Acts; 318,663 references checked; 103,794 faults proved in Lean; n/a confirmed genuine; 415 found by reading. Basis: README, corpus fetched 2026-12-08 (README re-read 2026-12-16, commit ae56186 of 2026-12-15). References checked = 215,653 proved + 103,010 reference faults; Found by reading = 191 + 224 confirmed readings; 102,330 proved faults screened as likely not slips.
- **Techniques:** ref-resolve (Kernel proves references name provisions that exist); in-force (References checked to name provisions in force); proved-vs-read (Proved faults separated from model and blind reading layers); llm-extraction (Language-model reads of twelve Acts, checked by programs)
- **Approach (A, L1 + LLM reading layers):** Modelled on lexifina/lean-us-law 'without its Gödel part'; LLM read layers for logic and wording faults in twelve core Acts.
- First seen 2026-12-09, last checked 2026-12-16.

<a id="unfccc-decisions"></a>
### David Dao: 953 UNFCCC decisions (COP/CMP/CMA) in Lean

- **Who:** David Dao (@dwddao)
- **Jurisdiction / domain:** International (UN climate regime) – All adopted COP, CMP and CMA decisions since 1995
- **Corpus:** UNFCCC decisions converted to XML. Size: 953 decisions. Official source: UNFCCC decision texts (presumably).
- **Repository:** none found
- **Replication:** Lean unknown; Mathlib: unknown. Build: no public repo found (author's GitHub account, the GainForest organisation and code search checked 23 Dec 2026). Status: n/a. Verdict: not replicable yet.
- **Corpus and faults (as reported):** 953 decisions; n/a references checked; n/a faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: input notes only (no repo).
- **Approach (A, L1):** Reference layer over decisions of treaty bodies (COP/CMP/CMA).
- **To do:** Still no repository on 23 Dec 2026 and no later post on it; keep watching.
- Post: [@dwddao, 2026-12-09](https://x.com/dwddao/status/2130652289471758531) – After COP31 (Türkiye): 953 decisions converted to XML, Lean found 12 slips and wrong references.
- First seen 2026-12-09, last checked 2026-12-23.

<a id="georgia-lint"></a>
### lean-ge-law: Georgian Law Lint, reference and numbering faults in all laws in force

- **Who:** arazorda (GitHub)
- **Jurisdiction / domain:** Georgia – All 507 laws, codes and organic laws in force (tax, criminal and others), with historical versions and draft bills
- **Corpus:** Consolidated texts from Matsne (the official legislative herald), taken via Lexifina's public copy; bills from the Parliament API. Size: 507 acts in force; 8,003 historical snapshots; 22,136 intra-act references; 7,086 cross-law references; 6 .lean files. Official source: yes (Matsne, via a copy).
- **Repository:** https://github.com/arazorda/lean-ge-law – licence None, created 2026-12-08, last commit 2026-12-09, 67 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.34.1; Mathlib: no. Build: TypeScript tool (bun) plus Lean project in lean/; layout follows Lexifina's Kernel/Fault.lean. Status: Repository returns HTTP 404 since 10 Dec 2026. On 9 Dec the CI 'check' run passed (several earlier runs the same day failed). Verdict: repository no longer public (404 since 10 Dec 2026); as read on 9 Dec: small Lean part (6 files, ~46 KB); most of the repo is TypeScript; no licence file.
- **Corpus and faults (as reported):** 507 acts; 22,136 references checked; 337 faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README, Dec 2026. Proved = 229 reference faults + 77 duplicate labels + 31 numbering gaps; README also cites 26,562 sound refs.
- **Techniques:** ref-resolve (Kernel proves each dangling reference fault on parsed article trees); in-force (References to missing, deleted or not-yet-in-force targets flagged); numbering (77 duplicate labels and 31 numbering gaps proved); versions (Bill linting applies amendment instructions and reruns checks before and after); proved-vs-read (Lean-proved structural faults kept apart from AI-read logic suspects)
- **Approach (A, L1):** Lexifina-style kernel (fault evidence checked with decide +kernel on parsed article trees) for dangling, inactive and not-yet-in-force references, duplicate labels and numbering gaps. Around it a TypeScript tool adds cross-law checks, Constitutional Court follow-up, bill linting with amendment replay and AI reading for logic faults; those parts are not proved in Lean.
- **To do:** Repo arazorda/lean-ge-law returned 404 on 12 Dec 2026 (deleted, private or moved).
- First seen 2026-12-09, last checked 2026-12-13.

<a id="municipal-london-ont"></a>
### lean-london-ont-law: London (Ontario) penalty by-law citations checked

- **Who:** oldsnakenewtrik (GitHub)
- **Jurisdiction / domain:** London, Ontario, Canada (municipal) – AMPS penalty by-law A-54 schedules against 31 by-laws; sign, idling, yard and lot, ventilation, stale by-law references
- **Corpus:** Posted office consolidations of London's by-laws. Size: 1,050 provision citations checked; 8 .lean files (~76 KB). Official source: partly (posted consolidations).
- **Repository:** https://github.com/oldsnakenewtrik/lean-london-ont-law – licence MIT, created 2026-12-09, last commit 2026-12-09, 4 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.33.1; Mathlib: no. Build: lake build; Python checks in tools/. Status: CI 'Verify': latest runs success. Verdict: reproducible; small; third release after audits.
- **Corpus and faults (as reported):** 1,050 provision citations; 1,050 references checked; 28 faults proved in Lean; n/a confirmed genuine; 43 found by reading. Basis: README. Found by reading = 34 wrong-paragraph citations + 9 wording mismatches, read by hand; 4 weaker cases excluded.
- **Techniques:** ref-resolve (penalty citations checked against printed sections); in-force (citations of repealed by-laws found); proved-vs-read (wrong-paragraph citations read by hand or AI, not Lean)
- **Approach (A, L1):** Mostly structural: do penalty citations resolve to printed sections, are by-law numbers repealed. Findings: 28 citations miss the text, at least 34 more cite the wrong paragraph (read by hand or AI, not by Lean), nine wording mismatches. A few small rule models (idling, yard and lot) exist.
- **To do:** Counts are the author's.
- First seen 2026-12-09, last checked 2026-12-27.

<a id="germany-federal"></a>
### lean-german-law: German federal law, cross-references checked by the kernel

- **Who:** 0hEve (GitHub; copyright line names Kevin G)
- **Jurisdiction / domain:** Germany (federal) – All consolidated federal laws and regulations: sections, Artikel, Anlagen, their Absätze, Nummern and Buchstaben, and the citations between them
- **Corpus:** gesetze-im-internet.de, fetched 9 Dec 2026; citations found by a text parser because the German XML does not tag references. Size: 6,153 instruments; 109,342 units; 688,155 citations found; 452,289 references checked by the kernel; 96 check shards with 24,033 theorems; 185 .lean files. Official source: yes (gesetze-im-internet.de).
- **Repository:** https://github.com/0hEve/lean-german-law – licence MIT, created 2026-12-09, last commit 2026-12-10, 82 commits, 2 stars
- **Replication:** Lean leanprover/lean4:v4.23.0; Mathlib: no. Build: tools/build-all.sh runs the check shards one by one with lake env lean (about 2.5 min on 18 cores per README); REPRODUCE.md. Status: no CI. Verdict: large (185 .lean files, ~70 MB); soundness lemma in DeLaw/Sound.lean, no sorry stated.
- **Corpus and faults (as reported):** 109,342 units (§§, Artikel, Anlagen, Anhänge, Eingangsformeln) in 6,153 instruments; 452,289 references checked; 4,431 faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-12 (commit 0bdc8a4); data fetched 2026-12-09. Proved on the parsed law: 495 missing section, 1,407 missing paragraph or item, 2,521 repealed target, 8 duplicate designations. A fresh independent sample judged 68% (13 of 19) and 63% (12 of 19) of the first two lists to be real loose ends (95% intervals 46-85% and 41-81%); the repealed list was not resampled. Hand-read verdicts cover samples only.
- **Techniques:** ref-resolve (Kernel proves parsed references point at missing targets); in-force (Kernel proves references to repealed provisions); numbering (Duplicate designations in one law proved); proved-vs-read (Proved faults separated from hand-read sample precision)
- **Approach (A, L1):** Lexifina-style structural layer. The kernel proves that parsed references point to a missing or repealed provision. The README separates what is proved about the parsed law from hand-read samples (in a fresh sample 63-68 percent of two fault lists are real loose ends) and logs corrections to earlier numbers in CORRECTIONS.md.
- **To do:** Licence file is MIT although GitHub detection says NOASSERTION; no CI.
- Post: [@kevin47959, 2026-12-09](https://x.com/kevin47959/status/2130811305942728852) – Points to the repo.
- First seen 2026-12-09, last checked 2026-12-12.

<a id="norway"></a>
### lean-norway-law: Norwegian laws and regulations checked with a Lean kernel

- **Who:** olebird (GitHub)
- **Jurisdiction / domain:** Norway – Laws and central regulations in force: broken references, invalid legal basis (hjemmel), numbering faults, outdated bodies
- **Corpus:** Lovdata open data (NLOD 2.0), fetched 8 Dec 2026; kernel forked from a Lexifina repository; a free model reads the medium-confidence issues and writes the rules. Size: 5,933 documents with 95,788 paragrafs; 13,066 issues listed (2 high, 520 medium, 12,544 low); 279,626 AI-extracted rules from 88,091 paragrafs in force, not in Lean yet; 27 .lean files committed. Official source: yes (Lovdata).
- **Repository:** https://github.com/olebird/lean-norway-law – licence CC0-1.0, created 2026-12-08, last commit 2026-12-28, 67 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.35.0; Mathlib: no. Build: lake build for kernel and fixtures; corpus build needs the fetch, parse and gen_lean tools in README. Status: GitHub Actions on the default branch: CI=success (2026-12-12). Verdict: CI green; small in the repository (27 .lean files); the full corpus must be regenerated locally.
- **Corpus and faults (as reported):** 95,788 paragrafs (5,933 documents); 188,016 references checked; 5,200 faults proved in Lean; 36 confirmed genuine; 194 found by reading. Basis: README of 2026-12-16 (commit 64b1f1a; README figures as of 2026-12-12) and REPORT.md. References checked = 181,775 that resolve + 6,241 that miss (the README gives the two figures, not a total). Proved = 5,200 of the 13,066 issues; the other 7,866 are only recorded. Found by reading = 194 of the 520 medium issues, confirmed by a free model's two readings, unreviewed by people. 36 issues sent to Lovdata on 8 Dec 2026 were confirmed by Lovdata as real reference errors; Lovdata said references to repealed provisions and old hjemmel need no fix, so those are rated low. The README says no person has checked these figures; Claude agents found about a third of medium issues real in a sample (17 of 52).
- **Techniques:** ref-resolve (Kernel checks resolved references and broken ones); in-force (Outdated bodies and invalid legal-basis references flagged); numbering (Numbering faults listed among mechanical issues); proved-vs-read (Mechanical findings separated from AI reading with precision note)
- **Approach (A, L1):** Same structural-reference design as the Lexifina template, with Norwegian parsing and an extra check on legal-basis (hjemmel) references. The repository holds the kernel, fixtures and result files; the large generated Lean is built on demand. Mechanical findings are separated from an AI reading, with a precision note. Since 12 Dec an AI-extracted list of 279,626 rules (duty, prohibition, permission and so on) is published, AI-checked on samples and not yet in Lean. Lovdata's reply to 36 reported issues led to downgrading hjemmel and repealed-provision issues to low.
- **To do:** Licence: code CC0, but Lovdata data under NLOD 2.0 and not covered by LICENSE.
- First seen 2026-12-09, last checked 2026-12-29.

<a id="switzerland-federal"></a>
### lean-ch-law: Swiss federal law with trilingual parity proofs

- **Who:** swissspidy (GitHub)
- **Jurisdiction / domain:** Switzerland (federal) – 2,129 active federal enactments in DE/FR/IT: references, trilingual structure parity, delegation (ingress) checks, scheduled-consolidation linter
- **Corpus:** Fedlex Akoma Ntoso XML, snapshot 2026-12-11, plus the 223 scheduled consolidations. Size: 2,129 of 2,130 active acts; 6,387 live and 667 scheduled XML files; 52,035 resolved citations; 507 kernel-checked structural findings among 945 in all. Official source: yes (Fedlex).
- **Repository:** https://github.com/swissspidy/lean-ch-law – licence Apache-2.0, created 2026-12-08, last commit 2026-12-14, 73 commits, 5 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build (README: 344 jobs, no sorry, no native_decide, standard axioms only). Status: CI: success (recent runs). Verdict: medium-large (172 .lean files); fault certificates include a mutation test suite.
- **Corpus and faults (as reported):** 2,129 active federal acts; 52,321 references checked; 512 faults proved in Lean; 391 confirmed genuine; n/a found by reading. Basis: README of 2026-12-14 (commit b6f24c5). 52,321 resolved citations proved sound; 512 kernel-checked structural findings out of 959; 391 confirmed (56 substantive), reviewed by AI assistants (Claude, Gemini), not a lawyer. Some kernel-checked findings were parser false positives.
- **Techniques:** ref-resolve (Ref.all_sound proves 52,035 cross-references point to existing articles); in-force (Inactive and not-yet-in-force targets modelled; refToInactive faults proved); multilingual (Three official language versions compared for structure and numbers); proved-vs-read (Evidence.check rejects heuristics; mismatches reported, not proved)
- **Approach (A, L1):** Lexifina-style reference and fault layer extended to three official languages, with certificates that Lean checks and a clear line between kernel-proved and merely extracted findings (structural parity of the three language versions is proved; 140 text comparisons between them are extracted and reported, not proved). Precision is measured on held-out samples. Showcase findings include number differences between language versions.
- Source: [Interactive Explorer](https://swissspidy.github.io/lean-ch-law/)
- Source: [Further Swiss repositories, not reviewed (three-language comparison)](https://github.com/apapez/swiss-law-lean)
- Source: [Outside recheck by VLRS (Checkable Law), trial run under no annex, not reviewed: the 304 reference faults, read in German (11 Dec 2026): 218 resolved at another date, 33 dangling, 53 undetermined](https://github.com/checkablelaw/vlrs/blob/main/runs/ch/REPORT.md)
- Post: [@_DBrugger, 2026-12-13](https://x.com/_DBrugger/status/2132191540671893913) – X article by a Swiss legal-tech lawyer: cites the Italian-version sentence and ceiling/floor errors and argues for language-version checks in drafting.
- Post: [@swissspidy, 2026-12-11](https://x.com/swissspidy/status/2131421525505143080) – Blog post: 2,000+ Swiss federal acts checked with Lean and AI, 365 confirmed errors, 51 substantive.
- First seen 2026-12-09, last checked 2026-12-17.

<a id="uk-social-security"></a>
### uk-law-as-lean: UK social security legislation, structure plus LLM rule extraction

- **Who:** alecgard (GitHub)
- **Jurisdiction / domain:** United Kingdom (England and Wales, Great Britain) – Social security: SSCBA 1992, SSAA 1992, Welfare Reform Act 2012, Universal Credit Regulations 2013
- **Corpus:** legislation.gov.uk XML and effects feeds for four instruments. Size: 13,811 provisions (12,594 in force, 856 repealed, 361 stubs); 5 .lean files, one of them 4.3 MB. Official source: yes (legislation.gov.uk).
- **Repository:** https://github.com/alecgard/uk-law-as-lean – licence none (no LICENSE file), created 2026-12-08, last commit 2026-12-08, 18 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build in lean/ (stage 2 of the Python pipeline regenerates the Lean files); needs Python, uv, and an LLM key for stage 3. Status: no Lean CI (only GitHub Pages deployment, success). Verdict: small file count but very large generated data files; theorems are decide checks on corpus tables.
- **Corpus and faults (as reported):** 13,811 provisions in four instruments; n/a references checked; n/a faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: out/stage2_report.md, 2026-12-08. README says earlier citation counts are superseded; stage 2 report lists 81 citation rows, 10 broken cases, not used.
- **Techniques:** ref-resolve (Kernel theorem that every citation resolves); proved-vs-read (Kernel-checked theorems separate from LLM-judge reviewed samples); llm-extraction (DeepSeek extracts rules with verified text offsets)
- **Approach (A, L1):** Python pipeline extracts provisions and citations, generates Lean data and kernel-checked theorems (corpus size, status tally, every citation resolves). A DeepSeek stage extracts structured rules with verified text offsets. Contradiction detection is only planned; an LLM judge reviews samples.
- **To do:** Stages 4 and 5 (impossible pairs) are marked planned; check later whether they appear. Add licence status if one is added.
- First seen 2026-12-09, last checked 2026-12-09.

<a id="brazil-br-law"></a>
### lean-br-law: Brazilian federal, state and municipal law with a live bill linter

- **Who:** bruno-lambreht (GitHub)
- **Jurisdiction / domain:** Brazil (Union, 26 states and the Federal District, 27 capitals) – Constitution and codes, 26 federal regulatory decrees, state constitutions, municipal organic laws; Chamber of Deputies bills (PlLint)
- **Corpus:** Consolidated texts of 208 norms; Senate catalogue of 8,251 norms; STF precedent. Size: 208 norms, 183,624 provisions (per README); 800 .lean files, 18 MB; 7,679 Hohfeldian norms in 194 modules. Official source: yes (official consolidated texts).
- **Repository:** https://github.com/bruno-lambreht/lean-br-law – licence CC0-1.0, created 2026-12-08, last commit 2026-12-09, 10 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build (targets BrLaw, PlLint, ClausulasPetreas); REPRODUCE.md; tools/audit.ps1 and mutation_test.py. Status: no Lean CI (only GitHub Pages deployment, success). Verdict: very large (800 .lean files); counts are the README's, not re-run.
- **Corpus and faults (as reported):** 183,624 provisions; n/a references checked; 3,394 faults proved in Lean; n/a confirmed genuine; 19 found by reading. Basis: README headline table. 18,700 references proved sound (total checked not stated); 4,462 faults verified in total, about 1,049 mechanical or court-based and not Lean-proved.
- **Techniques:** ref-resolve (fault certificates for references proved in Lean); deontic-types (extracted Hohfeldian norm layer with coverage checks); conflicts (conflicting figures, rules and definitions detected)
- **Approach (A, L1 (norm layer extracted, not outcome proofs)):** Lexifina-style structure and reference layer across four layers of the federation (federal laws, federal regulations, states and the Federal District, state capitals), with fault certificates (3,394 proved, per README), semantic checks in five Lexifina categories, an extracted Hohfeldian norm layer with coverage checks, and 13 theorems on the entrenched-clauses problem in the 1988 Constitution. A linter runs on bills before the Chamber.
- **To do:** Counts come from the README; not verified. Check how the 13 clausulas petreas theorems are built before relying on them.
- First seen 2026-12-09, last checked 2026-12-10.

<a id="canada-federal-lean-law"></a>
### Lean-Law: Canadian federal law, structural audit and legislative linting

- **Who:** Fink692 (GitHub)
- **Jurisdiction / domain:** Canada (federal, English and French) – Federal Acts, regulations and constitutional texts; bilingual reference and number discrepancies
- **Corpus:** Justice Canada laws-lois-xml, pinned revision 855cdfc, frozen 8 Dec 2026. Size: 5,877 instruments, 1.62 million bilingual structural records, 451,066 references (per README); 30 .lean files in the repo. Official source: yes (Justice Canada XML, Open Government Licence).
- **Repository:** https://github.com/Fink692/Lean-Law – licence none (README: no licence chosen yet), created 2026-12-09, last commit 2026-12-09, 17 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.19.0; Mathlib: no. Build: Python rebuild of the corpus from the pinned source; lake build in lean/; the 4,794 generated modules and the frozen database are not in the repo, only receipts. Status: no CI. Verdict: partial: generated modules and archives are held back by the author; only a small kernel and eight review modules are in the repo.
- **Corpus and faults (as reported):** 5,877 instruments; 451,066 references checked; n/a faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README, frozen 2026-12-08 corpus. 451,066 extracted references; 283,441 target certificates; 4,921 review candidates not confirmed errors.
- **Techniques:** ref-resolve (Importer resolves references, exports Lean reference-target certificates); multilingual (Bilingual corpus; English/French mismatch in Income Tax Act); versions (Amendment simulator and bill amendment lint); deontic-types (Small kernel models duties, permissions and powers); proved-vs-read (README says review candidates are not confirmed errors)
- **Approach (A, L1 (the semantic v2 kernel is a small abstract model)):** Python importer builds a bilingual structural corpus, resolves references and screens numbers, then exports Lean certificates. A small Lean kernel models duties, permissions and powers abstractly; eight review modules cover specific cases (e.g. a bill amendment that changed a reference, an English/French mismatch in the Income Tax Act). The README says review candidates are not confirmed errors.
- **To do:** Second Canadian project next to canada-federal (richardsondx). The LinkedIn post by Charles Backman (Blockscore.ca) is not confirmed by the repo (no mention found), so he is not named in who. If the post is wanted, add it under posts after reading it. Re-check for a licence.
- First seen 2026-12-09, last checked 2026-12-13.

<a id="el-salvador"></a>
### el-salvador-laws: El Salvador statutes, structure and fault certificates

- **Who:** nicolasburtey (GitHub)
- **Jurisdiction / domain:** El Salvador – 25 banking and financial statutes with the Constitution (EsLaw); 1,055 statutes in force across 33 domains (EsLawNational)
- **Corpus:** Official PDFs of laws in force from the Supreme Court documentation centre (CENDOC). Size: 1,066 PDFs; 40,477 articles; 215 .lean files, 9 MB; 7,467 references proved (per README). Official source: yes (official PDFs, parsed).
- **Repository:** https://github.com/nicolasburtey/el-salvador-laws – licence none (no LICENSE file), created 2026-12-09, last commit 2026-12-09, 7 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.35.0 (per README; no lean-toolchain file at root); Mathlib: no. Build: nix develop, then make verify or make verify-national (Nix flake). Status: no Lean CI (only GitHub Pages deployment, success). Verdict: large; README says 0 sorry, 0 native_decide, 0 custom axioms; 7 commits.
- **Corpus and faults (as reported):** 40,477 articles; n/a references checked; 532 faults proved in Lean; 206 confirmed genuine; n/a found by reading. Basis: README (national corpus). 7,467 references proved sound (total checked not stated); 532 kernel-proved structural faults, 206 confirmed genuine after triage.
- **Techniques:** ref-resolve (7,467 cross-references proved sound in kernel); in-force (repealed-law findings and repeal bill linter); deontic-types (typed Hohfeld Norm kernel for a few rules); conflicts (Hohfeldian semantic conflict theorems across national laws); proved-vs-read (532 kernel faults triaged to 206 judged genuine)
- **Approach (A, L1 (a few small Hohfeldian and arithmetic theorems)):** Lexifina method applied to the national corpus: structure, proved cross-references, kernel-checked structural faults (532, of which 206 judged genuine after triage). A small kernel of typed Hohfeld norms covers a few rules; a bill linter runs on a repeal bill; web explorer with source quotes.
- **To do:** Licence absent; the web explorer on GitHub Pages was not opened.
- Post: [@nicolasburtey, 2026-12-08](https://x.com/nicolasburtey/status/2130367921410957609) – Ran the approach on El Salvador banking laws and lists the laws with logic errors.
- First seen 2026-12-09, last checked 2026-12-17.

<a id="japan-jp-law-verification"></a>
### jp-law-verification-: Japanese law archive analysis with Lean certificates

- **Who:** takanotaiga (GitHub)
- **Jurisdiction / domain:** Japan – All laws in the e-Gov archive across revisions; amendment calendars, citations, commencement; selected civil and bond rules
- **Corpus:** e-Gov bulk XML archive plus e-Gov API v2 inventory, hashed manifest. Size: 291 .lean files, 37 MB; large Python and SQLite pipeline. Official source: yes (e-Gov).
- **Repository:** https://github.com/takanotaiga/jp-law-verification- – licence none (no LICENSE file), created 2026-12-08, last commit 2026-12-09, 152 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.19.0; Mathlib: no. Build: make check, make proof (several GB of data; 15 GB free advised); python -m jplaw.prove --replay. Status: Repository returns HTTP 404 (observed 16 Dec 2026). Earlier CI 'Verify' had passed. Verdict: repository no longer public (404 as of 16 Dec 2026).
- **Techniques:** ref-resolve (citation candidates with Lean certificates for selected claims); in-force (cessation audit compares history labels around repeal boundaries); source-fidelity (e-Gov archive pinned by SHA-256 manifest); versions (sentences indexed across revisions and editions); deontic-types (duties, prohibitions, permissions, rights, powers typed with validity windows); proved-vs-read (grades separate structure, review and Lean-proved status)
- **Approach (A, L1 (certificates for chosen claims; a small semantic core of typed rules exists)):** Python indexes every sentence and element of the archive across revisions, finds structural and citation candidates with grades, and generates Lean certificates for selected claims. A semantic core types duties, prohibitions, permissions, rights and powers with validity windows and precedence, but is small compared with the corpus.
- **To do:** Check whether CI covers lake build; compare with existing Japanese entries to avoid overlap.
- First seen 2026-12-09, last checked 2026-12-16.

<a id="toronto"></a>
### lean-toronto-law: Toronto Municipal Code as Lean data and a source audit

- **Who:** CyrusNuevoDia (GitHub)
- **Jurisdiction / domain:** Toronto, Canada (municipal) – Municipal by-laws (128 chapters of the Toronto Municipal Code), citation and source audit, a few selected rules such as animal limits
- **Corpus:** Captured chapter PDFs from toronto.ca, compiled into typed Lean values with pages, sections and clause labels; unofficial transcription of a dated capture. Size: 128 chapters in 301 generated shards; 321 .lean files (~15 MB). Official source: yes (City of Toronto chapter PDFs, hashed per capture).
- **Repository:** https://github.com/CyrusNuevoDia/lean-toronto-law – licence none (NOTICE.md: maintainer states permission to publish City text; City copyright applies), created 2026-12-09, last commit 2026-12-09, 8 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.33.1; Mathlib: no. Build: lake build TorontoCompiled (all shards); lake exe toronto-law case <name> for example cases. Status: no CI. Verdict: large (321 .lean files, mostly generated text shards); not built here.
- **Corpus and faults (as reported):** 128 chapters; n/a references checked; n/a faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README and AUDIT.md, capture of 9 Dec 2026. AUDIT.md lists six findings (discrepancies, candidates) with no proved/read split.
- **Techniques:** ref-resolve (Audit lists citations that do not lead to the expected rule); source-fidelity (Chapter PDF words compiled to Lean values keeping pages and labels); open-texture (Rules modelled over explicit facts and a stated interpretation); proved-vs-read (README: build proves stated result only, not meaning or contradiction)
- **Approach (A, L1 (text and clause structure as data); a handful of selected rules have input/outcome checks, closer to L3 but very small):** Compiler turns the words of the chapter PDFs into Lean values that keep pages, sections and clause labels. An audit layer lists where City publications disagree or where citations do not lead to the expected rule; the README states that a build does not certify meaning or completeness and that a discrepancy is not a legal contradiction. A few rules (e.g. a combined rabbit and guinea-pig cap) are modelled with explicit facts and an interpretation. Same author on this map: San Francisco.
- **To do:** No licence file; text reuse rests on a NOTICE statement. Repo is a few hours old at check time.
- First seen 2026-12-09, last checked 2026-12-27.

<a id="australia-federal"></a>
### australia-lean: Commonwealth of Australia law in Lean, with faults and tax loopholes

- **Who:** chaitanyarahalkar (GitHub)
- **Jurisdiction / domain:** Australia (Commonwealth) – Constitution, Acts and legislative instruments in force; reference and drafting-fault audit; tax Act loopholes
- **Corpus:** Latest compilations from the Federal Register of Legislation, December 2026: every unit and subdivision as a Lean value, references as lists with existence theorems, faults, typed norms for the Constitution only, 28 tax-Act loophole models. Size: 24,851 titles; 170,985 units; 14,567 .lean files (~78 MB); README lists 530 faults. Official source: yes (Federal Register of Legislation).
- **Repository:** https://github.com/chaitanyarahalkar/australia-lean – licence CC0-1.0, created 2026-12-09, last commit 2026-12-09, 3 commits, 1 stars
- **Replication:** Lean leanprover/lean4:v4.35.0; Mathlib: no. Build: lake build AuLaw; see REPRODUCE.md. Status: no CI. Verdict: very large (14,567 .lean files); not built here; README says it follows the Lexifina US method.
- **Corpus and faults (as reported):** 170,985 units; n/a references checked; 501 faults proved in Lean; n/a confirmed genuine; 12 found by reading. Basis: README results table. Total 530; 17 mechanical. 28 tax-Act loopholes counted separately.
- **Techniques:** ref-resolve (Theorems that every reference names an existing provision); in-force (Same theorems require the target to be in force); numbering (Numbering family: two subdivisions sharing one designation); deontic-types (Generated Rules layer of typed Norm for the Constitution); proved-vs-read (Results separate proved faults (proved.csv) from other bases)
- **Approach (A, L1 (structure and cross-references with kernel-checked existence); typed norms for the Constitution and 28 small propositional loophole models):** Follows the Lexifina US template: structure, references with theorems that each cited provision exists and is in force, and a fault layer in five families. Adds a Rules layer of typed norms (Constitution only) and a Loopholes file where each tax-Act defect is a small propositional model with a kernel-checked theorem that a case falls through every branch or a condition can never be met.
- **Copied by:** australia-conflicts-matteomekhail
- **To do:** Repo created and last pushed within hours at check time; recheck CI and counts.
- First seen 2026-12-09, last checked 2026-12-09.

<a id="italy-dvns"></a>
### DVNS Law: Italian state and regional law in Lean 4

- **Who:** Dove Vanno I Nostri Soldi (dg996, Italian Builders)
- **Jurisdiction / domain:** Italy – State and regional law, in force and historical, since 1861
- **Corpus:** Official Italian legislation as of 8 Dec 2026 (state and regional). Size: README: 96.9% of Italian law analysed (95.4% of law in force); v2 also checked all 116,748 state subsections. Official source: yes.
- **Repository:** https://github.com/domgag96/dvns-law – licence AGPL-3.0 with additional terms (code), commercial licence offered; data terms in the README, created 2026-12-09, last commit 2026-12-29, 40 commits, 146 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: see README. Status: GitHub Actions Lean workflow on the default branch: success (latest runs, 2026-12-12). Verdict: reproducible; CI green.
- **Corpus and faults (as reported):** 245,190 acts analysed (96.9% of about 252,900); n/a references checked; 4,681 faults proved in Lean; 1,588 confirmed genuine; n/a found by reading. Basis: README of 2026-12-25 (commit 1577cd5) and contributi/v2/REPORT.md. 4,681 Lean theorems: 1,647 from v1 (1,588 certain, confirmed on the official text, and 59 probable) and 3,034 from v2, which found a fault in 3,002 state subsections, none already among the 1,647. The v2 report says every counted fault was confirmed on Normattiva. The project calls both counts a lower bound and separately estimates about 17,400 faulty commi from a sample, with a wide interval (9,000 to 32,900). In v2 language models read 29,813 subsections; a repealed reference counts only when two different models agree. Counts unchanged on 25 Dec; the README now also describes a history of state law (205,125 acts, 351,421 versions), with its code promised for January 2027.
- **Techniques:** ref-resolve (Lean theorem for each broken reference); in-force (targets checked for repeal; median 12.7 years broken); proved-vs-read (certain (checked on official text) vs probable faults); llm-extraction (v2: a model read 29,813 subsections and a second model judged each flag)
- **Approach (A, L1):** Lexifina-style reference layer; focus on references to repealed provisions. Each published fault has a Lean theorem; "certain" faults are confirmed against the official text, "probable" ones still pending. Version 2 (12 Dec 2026) checks all 116,748 state subsections and adds 3,034 theorems (repealed references, wrong or impossible dates, missing articles or acts, repeated words). Separate data licence (CC BY 4.0).
- Source: [Outside recheck by VLRS (Checkable Law), trial run under no annex, not reviewed: the 682 flagged references in state law in force (8 Dec 2026): 670 resolved at another date, 9 resolved, 2 dangling, 1 undetermined](https://github.com/checkablelaw/vlrs/blob/main/runs/it/REPORT.md)
- Post: [@betterhn20, 2026-12-10](https://x.com/betterhn20/status/2131133863715815544) – Hacker News front-page bot: "We formalized the Italian law using Lean and found 1,658 errors".
- Post: [@v2Dark, 2026-12-09](https://x.com/v2Dark/status/2130727953621192905) – Dismisses the Italian claim as computing ignorance.
- Post: [@mazzettam2, 2026-12-09](https://x.com/mazzettam2/status/2130767972415291775) – On close reading the Italian findings are trivia or references to dead provisions.
- Post: [@PhilippaSigl, 2026-12-09](https://x.com/PhilippaSigl/status/2130767409258651756) – Asks who is doing this for German and EU law, quoting the Italian project.
- First seen 2026-12-10, last checked 2026-12-29.

<a id="netherlands-dutch-law"></a>
### lean-dutch-law: every Dutch national regeling in force

- **Who:** Ruben de Groot
- **Jurisdiction / domain:** Netherlands – All national regelingen in force on 9 Dec 2026, from the Grondwet to ministerial regulations and treaties
- **Corpus:** wetten.overheid.nl open data (BWB), tagged cross-references. Size: 22,377 regelingen; 365,000 articles; 662,794 tagged references. Official source: yes (open data; README stresses it is not an official version).
- **Repository:** https://github.com/degrootruben/lean-dutch-law – licence MIT, created 2026-12-10, last commit 2026-12-12, 12 commits, 131 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: see README. Status: GitHub Actions Lean workflow: success (latest run 12 Dec 2026, after the recheck merge); full build manual only. Verdict: reproducible; CI green; large (about 110 MB of Lean).
- **Corpus and faults (as reported):** 22,377 regelingen in force; 581,242 references checked; 1,079 faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README (generated from results/counts.json), 9 Dec 2026. Lean checked 217,351 references within a regeling and 363,891 to another one; 1,079 point at nothing (31 internal, 1,048 external). A dated recheck merged on 12 Dec 2026 (rechecks/vlrs, VLRS 0.1.0-beta.1, outside Lean) reads every version since 2002: 499 targets ended after the source took its text, 68 on that day and 168 before it, 61 have only the register's 'vervallen' marker, 137 stay dangling, 98 cannot be decided (mostly sources older than 2002) and 48 tags cite another unit than their words (errors in the register's own tags). So 499 worked when written and broke later, and 236 were broken on the day the source took effect. AI models (Grok 4.7, Claude Opus 5.5) did every reading; on 150 sampled results Claude judged 136 right and Grok 130; no person checked them.
- **Outside recheck (as reported):** Steddle (Mischa Sigtermans), VLRS 0.1.0-beta.1 (draft standard), outside Lean; 1,079 rows read at commit dd81558, as of 2026-12-09: dangling 137, resolved at other date 796, undetermined 98, not cited 48. Review: Every tag's words read by Grok 4.7 and Claude Opus 5.5, each alone; 150 sampled results read by both against the publisher's pages. [Page](https://checkablelaw.org/runs/nl), [owner's agreement](https://github.com/degrootruben/lean-dutch-law/pull/5).
- **Techniques:** ref-resolve (kernel proves exact list of dangling tagged references); source-fidelity (only officially tagged links used; counts generated from data); in-force (merged VLRS recheck dates each dangling target against versions since 2002); versions (recheck reads every register version since 2002, hash-pinned)
- **Approach (A, L1):** Only references the official dataset tags are checked, so no text extraction errors; README numbers are generated from a counts file, not typed by hand. Lean proves per regeling the exact list of dangling references. Since 12 Dec 2026 a merged recheck (VLRS draft standard, Mischa Sigtermans) dates each dangling reference: when its target ended, by which act, and whether it was already broken when the source text took effect. The standard behind it is on this map as VLRS (Checkable Law).
- **Copied by:** france-loi-francaise, hungary-aranyi
- Source: [A dated recheck of the 1,079 dangling references (rechecks/vlrs, PR #5 by Mischa Sigtermans, merged 12 Dec 2026)](https://github.com/degrootruben/lean-dutch-law/tree/main/rechecks/vlrs)
- Source: [VLRS run NL: the 1,079 rechecked (draft Verified Legal Reference Standard, Steddle / Checkable Law)](https://checkablelaw.org/runs/nl)
- Source: [Correction proposed by the author of the recheck (issue #10)](https://github.com/lszoszk/lean-law-map/issues/10)
- Source: [Proposal for the outside_recheck key, by the author of the recheck (issue #14)](https://github.com/lszoszk/lean-law-map/issues/14)
- Post: [@rubenpdegroot, 2026-12-10](https://x.com/rubenpdegroot/status/2130926185865674785) – Launch: 22,377 regelingen, 581,242 references checked, 1,079 broken; built with Claude, called an experiment.
- Post: [@rubenpdegroot, 2026-12-09](https://x.com/rubenpdegroot/status/2130682660712566973) – Announces the attempt; bulk download needs a form and a month, so fetched per law.
- Post: [@rubenpdegroot, 2026-12-10](https://x.com/rubenpdegroot/status/2130927386204008707) – Explains: structure not meaning; kernel proves each reference points to an existing article; 1,079 references in current Dutch law point to nothing.
- Post: [@mischamartijn, 2026-12-12](https://x.com/mischamartijn/status/2131806632224985571) – Mischa Sigtermans: the 1,079 dangling references re-run against every version the Dutch register holds since 2002 (VLRS draft standard); 499 worked when written and broke later, 236 were broken on day one, 48 are errors in the register's own tags; merged into the repo the same day.
- Post: [@mischamartijn, 2026-12-12](https://x.com/mischamartijn/status/2131821164657889308) – Reports the dated recheck of the 1,079 dangling references against every version in the Dutch register since 2002: 499 worked when written and broke later, 236 were broken from the start, 48 are errors in the register's own tags; merged into the repository.
- Post: [@mischamartijn, 2026-12-28](https://x.com/mischamartijn/status/2137591399906222198) – Recheck of 25 Dutch references said to lead nowhere: two AI models found that 7 do lead somewhere (4 texts listed under another name, 3 articles that start in 2027).
- First seen 2026-12-10, last checked 2026-12-28.

<a id="malaysia"></a>
### Malaysian federal law in Lean 4 (Constitution and six Acts)

- **Who:** Shinn Chong
- **Jurisdiction / domain:** Malaysia – Federal Constitution and six major Acts
- **Corpus:** English reprints (PDF) from the Attorney General's Chambers, parsed with pdftotext. Size: Federal Constitution + 6 Acts; 3,156 extracted reference rows. Official source: yes (official reprints).
- **Repository:** https://github.com/shinnc/malaysia-law-lean – licence MIT, created 2026-12-10, last commit 2026-12-20, 14 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.31.0; Mathlib: no. Build: see README. Status: check.yml (lean-action build plus Lean audits) on push to main and pull_request; latest main run success 20 Dec 2026, judged by hand. Verdict: reproducible in principle; small; verdicts AI-assisted.
- **Corpus and faults (as reported):** n/a units; 3,016 references checked; 25 faults proved in Lean; 9 confirmed genuine; n/a found by reading. Basis: README and docs/VERIFICATION.md of 2026-12-12 (commit 0109f8b). 26 records flagged; review classed 9 as apparent drafting faults (8 distinct printed citations), 16 as historical references, 1 as an editorial note. Lean verifies table lookups for 25 of the findings; the editorial note rests on PDF evidence. Review was AI-assisted; no lawyer has reviewed it.
- **Techniques:** ref-resolve (Lean checks extracted references against provision tables); proved-vs-read (flagged records triaged against PDF with reasons)
- **Approach (A, L1):** Small and careful: every flagged record was reviewed against the PDF (AI-assisted), and verdicts separate drafting faults from historical references and editorial notes. Not reviewed by a lawyer, as the README says.
- Source: [Interactive explainer and findings](https://malaysia-law-lean.pages.dev/)
- Post: [@shinnchong, 2026-12-10](https://x.com/shinnchong/status/2130897515046473728) – Launch, inspired by Lexifina: 3,016 cross-references, 26 flagged, 9 apparent drafting faults; explainer site.
- First seen 2026-12-10, last checked 2026-12-20.

<a id="korea-klaw"></a>
### klaw-lean4: deterministic compiler and Lean verifier for Korean law

- **Who:** klaw-lean4 (GitHub organisation)
- **Jurisdiction / domain:** Republic of Korea – Statutes, presidential decrees, ministerial orders, administrative rules and local ordinances
- **Corpus:** law.go.kr official XML via the Open API (not redistributed); statutes and administrative rules (snapshot 2026-12-09, re-analysed 2026-12-10) and the whole local-ordinance corpus; cross-checked against 38,760 Constitutional Court decisions. Size: 29,512 statutes and administrative rules; 167,988 local ordinances. Official source: yes.
- **Repository:** https://github.com/klaw-lean4/klaw-lean4 – licence Apache-2.0, created 2026-12-09, last commit 2026-12-29, 1741 commits, 3 stars
- **Replication:** Lean leanprover/lean4:v4.35.0; Mathlib: no. Build: bash scripts/check.sh (full check in 140 seconds on 2026-12-11, 837 declarations audited); raw XML must be fetched from the official API. Status: GitHub Actions 'check' workflow on main: success (last six runs, latest 7f4639a). Verdict: reproducible; CI green; raw XML must be fetched from the official API.
- **Corpus and faults (as reported):** 29,512 statutes and administrative rules; 1,120,717 references checked; n/a faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-18, snapshot 2026-12-09, re-analysed 2026-12-12. 1,094,422 of 1,120,717 references valid; the remainder are mechanical candidate signals (16,854 structural, 65 conflict candidates) that the project says are not stated to be defects. For the 162,348 local ordinances the README gives 1,621,916 of 1,677,620 valid references, 145,307 structural signals and 179 conflict candidates, on the same basis.
- **Techniques:** ref-resolve (1.09M of 1.12M citations resolved and checked in Lean); conflicts (norm conflict candidates narrowed and graded (65 for statutes, 179 for ordinances)); defeasibility (default-logic and exclusivity resolutions (2,076 for statutes)); source-fidelity (round-trip fidelity to official XML 99.997%)
- **Approach (A, L2):** Grammar-based parser (Earley/SPPF) into a norm intermediate representation, then Lean theorems on citations, norm conflicts, numeric contradictions and delegation scope. No LLM at run time; README claims no sorry or native_decide across 350,675 audited declarations for statutes and 1,390,631 (summed over 16 split builds) for local ordinances. Reports structural signals, conflict candidates and delegation candidates as mechanical signals, not as defects.
- First seen 2026-12-10, last checked 2026-12-29.

<a id="alberta"></a>
### Lean Alberta Law

- **Who:** Richardson Dackam
- **Jurisdiction / domain:** Alberta (Canada) – All consolidated Acts and regulations
- **Corpus:** Alberta King's Printer consolidated HTML (no tagged references; extracted by documented patterns). Size: 1,355 instruments (438 Acts, 917 regulations); 48,716 sections; 291,024 subdivisions. Official source: yes (consolidated HTML).
- **Repository:** https://github.com/richardsondx/lean-alberta-law – licence MIT, created 2026-12-09, last commit 2026-12-23, 12 commits, 7 stars
- **Replication:** Lean leanprover/lean4:v4.23.0; Mathlib: no. Build: see README. Status: GitHub Actions lean workflow: success. Verdict: reproducible; CI green.
- **Corpus and faults (as reported):** 1,355 Acts and regulations; n/a references checked; 4,523 faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README, Dec 2026. 2,150 internal references point nowhere and 2,373 external references do not resolve, proved exact for the extracted data; extraction is pattern-based, so some are artefacts.
- **Techniques:** ref-resolve (internal and external references checked by the kernel); proved-vs-read (separates proof over extracted data from extraction accuracy)
- **Approach (A, L1):** Companion to lean-canadian-law. States up front that Alberta does not tag references, so Lean proves the fault lists exact for the extracted data, while extraction quality is measured separately. Same author on this map: Lean Canadian Law; Lean Ontario Law; Lean British Columbia Law; lean-saskatchewan-law; lean-manitoba-law.
- Post: [@RichardsonDx, 2026-12-10](https://x.com/RichardsonDx/status/2130866210048717076) – Federal, Ontario, Alberta and BC done; Quebec blocked because LégisQuébec requires authorisation and royalties for AI processing.
- Post: [@RichardsonDx, 2026-12-10](https://x.com/RichardsonDx/status/2131060129093067170) – Alberta: 48,716 sections, 59,181 cross-references checked by the kernel, 2,150 unresolved (most cite another law).
- First seen 2026-12-10, last checked 2026-12-24.

<a id="british-columbia"></a>
### Lean British Columbia Law

- **Who:** Richardson Dackam
- **Jurisdiction / domain:** British Columbia (Canada) – All statutes and regulations in BC Laws
- **Corpus:** BC Laws CiviX XML (tags instrument links and defined-term uses; internal section references extracted). Size: 3,463 instruments (890 Acts, 2,573 regulations); 368,253 subdivisions. Official source: yes.
- **Repository:** https://github.com/richardsondx/lean-british-columbia-law – licence MIT, created 2026-12-09, last commit 2026-12-23, 8 commits, 2 stars
- **Replication:** Lean leanprover/lean4:v4.23.0; Mathlib: no. Build: see README. Status: GitHub Actions on the default branch: lean=success (2026-12-10). Verdict: CI green.
- **Techniques:** ref-resolve (tagged links and defined terms checked by the kernel); proved-vs-read (tagged layer proved; extracted layer sampled for accuracy)
- **Approach (A, L1):** Tagged reference classes form the kernel-proved layer; extracted internal references (59,525) are checked separately with a sampled accuracy check of 120. Same author on this map: Lean Canadian Law; Lean Ontario Law; Lean Alberta Law; lean-saskatchewan-law; lean-manitoba-law.
- First seen 2026-12-10, last checked 2026-12-12.

<a id="czech-cz-law"></a>
### lean-cz-law: Czech statutes in force (starter corpus)

- **Who:** thewulf7 (GitHub), for zurnalka.cz
- **Jurisdiction / domain:** Czechia – 18 core statutes (Constitution, Charter, Civil Code, Labour Code, procedure codes, tax); hierarchy checks against EU law and treaties
- **Corpus:** e-Sbírka open data of the Ministry of the Interior. Size: manifest of 46,136 acts; 18 core statutes formalised. Official source: yes.
- **Repository:** https://github.com/thewulf7/lean-cz-law – licence none stated (no LICENSE file), created 2026-12-09, last commit 2026-12-14, 13 commits, 1 stars
- **Replication:** Lean leanprover/lean4:v4.35.0; Mathlib: no. Build: see README. Status: no Lean CI (Pages deployment failing); README: 143/143 lake jobs pass. Verdict: starter corpus only; no licence.
- **Techniques:** ref-resolve (references in 18 statutes checked with decide +kernel); conflicts (hierarchy checks against Constitution, EU law, treaties)
- **Approach (A, L1):** Modelled on lexifina/lean-us-law; kernel decide only (no native_decide, no axioms, per README). A late commit adds conflict analysis against the Constitution, EU law and international treaties; its depth was not checked.
- **To do:** Second Czech repo darwin/lean-czech-law (income tax model) left in candidates; check the hierarchy/treaty layer.
- First seen 2026-12-10, last checked 2026-12-10.

<a id="denmark"></a>
### lean-danish-law: Danish legislation with EU acts

- **Who:** UALNT (GitHub)
- **Jurisdiction / domain:** Denmark – Danish statutes and executive orders, plus consolidated EU regulations, directives and treaties
- **Corpus:** Retsinformation.dk LexDania XML and pre-2007 HTML; EU Publications Office Cellar (ELI XHTML). Size: 13,020 instruments in the full audit (10,146 Danish, 2,874 EU); 479,218 cross-references. Official source: yes.
- **Repository:** https://github.com/UALNT/lean-danish-law – licence none stated (no LICENSE file), created 2026-12-09, last commit 2026-12-10, 24 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: see README. Status: GitHub Actions CI: success (last three runs). Verdict: CI green; no licence.
- **Corpus and faults (as reported):** 13,020 instruments (10,146 Danish, 2,874 EU); 479,218 references checked; n/a faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README (reports/audit_full_corpus.md). 417,582 references verified valid by the compiled Lean program (not kernel proofs); 2,414 Danish-to-EU links.
- **Techniques:** ref-resolve (references checked by a compiled Lean IO engine); source-fidelity (SHA-256 anchors to official text in rule files); calc-properties (small pure-kernel rule layer with theorems)
- **Approach (A, L1 + small L3):** The large reference check runs as a compiled Lean program (IO with hash maps), not as kernel proofs; a separate, small pure-kernel layer holds executable rules (customs representation, tax). Cross-links from Danish law to EU acts are resolved, which is unusual in this wave.
- First seen 2026-12-10, last checked 2026-12-10.

<a id="taiwan"></a>
### lean-tw-law: laws in force in Taiwan Province of China

- **Who:** yu2001-s (GitHub)
- **Jurisdiction / domain:** Taiwan Province of China – All laws and orders in force
- **Corpus:** Ministry of Justice law database open data (UpdateDate 27 Nov 2026). Size: 8,283 active laws and orders; 159,231 active articles. Official source: yes.
- **Repository:** https://github.com/yu2001-s/lean-tw-law – licence MITNC-1.0 (custom: MIT terms plus a no-Claude clause; GitHub reports NOASSERTION), created 2026-12-09, last commit 2026-12-22, 3 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.19.0; Mathlib: no. Build: see README. Status: GitHub Actions Verify Lean 4 Proofs: success. Verdict: CI green; no licence.
- **Corpus and faults (as reported):** 8,283 active laws and orders; n/a references checked; 3,001 faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README, Dec 2026. 65,000 references proved to resolve; 3,001 fault certificates (dangling targets, references to deleted or repealed provisions, outdated agencies, articles held unconstitutional and others).
- **Techniques:** ref-resolve (65,000 references proved by decide); in-force (references to deleted or repealed provisions certified)
- **Approach (A, L1):** Lexifina template; 65,000 references proved to resolve to provisions in force by decide; 3,001 fault certificates of many kinds, including outdated agencies and articles held unconstitutional; a bill linter.
- First seen 2026-12-10, last checked 2026-12-23.

<a id="new-zealand-employment"></a>
### nz-law-lean: New Zealand employment legislation

- **Who:** djcopp (GitHub)
- **Jurisdiction / domain:** New Zealand – Eight employment Acts and nine instruments made under them
- **Corpus:** Parliamentary Counsel Office XML, as-at dates and SHA-256 pinned. Size: 8 Acts + 9 instruments. Official source: yes.
- **Repository:** https://github.com/djcopp/nz-law-lean – licence none stated (no LICENSE file), created 2026-12-10, last commit 2026-12-10, 23 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.35.0; Mathlib: no. Build: see README. Status: no CI runs. Verdict: reproducible in principle; no licence.
- **Techniques:** ref-resolve (references in 17 instruments checked); source-fidelity (as-at date and sha256 per file); proved-vs-read (mechanical vs reading faults; raw readings kept)
- **Approach (A, L1):** Lexifina method on one area of law; mechanical faults separated from reading-based ones, and the raw first and second LLM readings are kept in git as evidence.
- First seen 2026-12-10, last checked 2026-12-10.

<a id="belgium-sigmadelta"></a>
### belgian-law-lean: Vlaamse Codex, Justel, Gallilex and Lex Iterata relations as Lean data, with kernel-checked dangling-reference lists

- **Who:** sigmadelta (@sigmadeltacto; GitHub sigmadeltasoftware)
- **Jurisdiction / domain:** Belgium – Belgian law, structure and references (per repository title)
- **Corpus:** Vlaamse Codex (Flemish law, snapshot 9 Dec 2026), a copy of Justel (consolidated legislation of all Belgian legislators), Gallilex (French Community) and Lex Iterata publication identifiers. Size: 40,010 Codex documents (445,008 headings and articles); 19,844 Justel acts; 27,765 Gallilex texts; 226,239 Lex Iterata identifiers; 3,164 Lean files. Official source: yes (open data of the Vlaamse Codex, Justel, Gallilex; README says it is not an official version).
- **Repository:** https://github.com/sigmadeltasoftware/belgian-law-lean – licence MIT, created 2026-12-10, last commit 2026-12-16, 275 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build over generated data (183.8 MB of .lean files); results/*/build.json records the build. Status: no GitHub Actions workflow; README numbers are generated from results/*/counts.json and build.json (not checked here against the build-evidence rule). Verdict: large generated data repository, public since about 16 Dec 2026; no CI.
- **Corpus and faults (as reported):** 40,010 Vlaamse Codex documents; n/a references checked; n/a faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-16 (generated from results/codex/counts.json). For the Vlaamse Codex, 91,159 relation views to a document and 13,752 to an article version were checked in 438 theorems: 1 document relation points at a document not in the Codex, 6 article relations at an article the target lacks, 14 state an article number that does not match. Separate counts are reported for Justel, Gallilex and Lex Iterata. The kernel checks positions claimed by the generator, so a generator error can give a false fault but not a false pass.
- **Techniques:** ref-resolve (Typed relations checked to exist at document and article level); in-force (Article versions in force distinguished from older versions); multilingual (Dutch-language Codex and French-language Gallilex sources both modelled)
- **Approach (A, L1):** Each act's structure and its typed relations to other acts are Lean data; per block of references a theorem states the exact list of relations that point at nothing (missing document, missing article, wrong article number). Method follows lean-dutch-law. The README lists what is not proved: that a relation is legally correct, that the relation list is complete, or anything about citations in article text.
- Post: [@sigmadeltacto, 2026-12-10](https://x.com/sigmadeltacto/status/2130965559412224091) – Reply to Ruben de Groot: 'Belgium done soon', with a link to sigmadeltasoftware/belgian-law-lean.
- First seen 2026-12-10, last checked 2026-12-18.

<a id="germany-simon"></a>
### German law in Lean: 16 errors in 8 laws (Simon, @ItsSyy)

- **Who:** Simon (@ItsSyy)
- **Jurisdiction / domain:** Germany (federal) – Federal statutes
- **Corpus:** not stated. Size: 8 laws. Official source: unknown.
- **Repository:** none found
- **Replication:** Lean unknown; Mathlib: unknown. Build: n/a. Status: no public repository found. Verdict: claims only, awaiting legal validation.
- **Approach (A, unknown):** Claims 16 errors in 8 German laws found with Lean, not yet validated by lawyers; the author frames the approach as quality assurance (a linter), not as treating statutes as axioms.
- **To do:** No code; different from germany-federal (0hEve). Watch for a repository.
- Post: [@ItsSyy, 2026-12-10](https://x.com/ItsSyy/status/2131031240807735788) – While experimenting with Lean on German law found 16 errors in 8 laws; asks lawyers to validate them before sending to the government. Describes it as a QA tool or linter, not axioms.
- First seen 2026-12-10, last checked 2026-12-10.

<a id="un-treaty-series"></a>
### Lean Treaty Law: the UN Treaty Series in Lean 4

- **Who:** aperswal (GitHub)
- **Jurisdiction / domain:** International (UN Treaty Series) – Treaties registered with the UN Secretariat (UNTS volumes)
- **Corpus:** Text of UNTS volumes taken from the UN PDFs with pdftotext; articles, subdivisions and internal article references. Size: 16,206 treaties from 3,224 volumes; 177,795 sections; 92,126 citations, of which 37,342 internal references checked (8,171 treaties complete, 8,035 partial). Official source: yes (UN Treaty Series PDFs).
- **Repository:** https://github.com/aperswal/lean-treaty-law – licence Apache-2.0, created 2026-12-10, last commit 2026-12-11, 4 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.23.0; Mathlib: no. Build: uv sync; make generate; make lean (needs local UNTS text files; optional Cloudflare run). Status: no CI runs on GitHub. Verdict: small repo (4 commits); data must be fetched and converted by the user.
- **Corpus and faults (as reported):** 16,206 treaties; 37,342 references checked; 8 faults proved in Lean; 8 confirmed genuine; n/a found by reading. Basis: README and results/counts.json (10 Dec 2026). 8 references proved to point at nothing (2 missing sections, 6 missing subdivisions); the README calls them confirmed errors. 45,074 citations are not checked.
- **Techniques:** ref-resolve (Kernel proves internal treaty article references that point at nothing)
- **Approach (A, L1):** Lexifina-style reference layer over the UN Treaty Series: each treaty becomes Lean data and the kernel proves which internal article references point at nothing. Most citations are left unchecked (bare or to other instruments); OCR-like PDF text limits completeness.
- **To do:** Read article.md (method, which 8 errors) and check whether the 8 are in the treaties or in the PDF text.
- Post: [@adiperswal, 2026-12-11](https://x.com/adiperswal/status/2131206701286346775) – Launch post: 16,206 treaties in 3,224 volumes since 1946, 37,342 cross-references checked, 8 pointing to articles that do not exist, each confirmed against the scan.
- First seen 2026-12-10, last checked 2026-12-12.

<a id="portugal-portugalean"></a>
### portugalean: Portuguese Constitution and eight codes in Lean 4

- **Who:** luis (@microchipgnu)
- **Jurisdiction / domain:** Portugal – Constitution, Civil, Penal, Labour, Civil and Criminal Procedure codes, three tax codes
- **Corpus:** Consolidated text from the Diário da República Eletrónico (no legal value, per README). Size: 9 instruments, 28,467 provisions, 12,812 references extracted (9,406 resolved). Official source: yes (DRE consolidated text).
- **Repository:** https://github.com/microchipgnu/portugalean – licence MIT, created 2026-12-10, last commit 2026-12-28, 526 commits, 103 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: make test; make check (about 15 s); make all fetches from DRE. Status: GitHub Actions ci: success. Verdict: small and reproducible (stdlib Python, pinned toolchain).
- **Corpus and faults (as reported):** 28,467 provisions (9 codes); 12,809 references checked; 22 faults proved in Lean; n/a confirmed genuine; 12 found by reading. Basis: README of 2026-12-28 (commit 0668f37). 22 verified structural defects and 12 left for legal review; the cross-check was by AI agents, and no lawyer has reviewed it. A separate run over all consolidated acts, reported apart, now has 2,389 candidates (2,410 before, after new parser rules), 2,387 read by AI agents and none by people; of the 829 read ones still on its board, 423 are confirmed.
- **Techniques:** ref-resolve (References to missing provisions proved against the dataset); in-force (References to repealed provisions flagged and proved); proved-vs-read (Candidates split into verified defects and those left for review)
- **Approach (A, L1):** Reference layer over nine codes: stable IDs per article, número and alínea; references to missing or repealed provisions proved against the dataset in Lean and compared with the acts as published. Limitations documented; cross-check done by an AI agent, not a lawyer.
- Post: [@microchipgnu, 2026-12-10](https://x.com/microchipgnu/status/2131093497901990041) – Announces Portuguese law in Lean; the Labour Code has cited a non-existent subparagraph for 17 years; code released the same night.
- First seen 2026-12-10, last checked 2026-12-29.

<a id="india-advocu-constitution"></a>
### lean-indian-constitution: structural audit of the Constitution of India (advocu)

- **Who:** Suyash Verma (@suyashverma)
- **Jurisdiction / domain:** India (Union) – Constitution of India (text as on 10 Sep 2026, up to the 106th Amendment)
- **Corpus:** Official English text as on 10 Sep 2026; PDF quote audit per rule. Size: 506 articles, 3,135 Lean nodes, 1,759 typed rules, 276 theorems; 96 Lean files. Official source: yes (official PDF).
- **Repository:** https://github.com/advocu/lean-indian-constitution – licence MIT, created 2026-12-09, last commit 2026-12-10, 95 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.33.0; Mathlib: no. Build: lake build. Status: no CI runs on GitHub. Verdict: careful about claims: tiers findings, archives refuted candidates, runs mutation tests on its checker.
- **Corpus and faults (as reported):** 506 articles; n/a references checked; 16 faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README (10 Dec 2026). 16 reference-graph faults stated as Lean theorems over the encoded data; of 50 catalogued findings only one is graded as proved in Lean, 13 withdrawn.
- **Techniques:** source-fidelity (1,759 rule quotes matched against the official PDF); ref-resolve (Reference-graph faults stated as Lean theorems); proved-vs-read (Findings graded in tiers; one graded proved, 13 withdrawn)
- **Approach (A, L1):** Constitution as Lean nodes and typed rules, each rule quote matched to the PDF; reference-graph faults stated as theorems; a separate catalogue grades 50 findings by tier, and only one is graded as proved in Lean. Different project from Leanvidhan.
- Post: [@suyashverma, 2026-12-10](https://x.com/suyashverma/status/2131060947796312370) – A practising lawyer announces the Constitution of India encoded in Lean 4: all 506 articles, 12 schedules and 3 appendices from the official English text.
- First seen 2026-12-10, last checked 2026-12-10.

<a id="eu-lean-eu-law"></a>
### lean-eu-law (Fredrikson): cross-references across all EUR-Lex acts

- **Who:** Gustav Fredrikson (@GustavFredr)
- **Jurisdiction / domain:** European Union – Treaties, Charter, regulations, directives, decisions, agreements
- **Corpus:** Lexifina european-union-law snapshot (cee7ccdd5d) of EUR-Lex, retrieved 3 Nov 2026. Size: 47,957 acts (44,633 in force); 1,511 Lean files, 139 MB. Official source: indirect (EUR-Lex via a Lexifina snapshot).
- **Repository:** https://github.com/GustavFredrikson/lean-eu-law – licence CC0-1.0, created 2026-12-10, last commit 2026-12-25, 21 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.35.0; Mathlib: no. Build: lake build. Status: GitHub Actions CI: success; web explorer deployed. Verdict: release v1; same author as the Swedish entry; no lawyer review.
- **Corpus and faults (as reported):** 47,957 acts; n/a references checked; 18,452 faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README, release v1 (10 Dec 2026). 18,452 references to repealed acts proved; 11,444 of them are covered by a redirect clause, 7,008 are not. Also 76 delegated or implementing acts whose parent act was repealed.
- **Techniques:** ref-resolve (265,962 cross-references proved valid in the kernel); in-force (References to repealed acts split by redirect clause)
- **Approach (A, L1):** Proves 265,962 valid cross-references and 18,452 references from acts in force to repealed acts, split by whether a repeal clause redirects them (e.g. Directive 95/46/EC still cited after the GDPR); a second check finds delegated and implementing acts whose parent act was repealed. Called reference anomalies, not contradictions. Same author on this map: Sweden.
- First seen 2026-12-10, last checked 2026-12-26.

<a id="switzerland-johnb"></a>
### lean-swiss-law (johnb8005): Swiss federal law in German, French and Italian

- **Who:** johnb8005 (GitHub)
- **Jurisdiction / domain:** Switzerland – Classified Compilation (SR/RS) in force, incl. treaties published in it
- **Corpus:** Fedlex, every instrument in force in DE/FR/IT. Size: 5,065 instruments, 406,457 articles in three languages; 174,008 article citations and 444,284 links checked; 165 Lean files, 51 MB. Official source: yes (Fedlex).
- **Repository:** https://github.com/johnb8005/lean-swiss-law – licence MIT, created 2026-12-10, last commit 2026-12-10, 7 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.23.0; Mathlib: no. Build: lake build. Status: GitHub Actions Verify and publish: success. Verdict: adapts lean-canadian-law (no code copied); explains which counts are not errors.
- **Corpus and faults (as reported):** 406,457 articles (5,065 instruments, counted in all three language versions); 618,292 references checked; 3,831 faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README results table (commit 7e4ed5b, 2026-12-10). 39 dead links plus 3,792 citations of a missing article, in three languages, among 618,292 references checked (174,008 article citations and 444,284 links); 2,983 of the citations are in international law and mostly not errors; 294 domestic in-range cases are the list worth reading. README: precision of the citation finder not measured on a judged sample. One case checked by hand (a lower-case l for 1).
- **Techniques:** ref-resolve (Citations of missing articles proved per language); multilingual (Same checks run on German, French and Italian texts)
- **Approach (A, L1):** Structure and citations per language; kernel proves dead links (39) and citations of missing articles (3,792). Most of the latter sit in international instruments published with protocols, so the README warns against reading the total as errors; 294 domestic in-range cases are the list worth reading. Separate from the swissspidy entry.
- First seen 2026-12-10, last checked 2026-12-12.

<a id="uk-odeenchang"></a>
### uk-law-lean (OdeenChang): all UK statutes and SIs audited in Lean

- **Who:** OdeenChang (GitHub)
- **Jurisdiction / domain:** United Kingdom – Acts and statutory instruments (legislation.gov.uk CLML XML)
- **Corpus:** CLML XML from a Hugging Face copy of legislation.gov.uk. Size: 159,689 instruments, 1,327,418 sections, 26,625 citations extracted; 395 Lean files, 71 MB. Official source: indirect (legislation.gov.uk via Hugging Face).
- **Repository:** https://github.com/OdeenChang/uk-law-lean – licence MIT, created 2026-12-10, last commit 2026-12-10, 3 commits, 0 stars
- **Replication:** Lean not pinned at the root (badge says 4.14.0); Mathlib: no. Build: lake build in lean/. Status: GitHub Actions Verify UK Law Lean Proofs: success. Verdict: one author published the same pipeline for Canada, Germany, Japan, China and the UK on one day.
- **Corpus and faults (as reported):** 159,689 instruments; n/a references checked; 8,812 faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README (10 Dec 2026). 8,812 proved, of which 6,280 broken XML links and 1,547 duplicated words; 779 dangling section citations and 205 mutual citation cycles.
- **Techniques:** ref-resolve (Dangling section citations proved by decide); in-force (Citations of repealed Acts flagged as zombie citations)
- **Approach (A, L1):** Tier-1 defects each proved by decide: dangling section citations (779), citation cycles (205), citations of repealed Acts (1), plus duplicated words (1,547) and broken XML links (6,280). Most of the headline count is typographic or markup-level.
- Source: [Same author, not reviewed: Canada, 498 proved faults; not reviewed](https://github.com/OdeenChang/ca-law-lean)
- Source: [Same author, not reviewed: Germany, 42 proved faults; not reviewed](https://github.com/OdeenChang/de-law-lean)
- Source: [Same author, not reviewed: Japan, 537 proved faults; not reviewed](https://github.com/OdeenChang/jp-law-lean)
- Source: [Same author, not reviewed: China; not reviewed](https://github.com/OdeenChang/cn-law-lean)
- First seen 2026-12-10, last checked 2026-12-11.

<a id="chile-chilean"></a>
### chiLEAN: the Constitution of Chile 1980–2026 replayed in Lean

- **Who:** maria-rcks (GitHub)
- **Jurisdiction / domain:** Chile – Constitution of 1980 and every reform to 2026
- **Corpus:** Constitutional text and its reforms, replayed byte for byte. Size: 1,009 edits replayed; 361 statements checked; 49 Lean files. Official source: not stated in the excerpt read.
- **Repository:** https://github.com/maria-rcks/chiLEAN – licence Apache-2.0, created 2026-12-10, last commit 2026-12-10, 3 commits, 26 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build. Status: no CI runs on GitHub. Verdict: small; Leanvidhan-style replay of amendments; separates proved from read contradictions.
- **Corpus and faults (as reported):** 1,009 edits replayed; n/a references checked; 2 faults proved in Lean; n/a confirmed genuine; 13 found by reading. Basis: README (10 Dec 2026). 15 contradictions: 2 marked Lean (the kernel proves both quotes are in the 2026 text), 13 found by reading.
- **Techniques:** versions (Every reform since 1980 replayed byte for byte); proved-vs-read (Contradictions marked Lean or Read); conflicts (Lists rules in force that cannot both be followed)
- **Approach (A, L1):** Replays every reform as an edit and checks the result; measures spent text (48% of words in force regulate past events) and lists 15 contradictions between rules in force, of which 2 are proved in Lean (both quotes present) and 13 rest on reading. Separate from the existing Chile entry.
- **Copied by:** mexico-leanstitucion
- Post: [@maria_rcks, 2026-12-10](https://x.com/maria_rcks/status/2131153183351455833) – Chilean Constitution rewritten in Lean; quips that 48% of it is dead code.
- First seen 2026-12-10, last checked 2026-12-17.

<a id="argentina-lucasputer"></a>
### Derecho argentino en Lean (lucasputer): references across InfoLEG versions

- **Who:** lucasputer (GitHub)
- **Jurisdiction / domain:** Argentina – Six national laws audited; all InfoLEG versions as a corpus
- **Corpus:** InfoLEG original and updated texts with provenance; SQLite release of 199,187 versions. Size: 3,928 articles and provisions audited; 80 Lean files. Official source: yes (InfoLEG).
- **Repository:** https://github.com/lucasputer/derecho-argentino-en-lean – licence None, created 2026-12-10, last commit 2026-12-10, 24 commits, 3 stars
- **Replication:** Lean leanprover/lean4:v4.36.0 (release of 9 Dec used 4.16.0); Mathlib: no. Build: Python tools plus lake build; data from a release. Status: no CI runs on GitHub. Verdict: careful provenance; no LICENSE file.
- **Corpus and faults (as reported):** 3,928 articles; n/a references checked; n/a faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-12 (commit 9e87a5d; audit copy 10 Dec 2026). Nine findings in six laws: two references without a literal match, five to repealed articles and two to historical decrees absent from the index. The README tabulates 980 internal references and 108 external citations in the six laws; it says Lean's theorems give the exact lists of discrepancies of the model, but does not state that the nine findings are themselves proved.
- **Techniques:** ref-resolve (References followed to the cited article or norm); versions (Original and updated InfoLEG versions kept with provenance); in-force (Five references to repealed articles found)
- **Approach (A, L1):** Follows each reference from the citing article to the cited norm across versions; nine findings (two unmatched references, five to repealed articles, two to historical decrees missing from the index) with passages and official links. Separate from the Argentine tax entry.
- First seen 2026-12-10, last checked 2026-12-12.

<a id="iccpr-lean"></a>
### iccpr-lean: ICCPR structure, five-text concordance and Article 4 derogation register in Lean 4

- **Who:** Łukasz Szoszkiewicz (lszoszk)
- **Jurisdiction / domain:** International (UN human rights treaty) – International Covenant on Civil and Political Rights: structure, limitation clauses, derogations under article 4
- **Corpus:** Certified true copy of the Covenant (base text) with the A/RES/2200(XXI) print as a variant layer; English, French, Russian, Spanish and Chinese authentic texts; UNTC derogation entries since 1976 and depositary notifications 2015–2026. Size: 53 articles, 134 paragraphs, 40 sub-paragraphs; 1,612 derogation notices; 92 theorems in 26 Lean files. Official source: yes (UN certified true copy, UNTC, depositary notifications).
- **Repository:** https://github.com/lszoszk/iccpr-lean – licence Apache-2.0, created 2026-12-10, last commit 2026-12-27, 2 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.23.0; Mathlib: no. Build: lake build; python3 tools/verify_all.py --without-gate. Status: GitHub Actions Verify Lean 4 Proofs & Provenance: success. Verdict: v0.1.0; 16 negative-control mutation fixtures and SHA-256 pinning of 35 data files.
- **Corpus and faults (as reported):** 53 articles; 41 references checked; 0 faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README v0.1.0 (10 Dec 2026). All 41 internal references resolve. The derogation register flags 15 notices naming a non-derogable provision; a blind second reading found a derogation in 2 (article 18). 19 date mismatches between depositary sources are logged.
- **Techniques:** ref-resolve (All 41 internal Covenant references proved to resolve); multilingual (Structure of five authentic texts compared marker by marker); source-fidelity (Certified true copy as base text; print variants logged); proved-vs-read (Notices naming article 4(2) are flags for reading, not findings)
- **Approach (A, L1):** One treaty as a tree: Lean proves all 41 internal cross-references resolve, that the hand-typed list of non-derogable provisions matches article 4(2), and that the five authentic texts share one structure (Chinese article 25 has one extra marker). A register of 1,612 derogation notices is checked for real provisions and dates and for agreement between the two depositary sources. It does not decide whether a derogation was lawful; notices naming article 4(2) provisions are flags for reading.
- Source: [Interactive explorer](https://lszoszk.github.io/iccpr-lean/)
- First seen 2026-12-10, last checked 2026-12-29.

<a id="ontario-lean-on-law"></a>
### lean-on-law: AI-run citation audit of Ontario law with a Lean 4 re-check

- **Who:** jaxson (GitHub)
- **Jurisdiction / domain:** Ontario (Canada) – Consolidated statutes (English and French) and regulations
- **Corpus:** e-Laws API, every current statute and regulation. Size: 3,084 current texts (857 statutes, 2,227 regulations); 70,166 sections parsed; 198,760 citations emitted to Lean; the published citation graph holds 2,376 texts and 33,939 citations; 5,812 Lean files, 31 MB. Official source: yes (Ontario e-Laws).
- **Repository:** https://github.com/jaxson/lean-on-law – licence MIT, created 2026-12-09, last commit 2026-12-09, 16 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.35.0; Mathlib: no. Build: lake build after the Python fetch and parse tools. Status: no CI runs on GitHub. Verdict: says plainly it is a citation audit, not a formalisation; version 2 corrected an example after outside criticism.
- **Corpus and faults (as reported):** 3,084 texts (857 statutes, 2,227 regulations); 33,939 references checked; n/a faults proved in Lean; 386 confirmed genuine; 386 found by reading. Basis: README, version 2, Numbers table (commit 3d1ff31, 2026-12-09). 1,390 citations flagged by script; 412 passed two AI readers; 386 held after a third AI check against the raw text (5 refuted, 21 undecided). Lean re-checks lookups; no person has reviewed the findings.
- **Techniques:** llm-extraction (Two AI readers triage flagged citations, a third checks raw text); ref-resolve (Lean re-checks each citation lookup); in-force (Citations to repealed or missing provisions kept as faults); proved-vs-read (Critique file says which criticisms of copied projects apply)
- **Approach (A, L1):** A script flags suspect citations, two independent AI readings triage them, and a third AI check against the raw e-Laws text keeps the survivors; Lean re-checks each lookup. A critique file lists which criticisms of the projects it copies also apply to it. Separate from the richardsondx Ontario entry.
- Source: [Found via the Legalese list (legal-formalization-resources)](https://github.com/legalese/legal-formalization-resources)
- Post: [@jaxson, 2026-12-09](https://x.com/jaxson/status/2130662134329536571) – Launch: 3,084 Ontario statutes and regulations, 198,760 references kernel-checked, 1,390 flagged, 412 confirmed by two AI readers.
- First seen 2026-12-10, last checked 2026-12-17.

<a id="russia-zakonlean"></a>
### zakonlean: the Constitution of the Russian Federation replayed through 157 edits and 20 laws

- **Who:** aidxhxr (GitHub, X)
- **Jurisdiction / domain:** Russian Federation – Constitution of the Russian Federation and its amendment history
- **Corpus:** Constitution of 1993 and every later change, with an article-by-day explorer. Size: 9,103 words in 1993, 13,093 today; 157 edits by 20 laws and decrees; 31 Lean files. Official source: official texts of the Constitution and amending acts, as stated in the README.
- **Repository:** https://github.com/aidxhxr/zakonlean – licence Apache-2.0, created 2026-12-11, last commit 2026-12-11, 62 commits, 1 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build (README). Status: no CI runs on GitHub. Verdict: readme reports 115 theorems and 0 sorry; not built here.
- **Corpus and faults (as reported):** 1 constitution; n/a references checked; n/a faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README (11 Dec 2026). Findings are descriptive (where words changed, which chapters were never touched); no fault count is given.
- **Techniques:** versions (157 edits replayed in order to rebuild the current text); source-fidelity (Every inserted word must be quoted from the amending law); ref-resolve (Quotations compile only if the article says those words on that day)
- **Approach (A, L1):** Dated versions: each edit must find the exact words it removes, and the replay has to equal the current official text. Every inserted word is quoted from the amending law. Theorems on the amendment procedure (which chapters can be changed, the term-limit wording in 1993 and 2020) are proved for the text, not for its meaning; the README says so. Same author on this map: Kazakhstan Constitution.
- Post: [@aidxhxr, 2026-12-11](https://x.com/aidxhxr/status/2131225834492973079) – Launch thread: 1993 text plus 157 edits from 20 laws and decrees must rebuild today's text character for character, or the build fails.
- First seen 2026-12-11, last checked 2026-12-11.

<a id="kazakhstan-atazanlean"></a>
### atazanlean: Kazakhstan's 1995 Constitution in nine redactions and the 2026 text

- **Who:** aidxhxr (GitHub)
- **Jurisdiction / domain:** Kazakhstan – Constitution of Kazakhstan (Russian and Kazakh) and its amendments
- **Corpus:** 1995 Constitution in nine redactions and the 2026 Constitution, in Russian and Kazakh. Size: 54 Lean files; 445 Russian edits (README); original supplies 7,301 of 9,834 words in 2023. Official source: adilet.zan.kz, the state register of legal acts.
- **Repository:** https://github.com/aidxhxr/atazanlean – licence none stated, created 2026-12-11, last commit 2026-12-11, 58 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build (README). Status: no CI runs on GitHub. Verdict: readme reports 318 theorems, tests and citations, 0 sorry; no licence file; not built here.
- **Corpus and faults (as reported):** 1 constitution; n/a references checked; n/a faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README (11 Dec 2026). 3,463 of 3,463 deliberately broken edits rejected; 23 of 445 Russian edits not found in any amending act, 17 of them punctuation only.
- **Techniques:** versions (Replays nine redactions letter by letter from the 1995 original); multilingual (Russian and Kazakh numbering and references compared on every redaction day); source-fidelity (Each change looked up in the act that made it); ref-resolve (Wrong cross-reference after renumbering found)
- **Approach (A, L1):** Same replay design as the Russian sister project, in two languages. Findings are proved statements about the text on given days: the unchangeable one-term clause does not protect itself, a referendum removed words called unchangeable, a cross-reference pointed to the wrong article for ten years. 23 of 445 Russian edits were not found in any amending act. A mutation test rejects all 3,463 broken edits. Same author on this map: Russian Federation Constitution (zakonlean).
- First seen 2026-12-11, last checked 2026-12-11.

<a id="uk-modikalch"></a>
### uk-lean-formalation: every UK Act on legislation.gov.uk checked by Lean namespaces

- **Who:** modikalch42-oss (GitHub)
- **Jurisdiction / domain:** United Kingdom – Acts in force (legislation.gov.uk)
- **Corpus:** Each provision becomes a Lean constant named after its citation; each cross-reference is a one-line check inside the citing provision's namespace. Size: 3,511 Acts with text in force; 412,488 internal cross-references; 4,863 Lean files (234 MB). Official source: legislation.gov.uk.
- **Repository:** https://github.com/modikalch42-oss/uk-lean-formalation – licence none stated, created 2026-12-10, last commit 2026-12-20, 9 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0 (README; no lean-toolchain file read); Mathlib: no. Build: lake build in lean/ (README). Status: no CI runs on GitHub. Verdict: hand-checked errors and precision per category in FINDINGS.md (not read in full); no licence file; very large.
- **Corpus and faults (as reported):** 3,511 Acts; 412,207 references checked; 5,199 faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-12 (commit 0f3b8e7). Rerun of 12 December 2026: the first run had lost Lean output on about 80 large Acts, so its totals under-counted. High-confidence findings carry a kernel-checked certificate (5,199 in 791 files), each re-checked against the XML by a script; hand-checked errors and per-category precision are in FINDINGS.md (not read in full here). Internal references only. Since 20 Dec 2026 the repository holds UK income-tax proofs; the README says the cross-reference check was retired (kept in history up to commit 0f3b8e7) and no longer states these counts.
- **Techniques:** ref-resolve (Unknown identifier means the cited provision does not exist); in-force (Repealed provisions carry a deprecated attribute); numbering (Duplicate declarations flag shared numbers)
- **Approach (A, L1):** Same idea as the US check, with a twist: Lean's own name resolution reads 'paragraph (a)' as a reader would, by trying the citing provision's namespace and then each enclosing one. Unknown names mean a missing target, deprecated names a repealed one, duplicate declarations a duplicated number.
- First seen 2026-12-11, last checked 2026-12-21.

<a id="france-frlean"></a>
### frLEAN: the French Constitution of 1958 replayed through 25 revision laws

- **Who:** paul-cch (GitHub)
- **Jurisdiction / domain:** France – Constitution of 4 October 1958 and its revisions
- **Corpus:** 1958 text from DILA, checked against the Journal officiel of 5 Oct 1958, replayed to the current text. Size: 370 edits across 24 dated versions and 25 revision laws; 27 Lean files. Official source: DILA; Conseil constitutionnel current text; Journal officiel.
- **Repository:** https://github.com/paul-cch/frLEAN – licence Apache-2.0, created 2026-12-10, last commit 2026-12-11, 19 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build. Status: GitHub Actions on the default branch: CI=success (2026-12-11). Verdict: CI green; README claims byte-for-byte match with the current official text.
- **Techniques:** versions (370 edits replayed across 24 dated versions); source-fidelity (Byte-for-byte match to the official current text); calc-properties (Amendment-route models for Arts. 89 and 11)
- **Approach (A, L1):** Edit replay with a table of provisions modelled in Lean (e.g. Art. 89 amendment procedure, the 1962 use of Art. 11, Art. 16 review thresholds), each linked to a decree or source extract. The readings are labelled as readings of the text, not rulings.
- First seen 2026-12-11, last checked 2026-12-12.

<a id="peru-leyes-pe"></a>
### leyes-pe: Peruvian legislation in Lean 4 with a live Congress bill monitor

- **Who:** Crafter Research (Lima)
- **Jurisdiction / domain:** Peru – Consolidated norms (SPIJ) and bills in Congress (SPLey)
- **Corpus:** 85 norms from the Ministry of Justice database with SHA-256 pins, plus a live monitor of bills. Size: 85 norms, 11,029 articles; 401 theorems (README). Official source: MINJUSDH SPIJ; Congreso SPLey.
- **Repository:** https://github.com/crafter-research/leyes-pe – licence MIT, created 2026-12-10, last commit 2026-12-21, 30 commits, 8 stars
- **Replication:** Lean not pinned in lean-toolchain (badge says 4.36); Mathlib: no. Build: lake build (README). Status: GitHub Actions on the default branch: verify=success (2026-12-12). Verdict: CI green; decide +kernel and omega, no native_decide, no sorry, per README; preregistration file in repo.
- **Corpus and faults (as reported):** 85 norms (11,032 articles); 2,848 references checked; 120 faults proved in Lean; 77 confirmed genuine; n/a found by reading. Basis: README of 2026-12-17 (figures of 2026-12-10). README table: 122 inconsistencies certified with evidence in Lean, of which 79 automatic findings confirmed and published and 43 withheld (artefact of the partial document DL-635 H682692 in SPIJ; 0 false positives published). Cross-references examined in the catalogue: 2,848 (2,817 proved live, 31 broken: 20 confirmed, 11 withheld); 271 more outside the catalogue. 14 logical/legal findings read in depth by three model families and checked as literal quotes in SPIJ. Total articles 11,029. The README now counts 120 certified inconsistencies, made up of 77 automatic findings published plus 43 withheld; articles modelled are now stated as 11,032 (the release dataset line still says 11,029).
- **Techniques:** source-fidelity (Official snapshot pinned with SHA-256); ref-resolve (Cross-references to in-force and repealed norms checked); in-force (Repealed references separated from valid ones)
- **Approach (A, L1):** Structural, arithmetic and textual facts about a pinned snapshot, plus a public observatory site. The README states the theorems are not legal advice and cites a preregistration.
- Post: [@CrafterStation, 2026-12-12](https://x.com/CrafterStation/status/2131569807854100565) – Says everything is public under MIT on official SPIJ/SPLey texts, with a public observatory site; certifies textual facts, not legal advice.
- Post: [@RaillyHugo, 2026-12-12](https://x.com/RaillyHugo/status/2131570655560925205) – Quote of the Crafter Research launch: a statute whose minimum fine exceeds its maximum, 17 collisions in pending bills, 453 theorems, open source observatory.
- Post: [@CrafterStation, 2026-12-12](https://x.com/CrafterStation/status/2131742366679630321) – v0.3.0: Congress bill tracker, Obsidian vault with 2,817 citations, legal hierarchy in Lean (401 theorems), web linter.
- First seen 2026-12-11, last checked 2026-12-22.

<a id="south-africa-rsa-lean"></a>
### rsa-lean: the Constitution of South Africa (and Botswana) on a shared Lean core

- **Who:** Zaangazowanie (GitHub)
- **Jurisdiction / domain:** South Africa; Botswana – Constitutions and amendment acts
- **Corpus:** All 14 chapters and schedules of the 1996 Constitution with 18 amendment Acts as dated changes; Botswana Constitution on the same kernel. Size: rsa-lean 29 Lean files; bw-lean 22; law-lean-core 9. Official source: official PDFs kept under sources/text.
- **Repository:** https://github.com/Zaangazowanie/rsa-lean – licence MIT, created 2026-12-11, last commit 2026-12-11, 25 commits, 2 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build (README). Status: GitHub Actions build: success (3 runs). Verdict: CI green on all three repositories.
- **Techniques:** versions (Amendment history as dated changes; text 'as at' any date); ref-resolve (Every reference resolves to an existing, in-force provision); source-fidelity (Models pinned to exact words by anchor checks); deontic-types (s 37 table of non-derogable rights and s 36 limitation structure modelled)
- **Approach (A, L2):** References resolve and are in force; the Eighteenth Amendment is replayed word for word; models of the s 74 majorities, the s 37 table of non-derogable rights, the s 36 limitation structure and separation of powers are pinned to exact words by anchors. The README calls it a formal model of the text, not legal advice.
- Source: [Botswana Constitution on the same kernel](https://github.com/Zaangazowanie/bw-lean)
- Source: [Shared kernel for national law](https://github.com/Zaangazowanie/law-lean-core)
- First seen 2026-12-11, last checked 2026-12-11.

<a id="venezuela-lean"></a>
### lean-venezuelan-law: the Official Gazette index and constitution in Lean 4

- **Who:** igBerroteran (GitHub)
- **Jurisdiction / domain:** Venezuela (Bolivarian Republic of) – Official Gazette index 1999 to 2026 and the Constitution
- **Corpus:** Index of Official Gazettes and summary-level references between them. Size: 7,247 numbered Gazettes (1999 to 2026); 1,130 Gazette-to-Gazette references checked; 124 numbering gaps for 232 unpublished extraordinary issues. Official source: gacetaoficial.gob.ve and public archives.
- **Repository:** https://github.com/igBerroteran/lean-venezuelan-law – licence MIT, created 2026-12-11, last commit 2026-12-11, 1 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build. Status: GitHub Actions Lean 4 Kernel Check: success. Verdict: CI green; all numbers generated from results/counts.json.
- **Corpus and faults (as reported):** 7,247 Gazettes; 1,130 references checked; n/a faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README (11 Dec 2026). 975 references resolved; 16 acts cite unpublished extraordinary Gazettes; 124 verified numbering gaps.
- **Techniques:** numbering (124 gaps in the Gazette sequence proved); ref-resolve (1,130 Gazette references checked by the kernel); source-fidelity (Counts rendered from a results file, none typed by hand)
- **Approach (A, L1):** Numbering gaps and Gazette-to-Gazette citations proved in the kernel; 16 official acts cite extraordinary Gazettes that are not published, which the README reads as proof those issues exist. The reading goes beyond what Lean proves.
- First seen 2026-12-11, last checked 2026-12-11.

<a id="pakistan-lean"></a>
### Lean Pakistani Law: federal statutes, the 1973 Constitution and a state-machine model

- **Who:** BuildIndus (GitHub)
- **Jurisdiction / domain:** Pakistan – Federal statutes and the 1973 Constitution (to the 27th Amendment)
- **Corpus:** Pakistan Code instruments and the National Assembly text of the Constitution; second layer models the 27th-Amendment constitution as a state machine; third layer encodes the operative rules of federal statutes below verbatim quotes from the official PDF. Size: 962 federal statutes, 38,962 sections, 138,659 subdivisions; 530 constitutional entries; 29,845 cross-references; 685 of the 962 statutes cited in 79 hand-written rule modules (71.2%); about 198,400 lines of hand-written Lean. Official source: pakistancode.gov.pk; National Assembly PDFs.
- **Repository:** https://github.com/BuildIndus/PakistanLawFormalized – licence MIT, created 2026-12-10, last commit 2026-12-11, 34 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.23.0; Mathlib: no. Build: lake build (README). Status: no CI runs on GitHub. Verdict: README: core Lean, zero sorry, zero custom axioms; not built here.
- **Corpus and faults (as reported):** 962 statutes; 29,845 references checked; n/a faults proved in Lean; 8 confirmed genuine; n/a found by reading. Basis: README of 2026-12-12 (commit c6abc26, committed 2026-12-11). 8 of 8 constitutional faults confirmed in both official PDFs, per the README; 5,862 of 5,862 verbatim quotes found on their cited PDF page; statute-level fault counts not copied here. The 6,912 hand-written theorems (6,325 public, 587 private; 0 axioms) prove properties of each module's encoding; the README says the step from quote to encoding is a human reading, reviewed but not machine-checked.
- **Techniques:** ref-resolve (Internal and cross-statute references checked); numbering (Numbering gaps proved); open-texture (Interpretive regimes and court postures as explicit parameters); source-fidelity (5,862 of 5,862 quotes found on the cited PDF page by a verifier script); calc-properties (Boundary theorems: last lawful day, first rupee over a ceiling)
- **Approach (A, L1):** Layer 1: fault lists, numbering gaps and cross-statute references proved. Layer 2 anchors 86 excerpts across 33 articles and proves reachability of outcomes under four interpretive regimes and three court postures, which is a framework (route C) built on top of a structural layer. Layer 3 (Statutes) has 79 hand-written modules that encode rates, thresholds, limitation clocks, penalty bands and quorums of federal statutes, each below a verbatim quote, with boundary theorems and proved drafting anomalies in the printed text; it does not track later amendments or case law.
- First seen 2026-12-11, last checked 2026-12-12.

<a id="colombia-cgarciae"></a>
### lean-colombian-law: Colombian statutes

- **Who:** cgarciae (GitHub)
- **Jurisdiction / domain:** Colombia – Colombian statutes with extracted citations
- **Corpus:** Colombian statute texts, citations extracted. Size: 441 Lean files (6.2 MB). Official source: yes.
- **Repository:** https://github.com/cgarciae/lean-colombian-law – licence MIT, created 2026-12-11, last commit 2026-12-11, 2 commits, 8 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: see README. Status: GitHub Actions CI: success. Verdict: CI green.
- **Techniques:** ref-resolve (citations extracted and checked); calc-properties (statutory proofs and cliff simulator named in README)
- **Approach (A, L1 + L3 (claimed)):** README promises structure, citations and statutory proofs plus a web explorer, a tax-cliff simulator and a bill linter. CI on GitHub Actions green; classification from README and description only.
- Post: [@cgarciae88, 2026-12-11](https://x.com/cgarciae88/status/2131271243672559678) – Post says the author had a model formalise Colombian law (text truncated in the search view).
- First seen 2026-12-11, last checked 2026-12-11.

<a id="israel-open-law-book"></a>
### lean-israeli-law: Israel's Open Law Book

- **Who:** kaminskypavel (GitHub)
- **Jurisdiction / domain:** Israel – Israeli consolidated laws and regulations (Hebrew Wikisource)
- **Corpus:** Open Law Book of Hebrew Wikisource, 1 Dec 2026 snapshot. Size: 6,204 laws and regulations. Official source: no (Hebrew Wikisource; the README says the official text is the one published in Reshumot).
- **Repository:** https://github.com/kaminskypavel/lean-israeli-law – licence Apache-2.0, created 2026-12-11, last commit 2026-12-13, 32 commits, 54 stars
- **Replication:** Lean leanprover/lean4:v4.23.0; Mathlib: no. Build: see README. Status: GitHub Actions CI: success. Verdict: CI green.
- **Corpus and faults (as reported):** 6,204 laws and regulations; 264,846 references checked; 1,287 faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-13 (commit f2595bb). 1,287 references point to something the book does not hold (450 internal, 598 to other laws, 239 to sections of other laws); 4,239 borrowed definitions not found in the cited law are counted separately, and 72 further entries are listed as not faults because the text exists outside the book. The source is Wikisource, not the official Reshumot text. A person compared only four faults with other published copies: one is an error in the law, two are Wikisource typos, one is open.
- **Techniques:** ref-resolve (unresolved references proved by decide +kernel); source-fidelity (states that text is Wikisource, not official); proved-vs-read (only four faults checked by a person, says README)
- **Approach (A, L1):** Follows the Lexifina template. One Lean file per law; unresolved references are stated as theorems proved with decide +kernel. Text is Wikisource, not the official Reshumot text; the README says a person checked only four faults.
- Post: [@KaminskyPavel, 2026-12-11](https://x.com/KaminskyPavel/status/2131380553287122991) – Launch: all 6,204 Israeli laws and regulations in Lean.
- Post: [@KaminskyPavel, 2026-12-11](https://x.com/KaminskyPavel/status/2131380557280072191) – 264,846 cross-references checked.
- Post: [@KaminskyPavel, 2026-12-12](https://x.com/KaminskyPavel/status/2131700400344449268) – Hebrew post: says he moved the whole Israeli book of laws into Lean with Claude's help and promises 'funny things' in the thread; a reply from @liveknesset points to a git repository of Israeli laws and Knesset bills (not Lean) and suggests checking pending bills too.
- Post: [@KaminskyPavel, 2026-12-12](https://x.com/KaminskyPavel/status/2131700451272015901) – Author links the open-source repository under his announcement thread.
- Post: [@liveknesset, 2026-12-12](https://x.com/liveknesset/status/2131726048064844214) – Knesset bills tracker keeps the statute book as a git repository with bills as pull requests; proposes checking pending bills in Lean too.
- Post: [@KaminskyPavel, 2026-12-12](https://x.com/KaminskyPavel/status/2131700435006488796) – Thread example: a penalty section still cited though repealed in 2014.
- Post: [@KaminskyPavel, 2026-12-12](https://x.com/KaminskyPavel/status/2131700444850512234) – Thread example: traffic regulations still list states that no longer exist.
- Post: [@KaminskyPavel, 2026-12-12](https://x.com/KaminskyPavel/status/2131700448461791523) – Link to the site of the Open Law Book checked in Lean.
- Post: [@KaminskyPavel, 2026-12-12](https://x.com/KaminskyPavel/status/2131700432544157958) – Thread item 5: a Penal Law offence (possessing a stamp-forging device, up to 7 years) shown on the Lean-checked site.
- First seen 2026-12-11, last checked 2026-12-19.

<a id="china-ctf714"></a>
### lean-china-law: central PRC statutes (ctf714)

- **Who:** ctf714 (GitHub)
- **Jurisdiction / domain:** China – Central PRC statutory law, Legislation Law hierarchy
- **Corpus:** Central PRC statutes. Size: 33 Lean files (4.9 MB). Official source: yes.
- **Repository:** https://github.com/ctf714/lean-china-law – licence MIT (code) / CC0-1.0 (data), created 2026-12-11, last commit 2026-12-11, 6 commits, 4 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: see README. Status: GitHub Actions CI: success. Verdict: CI green.
- **Techniques:** ref-resolve (cross-tier reference proofs); conflicts (hierarchy of norms modelled as a partial order)
- **Approach (A, L1 + L2 (claimed)):** Models the hierarchy of the Legislation Law as a partial order and checks cross-tier references; CI also runs an axiom audit. Licence not detected (NOASSERTION). Classified from README only.
- **To do:** Read licence file; open core .lean to check hierarchy proofs.
- Post: [@mingrilengyue, 2026-12-11](https://x.com/mingrilengyue/status/2131331445880959373) – 1,327 central acts, 55,026 articles, 11,252 proved references, 165 kernel-proved faults, 98.3% precision claimed.
- First seen 2026-12-11, last checked 2026-12-12.

<a id="slovakia-mikusat"></a>
### lean-slovak-law: Zbierka zákonov SR

- **Who:** MartinMikusat (GitHub)
- **Jurisdiction / domain:** Slovakia – Slovak consolidated acts, regulations, decrees, constitutional laws
- **Corpus:** Slov-Lex consolidated texts. Size: 4,865 active instruments; 434 Lean files (259 MB). Official source: yes.
- **Repository:** https://github.com/MartinMikusat/lean-slovak-law – licence None, created 2026-12-10, last commit 2026-12-11, 22 commits, 7 stars
- **Replication:** Lean leanprover/lean4:v4.23.0; Mathlib: no. Build: see README. Status: GitHub Actions CI: success. Verdict: CI green; no licence.
- **Techniques:** ref-resolve (non-membership proofs for references); proved-vs-read (stratified precision audit named in README); calc-properties (Labour Code pilot)
- **Approach (A, L1 + L3 pilot):** Core Lean only. Claims kernel-certified non-membership proofs, a stratified precision audit and a Labour Code pilot at L3. Latest runs mixed (one cancelled, the Pages deploy failing). No licence.
- Post: [@0xpatrik, 2026-12-14](https://x.com/0xpatrik/status/2132534891967561910) – Reply sharing the Slovak repository; no new figures.
- First seen 2026-12-11, last checked 2026-12-15.

<a id="saskatchewan-richardsondx"></a>
### lean-saskatchewan-law

- **Who:** richardsondx (GitHub)
- **Jurisdiction / domain:** Saskatchewan (Canada) – Provincial Acts and regulations
- **Corpus:** Freelaw consolidations of the King's Printer. Size: 24 Lean files (6.3 MB). Official source: yes.
- **Repository:** https://github.com/richardsondx/lean-saskatchewan-law – licence MIT, created 2026-12-10, last commit 2026-12-28, 47 commits, 1 stars
- **Replication:** Lean leanprover/lean4:v4.23.0; Mathlib: no. Build: see README. Status: GitHub Actions CI: success. Verdict: CI green.
- **Techniques:** ref-resolve (kernel-proved cross-references); source-fidelity (official consolidation as data)
- **Approach (A, L1):** Same template as the Canadian federal project: law as data with a kernel-proved reference layer. Licence detection NOASSERTION. Same author on this map: Lean Canadian Law; Lean Ontario Law; Lean Alberta Law; Lean British Columbia Law; lean-manitoba-law.
- First seen 2026-12-11, last checked 2026-12-11.

<a id="manitoba-richardsondx"></a>
### lean-manitoba-law (C.C.S.M.)

- **Who:** richardsondx (GitHub)
- **Jurisdiction / domain:** Manitoba (Canada) – Provincial Acts and consolidated regulations, English and French
- **Corpus:** Continuing Consolidation of the Statutes of Manitoba. Size: 47 Lean files (12.7 MB). Official source: yes.
- **Repository:** https://github.com/richardsondx/lean-manitoba-law – licence MIT, created 2026-12-10, last commit 2026-12-23, 31 commits, 3 stars
- **Replication:** Lean leanprover/lean4:v4.23.0; Mathlib: no. Build: see README. Status: GitHub Actions CI: success. Verdict: CI green.
- **Techniques:** ref-resolve (kernel-proved reference layer); multilingual (English and French titles)
- **Approach (A, L1):** Provincial instance of richardsondx's Canadian project, bilingual banner, kernel-proved reference layer. Same author on this map: Lean Canadian Law; Lean Ontario Law; Lean Alberta Law; Lean British Columbia Law; lean-saskatchewan-law.
- First seen 2026-12-11, last checked 2026-12-11.

<a id="iceland-legalcode"></a>
### lean-icelandic-law: Lagasafn 158a

- **Who:** legalcode-md (GitHub)
- **Jurisdiction / domain:** Iceland – Icelandic laws and regulations
- **Corpus:** Lagasafn 158a (1 Oct 2026) with regulations. Size: 1,724 laws, 777 acts, 3,303 regulations; 871 Lean files (192 MB). Official source: yes.
- **Repository:** https://github.com/legalcode-md/lean-icelandic-law – licence CC BY-NC 4.0, created 2026-12-10, last commit 2026-12-10, 1 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: see README. Status: GitHub Actions CI: success. Verdict: CI green.
- **Techniques:** ref-resolve (references and relations checked); source-fidelity (single frozen official release)
- **Approach (A, L1):** README (Icelandic): Lean kernel verifies positions, references, relations, counts and faults; built on one frozen release of the law book.
- First seen 2026-12-11, last checked 2026-12-11.

<a id="finland-docceri"></a>
### finnishlawlean: Finlex consolidated legislation

- **Who:** docceri (GitHub)
- **Jurisdiction / domain:** Finland – Finnish-language Finlex consolidated legislation
- **Corpus:** Finlex XML snapshot of 9 Dec 2026. Size: 65 Lean files (9 MB). Official source: yes.
- **Repository:** https://github.com/docceri/finnishlawlean – licence None, created 2026-12-10, last commit 2026-12-10, 4 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.19.0; Mathlib: no. Build: see README. Status: Workflow 'Finlexin kuukausipäivitys' (monthly cron + manual): only run is a manual one, 2026-12-10, success; no push/PR build, so not counted (CI judge, 12 Dec 2026). Verdict: no CI to observe; no licence.
- **Techniques:** ref-resolve (reference audit of Finlex); source-fidelity (XML snapshot released with results)
- **Approach (A, L1):** Cross-reference audit credited to the Dutch project of Ruben de Groot; catalogue and findings on Pages. Only the Pages deployment appears in CI; no Lean CI; no licence.
- First seen 2026-12-11, last checked 2026-12-11.

<a id="lithuania-friebay"></a>
### LtLaw: nine Lithuanian codes

- **Who:** Friebay (GitHub)
- **Jurisdiction / domain:** Lithuania – Nine core codes and acts
- **Corpus:** Official e-TAR consolidated texts. Size: 9 codes (5,184 articles, 1,910 references) plus 4 further acts in Lean; Python pipeline run over 2,064 base and approval acts (26,408 articles, 21,308 references) and 10,343 amending laws (69,473 articles, 92,332 references). Official source: yes.
- **Repository:** https://github.com/Friebay/lt-law – licence MIT, created 2026-12-10, last commit 2026-12-12, 40 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: see README. Status: no CI runs. Verdict: no CI to observe.
- **Corpus and faults (as reported):** 26,408 articles in 2,064 base acts (pipeline run); n/a references checked; 12 faults proved in Lean; 12 confirmed genuine; n/a found by reading. Basis: README of 2026-12-12 (commit 7c8a4a9). 12 broken references (to repealed articles or parts), each hand-checked against the official e-TAR text and proved in Lean; the README says the theorem proves a statement about the text as read, and that the reading was checked. The Lean part covers the 9 codes and 4 more acts; the pipeline over all in-force laws is Python. Adjudication of temporal candidates is now reported as finished (batches 1-9): 12,083 candidates, 2,409 genuine, most artefact mechanisms identified and fixed. Semantic layer: 2 verified impossible dates and 22 hand-checked dead definitions.
- **Techniques:** ref-resolve (kernel theorems for references); in-force (references to repealed articles or parts; temporal check of target validity)
- **Approach (A, L1):** Experiment inspired by the Italian DVNS and Lexifina projects; kernel theorems for cross-references and for broken references found by a Python pipeline run over all in-force Seimas laws, with a temporal check on repealed targets. Each error was hand-checked against the official text. No CI.
- First seen 2026-12-11, last checked 2026-12-13.

<a id="denmark-ainders"></a>
### lean-danish-law (Ainders)

- **Who:** joangorting / Ainders (GitHub)
- **Jurisdiction / domain:** Denmark – Danish laws and executive orders
- **Corpus:** Retsinformation catalogue entries, in force on 10 Dec 2026 (five main document types); v2 also lints 10 bills introduced in 2026-27. Size: 10,142 laws and orders; 154,055 paragraphs; 16,514 Lean files (v1.0.1) plus 77 for v2.0.0. Official source: yes.
- **Repository:** https://github.com/joangorting/lean-danish-law – licence MIT, created 2026-12-10, last commit 2026-12-11, 6 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.33.1; Mathlib: no. Build: see README. Status: GitHub Actions 'Verify Lean Core, Source Audit & Tamper Controls': success on the default branch (latest runs, 2026-12-11). Verdict: CI green.
- **Corpus and faults (as reported):** 10,142 in-force instruments (154,055 paragraphs); n/a references checked; n/a faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-12 (commit da4d744, committed 2026-12-11). Raw structural mismatches of 4,369 internal and 2,860 cross-instrument references are reported; the README says they are not in themselves legal errors (staged entry into force, transitional clauses, later amending orders). v2 adds 68 kernel-proved structural enabling-clause (hjemmel) mismatches, which the README says are not ultra vires faults. Not triaged by a lawyer; a 20-case spot-check of the enabling-clause parser found no errors.
- **Techniques:** ref-resolve (kernel-checked reference theorems); source-fidelity (source audit and tamper controls in CI); versions (staged entry into force and commencement versus effect dates modelled); calc-properties (2026 tax and benefit cliffs proved in exact integer arithmetic)
- **Approach (A, L1):** Second Danish project (different author from the earlier UALNT entry). Core Lean 4; 33,991 kernel-checked theorems in v1.0.1; v2.0.0 (11 Dec 2026) adds 723 theorems in six packages (staged entry into force, 2026 tax and benefit rules in exact integer arithmetic, subsection-shift rewriting, realm partition, enabling-clause check, definitions atlas), with 19 tamper controls; CI adds a tamper-control and source audit. Done with AI assistants. The README says structural hits are not in themselves legal errors (staged entry into force, transitional rules).
- First seen 2026-12-11, last checked 2026-12-12.

<a id="croatia-sime443"></a>
### lean-croatian-law: dated statute index

- **Who:** sime443 (GitHub)
- **Jurisdiction / domain:** Croatia – Croatian national legislation
- **Corpus:** Narodne novine editions as of 10 Dec 2026. Size: 7,112 records; 42 Lean files. Official source: yes.
- **Repository:** https://github.com/sime443/lean-croatian-law – licence None, created 2026-12-10, last commit 2026-12-10, 1 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.8.0; Mathlib: no. Build: see README. Status: GitHub Actions CI: success. Verdict: CI green; no licence.
- **Techniques:** ref-resolve (article and paragraph references checked); versions (dated index with later changes)
- **Approach (A, L1):** Dated index with source evidence and article-level citation checks. Toolchain pinned to Lean v4.8.0, much older than the other projects.
- First seen 2026-12-11, last checked 2026-12-11.

<a id="nepal-sambidhancheck"></a>
### Sambidhancheck: Constitution of Nepal 2072

- **Who:** pratikkuikel (GitHub)
- **Jurisdiction / domain:** Nepal – Constitution of Nepal and both amendments
- **Corpus:** Constitution text and amendments against official texts. Size: 84 Lean files. Official source: yes.
- **Repository:** https://github.com/pratikkuikel/sambidhancheck – licence Apache-2.0, created 2026-12-10, last commit 2026-12-10, 11 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: see README. Status: GitHub Actions: only pages build and deployment; no Lean build. Verdict: no Lean build in CI (the only workflow publishes the website).
- **Techniques:** source-fidelity (letter-by-letter replay against official texts); versions (amendments replayed)
- **Approach (A, L0):** Replays the constitution and its amendments letter by letter and compares them with official texts; the README says it checks wording, not meaning. Fits the constitution-replay pattern of the Russia and Kazakhstan projects.
- First seen 2026-12-11, last checked 2026-12-12.

<a id="italy-calculemus"></a>
### calculemus_lean_it: errors in Italian law

- **Who:** MorkMindy74 (GitHub)
- **Jurisdiction / domain:** Italy – Errors in force Italian legislation
- **Corpus:** Official text of Italian laws in force: state corpus (Normattiva), regional laws and references to EU law. Size: The tools found 21,960 candidates; 69 errors published after hand reading; 8 .lean files. Official source: yes.
- **Repository:** https://github.com/MorkMindy74/calculemus_lean_it – licence MIT, created 2026-12-10, last commit 2026-12-11, 3 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.35.0; Mathlib: no. Build: see README. Status: no CI runs. Verdict: no CI to observe.
- **Corpus and faults (as reported):** n/a units; n/a references checked; n/a faults proved in Lean; n/a confirmed genuine; 69 found by reading. Basis: README of 2026-12-12 (commit 4c44343, committed 2026-12-11). 69 published errors, each read by hand with a link to the official text and a Lean theorem: 14 impossible dates, 34 repeated words, 1 double article number, 9 references to repealed articles, 6 to repealed paragraphs, 1 to a repealed EU act, 4 regional references to state rules already repealed. The first count of 3,316 was withdrawn on 11 Dec 2026 after an independent review. Readers on the new samples were language models, spot-checked; Wilson lower bounds for the reference classes are 0.10, 0.07 and 0.07 (publication threshold 0.90). The README says Lean does not decide whether a reference is an error; that is by reading.
- **Techniques:** ref-resolve (references to repealed articles); in-force (repeal effective at the check date; calendar of future repeals kept apart from errors); proved-vs-read (Lean proves the rule on extracted facts; whether a reference is an error is decided by reading); llm-extraction (samples read by language-model readers, spot-checked)
- **Approach (A, L1):** Looks for impossible dates, repeated words, duplicate article numbers and references to repealed provisions, with a Lean theorem for each published error. On 11 Dec 2026 the project withdrew its first count of 3,316 errors after an independent review showed many references still work, added legal filters, and now publishes only the 69 cases read one by one; the 623 'will break' entries became a calendar of future repeals (986 at the last check). On fresh samples only 8 of 40 article references, 5 of 30 paragraph references and 5 of 30 regional references were true errors, so no class of references is published whole. The README says Lean proves the rule on the extracted facts and that whether a reference is an error is decided by reading. No CI.
- First seen 2026-12-11, last checked 2026-12-12.

<a id="germany-julibd"></a>
### lean-german-law (JuliBD)

- **Who:** Julian D. (X: @JulianD58219936)
- **Jurisdiction / domain:** Germany – German federal statutes
- **Corpus:** Federal statutes, 6,153 statutes. Size: 6,153 statutes, 109k norms, 220k cross-references (as the post states). Official source: yes.
- **Repository:** https://github.com/JuliBD/lean-german-law – licence MIT, created 2026-12-10, last commit 2026-12-10, 2 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: see README. Status: no CI runs. Verdict: no CI to observe.
- **Techniques:** ref-resolve (220k cross-references audited, per post); llm-extraction (built by a model in one session)
- **Approach (A, L1):** Built with a model in one session; post says the audit ran in 37 seconds and found bugs in brand-new 2026 laws. MIT; no CI.
- Post: [@JulianD58219936, 2026-12-11](https://x.com/JulianD58219936/status/2131158712765063414) – Reports a Lean verifier over all German federal statutes written with a model and found live bugs in 2026 laws.
- Post: [@JulianD58219936, 2026-12-11](https://x.com/JulianD58219936/status/2131304611050827855) – Reply giving the repository link.
- First seen 2026-12-11, last checked 2026-12-11.

<a id="poland-kardas"></a>
### polish-law-lean: agent reading of all Polish statutes in force, selected findings in Lean

- **Who:** Mateusz Kardaś (@jestlato)
- **Jurisdiction / domain:** Poland – Polish statutes in force and regulations issued under them: dangling references, lapsed delegations, missing regulations, stale EU references, database metadata
- **Corpus:** All Polish statutes in force and their implementing regulations, snapshot of 11 Dec 2026, with ISAP/ELI metadata. Size: 1,169 of 1,177 statutes in force read in full (8 have no text in the official API); Lean files and size no longer stated (README). Official source: yes (ISAP / ELI API).
- **Repository:** https://github.com/mateuszkardas/polish-law-lean – licence MIT, created 2026-12-11, last commit 2026-12-22, 5 commits, 47 stars
- **Replication:** Lean not stated; Mathlib: no. Build: cd lean && lake build (Lean 4.36, no dependencies, README says about 3 s). Status: no CI runs. Verdict: not built; no CI.
- **Corpus and faults (as reported):** n/a statutes in force; n/a references checked; n/a faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-13, later version (commit 8a146d9). Confirmed by Claude reading the provision, its amendment history and the transitional provisions; the README says none of it has been reviewed by a lawyer: 51 dangling references, 153 internal defects (105 minor), 27 defects described by a court and still in the text (15 minor), 30 stale EU references, 22 regulations without basis, 21 missing regulations, plus metadata errors (50 + 41). Only selected findings are in Lean, as theorems over dates taken from the official data, and Lean does not check that those dates are right. The README gives no overall total, so none is shown here.
- **Techniques:** llm-extraction (agent pipeline of several models reads every statute); ref-resolve (dangling references over ELI data proved by decide); in-force (repeal and basis status checked on snapshot date); proved-vs-read (most defect classes found by reading; selected ones stated in Lean)
- **Approach (A, L1):** Multi-model agent pipeline finds drafting defects by reading; each finding was checked by an LLM against text and history, none by a lawyer. Lean only checks dated facts over the ELI data (target repealed on a date, delegation without regulation), proved by decide.
- Post: [@jestlato, 2026-12-11](https://x.com/jestlato/status/2131494968338641242) – Agents read every Polish statute in force in about a day; work split across several models to keep cost down.
- Post: [@jestlato, 2026-12-11](https://x.com/jestlato/status/2131492997883642170) – Links the repo and a Polish blog post with the main findings and amendment histories.
- First seen 2026-12-12, last checked 2026-12-24.

<a id="italy-lorenzo"></a>
### lean-italian-law: Constitution, codes, all state and regional acts on Normattiva

- **Who:** ls-lorenzo97 (GitHub)
- **Jurisdiction / domain:** Italy – Italian state law since 1861 and the laws of 20 Regions and 2 autonomous Provinces; the 48 codes read in depth
- **Corpus:** 256,926 acts indexed; 97,951 acts in force checked; 903,561 references judged. Size: 2,071 Lean files (169.8 MB). Official source: yes (Normattiva and regional bulletins).
- **Repository:** https://github.com/ls-lorenzo97/lean-italian-law – licence MIT, created 2026-12-11, last commit 2026-12-28, 58 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build (very large generated corpus). Status: Workflow 'checks' (checks.yml) on push to main and pull_request: leanprover/lean-action build plus axiom audits; latest main run 15 Dec 2026 success (judged by hand under CI rules, 16 Dec 2026). Verdict: CI green.
- **Corpus and faults (as reported):** 97,925 acts in force; 905,557 references checked; 39,652 faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-28 (commit 3c35daa). 39,652 references to repealed or absent text (26,052 state, 13,600 regional; 36,243 in all a day earlier); 31,891 cases reported apart and not counted, 11,852 of them covered by a redirect clause. A separate random sample of 200 state references read by Claude found 93 broken references in a rule that still has legal effect, 92 of them still counted (45.5% of the state count, 95% interval 38.8%-52.4%); references found after the sample was drawn are not in that estimate, and the regional references are not sampled.
- **Techniques:** ref-resolve (893,682 references judged by the kernel); in-force (repealed targets distinguished from absent ones); numbering (act, article and comma structure as data)
- **Approach (A, L1):** Lexifina template on the largest corpus seen so far: references to repealed or absent text stated as theorems and proved; 179,989 theorems using no axiom beyond propext. Separates redirect-clause cases from faults.
- Post: [@LoreSch97, 2026-12-14](https://x.com/LoreSch97/status/2132442928710660602) – Launch thread (Italian): 256,926 acts as structured data in Lean; modelled on the US and Canadian repos; asks for a lawyer to verify.
- Post: [@LoreSch97, 2026-12-14](https://x.com/LoreSch97/status/2132442940861804760) – Launch thread (Italian): 256,926 acts as structured data in Lean; modelled on the US and Canadian repos; asks for a lawyer to verify.
- Post: [@LoreSch97, 2026-12-28](https://x.com/LoreSch97/status/2137476271009337477) – Author points to the repository in a reply to another Italian project that keeps the statutes as versions in Git.
- First seen 2026-12-12, last checked 2026-12-29.

<a id="philippines-suri-batas"></a>
### Suri Batas: Philippine law checked against itself in Lean

- **Who:** marrielserinas (GitHub)
- **Jurisdiction / domain:** Philippines – Philippine Codes and Republic Acts: dated provision histories, amendment replay, citation graph
- **Corpus:** Pilot corpus of 5,107 provisions. Size: 58 Lean files (20.6 MB). Official source: yes (stated).
- **Repository:** https://github.com/marrielserinas/lean-saligang-batas – licence none stated, created 2026-12-11, last commit 2026-12-11, 44 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: bash tools/audit.sh. Status: GitHub Actions on the default branch: build=success (2026-12-11). Verdict: CI green.
- **Techniques:** versions (amending laws replayed as proved edits); ref-resolve (citation graph checked over pilot corpus)
- **Approach (A, L1):** Explicitly modelled on India's leanvidhan, Mexico and Lexifina: amendments replayed as proved edits, references checked, only confirmed defects to be published. README says human review gates are still open and no lawyer has reviewed it.
- **To do:** No LICENSE file; README says review gates G1–G5 outstanding.
- First seen 2026-12-12, last checked 2026-12-12.

<a id="texas-cole"></a>
### texas-law-lean: Texas Constitution and codes, with lean-law-core and lean-caselaw

- **Who:** Carter Cole (@CarterCole; GitHub neopunisher, CarterCole)
- **Jurisdiction / domain:** United States (Texas) – Texas Constitution and 30 codes; Harris County Code; City of Houston Charter and Code of Ordinances; Texas case law (separate repo); 33 Supreme Court of Texas decisions of 4 Dec 2026
- **Corpus:** 31 state codes (fetched 10 Dec 2026), 4,984 chapters, 123,382 sections, 125,760 tagged cross-references; City of Houston Charter and 47 chapters of the Code of Ordinances (Municode print, through Supplement No. 92, which the source marks 'not an official copy'); Harris County Code (fetched 10 Dec 2026); case law from CourtListener bulk data in CarterCole/lean-caselaw. Size: State: 31 codes, 123,382 sections. Houston: 162 Charter sections, 5,027 Code sections. Harris County: 2,560 provisions in 24 chapters with text. Official source: yes (Texas Legislature files).
- **Repository:** https://github.com/neopunisher/texas-law-lean – licence MIT, created 2026-12-11, last commit 2026-12-24, 100 commits, 1 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build; counts recomputed by #guard in TxLaw/Check.lean. Status: GitHub Actions lake build: success. Verdict: CI green; rules blocks written and reviewed by AI agents, no lawyer review.
- **Corpus and faults (as reported):** 123,382 sections and articles; 125,739 references checked; 19 faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-24 (commit 88588d2). State codes: 19 references name no section or chapter of the cited code; each is read against the text in the README. Houston: 184 Code section citations (186 before), 2 Charter citations and 19 state-code citations name nothing (proved by the kernel). Harris County: 9 links into the state codes name no section or chapter (proved), and 41 internal links name an anchor the code does not have. The rule layer grew to 378 blocks and 7,009 theorems (161 and 3,877 the day before); open case-law questions are left as unproved stubs. Blocks and norm readings are machine-written and not reviewed by a lawyer.
- **Techniques:** ref-resolve (125,739 state references checked, 19 name nothing; Houston and Harris citations checked the same way); numbering (chapter and section counts recomputed by #guard; Houston out-of-range and duplicate labels listed); deontic-types (shared core defines must, must not, may, need not; Harris norm layer with 31 kinds); calc-properties (theft grading: every set of facts gets a grade, proved); procedure (deadlines, votes and waiting periods among the 161 rules blocks); open-texture (judgment standards as Bool inputs; open case-law questions as stubs); conflicts (theft block proves the text gives two grades for one set of facts (e_gives_two_grades); Harris and Houston blocks prove conflicts in the text)
- **Approach (A, L3):** Lexifina template for a US state, with additions: lean-law-core, a shared core merged from the US, Canadian and Texas projects, and lean-caselaw (court hierarchy, case and statute citations). 161 rules blocks in 30 state codes state operative rules over typed facts, with open case-law questions as stubs. The same checks now cover the Houston Charter and Code (reference proofs; rules written out for 3,439 of 4,435 live sections) and Harris County Code (reference proofs, 120 rules blocks, and a norm layer of 14,760 norms). 33 Supreme Court of Texas decisions are formalized as cases. Blocks and cases were written and reviewed by AI agents; no person has checked them.
- **To do:** Open case-law questions are stubs that use sorry (994 theorems depend on sorryAx, all of them CaseLaw settled stubs); rules blocks, norms and the 33 case formalizations are written by AI agents and not reviewed by a lawyer or any person.
- Source: [Correction requested by the maintainer (issue #5)](https://github.com/lszoszk/lean-law-map/issues/5)
- Source: [lean-caselaw: court decisions and citations in Lean (same author)](https://github.com/CarterCole/lean-caselaw)
- Post: [@CarterCole, 2026-12-11](https://x.com/CarterCole/status/2131405378122342435) – Announces texas-law-lean.
- Post: [@CarterCole, 2026-12-11](https://x.com/CarterCole/status/2131447644996382729) – Says the project goes beyond structure to definitions and checks.
- Post: [@CarterCole, 2026-12-11](https://x.com/CarterCole/status/2131482502762266841) – Asks people formalising law in Lean to use his shared core, lean-law-core; accepting pull requests.
- Post: [@CarterCole, 2026-12-11](https://x.com/CarterCole/status/2131487460467060891) – Proposes to Lexifina a common set of law definitions.
- Post: [@CarterCole, 2026-12-15](https://x.com/CarterCole/status/2132619368580423924) – Explains that case facts are compiled into Lean and proofs check that they yield the court's outcome (example: a 2013 Court of Criminal Appeals case).
- First seen 2026-12-12, last checked 2026-12-25.

<a id="india-pramana-satyam"></a>
### Pramana: Indian Constitution and central Acts in Lean (Lexifina design)

- **Who:** sk1122 (GitHub)
- **Jurisdiction / domain:** India – Constitution of India; BNS, BNSS and BSA (2023 criminal codes); 452 other central Acts
- **Corpus:** Constitution (471 articles in force, 12 Schedules); 3 criminal codes from the Gazette; 452 central Acts from Lexifina's copy of India Code. Size: 5,455 Lean files (104.6 MB). Official source: yes (Legislative Department, Gazette of India).
- **Repository:** https://github.com/sk1122/pramana – licence CC0-1.0, created 2026-12-10, last commit 2026-12-12, 6 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build. Status: no CI runs. Verdict: not built; no CI.
- **Techniques:** ref-resolve (33,068 references in central Acts resolve); numbering (Constitution body agrees with official contents list); source-fidelity (findings reported only after official-text check)
- **Approach (A, L2 (partial)):** Lexifina design with one hand-written kernel and generated data; constitutional references resolved or given a proved status, 33,068 Act references resolve; punishments, definitions and conditions modelled only for BNS Chapter XVII. Findings published only after a check against the official text. Distinct from the tax project 'Pramaana'.
- First seen 2026-12-12, last checked 2026-12-12.

<a id="brazil-direito-em-lean"></a>
### direito-em-lean: Brazilian federal law checked in Lean, plus the 2026 income tax reform

- **Who:** Guilherme David (GitHub gdavidss)
- **Jurisdiction / domain:** Brazil – Brazilian federal law (Constitution to Traffic Code); Lei 15.270/2025 income tax reform
- **Corpus:** All federal law from Lexifina's public-domain brazil-law history; certificates checked against the Planalto compiled pages. Size: 10 Lean files (1.2 MB). Official source: yes (Planalto).
- **Repository:** https://github.com/gdavidss/direito-em-lean – licence MIT, created 2026-12-09, last commit 2026-12-09, 2 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.35.0; Mathlib: no. Build: lake build. Status: no CI runs. Verdict: not built; no CI.
- **Corpus and faults (as reported):** n/a references in force (87 provisions, 41 laws); n/a references checked; 103 faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-09. 103 references in force to revoked, vetoed, renumbered or never-enacted provisions.
- **Techniques:** ref-resolve (103 references to revoked or vetoed provisions); differential (certificate checked against repo text and Planalto page); calc-properties (2026 income tax reform proved for all inputs)
- **Approach (A, L3 (tax part)):** References to revoked, vetoed, renumbered or never-enacted provisions, each with a kernel-checked certificate against two sources; separately proves for every input what the 2026 income tax reform does, replicating Lexifina's US Title 26 work.
- First seen 2026-12-12, last checked 2026-12-12.

<a id="kazakhstan-kz-law-lean"></a>
### kz-law-lean: Kazakh legislation (Tax and Labour Codes) in Lean

- **Who:** IgorBlink (GitHub)
- **Jurisdiction / domain:** Kazakhstan – Kazakh legislation: 313 acts with Lean structures (codes and laws, incl. Tax Code snapshot of 10 Sep 2026), Labour Code models (340 questions, 770 rules), budget and calendar examples
- **Corpus:** Two third-party archives of Kazakh legislation (LawCodex/kz and lexifina/kazakhstan-law) at pinned revisions; neither is a census of law in force. Size: 313 acts with article structures; 21,180 articles; 148,713 numbered positions (5,499 marked excluded; 25,060 without a direct model; 1,538 with a manual model of some part); 3,778 archive identifiers; 1,164 treaty records checked separately (README). Official source: yes (gov.kz / Adilet archives).
- **Repository:** https://github.com/IgorBlink/kz-law-lean – licence none stated, created 2026-12-11, last commit 2026-12-13, 36 commits, 27 stars
- **Replication:** Lean leanprover/lean4:v4.35.0; Mathlib: no. Build: lake build. Status: no CI runs. Verdict: not built; no CI.
- **Corpus and faults (as reported):** n/a citation flags in 41 articles; n/a references checked; n/a faults proved in Lean; n/a confirmed genuine; 75 found by reading. Basis: README of 2026-12-13 (commit 56d30bb). 75 citation flags cover 41 articles: 31 possible hierarchy mismatches, 31 targets marked as excluded, 10 missing units, two missing articles and one numbering gap. The README calls a flag a review request and does not say how many are confirmed. In the Labour Code models two combinations give conflicting outputs and three give gaps.
- **Techniques:** ref-resolve (dangling sub-point references proved by decide +kernel); conflicts (Labour Code models: two rule combinations give conflicting outputs, three give gaps); multilingual (Russian and Kazakh budget tables compared); procedure (work calendar and three-working-day settlement deadline checked over the whole year)
- **Approach (A, L1):** Reference checks proved by decide +kernel on archived texts (parsed structure, not the printed text); 75 citation flags in 41 articles offered for review; Labour Code models (340 questions, 770 rules) where conditions can be changed, with a work-calendar and wage example; checks of two budget tables and of publication dates. README says a full formalisation is still open and that legal interpretation and parsers lie outside the Lean kernel.
- **To do:** No LICENSE file.
- Post: [@IgorBlinkk, 2026-12-14](https://x.com/IgorBlinkk/status/2132361846107816042) – Launch thread: 21,180 articles, 6,714 machine-checked theorems; headline claims a USD 2.68 billion budget gap. In replies a reader traced it to one extra digit between the Russian and Kazakh texts, and the author agreed it looks like a typo.
- First seen 2026-12-12, last checked 2026-12-14.

<a id="france-loi-francaise"></a>
### loi_francaise_lean: French LEGI law in force (119,861 texts)

- **Who:** Eytan Rozenblum (GitHub EytanRozenblum)
- **Jurisdiction / domain:** France – All consolidated French law in force in DILA's LEGI database: Constitution, 76 codes, lois, ordonnances, décrets and arrêtés
- **Corpus:** 119,861 texts in force on 10 Dec 2026 (696,934 articles in force; 356,810 historical articles kept as not in force). Size: 119,861 texts; 696,934 articles in force; 754,170 tagged references checked; 509 Lean files (399.6 MB). Official source: yes (DILA LEGI open data, Licence Ouverte).
- **Repository:** https://github.com/EytanRozenblum/loi_francaise_lean – licence MIT (code; LEGI open data separate), created 2026-12-10, last commit 2026-12-10, 1 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build (author: 13 min on 10 cores / 16 GB RAM, peak 1.6 GB; tools/audit_axioms.lean verifies zero axioms). Status: GitHub Actions Lean workflow: success. Verdict: CI green; zero axioms.
- **Corpus and faults (as reported):** 696,934 articles in force; 451,352 references checked; 30,081 faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-10 (LEGI snapshot 2026-12-10). Autonomous articles in force (451,352 checked: 339 dangling, 29,742 dead; 33,403 to repealed texts kept apart). Total kernel-checked including visas (296,748) and amending articles (6,070) is 754,170. Independent SQL spot-check on 6,355 rows gave 0 disagreements.
- **Techniques:** ref-resolve (kernel searches sorted indexes to prove dangling and resolving tags); in-force (distinguishes in-force targets from 29,742 dead repealed/transferred targets); differential (tools/spot_check.py re-checks 6,355 rows in SQL with 500-row self-test); proved-vs-read (keeps kernel-proved tag checks separate from unproved in-text pattern finder); source-fidelity (SHA-256 snapshot manifest of official DILA LEGI archives)
- **Approach (A, L1):** Follows lean-dutch-law but has the kernel search well-formed sorted indexes (Texte.wf) itself so 'not found' is proved rather than trusted from the generator; encodes LEGI IDs and article numbers as natural numbers (no strings in the kernel), proves zero axioms with decide +kernel, keeps visas and amending articles separate, and runs an independent SQL spot-check with a 500-row mutation self-test.
- First seen 2026-12-12, last checked 2026-12-12.

<a id="cyprus-north-kktc"></a>
### lean-kktc-law: Turkish Cypriot legislation in Lean 4 + L4 pilot

- **Who:** Rustu Yucel (GitHub RYucel)
- **Jurisdiction / domain:** Cyprus (northern part) – Constitutions, statutes and bylaws (Anayasa, yasalar, tüzükler), plus an L4 executable leave pilot
- **Corpus:** 4,724 documents (4 constitutions, 1,164 statutes, 3,556 bylaws) and 53,373 articles compiled from sources published by the Turkish Cypriot authorities. Size: 4,724 documents; 53,373 articles; 6,408 references; 79 Lean files (7.2 MB). Official source: yes (compiled via kktc-mevzuat-api release with SHA-256).
- **Repository:** https://github.com/RYucel/lean-kktc-law – licence MIT, created 2026-12-10, last commit 2026-12-29, 209 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.23.0; Mathlib: no. Build: tools/build.sh (GitHub Actions rebuilds hourly on input hash change; PRs test seeded-fault fixture). Status: GitHub Actions build workflow: success. Verdict: CI green.
- **Corpus and faults (as reported):** 53,976 articles; n/a references checked; 178 faults proved in Lean; 5 confirmed genuine; n/a found by reading. Basis: README of 2026-12-21 (commit 341fb60; unchanged) and results/faults.md (API build of 2026-12-22). README: all 178 candidates were checked against official PDF or DOC text; 5 are real text errors, the rest mostly the project's own splitting, extraction or OCR faults. Lean proves only that a reference does not resolve in the extracted data. No lawyer has confirmed any finding. The regenerated results file lists fewer findings per category than the README's 178 and gives no overall total; the project does not reconcile the two.
- **Techniques:** ref-resolve (internal, cross-act and enabling-act references proved by decide); in-force (tracks active, repealed (mulga) and court-annulled (iptal) status); numbering (orderFaults checks duplicate and out-of-order article numbers); proved-vs-read (sample verification measures precision bounds per fault category); source-fidelity (SHA-256 input release triggers hourly CI rebuilds)
- **Approach (A, L1 (Lean); L3 pilot in L4):** Ported from lean-canadian-law (MIT) using core Lean and by decide over sharded statutes and bylaws, with hourly CI rebuilds, seeded-fault negative controls, sample precision measurement per category and a year-level amendment-history classifier (tools/tarihce.py). Adds a separate L4 executable pilot for Civil Servants Act leave articles (106, 108, 109) exposed as REST and MCP.
- Source: [Upstream legislation corpus release (kktc-mevzuat-api).](https://github.com/RYucel/kktc-mevzuat-api)
- First seen 2026-12-12, last checked 2026-12-29.

<a id="italy-lupo"></a>
### Lupo (ItalianLaw): Italian Constitution, Civil Code Book I and tax codes in Lean 4

- **Who:** Jacopo Mileto (GitHub VKappaKV)
- **Jurisdiction / domain:** Italy – Constitution, Preleggi, Civil Code (Book I in Lean, Books I–VI mechanical audit), and 9 tax statutes including the 2027 Testi Unici
- **Corpus:** 2,028 provisions formalised in Lean (Constitution 157, Preleggi 31, Civil Code Book I 510, 9 tax statutes 1,330) plus a 3,250-article Civil Code mechanical audit; Normattiva texts CC BY 4.0. Size: 2,028 provisions in Lean; 2,440 internal citations; 47 Lean files (3.4 MB). Official source: yes (Normattiva.it Akoma Ntoso 3.0 XML, CC BY 4.0, SHA-256 manifest).
- **Repository:** https://github.com/VKappaKV/Lupo – licence MIT, created 2026-12-09, last commit 2026-12-14, 2 commits, 1 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build && lake exe italian-law (author: 141/141 targets green; tools/CheckAxioms.lean audits axioms). Status: Repository returns HTTP 404 since 23 Dec 2026 at the latest. Workflow 'Lean 4 CI' (lean.yml) on push and pull_request uses leanprover/lean-action, runs lake exe italian-law and an axiom check; latest run on main 14 Dec 2026 13:41 UTC succeeded (run 49299909734) (CI judge, 14 Dec 2026). Verdict: repository no longer public (404 on 23 Dec 2026); before that: not built; author claims 0 sorry, 0 native_decide.
- **Corpus and faults (as reported):** 2,028 provisions in Lean; 2,440 references checked; 10 faults proved in Lean; 92 confirmed genuine; 1 found by reading. Basis: README of 2026-12-09 (Normattiva vigenza 2026-12-09). 92 findings split into 10 kernelProved (broken citations in TUIR and Decreto IVA to repealed articles), 1 doubleReadConfirmed and 81 mechanicalConfirmed (including obsolete lire amounts and 2026→2027 Testi Unici transition exposure).
- **Techniques:** ref-resolve (2,440 internal citations checked across Constitution, Civil Code I and tax codes); in-force (checkAllRefsResolveInForce_sound flags citations to repealed tax articles); numbering (unique-designation and contiguity proofs per code); deontic-types (Norms.lean types duties, prohibitions, powers and permissions with verbatim quotes); proved-vs-read (splits findings into kernelProved (10), doubleReadConfirmed (1) and mechanicalConfirmed (81)); source-fidelity (SHA-256 Normattiva AKN manifest and verbatim quote fields)
- **Approach (A, L1–L2):** Inspired by Lexifina; pairs a ~650-line pure Lean 4 kernel (source hierarchy proofs, unique/contiguous numbering, in-force citation resolution, typed deontic/normative records with verbatim quotes, and a pre-enactment DDL bill linter) with a Normattiva Akoma Ntoso ingestion pipeline and a Svelte 5 explorer, separating kernel-proved, double-read and mechanical faults.
- **To do:** Repository returned 404 on 23 Dec 2026 (deleted, private or moved); re-check. 
- First seen 2026-12-12, last checked 2026-12-23.

<a id="hungary-aranyi"></a>
### hungarian-law: Hungarian Civil, Criminal and Civil Procedure Codes pilot

- **Who:** Attila Aranyi (GitHub attila-aranyi)
- **Jurisdiction / domain:** Hungary – Three core codes as promulgated (Civil Code Ptk., Criminal Code Btk., Civil Procedure Code Pp.) plus Magyar Közlöny Btk. citation scan
- **Corpus:** Ptk. (1,596 §§), Btk. (465 §§) and Pp. (633 §§) parsed from official Magyar Közlöny promulgation PDFs (consolidated NJT text barred from bulk processing). Size: 2,694 §§ across 3 enacted codes; 1,856 references checked in Lean; 9 Lean files (0.3 MB). Official source: yes (Magyar Közlöny official PDFs).
- **Repository:** https://github.com/attila-aranyi/hungarian-law – licence MIT (code; law texts excluded), created 2026-12-10, last commit 2026-12-10, 8 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: python3 -I tools/check_lean_source.py && lake build. Status: GitHub Actions Lean workflow: success. Verdict: CI green; zero axioms.
- **Corpus and faults (as reported):** 2,694 sections (§); 1,856 references checked; 0 faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-10. 0 dangling references across the 3 as-enacted codes (1,856 refs checked with decide +kernel), expected before later amendments. A separate scan of 2,842 Btk. citations across 274 Magyar Közlöny issues since 2012 found 3 non-existent Btk. citations (1 Act, 2 court decisions).
- **Techniques:** ref-resolve (1,856 section/paragraph/point references checked by decide +kernel); proved-vs-read (separates kernel proof on extracted refs from sample-measured parser precision)
- **Approach (A, L1):** Adapts lean-dutch-law's heap-code balanced-tree model to Hungarian official gazette PDFs using decide +kernel and zero axioms, with a toy dangling-reference example module, explicit note on NJT licensing barriers, and careful explanation of why as-enacted codes show zero dangling internal links.
- First seen 2026-12-12, last checked 2026-12-12.

<a id="template-lean-corpus"></a>
### lean-corpus-template: Reusable Lean 4 template for legal and compliance corpora

- **Who:** Pascal Andy (GitHub pascalandy)
- **Jurisdiction / domain:** General (examples: Canada Privacy Act, NIST SP 800-53r5) – Reusable scaffold for statutes, regulations, standards and policies (reference checks + typed rule blocks)
- **Corpus:** Two bundled example corpora: Canada Privacy Act and NIST SP 800-53r5. Size: 11 Lean files (0.5 MB); shared schema, generator, rules checker & CI. Official source: yes (official example sources fetched by just check).
- **Repository:** https://github.com/pascalandy/lean-corpus-template – licence MIT, created 2026-12-09, last commit 2026-12-22, 6 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.23.0; Mathlib: no. Build: just check (NIST example ~2.5 min / 7 GB RAM; zero sorry, zero native_decide). Status: GitHub Actions check workflow: success. Verdict: CI green.
- **Techniques:** ref-resolve (position-form decide proofs for internal, external and definition links); deontic-types (Corpus/Rules.lean encodes nine typed norm kinds as Lean records); defeasibility (five typed override edge kinds checked for target resolution); source-fidelity (check_rules.py verifies verbatim quotes against corpus.json); proved-vs-read (kernel checks rule-block invariants; second-family model judges faithfulness)
- **Approach (A, L1–L2):** Packages lean-canadian-law's MIT architecture into a jurisdiction-agnostic GitHub template: position-form decide reference proofs, typed rule blocks (Corpus/Rules.lean: 9 rule kinds, 5 override kinds, exact amounts, verbatim quote checks), seeded-fault negative controls, a cross-family second-reader judge procedure and an agent starter prompt.
- First seen 2026-12-12, last checked 2026-12-12.

<a id="ukraine-vladknysh"></a>
### ua-law: Ukrainian law in force, reference-checked, with hand-written drafting-error theorems and rule models

- **Who:** vladknysh (GitHub)
- **Jurisdiction / domain:** Ukraine – 2,477 acts in force: Constitution, 23 codes, laws, ratifications; plus Cabinet resolutions; references, drafting errors, rule models (leave, pensions, taxes, deadlines)
- **Corpus:** Verkhovna Rada open-data register, parsed into generated Lean act modules; Cabinet resolutions fetched from the same portal. Size: 2,477 acts; about 5,300 .lean files; 38,045 references checked. Official source: yes (Rada open data portal).
- **Repository:** https://github.com/vladknysh/ua-law – licence MIT, created 2026-12-12, last commit 2026-12-13, 192 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build (README: about 10,000 jobs); needs Node and pnpm for regeneration. Status: no CI workflow; not built. Verdict: very large generated library; not built here; no CI.
- **Corpus and faults (as reported):** 2,477 acts in force; 38,045 references checked; n/a faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-12. Broken references reported as 28 in the codes, 155 in other laws and 13 in Cabinet resolutions, each stated as a theorem; the code findings were checked by hand and by an independent audit, the rest by sampled audits.
- **Techniques:** ref-resolve (kernel checks 38,045 references against existing provisions); in-force (proves references to repealed parts or points); calc-properties (executable leave, pension, tax and deadline rules with proofs); source-fidelity (numbers tied to quotes a checker finds in official text); proved-vs-read (sampled audits separate proved findings from read ones)
- **Approach (A, L3):** Generated act models with kernel-checked cross-references, plus hand-written theorems for individual drafting errors (dead fines, repealed definitions) and executable rules such as leave, pensions and penalty ladders. Findings were audited by sampling.
- **To do:** Rule layer is hand-written for selected topics only.
- Post: [@ea_vlad_knysh, 2026-12-13](https://x.com/ea_vlad_knysh/status/2132058329359024223) – Author quotes Lexifina's launch and links the repository: Ukrainian law in Lean.
- First seen 2026-12-12, last checked 2026-12-13.

<a id="hong-kong-reowszer"></a>
### Hong Kong SAR law in Lean (reowszer): bilingual e-legislation round trip, reference and status checks

- **Who:** reowszer (GitHub)
- **Jurisdiction / domain:** China, Hong Kong Special Administrative Region – Hong Kong e-legislation, English and Traditional Chinese: round trip of all XML editions, reference lookups, paired-text comparison, fine scales, selected rule models
- **Corpus:** Official Hong Kong SAR e-Legislation current-version archives (lists of 7 December 2026), both languages. Size: 3,174 chapter and instrument identifiers; 6,348 XML editions; 42 .lean files. Official source: yes (data.gov.hk / e-Legislation).
- **Repository:** https://github.com/reowszer/hong-kong-law-lean – licence none stated, created 2026-12-12, last commit 2026-12-29, 37 commits, 24 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: scripts/check.sh (Lean build, hierarchy check, 17 result groups); bootstrap script pins Lean; author reports about 5 minutes on a Mac. Status: workflow exists, no runs seen; not built. Verdict: single commit; large text modules generated locally, not stored.
- **Corpus and faults (as reported):** 3,174 chapter and instrument identifiers; 22,639 references checked; n/a faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-12. Reports 400 unsuccessful lookups (197 recovered by printed numbering) and 60 target-status reviews, but says the figures overlap and are not a count of legal defects. The README no longer states 22,639 lookup groups; that figure remains in REPORT.md.
- **Techniques:** source-fidelity (every XML edition rebuilt and matched to original bytes by hash); multilingual (English and Chinese editions paired and their references compared); ref-resolve (22,639 paired same-file lookups checked); in-force (target status of references reviewed; repealed targets flagged); proved-vs-read (report separates machine observations from suggested changes)
- **Approach (A, L2):** All listed XML editions are reconstructed in Lean and matched by SHA-256; structure, references and paired English/Chinese lookups are checked. Small hand models cover a notice rule and a voting annex. Report separates machine observations from legal conclusions.
- **To do:** No LICENSE file.
- First seen 2026-12-12, last checked 2026-12-29.

<a id="russia-akulov"></a>
### lean-russia-law (OlegVAkulov): Russian law in force on the Lexifina template, with defect certificates

- **Who:** OlegVAkulov (GitHub)
- **Jurisdiction / domain:** Russian Federation – Constitution, 20 codes, three pilot federal laws and slices of federal laws from 1994 to 2026: references, repealed targets, numbering, wording defects
- **Corpus:** Official legal portal (pravo.gov.ru, ips.pravo.gov.ru); texts read at build time, only structure, quotes, hashes and URLs kept in git. Size: 86 acts (1 Constitution, 20 codes, 3 pilot laws, 62 federal-law slices); manifest of 11,577 federal laws; 461 .lean files. Official source: yes (official portal).
- **Repository:** https://github.com/OlegVAkulov/lean-russia-law – licence CC0-1.0, created 2026-12-11, last commit 2026-12-11, 5 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.35.0; Mathlib: no. Build: lake build (README: 458 modules, no sorry or native_decide, core only). Status: no CI; author-stated build only. Verdict: plausible and well documented; not built.
- **Corpus and faults (as reported):** 86 acts (1 + 20 + 3 + 62); n/a references checked; n/a faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-11. README reports 3,164 defects (2,797 dangling references, 171 of them flagged for triage in one act's lists), 26,665 proved references and 1,785 triage candidates; it does not separate kernel-proved from mechanical defects in its headline.
- **Techniques:** ref-resolve (each parsed reference is a Lean value proved to hit a provision); in-force (references to repealed provisions proved as faults); numbering (broken numbering is one of five fault families); source-fidelity (only quotes, hashes and URLs kept; text re-read from portal); proved-vs-read (faults labelled kernel-proved, mechanical or read)
- **Approach (A, L1):** Lexifina-style layers: structure, references and faults as kernel-checked data, with five defect families. A rules kernel with typed norms is written but the reading layer is a later phase. Defects are marked proved or only mechanical or read.
- **To do:** Rule-reading layer not yet built. Check the proved/mechanical split of the 3,164 defects.
- First seen 2026-12-12, last checked 2026-12-12.

<a id="india-syedazeez-constitution"></a>
### lean-indian-constitution: Constitution of India (10 Sept 2026 edition) with 444 kernel-checked references, 50 audited faults, typed norms and amendment-bill linting

- **Who:** syedazeez337 (GitHub)
- **Jurisdiction / domain:** India (Union) – Constitution of India as on 10 September 2026: articles, schedules, appendices; 2024 to 2026 Constitution Amendment Bills
- **Corpus:** Official Legislative Department PDF turned into generated Lean shards; source hash logged. Size: 522 top-level provisions (506 articles, 12 schedules), 2,135 structural units; 40 Lean files (2.7 MB). Official source: yes (Ministry of Law and Justice PDF).
- **Repository:** https://github.com/syedazeez337/lean-indian-constitution – licence MIT, created 2026-12-09, last commit 2026-12-09, 1 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: sequential shard build script for low memory; axiom and sorry audit scripts. Status: GitHub Actions 'Verify Lean 4 Proofs' succeeded; not built here. Verdict: CI green on the single commit.
- **Corpus and faults (as reported):** 506 articles; 444 references checked; 50 faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-12. README says every one of 50 faults carries a certificate checked by the kernel, 47 in the enacted text and 3 compilation artefacts of the official PDF; the source file says the structural and textual half is checked. 21 findings on four amendment bills are listed separately. No count of faults confirmed by outside review is given.
- **Techniques:** ref-resolve (444 references checked; 14 point to inactive provisions); in-force (references to omitted or struck-down articles proved); deontic-types (1,992 typed norms: duty, prohibition, power, right); source-fidelity (verbatim quote equality proved by rfl); conflicts (Art. 334A(1) versus (2) and Art. 22(4) timing witnesses)
- **Approach (A, L3):** Generated article shards with kernel-checked cross-references, 1,992 typed norms with verbatim quote checks, a registry of 50 faults with certificates, six small logic models and a bill linter. Some logic theorems are thin, e.g. an unbounded delay stated as a trivially true predicate.
- **To do:** Same-named projects exist (advocu, saientropy, Kuberwastaken); these are separate repositories.
- Source: [Live explorer](https://syedazeez337.github.io/lean-indian-constitution/)
- First seen 2026-12-12, last checked 2026-12-12.

<a id="us-irc-platonicsocrates"></a>
### U.S. tax code in Lean: structure and 97,020 citation lookups for Title 26 and its regulations, plus a few rate and retirement-rule models

- **Who:** platonicsocrates (GitHub)
- **Jurisdiction / domain:** United States (federal tax) – Internal Revenue Code (through Pub. L. 119-154) and eCFR Title 26 regulations; section 11(b) rate, sections 72 and 401 retirement rules
- **Corpus:** House USLM statute XML and GovInfo eCFR Title 26 XML, bundled with source hashes. Size: 2,162 Code section records, 6,164 regulatory section records; 182 Lean files (9.8 MB). Official source: yes (House and GovInfo bulk data).
- **Repository:** https://github.com/platonicsocrates/lean-us-tax-code – licence none stated, created 2026-12-09, last commit 2026-12-09, 2 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.19.0; Mathlib: no. Build: python3 scripts/verify.py (needs lxml); proof-only replay offered. Status: no CI; a build record is committed; not built here. Verdict: large generated tree; not built; no CI.
- **Corpus and faults (as reported):** 2,162 Code section records; 97,020 references checked; n/a faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-12. 2,256 lookups find no direct target; the README says an overall count of drafting errors would need each miss adjudicated, so none is claimed. Three misses and two further results are traced by hand to the text. Independent review file is included.
- **Techniques:** ref-resolve (97,020 citation lookups resolved against outline and targets); numbering (parentage, ordinals and 17 repeated addresses checked); source-fidelity (source XML hashes and full ledger bundled); calc-properties (section 11(b) rate: additivity and cent decomposition proved); proved-vs-read (kernel results kept apart from prose spot-checks)
- **Approach (A, L3):** Generated outlines and a search-tree lookup proved exact for every citation occurrence, following the Canadian project. Separate small models give the 21% corporate rate with additivity and findings on conflicting retirement-age clauses and a disaster-loan window.
- **To do:** No LICENSE file; headline findings sit in a separate findings folder.
- First seen 2026-12-12, last checked 2026-12-12.

<a id="sweden-agency-regulations-sirmacke"></a>
### sweden-agency-regulations: Swedish agency regulations checked for references to repealed law, each published finding proved in Lean

- **Who:** SirMacke (GitHub)
- **Jurisdiction / domain:** Sweden – Regulations of central agencies, the Riksdag and county boards; separate pilot on municipal waste and public-order rules
- **Corpus:** Current regulation texts from agency sites (some via a community corpus), checked against statute-book status data. Size: 3,525 regulations in 78 of 91 collections (checked at least in part); 20,175 citations. Official source: yes (agency publications); statute status from Riksdag data.
- **Repository:** https://github.com/SirMacke/sweden-agency-regulations – licence MIT, created 2026-12-09, last commit 2026-12-28, 236 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.35.0; Mathlib: no. Build: lake build; depends on lean-swedish-law kernel. Status: GitHub Actions 'Lean' succeeded; not built here. Verdict: CI green.
- **Corpus and faults (as reported):** 3,525 regulations; 20,175 references checked; 414 faults proved in Lean; 414 confirmed genuine; n/a found by reading. Basis: README of 2026-12-26 (commit c718068). README reports 414 references to law no longer in force in 258 regulations (270 in provisions still applied; 429 before a second check of the sources on 26 Dec), plus 50 misprinted SFS numbers and 5 places where an agency's consolidated version differs from the printed regulation. Each published agency finding is proved and matched to the printed text. Pilot with partial coverage: no lawyer has reviewed the results. A separate municipal audit (289 of 290 municipalities: 565 confirmed live references, 89 misprints, 1,029 candidates held) has passed independent second review and is excluded from the agency totals. Lean checks 549 of the 565 municipal findings; the other 16 are marked unproved. They stay outside the agency totals. Update 24 Dec: a separate review, without Lean proofs and outside the totals, lists 27 decisions that misstated or incompletely cited the power to issue the regulation.
- **Techniques:** ref-resolve (19,764 citations scanned against statute structure); in-force (cited act or section proved repealed or absent); source-fidelity (findings checked against printed regulation text); proved-vs-read (candidates and waiting items kept out of proofs); llm-extraction (AI agents read each candidate; second AI review)
- **Approach (A, L1):** Built on an existing Swedish statute-book kernel. Rule-based scan finds SFS citations, an AI agent and a second review filter candidates, a check against the printed regulation follows, and each kept finding becomes a theorem proved by decide +kernel.
- **To do:** Municipal findings not yet imported; seven county boards have no list online.
- Source: [Findings page](https://sirmacke.github.io/sweden-agency-regulations/)
- First seen 2026-12-12, last checked 2026-12-29.

<a id="philippines-lexifina-layer-aaronher"></a>
### lean-ph-law: Philippine law in Lean 4 on the Lexifina kernel (1987 Constitution, major codes, Rules of Court)

- **Who:** aaronher1030-glitch (GitHub)
- **Jurisdiction / domain:** Philippines – 1987 Constitution, Civil Code, Revised Penal Code, Family Code, Labor Code, Administrative Code, tax code, 144 Rules of Court
- **Corpus:** Generated from a community Philippine law corpus, pinned to a commit; kernel and logic libraries taken unchanged from Lexifina. Size: 151 instruments, 5,001 provisions; 244 Lean files (1.2 MB). Official source: indirect (public-domain texts via a community corpus).
- **Repository:** https://github.com/aaronher1030-glitch/lean-ph-law – licence CC0-1.0, created 2026-12-10, last commit 2026-12-11, 106 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.35.0; Mathlib: no. Build: lake build (188 jobs); README says a clean build takes about 25 minutes on a 7 GB machine. Status: no CI; not built here. Verdict: not built; no CI.
- **Corpus and faults (as reported):** 5,001 provisions; 1,493 references checked; n/a faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-11. No faults are reported yet. README states gaps openly: 929 Administrative Code sections and 899 Republic Acts have no file in the source corpus, and two split defects were found.
- **Techniques:** ref-resolve (1,493 references proved to resolve on the stated date); numbering (section series proved consecutive, no gap or duplicate); in-force (cited place must be in force on the chosen day); versions (consecutive provision versions proved to chain)
- **Approach (A, L1):** Structure and reference layer: each instrument as a module, numbering proved gap-free, versions chained, and 1,493 references proved sound on a stated date. Faults and rule readings are announced as later phases. Fork of lexifina/lean-us-law. Same author on this map: Philippines (NIRC core).
- **To do:** Faults and readings phases not yet done; Administrative Code and NIRC only partly stated.
- First seen 2026-12-12, last checked 2026-12-12.

<a id="australia-l0cka"></a>
### lean-aus-law: all in-force Commonwealth acts and instruments parsed, cross-references and definitions audited, 14,922 zero-axiom theorems

- **Who:** l0cka (GitHub)
- **Jurisdiction / domain:** Australia (Commonwealth) – 24,840 in-force Principal Acts, the Constitution Act and Legislative Instruments (snapshot of 2026-12-09); cross-reference faults, definition faults, mechanical register findings, definition-scope hazards
- **Corpus:** Official compilations from the Federal Register (EPUB and Word renditions) parsed into provision trees; generated Lean modules per act. Size: 24,840 laws; 1,548,536 provisions; 91,569 definitions; 10 Lean files in the repository (generated act modules are not committed). Official source: yes (Federal Register of Legislation).
- **Repository:** https://github.com/l0cka/lean-aus-law – licence MIT, created 2026-12-09, last commit 2026-12-14, 44 commits, 2 stars
- **Replication:** Lean leanprover/lean4:v4.16.0; Mathlib: no. Build: lake build AusLaw auslaw-verify auslaw-audit; full register needs the Python pipeline scripts and a build host. Status: CI workflow with a lean-kernel job passed on the last five runs. Verdict: CI green on the committed kernel; the full-register build needs the pipeline and was not run here.
- **Corpus and faults (as reported):** 24,840 in-force laws (24,840 of 24,856 compilations parsed); 390,096 references checked; 1,286 faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-14 (commit 28355e5; register snapshot 2026-12-09). 1,286 operative cross-reference faults (Tier 1; blind sample of 48 rows read 94-97% true). Separately 12,654 proved rows in all tiers, partly parser noise; 1,004 mechanical register findings and 737 definition-binding hazards are not counted as faults.
- **Techniques:** ref-resolve (390,096 parsed citations checked against provision trees); in-force (repealed target acts and provisions proved); numbering (duplicate sibling numbers proved, with noise caveat); proved-vs-read (tiers separate proved, mechanical and hazard rows; blind spot checks)
- **Approach (A, L1):** Parser output is compiled into search trees; kernel checks by rfl find missing, repealed or duplicated targets. Adds scoped-definition theory with hazards where an inner definition may change meaning. Results published as CSV and JSON by fault tier.
- **To do:** Nearly all generated Lean is outside the repository, so the headline figures cannot be rebuilt from it alone.
- First seen 2026-12-12, last checked 2026-12-14.

<a id="spain-open-world-audits"></a>
### Open World Audits: corpus audits of a whole country's legislation in Lean (Spain first), five structural checks

- **Who:** lefttocodify (GitHub)
- **Jurisdiction / domain:** Spain (launch country; framework for other countries) – Consolidated legislation of the Spanish official gazette (BOE): references to repealed or non-existent provisions, impossible dates, duplicate numbering, reference-chain depth
- **Corpus:** Publisher's XML for each norm, read through a pinned text mirror; one small Lean data file per norm, structure only, never law text. Size: BOE lists 12,507 norms (about 2.1 GB raw); repository holds a 10-norm fixture; a 168-norm sample was evaluated. Official source: yes (BOE open data API, consolidated texts, informative not authentic).
- **Repository:** https://github.com/lefttocodify/open-world-audits – licence Apache-2.0 (code); CC BY 4.0 (data), created 2026-12-10, last commit 2026-12-28, 88 commits, 1 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build --wfail; end-to-end audit runs through tools/audit/run_audit.py. Status: CI and Publish workflows passed; CI runs the invented and Spanish fixtures end to end. Verdict: CI green; full Spanish run not made.
- **Techniques:** ref-resolve (reference-to-nothing check over cited provision numbers); in-force (reference-to-repealed check by date); versions (each provision held as dated wordings); numbering (duplicate-numbering check per norm and day); proved-vs-read (candidate, confirmed, withdrawn states; sample reviews recorded)
- **Approach (A, L1):** Three stages: parse each norm to a structure file, run checks as compiled Lean, then prove each candidate as a small theorem. Findings stay candidates until a person or second model confirms them; checks that fail hand review are withheld.
- **To do:** No run of the whole collection yet: the evidence store that serves raw copies does not exist. README reports 168-norm sample results only; reference-to-nothing held back (0 of 12 candidates held).
- Source: [Open World Laws (main repository of the same author)](https://github.com/lefttocodify/open-world-laws)
- Post: [@karlasuarr, 2026-12-12](https://x.com/karlasuarr/status/2131556269714735244) – Open World Laws thread: a Lean-verified repository of written laws, starting with 43 questions about Spain.
- Post: [@rancelr23, 2026-12-25](https://x.com/rancelr23/status/2136533342766170405) – Open World Laws on Cuba: the Constitution and Electoral Law against a four-rule democracy test, said to fail rule 3. The post says all 43 topics are merged; the site listed 20 of 43 as done on 26 December and says it shows the text, not practice.
- Post: [@rancelr23, 2026-12-27](https://x.com/rancelr23/status/2137250223193993302) – Open World Laws on Cuba: claims that seven laws and the constitution are the smallest set to change to meet the conditions of the US Helms-Burton Act, on the authors' reading; invites smaller sets.
- First seen 2026-12-12, last checked 2026-12-26.

<a id="pakistan-bharara"></a>
### lean-pakistan-constitution: every Article as data, fault lists proved exact, and arithmetic models of elections, seats and amendment votes

- **Who:** bharara (GitHub)
- **Jurisdiction / domain:** Pakistan – Constitution of 1973 as published in the Pakistan Code; amendment authorship by instrument; election deadlines (Arts. 224, 52, 58), Senate and Assembly seats, amendment vote (Art. 239)
- **Corpus:** Pakistan Code text of the Constitution via an existing extraction, regenerated into Lean with offsets checked byte for byte. Size: 335 Articles and Schedules, 450 footnotes, 45 instruments; 25 Lean files (0.7 MB). Official source: yes (Pakistan Code official PDF, hash given; marked information only).
- **Repository:** https://github.com/bharara/lean-pakistan-constitution – licence Apache-2.0 (code); CC0 (derived data), created 2026-12-10, last commit 2026-12-10, 1 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build (about 90 s per README); no sorry, no native_decide, axioms propext and Quot.sound only. Status: build workflow passed on both runs. Verdict: CI green.
- **Corpus and faults (as reported):** 335 Articles and Schedules; n/a references checked; n/a faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: results/FINDINGS.md and fault theorems of 2026-12-12. Five reference faults and two repeated paragraph labels, each stated as a theorem; FINDINGS.md says each was checked by hand against the official PDF. The README gives no total count. Footnote-citation inconsistencies are listed separately.
- **Techniques:** source-fidelity (every claimed offset checked byte for byte; PDF hash pinned); ref-resolve (dangling references and clause labels listed exactly); numbering (repeated paragraph labels proved in two Articles); versions (1973 reading proved satisfiable, post-2010 reading not); calc-properties (seat and early-dissolution date arithmetic with theorems)
- **Approach (A, L3):** Text held as a number so the kernel slices and searches it; fault lists proved by decide +kernel. Hand-written models show Art. 224(1) became impossible to satisfy in 2010 and compute seat and amendment arithmetic.
- **To do:** Single commit, so no history to judge. Overlaps in topic with two other Pakistan entries (different repositories).
- Source: [Explorer site for the project](https://aaeen.hadi.ing)
- First seen 2026-12-12, last checked 2026-12-12.

<a id="bulgaria-alethia"></a>
### Koi go napisa (Where does the law lead?): every cross-reference in selected Bulgarian acts, rebuilt by date from the gazette and certified in Lean

- **Who:** Alethia Labs (alethialabs-io on GitHub)
- **Jurisdiction / domain:** Bulgaria – Eight acts (APK, GPK, DOPK, ZANN, ZDvP, ZOP, PPZOP, ZZLPSPOIN): references to repealed, non-existent, unconstitutional or not-yet-in-force provisions, with the gazette issue that broke each
- **Corpus:** Acts rebuilt point in time from the official State Gazette and amending laws; Constitutional Court rulings; every fetch hashed. Size: 8 acts; 14 Lean files (0.1 MB) in kernel/. Official source: yes (State Gazette, parliament and Constitutional Court sites).
- **Repository:** https://github.com/bobikenobi12/koigonapisa – licence mixed: Apache-2.0 (kernel, pipeline), AGPL-3.0-only (web app), CC0-1.0 (data, docs), created 2026-12-10, last commit 2026-12-29, 2076 commits, 1 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: Lean kernel in kernel/; heavy certification runs on GitHub Actions; pnpm and uv for the rest. Status: Workflow 'kernel' (kernel.yml), push to main (path filtered), run 2026-12-11: success (pipeline.yml failed on the same commit, separate workflow) (CI judge, 12 Dec 2026). Verdict: kernel CI green.
- **Corpus and faults (as reported):** 49 acts rebuilt and checked by hand; 62,604 references checked; 178 faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-28 (commit 1a4f906). 178 broken references in 38 acts (190 before), kernel-checked but labelled probable: not yet confirmed by a lawyer. A separate set built automatically from the gazette covers 303 laws and 43 implementing regulations (105,590 references); 492 of its findings were checked against the gazette by AI and are labelled probable.
- **Techniques:** ref-resolve (8,165 references resolved on every day); in-force (repealed, voided and not-yet-in-force targets distinguished); versions (acts rebuilt point in time from amending laws); source-fidelity (official sources only, every fetch hashed); proved-vs-read (Lean proves the rule; pipeline's reading documented per finding)
- **Approach (A, L1):** A declarative defect specification plus a checker proved sound for every corpus, reference and day. The pipeline extracts references and rebuilds acts; Lean certifies one theorem per finding. Output is a CC0 dataset, REST API, MCP server and fine checker.
- **To do:** The given repo name (murtvichlenove) now redirects to koigonapisa. The pipeline workflow was failing on the last run. Its LLM citation benchmark (36% against 100% with the tool, 174 citations) is self-reported.
- Source: [Project site, checker, REST API and MCP server](https://zakon.alethialabs.io)
- First seen 2026-12-12, last checked 2026-12-29.

<a id="france-dakotatexas-renvois"></a>
### Renvois casses dans le Code du travail: broken cross-references checked on LEGI and proved by decide

- **Who:** DakotaTexas (GitHub)
- **Jurisdiction / domain:** France – Labour Code in force on 3 December 2026: references to repealed, transferred, never-in-force or non-existent articles, mostly after the 2017 works-council reform
- **Corpus:** DILA LEGI database (full dump plus daily updates to 3 Dec 2026) with article versions; citing articles from a community Code du travail corpus. Size: 11,601 articles; 3 Lean files (0.1 MB). Official source: yes (DILA LEGI open data).
- **Repository:** https://github.com/DakotaTexas/code-du-travail-renvois – licence MIT (code); Licence Ouverte 2.0 (data), created 2026-12-10, last commit 2026-12-16, 5 commits, 2 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build in LeanRenvois/ (no Mathlib). Status: Lean workflow passed. Verdict: CI green.
- **Corpus and faults (as reported):** 11,601 articles of the Labour Code in force; n/a references checked; 324 faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-16 (e05e1c8). 324 broken references in 261 articles (86 in the legislative part), each stated as a theorem, in three batches: 283 (3 Dec), 31 kept after a re-read on 15 Dec (53 candidates, 21 rejected, 1 doubtful) and 10 added on 16 Dec. No lawyer has reviewed them; doubtful cases are listed separately and not counted.
- **Techniques:** ref-resolve (each reference looked up in the dated article index); in-force (cited article not in force on the reference date); versions (articles held as dated versions with status); proved-vs-read (Lean rejected a case the script had accepted)
- **Approach (A, L1):** Each article is a list of dated versions; a reference is broken if the citing article is in force and the cited one is not. One generated theorem per case, proved by decide. A case Lean refused led to excluding amendment sentences.
- **To do:** Counts differ from the other French labour code entry (different method, date and rules); no cross-check between them.
- First seen 2026-12-12, last checked 2026-12-17.

<a id="france-ragbase-code-du-travail"></a>
### lean-code-du-travail: 16,449 article references checked against an index of articles in force, 282 classed as broken

- **Who:** ragbase (GitHub)
- **Jurisdiction / domain:** France – Labour Code in force on 10 December 2026 and references to 51 other codes: missing targets, wrong level or code, typography, outdated names, decree gaps
- **Corpus:** DILA LEGI dump of 8 Nov 2026 plus 35 daily increments, archive names, sizes and SHA-256 hashes embedded in Lean. Size: 11,602 live article versions; 110 other codes indexed; 166 Lean files (28.2 MB, mostly index shards). Official source: yes (DILA LEGI open data).
- **Repository:** https://github.com/ragbase/lean-code-du-travail – licence MIT, created 2026-12-10, last commit 2026-12-11, 5 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build; Python tools rebuild indexes from the LEGI archives; audit.sh scans axioms. Status: no CI runs; not built; very large generated files. Verdict: not built; no CI.
- **Corpus and faults (as reported):** 11,602 live article versions; 16,449 references checked; 447 faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-12 (data of 2026-12-10). Lean checks 447 lookups with no live target. Rules class 282 of them as broken; AI models read the rows, no lawyer has. 65 outdated names and 4 decree gaps are listed as candidates only.
- **Techniques:** ref-resolve (16,449 references looked up in an index of live articles); in-force (cited article not live on 2026-12-10); numbering (no duplicate live article numbers, proved); source-fidelity (LEGI archive names and SHA-256 hashes embedded in Lean); proved-vs-read (kernel-checked lookups separated from rule classes; seeded blind samples)
- **Approach (A, L1):** Python extracts references and builds indexes; the kernel checks every lookup and the exact failing list. Rules then class failures (redirected, kept on purpose, data errors), written and read by AI models without lawyer review.
- **To do:** No lawyer review. No CI. Contributors count read as 0 from the API.
- Source: [Earlier list of 163 dead references (Oct 2026)](https://alisontartary.com/code-du-travail/)
- First seen 2026-12-12, last checked 2026-12-12.

<a id="india-leangst"></a>
### LeanGST: the CGST Act, 2017 with dated amendment histories, reference checks and kernel-checked findings

- **Who:** allthingssecurity (GitHub)
- **Jurisdiction / domain:** India – Central Goods and Services Tax Act, 2017 (193 sections and schedules) and selected CGST Rules; penalties, time limits, refund formula
- **Corpus:** CBIC tax portal pages for the Act as of 10 Dec 2026, with amendment histories derived from CBIC footnotes and checked against the 2017 Gazette; selected Rules. Size: 33 Lean files (1.1 MB); 175 sections with full history, 176 dated edits. Official source: yes (CBIC portal and Gazette of India).
- **Repository:** https://github.com/allthingssecurity/leangst – licence Apache-2.0, created 2026-12-10, last commit 2026-12-10, 1 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build; tools/audit.sh (README: clean build under a minute). Status: no CI runs; not built here. Verdict: not built; no CI; README reports 0 sorry, 0 native_decide.
- **Corpus and faults (as reported):** 193 sections and schedules of the CGST Act; 816 references checked; n/a faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-12. README reports 816 references in the Act (checked on each of 19 dates) and 998 in the CGST Rules, and lists faults found, each stated as a theorem; no total count of faults is given. It says the models are a first pass and lists limits (18 sections without derived history).
- **Techniques:** versions (176 dated edits replayed from the 2017 text to today); source-fidelity (2017 text of 149 sections matches the Gazette word for word); ref-resolve (816 references in the Act checked on each of 19 days); in-force (amendments passed but not in force dated as pending); calc-properties (penalty and refund formulas proved for every amount in scope)
- **Approach (A, L3):** Act text as dated, replayable edits checked against the Gazette; a bill language that tests proposed amendments against 21 stated tests; hand-written theorems on penalty bands, deadlines and an inverted-duty refund formula; reference faults stated as theorems. Same author on this map: India (Income-tax Act).
- **Copied by:** india-leanita
- **To do:** Work in progress; 18 sections lack derived history; IGST Act and rate notifications not in yet; reuses the Leanvidhan kernel (see india-leanvidhan).
- First seen 2026-12-12, last checked 2026-12-12.

<a id="korea-lean-kr-law-yyw"></a>
### lean-kr-law: citation checks on the Korean Constitution, Civil Act and Arbitration Act, and the effect of inserted articles on 'preceding three articles'

- **Who:** yyw0220-rgb (GitHub)
- **Jurisdiction / domain:** Republic of Korea – Constitution, Civil Act, Arbitration Act: cross-references, relative citations such as the preceding N articles, minors' voidability, form of arbitration agreement, parliamentary vote and amendment procedure
- **Corpus:** Official in-force versions from the national law portal; a separate public copy of Korean law re-analysed for comparison. Size: 1 Lean file (0.3 MB, generated single file); 1,373 article units; 1,146 recognised citations. Official source: yes (national law information centre).
- **Repository:** https://github.com/yyw0220-rgb/lean-kr-law – licence none stated (new code unlicensed; reused kernel CC0), created 2026-12-10, last commit 2026-12-10, 1 commits, 1 stars
- **Replication:** Lean leanprover/lean4:v4.35.0; Mathlib: no. Build: lean KrLaw.lean; python reproduce.py rebuilds from the ZIP. Status: no CI runs; not built here. Verdict: not built; no CI; README reports axiom output per theorem.
- **Corpus and faults (as reported):** 1,373 article units in the three acts; 1,146 references checked; n/a faults proved in Lean; 0 confirmed genuine; n/a found by reading. Basis: README of 2026-12-12. README: 1,146 citations recognised, 1,076 existence-checked, 65 unresolved, 5 out of scope; 3 relative-citation cases reviewed; no newly confirmed legal error. 164 named theorems; 72 use no axioms.
- **Techniques:** ref-resolve (1,076 of 1,146 citations verified present in 35 batches); in-force (existence of target kept apart from legal effect); numbering (branch-numbered articles shift what the preceding three include); procedure (parliamentary vote and constitutional amendment thresholds); proved-vs-read (one relative case in Lean, two as Python candidates)
- **Approach (A, L3):** Kernel from lexifina's US project adapted to Korean article, paragraph and branch numbering; citations checked for displayed existence, separate from legal effect; small semantic models of minors, arbitration form and quorum rules; error-injection tests.
- **To do:** No licence for the new code; README in Korean.
- First seen 2026-12-12, last checked 2026-12-12.

<a id="croatia-srpnt-leanlaw"></a>
### leanlaw: Croatian legislation to 10 December 2026, with citation index, kernel-checked reference faults and a findings site

- **Who:** srpnt (GitHub)
- **Jurisdiction / domain:** Croatia – Croatian statutes in force at the cutoff: references within and between statutes, calendar dates, repeated words, status of cited laws
- **Corpus:** Gazette indexes since 1990, government catalogue of legislative acts, source publications with hashes; 7,112 dated records. Size: 89 Lean files (3.7 MB); 935 catalogue acts; 798 original editions in the internal scan. Official source: yes (Narodne novine and government catalogue).
- **Repository:** https://github.com/srpnt/leanlaw – licence None, created 2026-12-10, last commit 2026-12-10, 26 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0 (lean/lean-toolchain); Mathlib: no. Build: python3 tools/verify.py (README: about 15 minutes). Status: CI green: Check Lean project, 4 recent runs. Verdict: CI passes.
- **Corpus and faults (as reported):** 798 original statute editions in the internal citation scan; n/a references checked; n/a faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-12. Counts: 56,840 internal citations (1,442 name a paragraph the index does not number, 0 a missing article) and 379 cross-statute (28 unresolved). Date and wording findings are judged by an AI assistant, not a lawyer; README says legal review is open.
- **Techniques:** ref-resolve (56,840 internal and 379 cross-statute citations checked); in-force (109 citations from in-force statutes to ceased ones); source-fidelity (gazette archive checksums and source hashes); proved-vs-read (each finding labelled proved or read); versions (dated status index and identified editions)
- **Approach (A, L2):** Statute editions indexed by article and paragraph; each broken reference listed in a kernel theorem; calendar and deadline findings checked by date rules; AI-assisted judgments kept apart from proved findings.
- **To do:** README calls the repo private and lists release steps open (double reading, legal review, 12 status conflicts); builds on sime443/lean-croatian-law (croatia-sime443), history kept.
- First seen 2026-12-12, last checked 2026-12-12.

<a id="switzerland-jessems"></a>
### lean-swiss-law (jessems): Swiss federal and cantonal law, three language versions compared

- **Who:** jessems (GitHub)
- **Jurisdiction / domain:** Switzerland (federal and cantonal) – Federal acts in force (SR 1–9, treaties excluded) in German, French and Italian; cantonal acts in four multilingual cantons; numbering of cantonal act versions in 23 cantons
- **Corpus:** Fedlex XML snapshot of 2026-12-10: 1,761 of 1,785 federal acts in force checked; cantonal layer from third-party renderings, spot-checked against official cantonal portals. Size: 8,832 Lean files; 7,003 theorems on language versions and footnote links, 5,283 on federal numbering. Official source: yes for the federal layer (Fedlex); cantonal layer from third-party renderings.
- **Repository:** https://github.com/jessems/lean-swiss-law – licence MIT (LICENSE file; GitHub reports NOASSERTION), created 2026-12-11, last commit 2026-12-28, 107 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build per layer (federal, cantonal, numbering, dates, cantonal references); guard scripts reject sorry and native_decide; mutation tests. Status: GitHub Actions verify workflow: success. Verdict: CI green; the kernel checks the lists against generated data, not the parser.
- **Corpus and faults (as reported):** 1,761 federal acts in force (three language versions); n/a references checked; n/a faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-16 (commit 4aab669; Fedlex snapshot 2026-12-10). Two proved classes of differences between language versions in the body of the acts: 1,804 elements present in one version and absent from another, and 34 repealed stubs that have text in another version. Precision was judged by three language models on samples (98.3 percent and 100 percent), not by lawyers. Footnote links: 0 to targets missing from the index, 1,349 to acts no longer in force. A difference is a fact about the published texts, not a judgement on the legislator.
- **Techniques:** multilingual (exact lists of elements missing between German, French and Italian versions); ref-resolve (footnote links to other federal acts checked against the Fedlex index); in-force (links to acts no longer in force; repealed stubs against live text); numbering (gaps, order breaks and duplicate labels proved per language version); proved-vs-read (heuristic Tier B findings kept out of proved counts; precision table per class)
- **Approach (A, L1):** Proves, per act, the exact list of structural elements present in one language version and absent from another, and the status of footnote links, with the list functions specified for all inputs. Numbering gaps and duplicates are checked per language. Precision is judged by three language models voting blind, not by lawyers; text heuristics are kept apart.
- Source: [Dashboard](https://jessems.github.io/lean-swiss-law/)
- Source: [Entry proposed by the author (PR #6), rewritten for the map](https://github.com/lszoszk/lean-law-map/pull/6)
- Post: [@jessems, 2026-12-12](https://x.com/jessems/status/2131615810141470773) – Swiss site update: 1,761 federal acts in three languages plus 16,882 cantonal act versions in 23 cantons; 1,804 provisions missing from one language version.
- First seen 2026-12-12, last checked 2026-12-29.

<a id="slovenia-kokelj"></a>
### lean-slovenian-law: all 2,079 Slovenian acts in force with every cross-reference checked in Lean

- **Who:** Žiga Kokelj (GitHub)
- **Jurisdiction / domain:** Slovenia – 62 acts incl. the code of obligations (OZ), companies (ZGD-1), civil and criminal procedure, criminal code, employment (ZDR-1), tax, insolvency, banking, insurance, pensions, public administration; plus a contract checker
- **Corpus:** Consolidated texts (NPB) from PIS, pinned with sha256 and version id; parsed to article, paragraph and point. Size: 2,079 acts, 63,398 articles, 177,459 paragraphs, 85,765 references checked, 30,379 Lean theorems (README). Official source: no (PIS consolidated texts are informational; the README says only the Uradni list RS is authoritative).
- **Repository:** https://github.com/zkokelj/lean-slovenian-law – licence Apache-2.0, created 2026-12-10, last commit 2026-12-28, 110 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no (not stated). Build: Python pipeline generates Lean per act; lake build. Status: Workflow 'CI' (ci.yml), added 27 Dec 2026, on push to main and pull_request runs lake build and an axiom audit; latest run on main 28 Dec 2026 succeeded (run 52399196090). Verdict: README states no sorry, no custom axioms, no native_decide; 275 .lean files in the tree.
- **Corpus and faults (as reported):** 2,079 acts (63,398 articles; incl. 1,285 treaty ratifications); 85,765 references checked; n/a faults proved in Lean; n/a confirmed genuine; 14 found by reading. Basis: README of 2026-12-28 (commit 06039df). Lean proves which extracted references point at repealed, annulled or missing text; most are intended transitional references. Of 69 suspicious references read twice and reviewed, 14 are dangling (51 intended or harmless, 3 unclear, 1 where readings differ). 798 more candidates await their readings. The README now estimates from a sample that 1,300 to 2,800 internal references are missed. Findings are candidates; none checked by a lawyer.
- **Techniques:** ref-resolve (27,560 internal, cross-act and relative references checked by the kernel); in-force (references to repealed or Constitutional-Court-annulled paragraphs proved); source-fidelity (pinned PIS bytes with sha256; contract quotes checked word for word); proved-vs-read (mechanical, proved and reading labels; two readings must agree); calc-properties (statutory floors and caps tested against contract values)
- **Approach (A, L1 (structure and references); small executable rules for a contract checker):** Lexifina-style structure and reference layer for 62 acts, with three labels for every result: mechanical (Python), proved (Lean kernel) and reading. Lean proves which references point at repealed, annulled or missing provisions; 69 suspicious ones were read twice, and only verdicts where both readings agree count (16 dangling, 48 intended, 3 unclear, 2 split). 26 references to missing paragraphs await a second reading. A contract checker reads contract values with clause id and verbatim quote and lets Lean test them against statutory floors and caps; a missing field comes out 'not stated', never 'passed'.
- **To do:** Check whether the second readings of the 798 waiting candidates land.
- Post: [@zigakokelj, 2026-12-13](https://x.com/zigakokelj/status/2132188201812894013) – Author's launch post: 62 acts, 27,560 references, 1,129 theorems, 16 references to repealed, annulled or missing provisions confirmed by two readings.
- Post: [@zigakokelj, 2026-12-16](https://x.com/zigakokelj/status/2133311315829809326) – Full corpus announced: 2,079 acts, 85,671 references checked by the kernel, no sorry.
- First seen 2026-12-12, last checked 2026-12-29.

<a id="korea-kds5601"></a>
### Korean_Law_Lean: 87 Korean statutes with per-article Lean definitions and a contradiction checker

- **Who:** KimDaeseong (GitHub KDS5601)
- **Jurisdiction / domain:** Republic of Korea – 87 laws: Constitution, Civil, Criminal and Commercial Codes, civil and criminal procedure, Framework Act on Administration, administrative procedure and litigation, tax, labour, social security, education, finance, plus 10 further laws chosen alphabetically
- **Corpus:** Texts of laws in force from the National Law Information Center (law.go.kr) split into article, paragraph, item and sub-item, with preamble and addenda; 50 laws taken from the legalize-kr archive at a pinned commit because law.go.kr could not be reached. Size: 87 laws, 10,213 articles (480 marked deleted), 1,815 addenda; 1,709 of the 9,733 non-deleted articles have an own Lean definition (README of 12 Dec 2026). Official source: yes for the laws fetched from law.go.kr; 50 laws come from an archive and were not compared with the latest official versions (README).
- **Repository:** https://github.com/KDS5601/Korean_Law_Lean – licence Apache-2.0, created 2026-12-12, last commit 2026-12-27, 27 commits, 1 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no (lakefile has no Mathlib dependency). Build: lake build; lake test; lake exe law (checks, article lookup, search); python scripts/build_site.py makes an offline reading page. Status: No GitHub Actions workflow in the repository (CI judge, 12 Dec 2026). Verdict: README states no sorry, axiom or native_decide count; lakefile sets warningAsError; 185 .lean files in the tree; nothing was built locally.
- **Techniques:** conflicts (candidate contradictions between and inside articles; Range.conflict_iff proved); deontic-types (duty or permission against prohibition clauses matched by act wording); defeasibility (proviso translated as condition and not exception implies effect); source-fidelity (import script pins version numbers, dates and archive commit; --check re-compares text)
- **Approach (A, L2 (typed definitions of articles); L3 only for the numeric-range and definition contradiction checks):** Statute text is stored per article, paragraph and item as Lean data. Articles are then translated by hand into Lean definitions (for example the age of majority as 19 <= age), and a sentence splitter separates condition, exception proviso and effect. A checker looks for candidate contradictions between articles (duty or permission against prohibition, or numeric ranges with no common value) and inside one article; a proved lemma says two ranges conflict exactly when they share no value. The README says the checker judges neither legal effect nor priority, that zero candidates proves nothing about consistency, and that same wording may apply in different contexts.
- **To do:** No CI. Check whether lists of contradiction candidates are committed or only shown in the generated page, and whether the 50 archive-sourced laws are compared with law.go.kr. No X post found yet. Other Korean entries: korea-klaw, korea-formalizelaw-kr, korea-constitution, korea-labour-ext.
- First seen 2026-12-12, last checked 2026-12-12.

<a id="spain-ivanpayan"></a>
### lean-spanish-law: every in-force consolidated BOE norm, state and regional, with references checked in Lean

- **Who:** Ivan Payan (GitHub IvanPayan)
- **Jurisdiction / domain:** Spain – All in-force consolidated norms in the BOE (6,865 state, 3,180 regional) at 11 Dec 2026; checks of links to other norms, article references between norms and internal references; amendment history of broken references
- **Corpus:** Consolidated XML (all versions of each provision) and HTML from the BOE open-data API, with SHA-256 for every downloaded text; snapshot of 11 Dec 2026. Size: 10,045 norms (6,865 state, 3,180 regional); 14,634 theorems; 124,406 BOE links, 58,212 article-level references to other norms and 123,244 internal references checked (README). Official source: no (BOE consolidated texts are informational; regional norms are official only in each region's gazette, per README).
- **Repository:** https://github.com/IvanPayan/lean-spanish-law – licence MIT, created 2026-12-12, last commit 2026-12-18, 33 commits, 2 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no (lakefile has no Mathlib dependency). Build: lake build in lean/; tools/auditoria.sh; mutation tests; SHA256SUMS check (README: about 100 s on 10 cores). Status: Workflow 'lean' (lean.yml), push and pull_request, runs lake build; latest run on main 12 Dec 2026 23:28 UTC: success (CI judge, 13 Dec 2026). Verdict: README: 14,634 theorems by decide +kernel, no sorry, no native_decide, no own axioms; checker proved equal to a linear-search specification; 10 altered theorems or data rejected by Lean; 96 .lean files in the tree.
- **Corpus and faults (as reported):** 10,045 in-force norms (6,865 state, 3,180 regional); n/a references checked; n/a faults proved in Lean; 1,563 confirmed genuine; n/a found by reading. Basis: README (snapshot of 2026-12-11), commit f36545f of 2026-12-18. Three layers: 124,406 BOE links (1,974 do not resolve), 58,215 article-level references to other norms (1,252 do not resolve), 123,401 internal references (3,807 do not resolve). 1,264 broken references are traced to a later reform. A row-by-row hand review of 2,996 faults found 1,563 real (1,114 from a reform that did not update the reference, 432 typos, 17 BOE consolidation errors), 1,216 understandable exceptions and 217 not faults; the README states 2,052 faults in law applicable today. All 3,336 implicit-reference candidates were reviewed: 508 real. Hand-checked samples are small and give an order of magnitude; some faults are deliberate transitional references.
- **Techniques:** ref-resolve (124,406 BOE links and 58,212 article references checked by the kernel); in-force (references to empty, repealed, annulled or lapsed blocks listed as faults); versions (BOE version history identifies the reform that broke each reference); proved-vs-read (kernel-proved lists apart from hand-sampled precision per family)
- **Approach (A, L1 (structure and references, with an equivalence proof for the checker)):** Lexifina-style structure and reference layer over the whole consolidated BOE, state and regional. Lean states, norm by norm, the exact list of references that point to something that does not exist, is empty or has lapsed, and the fast checker is proved equivalent to a naive search. Because the BOE keeps every version, each broken reference is traced to the amendment that broke it, and published reforms not yet in force are compared with today's text. Precision is hand-sampled per family; implicit internal references are candidates only (0 of 10 real in a sample). The README says the code and reviews were done by an AI assistant with human supervision, not a jurist, and that Lean does not interpret the law.
- **To do:** CI failing on the SHA256SUMS step; a newer run was in progress. Re-check. Compare with spain-leyprobada (32 laws), spain-constitution and spain-et, which the README names as related. No X post found yet.
- Source: [lean-spanish-law: explorer of all faults (GitHub Pages)](https://ivanpayan.github.io/lean-spanish-law/)
- Post: [@ivanpayanm, 2026-12-17](https://x.com/ivanpayanm/status/2133377663142084685) – Thread by the author: 2,052 faults (missing target articles, wrong citation dates, duplicate numbering) across 10,045 national and regional instruments.
- Post: [@ivanpayanm, 2026-12-17](https://x.com/ivanpayanm/status/2133377667294732524) – Same thread: credits the Lexifina method of 7 December and points to this map.
- First seen 2026-12-12, last checked 2026-12-19.

<a id="mexico-leanstitucion"></a>
### LEANstitución Mexicana: the Constitution of Mexico 1917–2026 as a Lean 4 program

- **Who:** Alexis Alberto Reyna Sánchez (GitHub)
- **Jurisdiction / domain:** Mexico – Constitution of the United Mexican States (CPEUM): 136 articles, 602 transitory articles of 159 reform decrees, dated reform histories since 1917; one proved contradiction (arts. 94 and 97); reform-drafting language
- **Corpus:** Official compiled CPEUM text of the Cámara de Diputados (last reform DOF 07-10-2026) and the chronological compilation of the Supreme Court (SCJN), 161 PDFs; source hashes in data/MANIFEST.json; the cut-off text enters the kernel as code points, the histories as byte edits. Size: 136 articles, 1,661 provisions, 130,225 words; 159 reform decrees with 602 transitory articles; 155 histories, 1,036 dated versions, 881 reforms, 16,383 edits; 377 theorems (README). Official source: yes (Cámara de Diputados compiled edition and SCJN compilation; the README says the project itself is not an official edition).
- **Repository:** https://github.com/AlejoReyna/LEANstitucion_Mexicana – licence Apache-2.0, created 2026-12-11, last commit 2026-12-12, 13 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no (README: core Lean 4 only). Build: lake build; lake exe reporte; scripts/audit.sh (fails the build on sorry, native_decide or non-standard axioms). Status: Workflow 'CI' (ci.yml, jobs lean and datos), push + pull_request + weekly schedule, run 2026-12-12 03:16 UTC: success (CI judge, 12 Dec 2026). Verdict: README: no sorry, no native_decide, no custom axioms; of 377 theorems 208 use no axiom and 169 only propext; 189 .lean files.
- **Techniques:** versions (881 reforms replayed from 1917 with checks after each reform); source-fidelity (source PDFs hash-pinned; final text equals SCJN version byte for byte); conflicts (theorem that art. 94 and art. 97 cannot both hold); proved-vs-read (394 rule-based and 208 read classifications kept apart, with confidence band); llm-extraction (208 transitory articles classified by AI-assisted reading, reasons recorded)
- **Approach (A, L2 (typed dates, counts and edit histories); one proved inconsistency between arts. 94 and 97):** Reads the Constitution as a program. Every reform is stored as an edit list over the previous version and the kernel replays all 155 histories from 1917, checking length and fingerprint after each reform and the final text byte for byte against the SCJN compilation; 4,405 sabotaged histories are rejected except 367 equivalent ones. It measures how much text is 'spent' (30.8 % of words, band 29.3–35.2 %; 73.9 % of transitory words), proves that art. 94 (presidency of the Court renewed every two years) and art. 97 (every four years) cannot both hold, and shows a dangling reference to the Asamblea Legislativa del Distrito Federal. A small language lets a reform be written, checked against the text and re-tested. The README states what is a judgment: 394 transitory classifications by rule, 208 by AI-assisted reading, none checked by a lawyer.
- **To do:** 208 transitory readings (57 doubtful) are AI-assisted and not lawyer-checked; the art. 99 SCJN duplicated-sentence case is open; the weekly CI checks the Cámara text for new reforms. No X post found yet.
- First seen 2026-12-12, last checked 2026-12-12.

<a id="nepal-nepaleansambidhan"></a>
### Nepaleansambidhan: the Constitution of Nepal with two amendments replayed as exact edits

- **Who:** Mumukshu D.C (GitHub)
- **Jurisdiction / domain:** Nepal – Constitution of Nepal (35 Parts, 308 Articles, 9 Schedules), 2072 text and two amendments; bill-writing language; 20 open findings on printing differences
- **Corpus:** 2072 base text, two amendments, the Law Commission 2081 text and the Ministry of Law consolidated copy (Nepali PDFs); each page read twice, from glyph ids and with Tesseract (nep); sources listed with sha256 in data/MANIFEST.json but not stored in the repository. Size: 35 Parts, 308 Articles, 9 Schedules; 20 open findings (README). Official source: no (Ministry of Law copies and Wayback copies of Gazette page scans; the README says no Gazette was checked by a human and the text is not official).
- **Repository:** https://github.com/scuba3198/nepaleansambidhan – licence Apache-2.0, created 2026-12-11, last commit 2026-12-12, 29 commits, 1 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no (no dependency in lakefile.toml). Build: lake build (the workflow limits it to two minutes); tools/audit.sh; python tools/build_site.py for the site. Status: Workflow 'site' (site.yml), push to main, calls 'build' (build.yml: lake build, audit, bill and kernel-rejection tests); run 2026-12-12 10:25 UTC: success (CI judge, 12 Dec 2026). Verdict: README: Lean proves recorded 2072 text plus recorded edits gives recorded 2081 text, not that the recorded texts match the print; 54 .lean files; audit script run in CI, no axiom counts stated.
- **Techniques:** versions (two amendments and print differences replayed as exact edits); source-fidelity (every source with address and sha256; no hand edits to force a match); differential (browser engine, Python and Lean replays must agree); llm-extraction (page readings settled by an AI agent comparing glyph and OCR reads); proved-vs-read (open findings kept apart from anything Lean proves)
- **Approach (A, L1 (structure, amendment history as checked edits, typed bills)):** Built from Leanvidhan. The Constitution is Lean data; the 2072 text, the two amendments and the printing differences between copies are byte edits that Lean, Python and JavaScript each replay to the recorded 2081 text. A bill language lets a bill be written against the 2081 text: a wrong quotation does not compile and a bill touching an open finding is warned. A static site offers reading, search, article history and a bill check in the browser. The README lists 20 places where the Law Commission 2081 text differs from the Ministry copy in a way that could affect meaning; none is verified by a person and none is called an error unless Lean proves it.
- **To do:** 20 open findings are unverified by any person; the date of the second amendment (2077-03-04 recorded, 2077-03-18 in the Ministry copy) is unexplained. Check for human verification against the Gazette. No X post found yet.
- Source: [Nepaleansambidhan – project site](https://scuba3198.github.io/nepaleansambidhan/)
- First seen 2026-12-12, last checked 2026-12-12.

<a id="canada-constitution-blair"></a>
### canadian-law-lean: the Canadian constitutional documents in English and French with every cross-reference checked, and Criminal Code Part I

- **Who:** Derek Blair (GitHub)
- **Jurisdiction / domain:** Canada – Constitution Acts 1867 and 1982 with the Charter, Canada Act 1982, the 30 documents named in the schedule to the Constitution Act, 1982 (s. 52(2)), and the Criminal Code (R.S.C. 1985, c. C-46) Part I, ss. 1–45
- **Corpus:** Justice Laws consolidations (XML, full-text HTML, index pages) pinned with SHA-256, English and French; documents not in Justice Laws are DERIVED consolidations with pinned sources, amendment chains and status qualifications. Size: 2,633 provision and structural nodes in 32 document identities; 1,715 checked reference edges; Criminal Code Part I: 708 English and 681 French nodes, 831 use sites over 151 defined terms (README). Official source: no (Justice Laws office consolidations; derived texts are labelled DERIVED and are not presented as Justice Laws consolidations, per the README).
- **Repository:** https://github.com/derekblair/canadian-law-lean – licence none (no LICENSE file in the repository), created 2026-12-09, last commit 2026-12-22, 96 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.35.0; Mathlib: no (bundled core and Std only, no external packages). Build: lake build; lake env lean CanadianLaw/Audit.lean; python3 tools/verify.py for the full offline release check. Status: No GitHub Actions workflow in the repository (CI judge, 12 Dec 2026). Verdict: README: standard axioms only, fully machine-checked with no gaps; 68 .lean files in the tree.
- **Corpus and faults (as reported):** 2,633 provision and structural nodes in 32 document identities; 1,715 references checked; n/a faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README read 2026-12-18. 1,715 is the number of checked target edges in the joined reference layer of the constitutional documents. A separate Criminal Code layer (Parts I-IV, 4,578 nodes, 2,020 internal edges) is reported apart, and FAULTS.md now lists findings M3-F001 to M3-F154. Update 22 Dec: the Criminal Code layer now runs to Part XIII plus Parts VIII and VIII.1 (10,085 nodes in the joined catalogue), with findings numbered to M3-F235.
- **Techniques:** ref-resolve (1,715 checked target edges; every internal link carries source and target identity); in-force (status carried per node; repealed and spent text retained and labelled); multilingual (English and French nodes paired; bilingual pairing theorems); source-fidelity (pinned Justice Laws files with SHA-256; DERIVED texts labelled with sources); versions (derived consolidations built from amendment chains, e.g. Manitoba Act, 1870)
- **Approach (A, L1 (structure, status and cross-references, bilingual pairing); a bounded semantic slice at L2 (division-of-powers classes, amendment thresholds, Senate and Commons arithmetic)):** A structure and reference layer for the Canadian constitutional documents. The headline theorem proves that the schedule rows are exactly 1–30 and that none is pending; the kernel checks provision identity, language, status, target resolution and English–French structural pairing. Criminal Code Part I is built the same way, with a definition graph whose use sites the kernel resolves from the definitions' stated scopes. The README says the legal meaning of the provisions is not formalised, that no theorem says what the law requires, and that source extraction, reference identification and legal classification are external steps. One finding it proves: the allocations listed in s. 37 sum to 309 while the sentence states 308.
- **To do:** No X post found yet. No LICENSE file and no CI. Check whether the later Criminal Code tranches land and whether the M3-F findings are reviewed. Complements canada-federal (federal Acts and regulations); this repo covers the constitutional documents.
- Source: [Preprint: methods and trust boundary (in the repository)](https://github.com/derekblair/canadian-law-lean/blob/main/paper/preprint.pdf)
- Post: [@derekblr, 2026-12-12](https://x.com/derekblr/status/2131870300203884855) – Author announces the repository: every document in the schedule to the Constitution Act, 1982, in English and French, with cross-references machine-checked.
- First seen 2026-12-12, last checked 2026-12-23.

<a id="japan-activetk-hourei-lean"></a>
### Hourei.lean: 9,000 Japanese laws in force checked for faults, 708 of them proved in Lean 4

- **Who:** ActiveTK (GitHub)
- **Jurisdiction / domain:** Japan – All laws in force on 2026-12-10 in e-Gov (statutes, cabinet and ministerial orders, rules): references, read-as clauses, numbering, brackets, unused defined terms, outdated titles
- **Corpus:** e-Gov law standard XML from the bulk download (taken 2026-12-09), one version per law by enforcement date; e-Gov law API v2 for amendment history; Official Gazette and House of Representatives texts for checking amendments. Size: 9,000 laws, 10,338 versions including different enforcement dates (README). Official source: no (e-Gov law search XML; amendments are checked against the Official Gazette and the House of Representatives texts).
- **Repository:** https://github.com/ActiveTK/hourei-lean – licence none (no LICENSE file in the repository), created 2026-12-10, last commit 2026-12-10, 1 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no (not stated). Build: Python scripts under tools/ check e-Gov XML and generate Lean (gen_lean2.py, gen_lean3.py); lake build takes about 40 minutes and up to 6 GB of memory per full-text module (README). Status: No GitHub Actions workflow in the repository (read 12 Dec 2026). Verdict: README: proofs are all decide +kernel; 691 .lean files in the tree; the README does not state a sorry or axiom audit.
- **Corpus and faults (as reported):** 9,000 laws in force on 2026-12-10; n/a references checked; 708 faults proved in Lean; 1,040 confirmed genuine; n/a found by reading. Basis: results/README.md of 2026-12-10. 1,040 faults confirmed in 552 laws after reading each candidate against the text; 708 of them are kernel-checked theorems. 4,039 stale references in spent provisions are kept apart and not counted. Findings are not checked by a lawyer.
- **Techniques:** ref-resolve (references to missing articles, paragraphs and items; 245 proved); in-force (references to deleted or repealed provisions and laws); numbering (duplicate paragraph or item numbers); versions (promulgated but not yet enforced versions also checked); proved-vs-read (708 of 1,040 faults kernel-checked, the rest confirmed by reading)
- **Approach (A, L1 (structure, references and wording faults)):** Python checks of every law in force for references to missing or deleted articles, paragraphs and items, mismatched law names and numbers, shifted references, read-as words absent from the target, duplicate numbers, bracket mismatches, unused definitions and citations by former titles. Confirmed faults become Lean theorems (Faults.lean, Faults2.lean) over generated law modules, proved by decide +kernel. The results page counts 1,040 confirmed faults in 552 laws, of which 708 are kernel-checked, and lists 4,039 further stale references in spent provisions separately, not counted as faults.
- **To do:** Single commit; no LICENSE file; no CI. Check whether CI, a licence and an X post appear. Compare with other Japanese entries (japan-jp-law-lean, japan-anno) for overlapping findings.
- Source: [法令.lean – project site](https://hourei-lean.activetk.jp/)
- First seen 2026-12-12, last checked 2026-12-12.

<a id="china-futuremeng-openlaw-drug-reg"></a>
### OpenLaw / drug-reg-lean: 469 Chinese drug-regulation documents with internal references checked in Lean 4

- **Who:** futuremeng (GitHub)
- **Jurisdiction / domain:** China – Pharmaceutical, vaccine, medical-device and cosmetics regulation: laws, administrative regulations, departmental rules, CDE guidance, directly affiliated agency documents and provincial documents of 31 provinces
- **Corpus:** Official docx from flk.npc.gov.cn, NMPA and SAMR rule pages, CDE guidance (two scanned documents by OCR), provincial agency sites; split into article, paragraph and item with a SHA-256 manifest. Size: 469 documents, 2,704,064 characters, 8,334 articles, 3,931 cross-references (README of corpus/drug-reg-lean). Official source: no (texts collected from official websites; the README says Lean guarantees only that the reference graph is self-consistent, not that extraction is faithful).
- **Repository:** https://github.com/futuremeng/OpenLaw – licence Apache-2.0, created 2026-10-23, last commit 2026-12-29, 357 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no (not stated). Build: scripts/gen_lean_corpus.py generates one Lean module per document; lake build in corpus/drug-reg-lean/lean; scripts/check_drug_lean.py is the gate. Status: Workflow 'ci' (ci.yml) runs Go vet, tests and desktop builds only, with no Lean step; latest run 2026-12-10 success. The CHANGELOG says the 469 modules with three theorems each were proved and lake build was green (read 12 Dec 2026). Verdict: DrugReg.lean header: three theorems per document (danglingInternal, externalIndex, designationsUnique), all by decide, no sorry and no custom axiom; 471 .lean files in the tree.
- **Techniques:** ref-resolve (danglingInternal theorem per document over 3,931 extracted references); numbering (designationsUnique theorem per document); source-fidelity (SHA-256 manifest and 129-article sampling against source texts); versions (2002 and 2026 versions of the drug administration regulation kept side by side); proved-vs-read (public ledger separates proved reference faults from sampled extraction checks)
- **Approach (A, L1 (structure and cross-references)):** OpenLaw is a Go knowledge base of Chinese legal texts; its corpus/drug-reg-lean part follows the Lexifina path for drug regulation. A generator turns the structured corpus into one Lean module per document, each with three theorems on dangling internal references, external references and unique designations. Faults are grouped into families with a regression gate, a public CORRECTIONS ledger with independent reviewer sign-off, and a sampling of 129 articles against the source texts that reached 100 percent on the stated accuracy axes after fixes. The README states the Lean layer does not guarantee extraction fidelity. The public repo is a read-only snapshot that can lag behind the internal one.
- **To do:** Lean layer is a subfolder of a Go project; CI has no Lean step. Check for a Lean CI, a Lean-specific README with fault counts and an X post. The README repo-class note says the public face can lag behind HEAD.
- First seen 2026-12-12, last checked 2026-12-12.

<a id="brazil-compilalei"></a>
### CompilaLei: 170 Brazilian federal norms with references, revoked and vetoed provisions and STF rulings checked in Lean 4

- **Who:** Lucca Zenóbio (GitHub themrzmaster)
- **Jurisdiction / domain:** Brazil – 170 federal complementary laws, ordinary laws and decrees, including LC 214/2025 and LC 227/2026 (tax reform) and Lei 14.133/2021 (public procurement); linter for bills (PL, PLP, PEC) via the Chamber of Deputies open-data API
- **Corpus:** Updated official texts from the Chamber of Deputies and Senate metadata, parsed to the structure of Complementary Law 95/1998 (articles, paragraphs, items, sub-items, annexes); overlay of STF decisions. Size: 170 federal norms, 86,341 provisions; 16,782 valid references proved; 504 failure certificates; 44 provisions held unconstitutional by the STF (README). Official source: no (compiled texts from the Chamber of Deputies; the README separates portal compilation errors from legislative errors).
- **Repository:** https://github.com/themrzmaster/compilalei – licence MIT, created 2026-12-08, last commit 2026-12-28, 20 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no (lake manifest lists no Mathlib). Build: lake build, then ./tools/audit.sh; Python pipeline fetches, parses and generates Lean (tools/gen_lean.py). Status: Workflow 'CI' (ci.yml), push to main + pull_request; job lean-and-audit runs lake build and tools/audit.sh; run 2026-12-10 success. A separate daily sync workflow also rebuilds the proofs (read 12 Dec 2026). Verdict: README: 504 failure certificates proved without sorryAx and native_decide; the audit accepts only propext, Classical.choice and Quot.sound; 354 .lean files in the tree.
- **Corpus and faults (as reported):** 170 federal norms (86,341 provisions); n/a references checked; 504 faults proved in Lean; 407 confirmed genuine; n/a found by reading. Basis: README of 2026-12-13 (commit ba1b9b3). 504 formal failure certificates; 407 findings marked tier_1_public after checking against the official Chamber HTML; 16,782 references proved valid; 44 provisions held unconstitutional by the STF still print in the compiled texts (34 whole, 10 partial). False positives are logged in results/audit_log.md.
- **Techniques:** ref-resolve (16,782 valid references proved in the kernel); in-force (revoked, vetoed and STF-annulled provisions tracked); numbering (duplicate numbering and parágrafo único versus §1º proved); source-fidelity (tools/verify_truth.py checks findings against official HTML); proved-vs-read (tier_1_public needs official-text check; LLM layer kept optional)
- **Approach (A, L1 (structure, status and references)):** Adaptation of lean-us-law to Brazilian legislative drafting: Lean modules for 170 federal norms prove which references hit existing provisions, which provisions are revoked, vetoed or struck down by the STF, duplicate numbering and mismatches between 'parágrafo único' and '§ 1º'. Findings are triaged into tiers; only those checked against the official Chamber HTML reach tier_1_public, and an optional language-model layer cannot enter that tier without human reading of the whole article. A web explorer, an amendment-draft generator, a bill linter, a veto simulator and a browser extension sit around the proofs.
- **To do:** Seven commits, very new. The README also contains a claim about a Riemann Hypothesis proof that is not about this project; ignore. Check the daily sync workflow (failed once on 2026-12-09) and look for an X post. Brazil already has other entries by different authors.
- Source: [CompilaLei – project site](https://compilalei.vercel.app)
- First seen 2026-12-12, last checked 2026-12-29.

<a id="brazil-lei-br-schneider"></a>
### lean-lei-br: the Brazilian Constitution of 1988, its amendments and three treaties in Lean 4, with 90 recorded errors

- **Who:** Victor Gabriel Schneider (GitHub)
- **Jurisdiction / domain:** Brazil – Federal Constitution of 1988 as in force, the own rules of amendments 1 to 142 and the 6 revision amendments, and the three treaties with the force of an amendment; complementary laws, ordinary laws and decree-laws are planned (0 read)
- **Corpus:** Planalto texts of the Constitution, of the amendments and of the treaties, converted to provisions; amendment text 1 to 139 and revision from the ctresb/leis repository. Size: 5,017 provisions read (Constitution 3,380; amendments 1,204; treaties 433); 5,167 rules; 90 errors (README); 69 .lean files. Official source: yes (Planalto; README says the conversion of the official text is not proved).
- **Repository:** https://github.com/VictorGSchneider/lean-lei-br – licence CC0-1.0, created 2026-12-09, last commit 2026-12-09, 5 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no (no dependencies in the manifest). Build: ./verificar.sh (needs elan, Python 3, pdftotext and a checkout of ctresb/leis). Status: No GitHub Actions workflow in the repository (CI judge, 12 Dec 2026). Verdict: Not built here; 69 .lean files in the tree; results shipped as CSV, JSON, SQLite and a static page.
- **Corpus and faults (as reported):** 5,017 provisions read (Constitution 3,380; amendments 1,204; treaties 433); n/a references checked; 11 faults proved in Lean; n/a confirmed genuine; 74 found by reading. Basis: README of 2026-12-09. 90 errors recorded (4 high, 33 medium, 53 low severity): 11 proved by the kernel, 5 model-based, 74 by language-model reading without proof. Findings not reviewed by a jurist.
- **Techniques:** ref-resolve (cross-references (remissões) converted to Lean; dangling ones listed as errors); in-force (11 errors proved: cited provision does not exist or is not in force); procedure (hand-written theorems on the legislative process); proved-vs-read (errors graded provado, modelo, leitura)
- **Approach (A, L1 (structure and cross-references); hand-written theorems for ranges, succession and the legislative process):** Lexifina-style structure and reference layer for the Constitution, amendments and treaties, with a kernel library adapted from lean-us-law (CC0). Errors are graded by what backs them: 11 proved (the kernel confirms the cited provision does not exist or is not in force), 5 model (a formalised scenario is proved; calling it an error is interpretation) and 74 reading (found and checked by language models, no proof). The README says the project was made with AI assistance, the findings were not reviewed by a jurist, take no account of statutes, rules of procedure or Supreme Court decisions, and are not legal advice.
- **To do:** No CI workflow yet; check later. Overlaps in corpus with brazil-constitution and the Cendar Lab entry (same Constitution, different method). Statutes (complementary and ordinary laws) are at 0 read.
- First seen 2026-12-12, last checked 2026-12-12.

<a id="brazil-erros-logicos-cf88"></a>
### Erros lógicos na Constituição de 1988: automated audit of the Constitution and ADCT, with Lean checks

- **Who:** Simião Cavalcante (GitHub)
- **Jurisdiction / domain:** Brazil – Federal Constitution of 1988 and ADCT as compiled by Planalto on 9 December 2026: numbering, references, numerals, numerical ranges, punctuation of lists
- **Corpus:** Planalto compilation of 9 December 2026, parsed to provisions with identifiers and amendment notes; texts of the amending acts checked for the serious findings. Size: 3,383 provisions in force; 1,025 internal references; 614 numbering groups; 186 numeral and spelled-out pairs; 5 .lean files (README). Official source: no (Planalto compilation, not the Diário Oficial; the README says so).
- **Repository:** https://github.com/simiao-cavalcante/erros-logicos-cf88 – licence MIT, created 2026-12-09, last commit 2026-12-09, 9 commits, 2 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no (no dependencies in the manifest). Build: cd lean && lake build; ./run.sh for the Python pipeline. Status: Workflow 'Provas em Lean' (lean.yml), push and pull_request, uses leanprover/lean-action; run of 2026-12-09: success (CI judge, 12 Dec 2026). Verdict: README: only standard axioms, no native_decide; mutation tests break each theorem; Lean data file regenerated in CI and diffed.
- **Corpus and faults (as reported):** 3,383 provisions in force; 1,025 references checked; 8 faults proved in Lean; 78 confirmed genuine; 70 found by reading. Basis: README of 2026-12-09. 78 confirmed findings: 8 serious errors, each with a Lean proof of a hand-made translation, and 70 slips. Three of the serious ones were found by scripts, five by model reading. 1,014 of 1,025 references point at a provision in force. No jurist has reviewed the findings.
- **Techniques:** ref-resolve (1,025 internal references checked in Lean; 5 point at revoked provisions); in-force (references to revoked provisions proved, e.g. ADCT art. 107); numbering (614 numbering groups checked against LC 95/1998); proved-vs-read (layer table separates scripts, proofs and model reading)
- **Approach (A, L1 for structure, references and numerals; L2 for hand-translated numerical ranges and serious errors):** Starts from the Lexifina study and its critique, and labels each layer for what it is: scripts re-checked in Lean for structure, references, numbering and numerals; ranges transcribed by hand and proved with omega; four further serious errors found by language-model reading, translated by hand to Lean with anchors to the official wording. 78 confirmed findings, 8 serious. The README states that Lean found no error on its own, that the kernel guarantees the computation and not the extraction or translation, and that no finding was reviewed by a jurist.
- **To do:** Check whether the planned run on a bill (PEC) in progress and the extension to long statutes (Law 14.133/2021, CTN, CPC) appear.
- Source: [Interactive report (GitHub Pages)](https://simiao-cavalcante.github.io/erros-logicos-cf88/)
- Source: [Lexifina study the project starts from, 'Formally detecting logical errors in US law'](https://lexifina.com/blog/logical-errors-in-us-law)
- First seen 2026-12-12, last checked 2026-12-12.

<a id="venezuela-venlean"></a>
### venLEAN: the Constitution of Venezuela as a Lean 4 program, with its chain of amendments

- **Who:** nochinxx (GitHub)
- **Jurisdiction / domain:** Venezuela – Constitution of the Bolivarian Republic of Venezuela (350 articles), the Amendment No. 1 of 2009, the rejected 2007 reform as a non-edition, and a historical corpus of 26 earlier constitutions
- **Corpus:** Official reproductions of the Constitution and of the 2009 amendment, cross-checked between two official editions and independent copies, with Gazette citations; 26 earlier constitutions downloaded, extracted and measured. Size: 350 articles encoded; 17 numeric cross-references; 7 .lean files (README). Official source: yes (Gaceta Oficial reproductions; no facsimile held, per README).
- **Repository:** https://github.com/nochinxx/venLEAN – licence MIT, created 2026-12-11, last commit 2026-12-19, 17 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no (README: no dependencies). Build: lake build. Status: Workflow 'Lean Action CI' (lean_action_ci.yml), push and pull_request, leanprover/lean-action; run of 2026-12-11: success (CI judge, 12 Dec 2026). Verdict: CI green; README: kernel checks numbering 1 to 350 without gaps, the 17 numeric references, that the 2009 amendment exhausted the five reelection limits, and the derivation of art. 230 from the 1999 text.
- **Corpus and faults (as reported):** 350 articles; 17 references checked; n/a faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-11. Numbering runs from 1 to 350 without gaps or repeats; none of the 17 numeric cross-references is broken. The README itself says the second check says less than it seems, because the text rarely cites itself by number.
- **Techniques:** numbering (kernel checks articles 1 to 350 without gaps or repeats); ref-resolve (17 numeric cross-references, none broken); versions (art. 230 in force derived from 1999 text plus 2009 amendment); source-fidelity (each article compared across two official editions); proved-vs-read (findings labelled Lean, Lectura or Ensayo)
- **Approach (A, L1 (structure, references, edition chain)):** Replays the constitutional text edition by edition: art. 230 in force is derived from the 1999 text by applying the 2009 amendment, and the rejected 2007 reform is kept in the chain as a non-edition. Every finding carries a label: Lean (kernel), Lectura (human reading with machine-checked quotes) or Ensayo (opinion). Records that one of two official editions is missing constitutional text (art. 49, art. 33). Only art. 230 is codified in detail; arts. 160, 162, 174 and 192 await sources that agree. The README says Lean does not check that a coding is faithful to the article, that the check of cross-references 'says less than it seems', and that it measures what the text says, not whether it is applied.
- **To do:** Five open issues, mostly missing facsimiles of the Gazettes; check whether arts. 160, 162, 174 and 192 and the 2017 constituent decrees are codified. Separate from venezuela-lean (Gazette index, different author).
- First seen 2026-12-12, last checked 2026-12-20.

<a id="bangladesh-songbidhan-dhrupo"></a>
### Bangladesher Songbidhan: a Lean 4 checker for the Constitution of Bangladesh and its 17 amendments

- **Who:** Dhrupo (GitHub dhrupo)
- **Jurisdiction / domain:** Bangladesh – Constitution of the People's Republic of Bangladesh: amendment footnotes, replay of the 17 amendments as a timeline, mechanical faults in the published text (act numbers, citation typos, article order, dead references, stale terms) and text left over from amendments struck down by the Appellate Division
- **Corpus:** Constitution as published on bdlaws (act-367) with its footnotes, loaded into Lean; official Bangla text from bdlaws act-957 for the site; court rulings entered by hand. Size: 170 sections, 133 cited footnotes, 17 amendments (README). Official source: bdlaws portal of the Ministry of Law (README does not say whether it is authoritative).
- **Repository:** https://github.com/dhrupo/bangladesher-songbidhan – licence none stated (no LICENSE file), created 2026-12-10, last commit 2026-12-13, 10 commits, 1 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no (lakefile has no dependencies). Build: lake build (runs every #guard and theorem); lake exe songbidhan check. Status: No Lean workflow in the repository; only the GitHub Pages deployment ran (CI judge, 12 Dec 2026). Default branch is 'first-version'. Verdict: README: Tests.lean pins every finding with #guard; 10 .lean files in the tree.
- **Corpus and faults (as reported):** 170 sections (133 cited footnotes); n/a references checked; n/a faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-12. 15 findings (4 errors) from the checker; the README pins them as #guard tests and does not describe lawyer triage of the findings.
- **Techniques:** versions (17 amendments replayed as a dated timeline from footnotes); in-force (text kept from an amendment struck down by the court is flagged); numbering (article-order check; amendments proved numbered 1 to 17 in date order); ref-resolve (dead-reference check for 'article N' pointing at omitted articles (finds none today))
- **Approach (A, L1 (structure, footnotes and amendment history; mechanical checks of the text)):** Loads all sections and amendment footnotes of the Constitution into Lean, replays the 17 amendments in date order (a theorem proves their count and order) and runs ten mechanical checks over the published text. Today it reports 15 findings (4 errors): malformed act numbers in footnotes, text kept from the Sixteenth Amendment that the Appellate Division struck down, and the caretaker-government chapter still shown as omitted after the Thirteenth Amendment was restored. The README says it checks the published text and footnotes, not legal meaning; history comes from footnotes, not a word-by-word replay, and court rulings are entered by hand. Inspired by Leanvidhan (India).
- **To do:** No X post found yet. No CI and no licence file. Court rulings are hand-entered; the Fifteenth Amendment's partly struck sections are not modelled.
- Source: [Project site (Bangla): amendment history, published text and findings, trend analysis](https://dhrupo.github.io/bangladesher-songbidhan/)
- First seen 2026-12-12, last checked 2026-12-13.

<a id="slovenia-kkris0"></a>
### lean-slovenian-law: structural reference checks for Slovenian legislation (PISRS) in Lean 4

- **Who:** GitHub kkris0
- **Jurisdiction / domain:** Slovenia – Consolidated Slovenian acts (NPB) from PISRS: articles, repealed articles, paragraphs and points, local definitions, internal and external references
- **Corpus:** Consolidated texts from the official PISRS API (CC BY 4.0); at first commit only an offline pilot corpus is in the repo, the full download waits for an API token. Size: pilot corpus only (no counts stated). Official source: yes (PISRS).
- **Repository:** https://github.com/kkris0/lean-slovenian-law – licence none (no LICENSE file), created 2026-12-12, last commit 2026-12-12, 1 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.23.0; Mathlib: no. Build: python3 tools/generate.py on the pilot corpus, then tools/build-all.sh. Status: no CI runs. Verdict: not built; one commit, pilot data only.
- **Techniques:** ref-resolve (internal and external references proved to resolve per act); in-force (live articles citing repealed (črtan) articles listed as faults); numbering (article labels like 15.a normalised and checked)
- **Approach (A, L1):** Lexifina/Canadian template adapted to Slovenian: a Python parser handles article labels such as 15.a, repealed markers and grammatical cases of article references, and writes sharded Lean files. Per act, four fault lists are proved by decide: references to missing articles, live articles pointing to repealed ones, unknown external act abbreviations, and terms used but not defined locally. Articles and subdivisions are strings.
- **To do:** Re-check once the full PISRS corpus is loaded and counts are published; no LICENSE yet.
- First seen 2026-12-12, last checked 2026-12-12.

<a id="taiwan-tw-law-lean-yanadsl"></a>
### tw-law-lean: reference checks over all laws and orders in Taiwan Province of China

- **Who:** GitHub yanadsl
- **Jurisdiction / domain:** Taiwan Province of China – All laws and administrative orders in the national laws database: articles, paragraphs, subparagraphs, items and table rows; cross-references within and between acts, historical versions, amendment instructions
- **Corpus:** Bulk JSON and per-act HTML from the Ministry of Justice laws and regulations database, snapshot of 27 November 2026, with SHA-256 of each source. Size: 11,809 acts (1,351 laws, 10,458 orders), 218,519 articles not marked deleted. Official source: yes (Laws & Regulations Database).
- **Repository:** https://github.com/yanadsl/tw-law-lean – licence Apache-2.0, created 2026-12-10, last commit 2026-12-11, 17 commits, 2 stars
- **Replication:** Lean leanprover/lean4:v4.27.0; Mathlib: no. Build: python3 -m tw_law_lean fetch / generate / verify (standard library only), then lean on the generated files. Status: Repository returns HTTP 404 since 23 Dec 2026 at the latest. no CI runs; README says 99 of 99 Lean files compile and 74 of 74 Python tests pass. Verdict: repository no longer public (404 on 23 Dec 2026); before that: not built; generated Lean files are not in the default branch tree (results ZIP on an artifacts branch).
- **Corpus and faults (as reported):** 11,809 laws and orders; 250,864 references checked; 3,043 faults proved in Lean; 26 confirmed genuine; n/a found by reading. Basis: RESULTS.md of 2026-12-11 (snapshot 2026-11-27). The project reports 3,043 references whose target is not found in the snapshot and 2,292 unresolved; both include confirmed and still-open cases (5,309 open in all). 26 citation problems are stated as confirmed. It says whether a reference is right still has to be checked against the original text and version.
- **Techniques:** ref-resolve (250,864 resolved references rechecked by native_decide); versions (historical references matched to official earlier versions); source-fidelity (SHA-256 of each HTML or bulk JSON source recorded); numbering (articles, paragraphs, items and table rows located by label)
- **Approach (A, L1):** Follows jp-law-lean. A Python extractor resolves Chinese and Arabic numerals, ranges, relative references (preceding article or paragraph) and short names, and writes a JSON report per act; generated Lean files recompute with native_decide whether each resolved reference exists in the snapshot and match the Python verdict. Historical references are checked against official earlier versions, and a lint command checks amendment instructions against the pre-amendment text. Review notes with suggested corrections are in REVIEW.md.
- **To do:** Repository returned 404 on 23 Dec 2026 (deleted, private or moved); re-check. Generated .lean files not visible in the tree; confirm where they are kept. Other Taiwan entries: taiwan, taiwan-constitution-hsiao.
- First seen 2026-12-12, last checked 2026-12-23.

<a id="ukraine-criminal-sanctions-formalized-ua-law"></a>
### criminal-sanctions: imprisonment terms and fines of the Ukrainian Criminal Code as exact bounds in Lean 4

- **Who:** GitHub Formalized-UA-Law
- **Jurisdiction / domain:** Ukraine – Criminal Code of Ukraine: prison terms (ranges, caps, floors, life imprisonment), fines in tax-free minimum incomes, and conversion rates between punishments
- **Corpus:** Criminal Code 2341-14, edition of 2026-11-28, taken from the project's source-of-truth corpus at a pinned commit; the HTML source is hashed (SHA-256), not copied. Size: 566 articles; 1,188 sanction records in Lean (e.g. 543 imprisonment ranges, 279 fine ranges, 44 life terms); 1,041 other measures and 94 thresholds left in JSON. Official source: yes (consolidated text of the Verkhovna Rada).
- **Repository:** https://github.com/Formalized-UA-Law/criminal-sanctions – licence none (no LICENSE file), created 2026-12-13, last commit 2026-12-13, 3 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: python3 tools/build_sanctions.py, lake build, python3 tools/verify.py (needs ../source-of-truth and ../skeleton at the pinned commits). Status: no workflows; no CI runs. README says the ten bound theorems and two count theorems depend on no axioms. Verdict: not built.
- **Techniques:** source-fidelity (corpus and skeleton commits and SHA-256 of source.htm pinned; verify.py re-parses the text); numbering (article codes such as 96-7 and 366-2 kept distinct with heading ordinal and part)
- **Approach (A, L2):** A third layer over the project's source corpus and article skeleton. A Python parser reads each punishment clause of the Criminal Code and writes it as typed quantities: terms in years or months and fines in tax-free minimums, held as reduced fractions with the article code, heading ordinal and line. Lean checks that each fraction is well formed, that low ends do not exceed high ends and that fixed terms have equal ends, comparing by cross-multiplication without floats; separate theorems fix ten record counts. Phrases such as 'the same term' are copied from the nearest earlier term and flagged, and other measures stay in JSON. The README is explicit that the list-length proofs are not a check against the Rada text; fidelity rests on the Python re-parse and the hash pins.
- **To do:** No LICENSE; no CI workflow. Check whether further layers (limitation periods, conversion table of art. 72) are added.
- Source: [Lower layer of the same project: source corpus](https://github.com/Formalized-UA-Law/source-of-truth)
- Source: [Lower layer of the same project: article skeleton](https://github.com/Formalized-UA-Law/skeleton)
- First seen 2026-12-13, last checked 2026-12-13.

<a id="spain-hgongra"></a>
### Spanish national law: references to articles that no longer exist, traced to the reform that broke them

- **Who:** Hugo G. Grañena (@HGongra)
- **Jurisdiction / domain:** Spain – All national laws in force (cross-references)
- **Corpus:** Spanish national laws (as stated on X; source not named). Size: 8,878 laws; 271,033 cross-references (X thread, 13 Dec 2026). Official source: not stated.
- **Repository:** none found
- **Replication:** Lean None; Mathlib: None. Build: None. Status: no public repository. Verdict: claims on X only; no code, data or report to inspect.
- **Corpus and faults (as reported):** 8,878 national laws; 271,033 references checked; 1,382 faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: X thread of 2026-12-13 (no repository). As stated on X, without code or data: 1,382 references point to articles that no longer exist, each said to be proved in Lean; 8,816 references point to laws repealed in full; 2023 and 2026 alone broke 320 references. The author says these are outdated references, not always legal gaps.
- **Techniques:** ref-resolve (references checked against the articles in force (X thread)); in-force (each dead reference traced to the reform that broke it (X thread))
- **Approach (A, L1):** Route A run over Spanish national law, following Lexifina's method: references to articles that no longer exist are traced to the reform that moved or repealed them. Examples in the thread: a February 2026 decree moved the workplace-accident insurance rates into the Social Security Act and 24 regulations still point to the repealed table (91 references); Law 30/1992 on administrative procedure, repealed in 2016, is still cited 1,753 times, and 8,816 references point to laws repealed in full. The author's caveat: these are outdated references, not always legal gaps, since repealing laws sometimes redirect old citations. No repository has been published.
- **To do:** On 13 Dec a separate repository over the same 8,878 BOE state norms appeared (spain-boe-references-quiquealfa, 506 dangling references); nothing links it to this author, so it is kept apart.
- Post: [@HGongra, 2026-12-13](https://x.com/HGongra/status/2132124491589583346) – Author, quoting Lexifina's launch: all 8,878 national laws, 271,033 cross-references, 1,382 pointing to articles that no longer exist, each traced to the reform that broke it and proved in Lean.
- Post: [@ohernandezdev, 2026-12-13](https://x.com/ohernandezdev/status/2132147549419024416) – Summary of the Spanish run: 1,382 references to articles that no longer exist across 8,878 laws.
- First seen 2026-12-13, last checked 2026-12-17.

<a id="brazil-brlaw-caarlos0"></a>
### lean-brlaw: Lean 4 audits of municipal legislation in Paraná, Brazil

- **Who:** Carlos Alexandro Becker (@caarlos0)
- **Jurisdiction / domain:** Brazil: municipal law of seven municipalities in Paraná (Marechal Cândido Rondon, Guaíra, Santa Helena, Mercedes, Entre Rios do Oeste, Nova Santa Rosa, Cascavel); the project began in Marechal Cândido Rondon – Municipal statutes and organic laws: drafting rules of Complementary Law 95/1998 (numbering, duplicated items, article formatting), impossible dates, written-out numerals against figures, fine ranges, quorum, publication and sanction dates, repeal clauses, budget credit clauses
- **Corpus:** Catalogues and PDFs of each city council's legislative system (SAPL), text extracted by pdftotext or OCR; norms keyed by LexML URN. Size: 577 .lean files (generated proof shards); the quick start fetches the 153 Leis Complementares of Marechal Cândido Rondon. Official source: yes (council catalogues; OCR text may be faulty).
- **Repository:** https://github.com/caarlos0/lean-brlaw – licence MIT, created 2026-12-10, last commit 2026-12-17, 236 commits, 2 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build; python3 -m scripts.run_mcr --tipos 2; task analyze. Status: CI workflow (ci.yml): push to main and pull_request; the lean job runs lean-action with build, then lake build of the per-city proof targets and kernel fixture tests; latest completed run on main succeeded 2026-12-13 (run 49077721917). Verdict: not built locally; CI green.
- **Techniques:** numbering (duplicate and skipped numbering of articles, paragraphs and items reported); source-fidelity (quoted spans with offsets and SHA-256; kernel decodes quote before checking the rule); conflicts (fine ranges from different clauses compared for disjointness); procedure (absolute-majority and two-thirds quorum thresholds with general theorems over Nat); proved-vs-read (findings labelled extracted, analyser-checked or kernel-verified); calc-properties (amounts, percentages and quorum thresholds checked by decide); in-force (duplicate repeal and future-reference checks from catalogue)
- **Approach (A, L2):** A Python pipeline fetches municipal norms, extracts text and metadata and writes one Lean theorem per finding, checked with decide +kernel. Checks cover numbering gaps and duplicates, article formatting under LC 95/1998, impossible dates (for example 31 November), mismatch between a figure and its written-out form, inverted or disjoint fine ranges and quorum arithmetic. Each finding records the exact quoted span with offsets and a SHA-256 of the text snapshot. The README states three evidence levels: extracted, checked by the Python analyser, and kernel-verified; for some categories the kernel decodes the quote itself, for others it checks the rule only over values Python extracted. Lean does not authenticate the PDF, OCR or catalogue. Findings from OCR text are marked probable. An optional triage script scores drafting style with an external model and is kept apart from the Lean results.
- **To do:** README gives no finding counts per city; re-check for published totals. Toledo is registered as planned.
- Source: [Project site](https://lean.caarlos0.dev/)
- Source: [Project the README credits (dg996/dvns-law)](https://github.com/dg996/dvns-law)
- Source: [Project the README credits (lexifina/lean-us-law)](https://github.com/lexifina/lean-us-law)
- First seen 2026-12-12, last checked 2026-12-13.

<a id="guatemala-lean-guatemalan-law-esnorki2008"></a>
### lean-guatemalan-law: 89 Guatemalan legal texts as Lean 4 data, with reference checks and selected rules

- **Who:** GitHub esnorki2008
- **Jurisdiction / domain:** Guatemala – Constitution, electoral, amparo and habeas corpus, freedom of thought, public order and 84 further laws, regulations and compilations (including a 1889 criminal code); rules on party suspension, electoral majority, antejuicio votes, fine scales, working hours
- **Corpus:** Transcribed copies of 89 index entries (208 Markdown files) kept in the repo; 15 texts and 121 individual articles come from the secondary lexifina/guatemala-law repo. Source PDFs are not distributed. Size: 89 entries; 208 Markdown files; 12,960 headings with distinct citations; 1,213 rules attached to 996 articles. Official source: no (transcriptions and secondary copies; the README says official publication, amendments and case law must be checked).
- **Repository:** https://github.com/esnorki2008/lean-guatemalan-law – licence none (no LICENSE file), created 2026-12-12, last commit 2026-12-18, 5 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: python scripts/generar.py --check; lake build; lake env lean --run Ejemplos.lean, Verificar.lean and Audit.lean. Status: no workflows; no CI runs; no build log. Verdict: not built.
- **Corpus and faults (as reported):** 90 index entries (legal texts); 677 references checked; n/a faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README and HALLAZGOS.md of 2026-12-18. 677 singular mentions with an identifiable destination were classified by Lean: 654 single unmarked heading, 13 no heading, 10 several matches, 0 marked as repealed. The 23 alerts include repeated mentions and are items to review, not stated faults; one documentary alert was resolved in the latest expansion; extraction is not claimed to be exhaustive.
- **Techniques:** ref-resolve (675 literal citations located and classified by number of matching headings); source-fidelity (Verificar.lean rebuilds each document from Lean data and compares with the Markdown); three-valued (omitted fact stays unknown; verdicts indeterminate, favourable, adverse or conflict); open-texture (named interpretation hypotheses (lecturas) switch rule readings and change outcomes); conflicts (tension search flags opposing modes on the same object)
- **Approach (A, L2):** Two layers. A documentary layer rebuilds each text from Lean data and checks it against the Markdown, gives every article heading a unique citation (bis, ter and repeated numbers kept apart) and lists literal cross-references found by conservative patterns: 675 singular mentions, of which the README reports 652 with one matching heading, 13 with none and 10 with several. A rule layer holds 1,213 readings, each an article, simultaneous conditions, a mode (duty, prohibition, permission, right, exemption) and an object, as strings; a query returns indeterminate, favourable, adverse or conflict, a missing fact is unknown, and a tension search flags opposing modes on one object. Theorems cover a few numeric comparisons: penal fine scales against the procedure code, antejuicio two-thirds votes, 44 versus 48 weekly hours, and two readings of electoral majority. Rules do not chain, and validity in time and hierarchy are not computed.
- **To do:** No LICENSE; no CI. The last commit message notes laws still to be added. Route could also be read as B because of the 1,213 rules; the facts are strings, not typed quantities.
- Source: [Text source named in the README (lexifina/guatemala-law)](https://github.com/lexifina/guatemala-law)
- First seen 2026-12-13, last checked 2026-12-18.

<a id="romania-lean-ro-law-raduuuuu"></a>
### lean-ro-law: broken and stale citations in 3,369 Romanian acts, re-checked by the Lean kernel

- **Who:** raduuuuu (GitHub)
- **Jurisdiction / domain:** Romania – Laws, emergency ordinances and ordinances in force 1990-2026 with text of their own, the Constitution and the codes
- **Corpus:** Consolidated texts from the Portal Legislativ (legislatie.just.ro, Ministry of Justice), snapshot 11-12 Dec 2026; the README notes that only the Monitorul Oficial is binding. Size: 3,369 acts; 72,622 resolved citations proved sound; 1,623 findings (README, 13 Dec 2026). Official source: no (portal consolidations are a working tool; Monitorul Oficial not read).
- **Repository:** https://github.com/raduuuuu/lean-ro-law – licence Apache-2.0, created 2026-12-12, last commit 2026-12-17, 23 commits, 1 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build; bash tools/audit.sh re-checks every proof and rejects sorry, extra axioms and native evaluation. Status: Workflow 'CI' (ci.yml), on push and pull_request, runs leanprover/lean-action and tools/audit.sh; latest run on main 13 Dec 2026 18:20 UTC: success (CI judge, 13 Dec 2026). Verdict: CI green; README states decide only, 0 sorry, 0 native_decide, no custom axioms, plus a mutation test of the proofs.
- **Corpus and faults (as reported):** 3,369 acts; n/a references checked; 1,623 faults proved in Lean; 1,370 confirmed genuine; n/a found by reading. Basis: README of 2026-12-13 (CI run 18:20 UTC). Lean proves 1,623 findings against the extracted model and that 72,622 resolved citations are sound. After two AI readings, 1,370 are confirmed (51 substantive, 1,266 minor, 53 typo-level, mostly portal consolidation defects), 193 not an error and 60 false positives; the README gives these as first-review counts and notes the detectors were tuned on the same corpus. None was read in the Monitorul Oficial.
- **Techniques:** ref-resolve (every citation resolved; Ref.all_sound theorem over 72,622); in-force (citations of repealed acts and subdivisions flagged); numbering (duplicate designations and skipped numbers proved); proved-vs-read (Lean-proved findings plus two AI reviews, verdicts kept separately)
- **Approach (A, L1):** Applies the Swiss lean-ch-law method to Romania: acts are parsed into articles, alineate, letters and points, citations resolved, and detectors flag citations of missing or repealed provisions, duplicates and numbering gaps. Each act becomes a Lean definition and each finding a decide theorem; Lean also proves that all 72,622 resolved citations point to provisions in force in the extracted model. Every finding has two independent AI readings (85% agreement); the README says no lawyer reviewed them and that the parser and attribution are not proved.
- **To do:** No X post found yet.
- First seen 2026-12-13, last checked 2026-12-17.

<a id="ukraine-tax-code-references-formalized-ua-law"></a>
### tax-references: internal references of the Tax Code of Ukraine checked in Lean 4, with 37 numbered findings

- **Who:** Formalized-UA-Law (GitHub)
- **Jurisdiction / domain:** Ukraine – Tax Code of Ukraine (act 2755-17), edition of 2026-11-28: references to articles, parts and points, repealed provisions, duplicated numbers, clashing thresholds and deadlines
- **Corpus:** Act 2755-17, edition of 2026-11-28; 315 article headings; HTML source hashed and pinned, not copied. Size: 3 Lean files (about 0.5 MB, mostly generated); 11 files in all. Official source: yes (official Rada page, via the project's source-of-truth corpus at a pinned commit).
- **Repository:** https://github.com/Formalized-UA-Law/tax-references – licence none (no LICENSE file), created 2026-12-13, last commit 2026-12-13, 2 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: python3 tools/build_references.py; lake build; python3 tools/verify.py (needs sibling checkouts of source-of-truth and skeleton). Status: no workflows; no CI runs. Verdict: not built; no CI.
- **Corpus and faults (as reported):** 315 article headings in the act; 2,800 references checked; n/a faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-13. Findings 1-5 come from the parser, 6-37 from a line-by-line reading in nine parts; each is pinned by a theorem on a stored list, which README says is not a check against the Rada text. Rejected candidates are listed. Counts of faults are not totalled in the README.
- **Techniques:** ref-resolve (reference words compared with named article, part and point existence); in-force (references to repealed article 209 and excluded points flagged); numbering (duplicated point numbers, e.g. paragraph 71 twice, proved on stored list); source-fidelity (source.htm SHA-256 and corpus commits pinned; verify.py re-parses); proved-vs-read (parser findings kept apart from line-by-line reading; rejected candidates listed)
- **Approach (A, L1):** Third layer over the project's corpus and skeleton: a parser compares reference words with the anchor the page attaches, and Lean theorems pin which references fail. A line-by-line reading adds findings on clashing deadlines and rates; the theorems fix stored lists, not the Rada text.
- **To do:** No LICENSE; no CI workflow. Needs sibling repos source-of-truth and skeleton to rebuild.
- First seen 2026-12-14, last checked 2026-12-14.

<a id="spain-boe-references-quiquealfa"></a>
### lean-derecho-espanol: cross-reference integrity of 8,878 BOE consolidated statutes, with a holdout audit and a draft-bill linter

- **Who:** QuiqueAlfa (GitHub)
- **Jurisdiction / domain:** Spain – Spanish state legislation: citations to missing, repealed or duplicated provisions; reverse-citation impact of repealing a provision
- **Corpus:** 8,878 consolidated state norms, snapshot 2026-12-12; 296,854 citations extracted; 73,863 official BOE relations classified. Size: 5 committed Lean files (31 KB); 1,776 more modules generated locally (2,603 theorems per README). Official source: yes (BOE open data API, consolidated legislation).
- **Repository:** https://github.com/QuiqueAlfa/lean-derecho-es – licence PolyForm Noncommercial 1.0.0, created 2026-12-13, last commit 2026-12-15, 19 commits, 4 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build EsLaw (core); full corpus build of 3,567 jobs (about 5 min on 6 cores, author's figure) after download and generation, see REPRODUCE.md. Status: no workflows; no CI runs; author's build log in results/. Verdict: not built; no CI; generated corpus modules not in repo.
- **Corpus and faults (as reported):** 8,878 consolidated state norms; 296,854 references checked; 506 faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README, snapshot 2026-12-12. 506 dangling citations are a candidate list: in the holdout, 6 of 60 were real printed errata and 49 of 60 false positives. Also reported: 12,857 citations to inactive targets and 854 duplicated designations. Counts proved over the extracted model, not the law.
- **Techniques:** ref-resolve (each citation classified valid, dangling or unresolved; proofs over the index); in-force (12,857 citations to inactive norms or provisions listed); numbering (854 duplicated designations in active norms, e.g. two 57th additional provisions); proved-vs-read (proved model kept apart from heuristic extraction; 480 cases audited by hand)
- **Approach (A, L1):** Every citation in the consolidated BOE texts is classified as valid, dangling, inactive or unresolved and obligations are proved in core Lean. A draft-bill linter shows which in-force norms lose a target. Extraction is heuristic; a 480-case manual audit measures it.
- **To do:** No CI. Gen/ modules must be generated locally; only a small core is committed. Licence is non-commercial (not open source).
- First seen 2026-12-14, last checked 2026-12-15.

<a id="us-oregon-lean"></a>
### Oregon Lean: Oregon statutes, rules and local codes with executable checks

- **Who:** browniefed
- **Jurisdiction / domain:** United States (Oregon) – Oregon statutes, administrative rules and city and county codes; housing, rent, zoning, deposits
- **Corpus:** 416,884 records in 801 books; all 241 cities and 36 counties have lookup scopes; 42,106 further LOCUS records under a separate licence. Size: 6,996 Lean files (167 MB); repository 756 MB. Official source: partly (state publications and local code publishers; some municipal text read from PDFs, one noncommercial compilation).
- **Repository:** https://github.com/browniefed/oregon-lean – licence MIT (software); bundled LOCUS data CC BY-NC 4.0, other sources keep their own terms, created 2026-12-13, last commit 2026-12-29, 262 commits, 4 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build (default targets Oregon, Portland, Metro, Examples, LocusOR, MunicipalReview) plus lake env lean --run tools/Check.lean; very large repository. Status: Workflow 'Check Oregon snapshot' (lean-action build, Lean check scripts) on push and pull_request to main; latest run 2026-12-14 success. Verdict: CI green; not built locally.
- **Techniques:** source-fidelity (Per-book manifests list chunks, counts and SHA-256 digests of the JSONL text); versions (Several editions per book; lookups pick January or October 2026 snapshots); calc-properties (Rent cap proofs: ceiling and monotonicity (Oregon/Rent.lean)); three-valued (Check verdicts include insufficient information and requires legal review)
- **Approach (A, L3):** Built on a pinned vendored copy of lexifina/lean-us-law for Oregon structure, adds city and county text and hand-written executable rules (deposit deadlines, rent caps, ADUs, middle housing, Portland zoning) with a few theorems and review verdicts.
- **To do:** README says most laws still need substantive modelling and legal review; 9 of 241 cities still have no book.
- First seen 2026-12-14, last checked 2026-12-14.

<a id="ecuador-leyes-ec-intelemi"></a>
### leyes-ec: Ecuador's 420 laws in force with a Lean 4 and Z3 audit of 187 findings

- **Who:** Intelemi (organisation)
- **Jurisdiction / domain:** Ecuador – All laws in force plus 16 general regulations: citations, numbering, constitutional hierarchy, references to repealed norms
- **Corpus:** 420 laws and 16 general regulations in force, as Markdown and JSONL with SHA-256 hashes; manifest of official sources (Registro Oficial, Constitutional Court rulings); data under a separate LICENSE-DATA. Size: 31,380 normative units (laws) + 3,459 (regulations). Official source: yes (Registro Oficial and state sources; README says only the Registro Oficial is binding).
- **Repository:** https://github.com/intelemi/ecuador-lean – licence Apache-2.0, created 2026-12-15, last commit 2026-12-16, 9 commits, 0 stars
- **Replication:** Lean Lean 4.36.0 (stated in README and CI; lean-toolchain sits in lean/); Mathlib: no. Build: bash scripts/validar.sh (standard: hashes, Z3, Python tests, Lean phase 6); --completo builds the whole Lean tree. Status: GitHub Actions ci.yml on push/PR runs scripts/validar.sh, which builds the Lean phase-6 modules (the README names this part); run on main 15 Dec success. Verdict: new (two commits on 15 Dec); large generated tree, partial build in CI.
- **Corpus and faults (as reported):** 31,380 normative units (420 laws); n/a references checked; 187 faults proved in Lean; 64 confirmed genuine; n/a found by reading. Basis: README of 2026-12-16 (commit 5a307ea), release v0.1.0. Baseline of 187 findings with proofs in Lean and Z3; 64 contrasted with clean official sources (21 against the gazette or Assembly or Court texts, 43 against other state sources) and 123 still awaiting that check. The project reports 290 discarded candidates. The README now also lists 15 newer findings (phases 7A to 7D; 7A and 7B are labelled as demonstrated in the formal model) and gives an accumulated total of 202 for release v0.1.0; the 64 and 123 figures refer only to the baseline of 187.
- **Techniques:** ref-resolve (Citation graph; references outside the corpus found by a proved function); in-force (References to repealed norms and abolished bodies summarised in Lean); numbering (Duplicates and gaps in article numbering checked by kernel); source-fidelity (Official-source manifest with SHA-256 and verbatim overlap checks); proved-vs-read (Findings labelled verified against gazette or still awaiting that check)
- **Approach (A, L1):** Corpus skeleton, citation graph, numbering and constitutional-hierarchy checks as decidable functions checked with decide +kernel, no Mathlib; findings also encoded for Z3; 388 seeded negative mutations the kernel must reject. Findings published as issues with priority labels and a separate flag for checks against the official gazette.
- **To do:** Very new (2 commits); re-check counts and whether the CI build widens beyond phase 6.
- First seen 2026-12-15, last checked 2026-12-16.

<a id="czech-kudrna-esbirka"></a>
### Kontrola konzistence českého práva: Czech Collection of Laws checked against e-Sbírka open data, findings certified in Lean

- **Who:** Pavel Kudrna (pavelkudrna83)
- **Jurisdiction / domain:** Czechia – All acts in force in the Collection of Laws (statutes, decrees, government orders)
- **Corpus:** Daily exports of e-Sbírka (Ministry of the Interior) with the links e-Sbírka itself prepared, plus Chamber of Deputies bill prints (psp.cz). Size: 15,082 acts and 275,084 references checked (of 20,014 acts in force), run of 13 Dec 2026. Official source: yes (e-Sbírka open data).
- **Repository:** https://github.com/pavelkudrna83/lean-czech-law – licence MIT, created 2026-12-11, last commit 2026-12-29, 53 commits, 0 stars
- **Replication:** Lean pinned in lean/lean-toolchain; Mathlib: no. Build: C# checker (dotnet run src/pravo.cs) writes findings, then generates theorems; cd lean && lake build (README). Status: no GitHub Actions workflow; daily run on the author's server. Verdict: Lean is a certificate layer over a C# checker; build commands given, not run in CI.
- **Corpus and faults (as reported):** 15,082 acts in force checked (of 20,014); 275,084 references checked; n/a faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: docs/vysledky-vse-2026-12-13.md (file last edited 14 Dec); README of 2026-12-19 (commit cf91139) no longer states counts. 383 findings in 116 acts after new rules separated deliberate references (5,253 at the start of the day): 272 references to repealed acts, 57 soon to break, 29 implementing acts without a parent statute, 24 typos, 1 impossible date. 33 have a fix on the way, 75 sit in acts amended since. A control sample found references to repealed acts to be real errors in 9 of 10 decrees and orders but only 2 of 10 statutes. The results file adds a correction of 13 Dec evening: three of the 29 implementing acts (state service) are not errors but a transitional state, because the new act 195/2026 keeps them usable until a replacement is issued.
- **Techniques:** ref-resolve (Links from e-Sbírka followed; repealed or missing targets certified in Lean); in-force (Separates repealed, soon-repealed and deliberately kept references); versions (Traces the amendment that broke each renumbered reference); proved-vs-read (README says Lean certifies the data claim, not that it is an error)
- **Approach (A, L1):** A C# checker follows e-Sbírka's own links (no text parsing of references), drops deliberate references to repealed law (transitional provisions, amendment points) and looks up whether a bill or later amendment already fixes each finding. Each finding about a repealed act or a missing provision gets a generated Lean theorem over a sorted search tree of the act's outline; the README says Lean shows the finding follows from the data, not that it is an error rather than intent.
- **To do:** No CI; re-read results when docs/ gets a newer run (nalezy-vse-2026-12-15.json exists).
- First seen 2026-12-15, last checked 2026-12-29.

<a id="france-cgi-lean-seryn33"></a>
### CGI Lean: drafting faults in the French General Tax Code proved on two LEGI snapshots

- **Who:** seryn33 (GitHub)
- **Jurisdiction / domain:** France – Tax law: General Tax Code (CGI) with annexes I to IV, Tax Procedures Code (LPF) and the Code of Taxes on Goods and Services (CIBS); cross-references, hierarchy and drafting defects; typing of rules by function
- **Corpus:** DILA LEGI open data: full dump of 8 Nov 2026 plus daily increments to 13 Dec 2026, archives pinned by SHA-256; findings compared between the two dates. Size: 7,440 articles and 23,407 cross-references; 492 .lean files (21.9 MB); 47,620 rules published. Official source: yes (DILA LEGI open data).
- **Repository:** https://github.com/seryn33/cgi-lean – licence Apache-2.0, created 2026-12-16, last commit 2026-12-21, 5 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.35.0; Mathlib: no. Build: tools/ci.sh; full rebuild with tools/reconstruire.sh from the LEGI archives (about 26 GiB free space); single proof via python3 examples/preuve.py <id>. Status: no GitHub Actions runs; a local CI script only. Verdict: not built; one-commit publication of a project with an earlier private history.
- **Corpus and faults (as reported):** 7,440 articles (CGI, annexes, LPF, CIBS) on 2026-12-13; 23,407 references checked; 261 faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-16 (initial commit). The dated report confirms 265 of 719 candidates, 261 with a structural proof; after review the catalogue keeps 261 findings (208 active, 53 with a future date), 8 corrected since 8 November and 4 excluded as false positives. The proofs cover extracted data, not legislative intent; no tax professional has validated the results; the share of missed anomalies is unknown.
- **Techniques:** ref-resolve (each finding's target looked up in the dated article index); in-force (targets checked against versions in force on the date); versions (two LEGI snapshots compared; corrected findings tracked); proved-vs-read (basis field separates proved from other findings; four excluded after review); llm-extraction (rule typing checked against blind language-model labels)
- **Approach (A, L1):** Python extracts articles and references from two LEGI snapshots; each finding is a Lean record (source, target identifiers, quoted words) and a theorem that the target is absent from the index of articles in force on the date, so the proof covers the extracted data only. An offline catalogue keeps active, future-dated, since-corrected and excluded findings, with reasons for each exclusion. A separate experiment types 47,620 rules by function and measures agreement with a blind language-model reading (80 to 85 percent strict on two samples of 60). The README says no tax professional has validated the results.
- **To do:** External Légifrance review of 30 sample findings pending (target: at least 28 conform). Relation to the other CGI project (benfavre/impots-lean) not stated; counts not comparable.
- First seen 2026-12-17, last checked 2026-12-22.

<a id="uk-calcutatator"></a>
### uk-law-lean (Calcutatator): UK statute book audit of citations, wording, commencement and territorial extent

- **Who:** Calcutatator (GitHub)
- **Jurisdiction / domain:** United Kingdom (UK, England and Wales, Scotland, Northern Ireland) – Whole statute book: citations, wording defects, commencement and territorial extent; selected rule models (income tax, data protection, worker status, consumer reviews)
- **Corpus:** Bulk CLML datasets of UK Acts and instruments, devolved and historical legislation and EU-origin material, with dated editions from legislation.gov.uk. Size: 8,993 Lean files (175 MB); 2,748,440 commencement or territory questions for 2010–2025, 732,532 still open. Official source: yes (legislation.gov.uk bulk data, Open Government Licence).
- **Repository:** https://github.com/Calcutatator/uk-law-lean – licence Apache-2.0, created 2026-12-17, last commit 2026-12-18, 7 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.33.1; Mathlib: no. Build: lake build (Lean witnesses per results folder; replay report recompiles 200 evidence files). Status: no GitHub Actions workflow. Verdict: large, core Lean only, no CI; README separates wording, commencement and rule questions.
- **Corpus and faults (as reported):** n/a units; n/a references checked; n/a faults proved in Lean; 64 confirmed genuine; n/a found by reading. Basis: README of 2026-12-17. 64 documented wording defects in 48 Acts and instruments, each with evidence from 54 dated XML matches or ten original-text reviews; the register separates wording defects from publication discrepancies.
- **Techniques:** ref-resolve (Citation inventories and tagged official references checked in Lean); in-force (Commencement and territorial extent dated per provision and territory); three-valued (Findings are established, ruled out or unverified; open questions counted); source-fidelity (Wording defects backed by dated XML editions and original-text reviews)
- **Approach (A, L1–L2 (citations, in-force dates, territorial extent); L3 for selected rule models):** Generated Lean evidence records the status of each commencement and extent question as established, ruled out or unverified, and documents wording defects against dated XML editions and original texts. Small hand-built models cover selected rules (income tax rates, data protection, worker status checked against Supreme Court judgments). The README says compiled theorem counts do not measure how much UK law is formalised.
- **To do:** Created 17 Dec with history from 10 Dec; re-check counts and whether CI is added.
- Post: [@Calcutat, 2026-12-18](https://x.com/Calcutat/status/2133869780759458050) – Author links the repository as fully open source and invites forks.
- First seen 2026-12-17, last checked 2026-12-18.

<a id="uk-leancharta"></a>
### Leancharta: UK constitutional Acts (Parliament Acts 1911 and 1949, Human Rights Act 1998) with every amendment replayed in Lean

- **Who:** Vishakha Sankhala (vishakhaytwork-beep, GitHub), Glasgow
- **Jurisdiction / domain:** United Kingdom – Constitutional statutes: Parliament Acts 1911 and 1949, Human Rights Act 1998, and the Acts and orders amending them
- **Corpus:** Provision histories from legislation.gov.uk: text as enacted plus each dated amendment, replayed to the current official text. Size: 3 Acts, 67 provisions, 143 amendments (38 by Acts, 50 by statutory instruments, 50 spacing or punctuation only, 5 unexplained). Official source: yes (legislation.gov.uk).
- **Repository:** https://github.com/vishakhaytwork-beep/leancharta – licence Apache-2.0, created 2026-12-18, last commit 2026-12-19, 4 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build. Status: build.yml on push/pull_request runs lake build; latest main run 18 Dec 2026 success (judged by hand). Verdict: small core-Lean project with CI; kernel checks by decide +kernel.
- **Techniques:** versions (Every dated amendment replayed from enacted text to current text); source-fidelity (Replay must equal official text byte for byte; inserted quotes checked); in-force (Quotation theorems fix wording on a given day, repeals included)
- **Approach (A, L0–L1 (text as in force on a date, word by word)):** Each provision's history is data; a theorem per Act states that applying every dated change in order to the enacted text yields today's official text byte for byte. Dated quotation theorems state what a provision said on a given day, and quoted inserted passages are checked against the amending instrument's own text. Findings (time limits, shifts of powers between ministers) are computed in Python and restated as theorems.
- **To do:** Three Acts so far (data/canon.json lists the plan); re-check scope and whether the five unexplained changes are resolved.
- First seen 2026-12-18, last checked 2026-12-18.

<a id="brazil-licitei-leis"></a>
### Licitei leis: Brazilian federal, state and municipal laws in Markdown with an error checker and an experimental Lean 4 layer

- **Who:** Licitei (GitHub organisation)
- **Jurisdiction / domain:** Brazil – Whole legal corpus (federal, state, municipal); Lean models of public procurement (Lei 14.133), small business (LC 123/238), the 2026–2027 tax reform transition (EC 132, LC 214/227), LINDB/LC 95 and CF/88 competences
- **Corpus:** Laws, decrees and other acts copied from official sources in original, historical and updated editions; coverage partial per README. Size: 232,863 norms (100,050 federal, 119,964 state and district, 12,849 municipal from 27 municipalities). Official source: yes (Planalto and state/municipal official sources; each confirmed error linked to the official text).
- **Repository:** https://github.com/Licitei/leis – licence MIT, created 2026-10-20, last commit 2026-12-19, 787 commits, 72 stars
- **Replication:** Lean leanprover/lean4:v4.36.0 (scripts/formal/lean); Mathlib: no. Build: scripts/formal/README.md (lake build, leanchecker, lake comparator). Status: formal-lean.yml runs lake build, leanchecker and comparator but only on pull_request and manual dispatch; no run on main found. Verdict: large corpus whose error detection is Rust/regex plus checks against the official text; Lean is a separate experimental layer over hand-written excerpts.
- **Corpus and faults (as reported):** 232,863 norms; n/a references checked; n/a faults proved in Lean; 706 confirmed genuine; n/a found by reading. Basis: README of 2026-12-17 (main). 706 confirmed records (697 unique cases), each checked against the official text; 212 of them shown to be in the official publication itself; 43 cases dropped as errors of the local copy. Detection is by program, not by Lean, so no count of faults proved in Lean.
- **Techniques:** source-fidelity (Each confirmed error linked to the official text; copy errors excluded); proved-vs-read (README separates Lean, Aeneas, Kani, cvc5 proofs from regex detection); calc-properties (Lean proves properties of procurement deadlines and tax-reform scenarios); versions (Original, historical and updated editions of each act kept)
- **Approach (A, L1 for the corpus checks (not Lean); L2–L3 in the Lean layer):** Error detection (impossible dates, amounts in words that disagree with figures, wrong citation dates, dangling references) runs in Rust with regexes and is confirmed case by case against the official text; the README says this part is not a formal proof. A separate Lean layer proves properties of hand-written models of selected provisions and tax-reform scenarios, and Aeneas links some Rust date functions to those models. Kani and cvc5 cover other parts. The README credits Lexifina's format.
- **To do:** Listed on the Legalese list earlier as non-Lean; Lean CI runs only on pull requests. Re-check whether a main-branch Lean run appears.
- Source: [Same organisation: Supreme Federal Court (STF) decisions linked to the norms](https://github.com/Licitei/precedentes)
- First seen 2026-12-19, last checked 2026-12-19.

<a id="new-zealand-djbooth"></a>
### lean-nz-law: structural checks of New Zealand's in-force Acts and secondary legislation in Lean

- **Who:** dj-booth (GitHub)
- **Jurisdiction / domain:** New Zealand – All in-force public Acts and PCO-drafted secondary legislation: cross-references, repeal and expiry status, history notes, labels, te reo Māori parity
- **Corpus:** Parliamentary Counsel Office XML from legislation.govt.nz, downloaded 14 Dec 2026; corpus not committed. Size: 8,890 instruments (2,992 Acts, 5,898 secondary); 414,195 cross-references; 17,796 generated Lean modules (outside the repo). Official source: yes (PCO XML).
- **Repository:** https://github.com/dj-booth/lean-nz-law – licence none stated, created 2026-12-12, last commit 2026-12-23, 215 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.23.0; Mathlib: no. Build: lake build covers the library and synthetic fixtures; the corpus modules are generated and kernel-checked by tools/corpus_run.py. Status: CI judged by hand: ci.yml (lean-action) on push/pull_request, also bans sorry and native_decide; latest main run 20 Dec 2026 success; covers fixtures only, as the README states. Verdict: whole statute book; fail-closed parser; two independent extractions agree.
- **Corpus and faults (as reported):** 8,890 instruments; 414,195 references checked; 9,032 faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-20 (corpus of 14 Dec 2026). 16,690 findings in ten categories, of which 9,032 are proved in Lean (dangling, repealed and expired references); the rest are mechanical checks. The project says many findings are deliberate drafting and none is a statement about what the law means.
- **Techniques:** ref-resolve (kernel recomputes status of 400,586 reference claims); in-force (references to repealed and expired provisions proved as separate lists); multilingual (te reo Māori and English structure compared, 58 findings); differential (own parser and an independent extractor agree on all files); proved-vs-read (proved rows split from mechanical ones; hand-read samples reported)
- **Approach (A, L1):** Lexifina-style reference layer: each instrument becomes Lean data and a check module whose theorems state the status (live, repealed, absent, expired, not in force) of every internal and resolvable external reference, proved with decide +kernel. Other categories (amendment chains, duplicate labels, Māori–English parity) are mechanical Python checks, reported apart. Two hand-read samples of 50 rows; the README calls findings facts about the published markup, not about what the law means.
- **To do:** No licence file; track whether the corpus layer gets a build log.
- Source: [Explorer site](https://dj-booth.github.io/lean-nz-law/)
- First seen 2026-12-21, last checked 2026-12-23.

<a id="andorra-ivanpayan"></a>
### lean-dret-andorra: internal cross-references of the law of Andorra

- **Who:** Ivan Payan (GitHub IvanPayan)
- **Jurisdiction / domain:** Andorra – All legislation marked in force or pending on the Portal jurídic (laws and regulations)
- **Corpus:** Consolidated texts of 880 documents (277 laws, 601 regulations, 2 others), read for articles, paragraphs and references to articles of the same act. Texts are not redistributed; only derived data and SHA-256 hashes are.. Size: 880 documents, 27,219 articles, 11,739 references checked, 892 theorems; 882 .lean files (2.6 MB). Official source: partly (consolidated Portal jurídic text, not official; faults checked against the official gazette, BOPA).
- **Repository:** https://github.com/IvanPayan/lean-dret-andorra – licence MIT (code), CC BY 4.0 (data), created 2026-12-17, last commit 2026-12-17, 4 commits, 1 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: cd lean && lake build; ./reproducir.sh. Status: Workflow 'lean' (lean.yml) on push and pull_request runs lake build, an axiom audit and mutation tests; latest run on main 17 Dec 2026 succeeded (run 50062155838). Verdict: CI green; decide +kernel only, no native_decide; full pipeline script given.
- **Corpus and faults (as reported):** 880 documents (27,219 articles); 11,739 references checked; 75 faults proved in Lean; 29 confirmed genuine; n/a found by reading. Basis: README of 2026-12-17 (commit 415e5cb). Lean proves that 75 references do not resolve in the extracted data; 32 of them are no error, since they refer to another act. 29 errors in 18 acts were confirmed by reading the gazette. The review was made with AI assistants and not by a lawyer. 6,047 citations of other acts or ambiguous ones were left unchecked.
- **Techniques:** ref-resolve (exact list of unresolved references proved for each act); proved-vs-read (each unresolved reference sorted into error, exception, no error or doubtful); source-fidelity (SHA-256 of downloaded texts; faults confirmed in the gazette)
- **Approach (A, L1):** The method of the same author's Spanish project on a small legal order. Lean proves, act by act, the exact list of references that do not resolve. Each of the 75 was then read and sorted: 29 are real errors confirmed in the gazette, 13 are understandable (transitional rules citing older wording), 32 are no error (another act is meant) and 1 is doubtful.
- **Copied by:** andorra-l3wi
- **To do:** Check whether references between acts are added; andorra-l3wi extends this project.
- Source: [Explorer of the unresolved references](https://ivanpayan.github.io/lean-dret-andorra/)
- First seen 2026-12-29, last checked 2026-12-29.

<a id="turkey-mevzuatlean-hasanimer"></a>
### MevzuatLean: references to repealed articles in Turkish statutes

- **Who:** Hasan İmer (GitHub hasanimer)
- **Jurisdiction / domain:** Turkey – Statutes and the Constitution; regulations and presidential decrees in a separate layer
- **Corpus:** Texts of 911 statutes downloaded from mevzuat.gov.tr, of which 887 could be read. Python extracts article references, a language model reads each candidate, and Lean checks the modelled record.. Size: 887 statutes, 15,618 article references, 260 theorems for the main scan; 25 .lean files (1.2 MB). Official source: yes (mevzuat.gov.tr, with the Official Gazette and parliament texts for gaps).
- **Repository:** https://github.com/hasanimer/mevzuatlean – licence MIT (code), CC BY 4.0 (data), created 2026-12-13, last commit 2026-12-28, 32 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build; scripts/lean_negatif_kontrol.py. Status: Workflow 'Lean' (lean.yml) on push to main and pull_request builds with leanprover/lean-action, audits axioms and runs negative controls; latest run on main 28 Dec 2026 succeeded (run 52260878724). Verdict: CI green; negative controls and axiom audit in CI.
- **Corpus and faults (as reported):** 887 statutes; 15,618 references checked; 260 faults proved in Lean; 277 confirmed genuine; n/a found by reading. Basis: README of 2026-12-28 (commit 0f84b35). 277 findings accepted after a language model read each candidate, 260 of them with a theorem over the extracted data. 112 have no redirect clause; 165 are covered by one. A single lawyer reviewed 31 findings: 25 confirmed, 4 false positives, 2 with a redirect found; the 4 false positives are still in the 277. Of 15 of these decisions the README says that they approve a proposal by Claude. A separate layer covers 4,278 regulations.
- **Techniques:** ref-resolve (each finding has a theorem that the target is repealed or missing); in-force (repealed statutes and articles marked with the date of effect); versions (time model gives the day since which a reference is broken); proved-vs-read (model readings, lawyer reviews and theorems recorded separately); llm-extraction (candidates read by a language model; quotations verified by code)
- **Approach (A, L1):** Asks of each reference to a repealed provision whether the repealing law redirects it to the new one: 112 findings have no redirect clause, 165 are saved in practice by a general one. The author measures what the scan misses (it reached 58% of the pairs found earlier by other means) and calls the list a lower bound. A time model gives the day since which a reference has been broken.
- **To do:** Check whether the false positives are removed, whether more findings get a lawyer's review, and overlap with turkey-lean-turkish-law.
- Source: [Search site and map of the statutes](https://mevzuat.hasanimer.com/)
- First seen 2026-12-29, last checked 2026-12-29.

## A+B. Reference layer plus some executable rules

<a id="china-lean-cn-law"></a>
### LEAN-CHINA-LAW (lean-cn-law)

- **Who:** YinkaiYu (GitHub)
- **Jurisdiction / domain:** People's Republic of China – Labour Contract Law, Individual Income Tax Law, Civil Code (succession), related regulations and judicial interpretations
- **Corpus:** National laws and regulations database text, SHA-256 fingerprinted. Size: 300 of 300 national laws (23,257 articles) checked for structure; 23,256 articles compiled to 48,546 rights, duties and penalty rules; deeper verification of 103 laws and regulations (4,842 articles). Official source: yes.
- **Repository:** https://github.com/lean-cn-law/lean-cn-law – licence Apache-2.0, created 2026-12-08, last commit 2026-12-29, 4855 commits, 344 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: see README. Status: Workflow 'Verify Lean 4 Formalization & Corpus Sync' (ci.yml), push/PR on main, run 2026-12-12: success; Lean is run through verify.py wrappers, not a bare lake step (CI judge, 12 Dec 2026). Verdict: reproducible, small.
- **Corpus and faults (as reported):** 23,256 articles (300 national laws); n/a references checked; 738 faults proved in Lean; 16 confirmed genuine; n/a found by reading. Basis: README of 2026-12-29 (auto-synced status table). Project's status table (auto-synced): 16 faults confirmed by manual review; 948 machine-screened candidates await manual review, 738 of them with a Lean 4 proof attached. These 738 are unreviewed candidates, not reviewed faults. Article-by-article comparison with the official text is done for 2,781 of 23,249 current articles.
- **Techniques:** ref-resolve (Kernel proves live internal cross-references across the corpus); numbering (Kernel proves contiguous article numbering; structural check of all 300 national laws); source-fidelity (Verbatim corpus locked by SHA-256 fingerprints); calc-properties (Typed threshold rules expose cliffs such as one yuan more salary); open-texture (Reserved zones for terms like serious circumstances left undecided)
- **Approach (A+B, L1 + L3 (boundary rules)):** Four layers: tamper-evident corpus, normative skeleton (numbering and references proved), typed rules for thresholds and ordering (finds 'cliffs' such as one yuan more salary), and explicit reserved zones for open-texture terms ('serious circumstances', 'reasonable period') that the machine must not decide.
- Source: [Online portal and phase-1 report](https://www.yykspace.com/lean-cn-law/)
- Source: [Lean CN Law community website](https://lean-cn-law.github.io/)
- Source: [cn-law-files: source texts and index for the project (Markdown with version and source per text, 13 Dec 2026)](https://github.com/lean-cn-law/cn-law-files)
- Post: [@itsAlexFan, 2026-12-12](https://x.com/itsAlexFan/status/2131746749173932082) – Chinese-language introduction of the project as the domestic counterpart of lean-us-law.
- Post: [@itsAlexFan, 2026-12-14](https://x.com/itsAlexFan/status/2132369525006078349) – Update: over 1,000 merged pull requests in under a week; says the repo ranks third on a trending list.
- Post: [@crazyphage, 2026-12-16](https://x.com/crazyphage/status/2133194741147959536) – Asks whether formal checks could show which conclusions need revalidation when a law changes in one jurisdiction.
- Post: [@yuyinkai, 2026-12-16](https://x.com/yuyinkai/status/2133285659888824700) – One week after release: the author reports the project placed third on a Lean community leaderboard and invites contributors via an agent instruction file.
- First seen 2026-12-09, last checked 2026-12-29.

<a id="wales"></a>
### Welsh primary legislation in Lean 4

- **Who:** O. J. Dutfield (GitHub PrinceOfWales-1)
- **Jurisdiction / domain:** Wales – All 100 Acts and Measures of the Senedd (EN/CY); Renting Homes (Wales) Act 2016
- **Corpus:** Acts and Measures as at 9 Dec 2026, English and Welsh. Size: 100 instruments; 9,410 cross-reference targets; 11 faults; 10 EN/CY contradictions. Official source: yes.
- **Repository:** https://github.com/mischasigtermans/welsh-law-lean – licence MIT, created 2026-12-09, last commit 2026-12-15, 5 commits, 0 stars
- **Replication:** Lean Lean 4.36.0 (pinned in lean/lean-toolchain); Mathlib: no. Build: cd lean && lake build (346 theorems, about three minutes); lake env lean tests/NegativeControls.lean (six false claims the kernel must reject). Status: no CI. Verdict: small and quick to reproduce.
- **Corpus and faults (as reported):** 100 instruments; 9,421 references checked; 21 faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README (data to 9 December 2026). References checked = 9,410 resolving + 11 faulty. Proved = 11 dead references + 10 EN/CY contradictions.
- **Techniques:** ref-resolve (unresolved references listed by checks and proved); in-force (references to repealed provisions among eleven faults); multilingual (ten English-Welsh contradictions proved from enacted texts); proved-vs-read (theorems on model, faults hand-checked against official print)
- **Approach (A+B, L1 + one L3 result):** Reference layer, bilingual contradictions proved from both enacted texts, and one rule-level theorem (a landlord's break clause cannot end an ordinary contract before term, except for tenancies starting 30/31 August). Includes negative controls: false claims that must fail.
- Source: [Paper 'Dangling references in the statute law of Wales' (Dutfield, Dec 2026), from the author](https://github.com/PrinceOfWales-1/welsh-law-lean)
- Source: [Outside recheck by VLRS (Checkable Law), trial run under no annex, not reviewed: the 11 reference faults (9 Dec 2026): 6 resolved at another date, 5 dangling](https://github.com/checkablelaw/vlrs/blob/main/runs/uk/REPORT.md)
- First seen 2026-12-09, last checked 2026-12-16.

<a id="japan-lawean"></a>
### lawean: legal IR and amendment compiler for Japanese law

- **Who:** bokuweb (GitHub)
- **Jurisdiction / domain:** Japan – Amendment acts (kaisei-bun) applied to consolidated statutes, cross-law impact, temporal consistency; first target is the Land Lease and Building Lease Act
- **Corpus:** e-Gov Law XML (statutes and revisions) and Diet amending acts. Size: 499 files; 59 .lean files (~4 MB, mostly generated revision data); Rust crates; 3,620 amendment units benchmarked. Official source: yes (e-Gov).
- **Repository:** https://github.com/bokuweb/lawean – licence PolyForm-Noncommercial-1.0.0, created 2026-09-20, last commit 2026-10-04, 34 commits, 2 stars
- **Replication:** Lean leanprover/lean4:v4.15.0; Mathlib: no. Build: cargo test; (cd lean && lake build); Z3 needed for the Rust verifier. Status: CI 'ci': latest run success (an earlier run failed on 4 Oct). Verdict: large Rust workspace with a small hand-written Lean core; generated data files are big; non-commercial licence.
- **Corpus and faults (as reported):** 3,620 amendment units (benchmark); n/a references checked; n/a faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README. Benchmark size, not a corpus count; no fault totals stated.
- **Techniques:** versions (amendments parsed and applied to statute XML to consolidate); differential (consolidation checked against real e-Gov revisions in Lean)
- **Approach (A+B, L1 + L3 pilot (8 articles)):** Rust compiler that parses amendments and applies them to statute XML, with a Lean patch algebra (commutativity of independent amendments, checked consolidation of real revisions, relying on native_decide) and Z3 for property checks. The README's roadmap marks the Lean semantics milestones done: an evaluator (Sem.lean), 8 hand-encoded articles of the lease act with 6 properties, a frame theorem that carries 5 properties across a real amendment without re-proof, and Lean compiled to C and WASM for the checker and the browser playground.
- **To do:** Last commit 27 Sept; pushes after that exist (4 Oct). Check whether the LICENSE applies to the whole repo. The README's document table still labels the Lean semantics 'plan' while its roadmap marks it done.
- Source: [Amendment checker playground (Lean compiled to WASM)](https://bokuweb.github.io/lawean/)
- First seen 2026-12-09, last checked 2026-12-10.

<a id="halifax"></a>
### lean-halifax-law: Halifax Regional Municipality by-laws and charter

- **Who:** meetr1912 (GitHub)
- **Jurisdiction / domain:** Halifax, Nova Scotia, Canada (municipal) – By-law catalogue, Noise N-200, Residential M-200, Animal A-700, winter parking order, HRM Charter voting rules, plus open data on collisions and transit
- **Corpus:** halifax.ca catalogue and PDFs (frozen 2026-12-08), NS legislature HTML, city open data. Size: 334 catalogue entries; 17 .lean files (~123 KB); 48,638 collision rows summarised. Official source: partly (official municipal and provincial publications).
- **Repository:** https://github.com/meetr1912/lean-halifax-law – licence MIT, created 2026-12-09, last commit 2026-12-11, 112 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.33.1; Mathlib: no. Build: lake build; python tools/catalogue.py --check. Status: CI 'Verify': latest runs success. Verdict: reproducible; small Lean core; large Python and data side.
- **Corpus and faults (as reported):** 334 catalogue entries; n/a references checked; n/a faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README, snapshot of 2026-12-08. No corpus-wide counts; kernel-proved findings are individual (12 number collisions, doubled s. 79A).
- **Techniques:** ref-resolve (Kernel checks that references in a frozen snapshot resolve); numbering (Duplicate by-law numbers and Charter's repeated section 79A proved); calc-properties (Exact boundary theorems for temperatures, leash and length limits); procedure (Council voting denominators and winter parking date window proved)
- **Approach (A+B, L2):** Catalogue and article inventories checked by the kernel, plus theorems on schedule windows, date ranges, voting thresholds with two denominators and numeric limits at exact boundaries. Findings include duplicate by-law numbers and a doubled section in the Charter. Data analytics sections are outside Lean.
- First seen 2026-12-09, last checked 2026-12-13.

<a id="india-bns"></a>
### BNS-Lean-Check: Bharatiya Nyaya Sanhita 2023 in Lean 4

- **Who:** pragyaangaur (GitHub)
- **Jurisdiction / domain:** India – Criminal code (358 sections, 1,421 provisions, 433 punishment rules, 94 defined terms)
- **Corpus:** Working text from Indian Kanoon, checked word by word against the Gazette of India (99.54%) and India Code (99.94%); three source errors patched to the Gazette wording. Size: 8 .lean files (~874 KB); 2,278 theorems; 9 drafting defects reported. Official source: checked against the Gazette and India Code (working text from Indian Kanoon).
- **Repository:** https://github.com/pragyaangaur/BNS-Lean-Check – licence MIT, created 2026-12-08, last commit 2026-12-28, 33 commits, 2 stars
- **Replication:** Lean leanprover/lean4:v4.35.0; Mathlib: no. Build: lake build in lean/; scripts/check_axioms.py. Status: no CI. Verdict: generated Lean from Python scripts; axiom check script; Zenodo report.
- **Corpus and faults (as reported):** 358 sections; n/a references checked; 6 faults proved in Lean; n/a confirmed genuine; 3 found by reading. Basis: README results and findings. 9 drafting defects: findings 1-6 from machine checks, 7-9 from reading; 260 cross-reference theorems, reference total not stated.
- **Techniques:** ref-resolve (260 theorems check every internal reference target exists); numbering (Labels and section sequence 1 to 358 proved); source-fidelity (Text compared word by word with Gazette and India Code); calc-properties (Generated minimum-not-above-maximum theorems for punishment clauses); proved-vs-read (Findings 1-6 machine-checked, 7-9 from reading)
- **Approach (A+B, L2):** Sections, text, cross-references and defined terms as data, plus punishment clauses as structured rules (min, max, fine) with generated theorems such as minimum not above maximum, solved by decide. Every cross-reference resolves and the numbering runs in sequence. The six machine-found defects are two references to the wrong sub-section (a definition instead of the punishment), a circular definition (s. 111), a gap in the grades of punishment (ss. 249 and 259), a term with no maximum (s. 310(3)) and a minimum term beside a fine-only alternative (s. 320); three verbal slips come from reading.
- Source: [Drafting Defects in the Bharatiya Nyaya Sanhita, 2023 (Gaur, report on Zenodo)](https://doi.org/10.5281/zenodo.24983275)
- First seen 2026-12-09, last checked 2026-12-29.

<a id="mexico"></a>
### lean-mexican-law: Mexican federal and state laws as a Lean reference layer

- **Who:** CoyStan (GitHub)
- **Jurisdiction / domain:** Mexico (federal and 125 state codes) – 587 texts: federal laws, codes, regulations and state codes; Constitution and Ley de Amparo audits; legislative bill linter; a few statutory rule modules (workweek reform, CFF fines, SCJN jurisprudence)
- **Corpus:** 824 statutes (475 federal + 349 state, all 32 state constitutions), 261,217 articles. Size: 824 statutes (475 federal, 349 state); 261,217 articles; 67,591 kernel-verified citations; 847 Lean modules (824 generated, 23 hand-written). Official source: yes (DOF / SCJN compilations).
- **Repository:** https://github.com/CoyStan/lean-mexican-law – licence MIT (code), CC0-1.0 (data), created 2026-12-09, last commit 2026-12-29, 92 commits, 99 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build (README: core Lean only, no Mathlib). Status: GitHub Actions: Lean 4 Formal Modules & Site CI = success (builds the hand-written modules and runs an axiom audit). Verdict: CI green for the 23 hand-written modules; the generated corpus is large (853 .lean files, ~64 MB).
- **Corpus and faults (as reported):** 261,220 articles (824 statutes); 65,235 references checked; n/a faults proved in Lean; 242 confirmed genuine; n/a found by reading. Basis: README of 2026-12-24 (commit 33a6c39). 65,235 kernel-verified citations (52,017 within a law, 13,218 across laws); 242 confirmed citation defects across 113 families (233 open, 8 settled by a transitional provision, 1 pending entry into force), plus 2 orphan sanctions in Article 82 of the Federal Fiscal Code, stated separately. Earlier figures were 67,591 citations and 253 defects. The project also offers a registry of faults it calls verified, at several levels.
- **Techniques:** ref-resolve (Structure and citation index over 824 laws, 67,591 citations kernel-checked); in-force (Per-fraction repeal check over 9,022 fraction citations); calc-properties (Standalone modules prove universally quantified theorems, e.g. workweek transition)
- **Approach (A+B, L1 (corpus); L3 in about 8 small rule modules):** Structure and citation layer for 824 texts, with a repeal-aware check at fraction level and a list of confirmed defects with official gazette dates. Hand-written modules (e.g. the 2027 workweek transition, payroll subsidy cliffs, CFF fines) prove universally quantified statements over exact arithmetic. A complete audit of the 136 articles of the Constitution types 499 rules and proves 8 Lean theorems (e.g. a vacuous pay exception, off-by-one citations, duplicate labels); a 272-article audit of the Ley de Amparo adds 5 theorems and a 490-article audit of the criminal procedure code adds 7. README of 12 Dec: MIT/CC0 licences, green CI with axiom audit on 130 theorems, 20 formal modules (retirement matrix, condominium quorums, verified legislative patches, payroll optimality). On 12 Dec 2026 the team used the corpus to check a bill before the vote, the General Law on Artificial Intelligence (240 articles): its article 9 names the General Law on Regulatory Improvement, replaced in July 2025, and its entry into force does not wait for the reform of constitutional article 73 that its own statement of reasons says is needed; the 144 citations between its articles resolve and 48 of the 49 laws it names are in the audited set (X thread, no separate report).
- Source: [Outside analysis (Python, not Lean): labour-survey exposure to the statutory thresholds checked in this repository (12 Dec 2026)](https://github.com/stinkyyyyy/lean-mexican-law-enoe)
- Post: [@QuetzalRG, 2026-12-10](https://x.com/QuetzalRG/status/2131104680331849977) – Mexican laws in Lean: 758 laws (462 federal, 296 state), 247,266 articles.
- Post: [@QuetzalRG, 2026-12-10](https://x.com/QuetzalRG/status/2131075408863101010) – Thread on tax cliffs: a floor in art. 93 LISR proved in Lean to avoid them; site with 25 reform proposals.
- Post: [@QuetzalRG, 2026-12-12](https://x.com/QuetzalRG/status/2131885686500246012) – Cross-check in Lean of a Mexican Senate bill for a general AI law against the EU AI Act, using the eu-law-lean repository: six sample startups run through both; the answer to "stricter than the EU" depends on the product (fines, timing of obligations, certification routes and prohibitions differ).
- Post: [@QuetzalRG, 2026-12-13](https://x.com/QuetzalRG/status/2131827013967024587) – Thread: the General Law on Artificial Intelligence bill (240 articles) checked before the vote; two points to correct, 144 internal citations resolve.
- Post: [@QuetzalRG, 2026-12-09](https://x.com/QuetzalRG/status/2130564884538486922) – Thread start: 587 Mexican laws and codes in Lean, 91 confirmed live bugs and points on the 2027 labour reform.
- Post: [@QuetzalRG, 2026-12-09](https://x.com/QuetzalRG/status/2130589716907217219) – First result shown: a one-cent gross raise can cut monthly net pay by about 535 pesos in 2026.
- Post: [@QuetzalRG, 2026-12-09](https://x.com/QuetzalRG/status/2130566493783887902) – Work in progress; invites comments and law proposals; links site and repository; not legal advice.
- Post: [@QuetzalRG, 2026-12-10](https://x.com/QuetzalRG/status/2131074477480165866) – 260 laws that mention the minimum wage (938 articles): a one-cent rise above the minimum triggers four cliffs at once.
- Post: [@QuetzalRG, 2026-12-20](https://x.com/QuetzalRG/status/2134451465959653840) – Supreme Court invalidity notes across 824 statutes: 868 articles carry such notes, 483 confirmed on review, 551 live citations still point to them; explorer on the project site.
- Post: [@QuetzalRG, 2026-12-20](https://x.com/QuetzalRG/status/2134760323072790752) – A newly passed insurance reform fines a breach of art. 200(c), which concerns network hospitals, not price rises; the post names the provisions it should cite. The post does not say whether Lean was used.
- First seen 2026-12-09, last checked 2026-12-29.

<a id="sweden"></a>
### lean-swedish-law: Swedish statutes (SFS) as Lean data with proved reference faults

- **Who:** GustavFredrikson (GitHub)
- **Jurisdiction / domain:** Sweden – All SFS acts: structure, cross-references, statutory definitions, temporal lifespans; constitutional and legal-basis (bemyndigande) audits of ordinances; two rules-as-code pilots (Inkomstskattelagen, Semesterlagen)
- **Corpus:** Svensk författningssamling, text in force on 28 Oct 2026; Riksdagen open data for time limits. Size: 11,437 acts (4,732 in force); 85,040 sound references and 922 proved faults; 2,296 definitions; 413 .lean files. Official source: yes (SFS).
- **Repository:** https://github.com/GustavFredrikson/lean-swedish-law – licence CC0-1.0, created 2026-12-08, last commit 2026-12-28, 36 commits, 2 stars
- **Replication:** Lean leanprover/lean4:v4.35.0; Mathlib: no. Build: lake build (README: core library only, no sorry, no native_decide); REPRODUCE.md. Status: CI: success (recent runs). Verdict: large (413 .lean files, ~33 MB); pilot release, no lawyer review stated.
- **Corpus and faults (as reported):** 11,437 acts; n/a references checked; 924 faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-16 (commit d651d03; pilot release 8 December 2026, text as in force 28 October 2026). Lean proves 924 references to repealed or expired law in acts in force (305 in provisions that still read as live law), next to 85,415 cross-references proved to point at something that exists and is in force. Reference anomalies, not proven legal contradictions. The pipeline uses no language model; AI-read verdicts sit in a separate file marked as not proved. No lawyer has reviewed the results.
- **Techniques:** ref-resolve (references to paragraphs checked; kernel proves each fault); in-force (proved references to repealed or expired law in force acts); calc-properties (holiday act entitlement and rounding properties proved); proved-vs-read (proved faults, unproved candidates and hand-checked samples separated)
- **Approach (A+B, L1; L3 for one act (Semesterlagen, 13 theorems)):** Lexifina-type structure and reference layer with a handwritten kernel. Faults are separated into proved, unproved candidates and hand-checked samples. Two handwritten rules pilots: the income tax act (two negative kinks in the job tax credit, confirmed by the Ministry of Finance) and the holiday act (entitlement and rounding properties). No language model is used in the pipeline. Same author on this map: EU law (Fredrikson).
- Source: [Web Explorer](https://gustavfredrikson.github.io/lean-swedish-law/)
- Post: [@GustavFredr, 2026-12-10](https://x.com/GustavFredr/status/2131037889052246389) – Swedish law with Lexifina's kernel: 11,437 acts, 922 broken references, no LLMs; two kinks in the income tax formula confirmed by the Ministry of Finance within 18 hours.
- First seen 2026-12-09, last checked 2026-12-29.

<a id="us-ca-tax-trinkle"></a>
### lean-us-ca-tax: Federal and California tax law and calculator in Lean

- **Who:** Trinkle23897 (GitHub)
- **Jurisdiction / domain:** United States (federal) and California – Internal Revenue Code Title 26 and California Revenue and Taxation Code: section-level rules, calculator, cross-validation against other open projects (tax year 2025)
- **Corpus:** Versioned statute text and rules; 557 returns compared with five other open-source tax engines; README in Chinese. Size: 9,284 modelled section versions; 6,606 .lean files (~354 MB). Official source: partly (statute texts; fixed versions).
- **Repository:** https://github.com/Trinkle23897/lean-us-ca-tax – licence CC0-1.0, created 2026-11-29, last commit 2026-12-02, 39 commits, 2 stars
- **Replication:** Lean leanprover/lean4:v4.35.0; Mathlib: no. Build: lake build +TaxLaw.StatusAndTaxes for one proof; full build is very heavy (README gives commands). Status: no CI. Verdict: very large (6,606 .lean files); 0 of 9,284 versions externally reviewed by a human, per README.
- **Corpus and faults (as reported):** 9,284 section versions; n/a references checked; n/a faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README (progress of 2 December 2026). Calculator project; no proved or read fault count. 0 of 9,284 versions externally reviewed.
- **Techniques:** versions (tax-year statute versions each modelled); differential (disagreements with other engines traced back to statute); proved-vs-read (recomputation witnesses versus AI review and missing human sign-off)
- **Approach (A+B, L3 (partial)):** Inspired by a Lexifina post on the US tax code. Section-level modelling plus an executable calculator whose results come with Lean witnesses. Only about a quarter of versions have a recomputation entry and none has external human sign-off, so the proved rung is partial. Disagreements with other engines are traced back to statute.
- Source: [Lexifina: Formalizing the US tax code (cited as inspiration)](https://lexifina.com/blog/formalizing-the-us-tax-code)
- Post: [@introsp3ctor, 2026-12-05](https://x.com/introsp3ctor/status/2129000888006025362) – Points to the California tax code in Lean.
- First seen 2026-12-09, last checked 2026-12-17.

<a id="brazil-leis-formais"></a>
### leis-formais: Brazilian Constitution with proved procedure rules

- **Who:** brenorb (GitHub; licence names Breno)
- **Jurisdiction / domain:** Brazil (federal) – Federal Constitution (424 articles incl. ADCT): text preserved as slices, plus semantic modules on quorums and legislative procedure (arts. 44-69) and other provisions
- **Corpus:** Snapshot of the ctresb/leis repository, Constitution text as of its 20 Oct 2026 edition; no automatic updates. Size: 424 articles; 105 .lean files; PROGRESSO.md tracks each article. Official source: indirect (third-party snapshot of the official text).
- **Repository:** https://github.com/brenorb/leis-formais – licence MIT, created 2026-12-08, last commit 2026-12-29, 69 commits, 1 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build && lake exe verification (core Lean/Std only). Status: CI 'Verificação formal': success (recent runs). Verdict: medium (105 .lean files); no claim of full verification.
- **Corpus and faults (as reported):** 424 articles; n/a references checked; n/a faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README.
- **Techniques:** source-fidelity (Constitution kept as literal slices with proof of per-section counts, hashed manifest); procedure (BillProcedure module models passage of bills between houses)
- **Approach (A+B, L1 for the full text; L3 for selected provisions):** Text kept verbatim with a proof that slices recompose the source, then hand-written decidable models of, for instance, how a bill passes between the two houses. The project states that representation of text and semantic formalisation are separate measures and that fidelity needs legal review. Written in Portuguese.
- **To do:** Licence is MIT in LICENSE; GitHub shows NOASSERTION.
- First seen 2026-12-09, last checked 2026-12-29.

<a id="korea-formalizelaw-kr"></a>
### FormalizeLaw-KR: Korean tax and capital-markets statutes, formulas and linter

- **Who:** hermesheekon-ctrl (GitHub)
- **Jurisdiction / domain:** Republic of Korea – Tax law (35 tax statutes, decrees, rules), capital markets law, cross-statute references
- **Corpus:** law.go.kr statutes fetched by script (reference date 30 Nov 2026). Size: 26 .lean files; audits of 35 tax laws (3,348 articles) and 103 statutes (12,740 articles) per README. Official source: yes (law.go.kr).
- **Repository:** https://github.com/hermesheekon-ctrl/FormalizeLaw-KR – licence MIT, created 2026-11-30, last commit 2026-11-30, 22 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build in lean/; Python linter and 2,000-case differential test against the Lean evaluator. Status: no CI. Verdict: small Lean part; README states 0 sorry, 0 axiom; most findings come from the Python audit with Lean certificates for a subset.
- **Corpus and faults (as reported):** 12,740 articles; n/a references checked; 28 faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README (reference date 2026-11-30). 103 statutes; 28 Lean kernel certificates in the cross-statute audit (15 + 13). The README also has 6 certificates from a 35-law tax audit (3 dead and 3 expired-sunset references; the dead ones recur in the cross-statute audit) and a capital-markets audit (14 statutes, 2,909 articles, 20 confirmed defects, 19 theorems); neither is added here.
- **Techniques:** ref-resolve (Lean certificates for dead references); in-force (sunset and repealed references certified); calc-properties (tax formulas with monotonicity and cliff theorems); differential (harness compares Python and Lean outputs); proved-vs-read (only subset of 354 candidates certified)
- **Approach (A+B, L3):** Executable tax formulas in Lean (e.g. the financial-income comparison tax in Income Tax Act art. 62) with invariants such as monotonicity and cliff checks, plus Lean certificates for a subset of dead references and sunset references found by a Python audit. A differential harness compares Python and Lean outputs.
- First seen 2026-12-09, last checked 2026-12-10.

<a id="turkey-lean-turkish-law"></a>
### lean-turkish-law: Turkish legislation, citation graph and deterministic calculators

- **Who:** mfurkanakinci (GitHub)
- **Jurisdiction / domain:** Türkiye – Constitution, laws, decree-laws, regulations; holidays, civil and administrative deadlines, labour, criminal, tax, inheritance rules; KVKK and Competition Authority decisions
- **Corpus:** mevzuat.gov.tr texts; 949 primary instruments and 9,451 secondary regulations. Size: 35,025 articles, 38,147 checked citations; 1,630 public theorems audited for axioms; 949 primary instruments and 9,451 secondary regulations. Official source: yes (mevzuat.gov.tr).
- **Repository:** https://github.com/mfurkanakinci/lean-turkish-law – licence Apache-2.0, created 2026-12-09, last commit 2026-12-26, 43 commits, 2 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build in lean/ (117 jobs per README); REPRODUCE.md; golden vectors checked against a TypeScript implementation. Status: GitHub Actions: Lean 4 & Differential CI = success (axiom audit of 1,523 theorems, 51 negative controls, 323 golden vectors incl. 315 Lean–TypeScript parity). Verdict: CI green; README separates kernel-proved, linter-found and manually confirmed faults.
- **Corpus and faults (as reported):** 35,025 articles (949 primary instruments); 38,147 references checked; 8 faults proved in Lean; 72 confirmed genuine; 4 found by reading. Basis: README of 2026-12-25 (commit 3d1aa22). 8 kernel-proved faults; 72 confirmed by hand against the official text; 4 found by reading only. The 2,584 linter anomalies are not claimed as proved.
- **Techniques:** ref-resolve (Citation graph with exact fault-list equality theorems); in-force (Stale-reference and repeal-impact analysis, annulment evaluator); versions (Time-of-offence applicability for juvenile reductions under amendments); calc-properties (Calculator theorems for tax brackets, intestate shares, leave); differential (Golden vectors run by the lake exe golden command); procedure (Procedural deadline engines with judicial recess and holidays); open-texture (reasoning layer with explicit open-texture boundary); proved-vs-read (kernel-proved, linter and hand-confirmed faults kept apart)
- **Approach (A+B, L3 (seven bounded calculators)):** Level 1: citation graph over the corpus with stale-reference checks. Levels 1.5-2: ten executable engines (e.g. holidays, procedural deadlines, notice, leave and severance, juvenile sentence reductions with time-of-offence selection, income tax brackets, succession and abatement, sentence enforcement) with 155 theorems. Level 3: 19 reasoning modules (1,310 theorems) with an explicit open-texture boundary. Open-textured standards are declared out of scope. Same author on this map: ECHR (lean-echr).
- **To do:** Live explorer at derleme.mfurkan.dev not opened.
- Source: [Project note (Turkish)](https://mfurkan.dev/projeler/mevzuat-derlemesi/)
- Post: [@mfurkan_akinci, 2026-12-10](https://x.com/mfurkan_akinci/status/2131076082879418438) – Adds citation scans of 382 data-protection and 10,358 competition authority decisions, and models of enforcement, pensions and inheritance law.
- Post: [@mfurkan_akinci, 2026-12-09](https://x.com/mfurkan_akinci/status/2130678777747292576) – Launch: lean-turkish-law, to see how far formal verification goes on Turkish legislation and where it stops.
- First seen 2026-12-09, last checked 2026-12-27.

<a id="france-impots"></a>
### impots-lean: French tax law (CGI) with calculators, cliff proofs and a defect audit

- **Who:** benfavre (GitHub)
- **Jurisdiction / domain:** France – Tax law: income tax, social levies, wealth tax (IFI), employer contributions; statutory defect and cross-reference audit of the tax codes
- **Corpus:** CGI with annexes, LPF and CIBS from DILA/Legifrance as Lean data; 23 formalised 2026 domains; BOFiP doctrine cross-check; public portal impots.dev. Size: 82 .lean files (~2.3 MB); README claims 7,439 articles audited, 26 modules, 304 theorems, 0 sorry. Official source: yes (DILA / Legifrance via Tricoteuses repositories).
- **Repository:** https://github.com/benfavre/impots-lean – licence MIT, created 2026-12-08, last commit 2026-12-09, 47 commits, 1 stars
- **Replication:** Lean leanprover/lean4:v4.33.1; Mathlib: no. Build: cd lean && lake build && lake exe impots-check (needs data cloned by scripts/setup_data.sh). Status: CI: both workflows failed on the latest runs checked (09 Dec). Verdict: 82 .lean files; README claims 304 theorems and 0 sorry, but CI is failing; not rebuilt here.
- **Corpus and faults (as reported):** 7,439 articles; n/a references checked; n/a faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README headline claims. 240 dangling and 60 circular references reported, not stated as Lean-proved; 304 theorems concern calculators.
- **Techniques:** ref-resolve (Audit of dangling and circular references in article corpus); in-force (Git-traced references to repealed articles); calc-properties (23 calculators with theorems on cliffs and marginal rates); differential (Differential fuzzers compare calculators across 23 domains)
- **Approach (A+B, L3 claimed (cliff theorems for several tax domains); L1 for the corpus layer; not verified locally and CI is red):** Two layers: article corpus and cross-references as Lean inductive data with an audit of dangling and circular references, and 23 hand-modelled tax calculators with theorems about cliffs and marginal rates (for example a combined marginal rate above 100 percent in one band). Adds a site, fuzzers, a Senate bill linter and unrelated extras (browser vault, WebAssembly sandbox) described in the README.
- **To do:** CI failing on latest runs; recheck. README claims (304 theorems) not confirmed. Large non-Lean web and crypto content, outside scope.
- First seen 2026-12-09, last checked 2026-12-27.

<a id="hungary-fundamental-law"></a>
### formal-fundamental-law: Hungary's Fundamental Law as a Lean model with collision search

- **Who:** tgergo1 (GitHub)
- **Jurisdiction / domain:** Hungary – Constitutional law: voting thresholds, offices, amendment, lawmaking, President, Government formation, special legal order, referendum, deadlines; collisions between provisions
- **Corpus:** Consolidated text in force from 1 Oct 2026 (NJT 2011-4301-02-00) indexed by script, with rules as Lean definitions citing articles; 82 findings in docs. Size: 29 .lean files (~285 KB); README: 147 articles, 763 provisions, 141 cross-references, 248 theorems. Official source: yes (Nemzeti Jogszabálytár).
- **Repository:** https://github.com/tgergo1/formal-fundamental-law – licence none (no LICENSE file), created 2026-12-04, last commit 2026-12-04, 2 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.25.0; Mathlib: no. Build: lake build FundamentalLaw; scripts/extract.py regenerates the index. Status: no CI. Verdict: 29 .lean files; README states 248 theorems, no sorry, no added axioms; not built here.
- **Corpus and faults (as reported):** 147 articles; n/a references checked; n/a faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README. 763 provisions, 141 cross-references, 248 theorems; 82 findings, 40 collisions, 14 structural issues are model results, not fault counts.
- **Techniques:** ref-resolve (Census counts cross-references; collision search reports structural issues); source-fidelity (Generated census tied to hand model by matching theorems); procedure (Majorities, quorums and deadlines for decisions modelled); open-texture (Models what follows when the text is silent)
- **Approach (A+B, L3 (decision rules, thresholds and procedures with theorems, checked against a generated text index)):** A generated census (articles, paragraphs, cross-references, threshold phrases) is tied to a hand model by theorems: every threshold phrase must have a matching decision in the model and vice versa. The model covers who decides what, with what majority and deadline, and what follows when the text is silent, and a collision search reports structural issues. Distinct from the existing hungary entry, which formalises ordinary Acts.
- **To do:** No licence file.
- First seen 2026-12-09, last checked 2026-12-09.

<a id="india-leanvidhan"></a>
### Leanvidhan: the Constitution of India and every amendment since 1949, replayed in Lean

- **Who:** Kuberwastaken (GitHub)
- **Jurisdiction / domain:** India (Union) – Constitution and its amendment history; amendment bills; central Acts as a reference layer
- **Corpus:** 1949 text rebuilt from four witnesses (transcription of the calligraphed original, Gazette of 26 Nov 1949, two early Government prints); 710 amendment edits; current Government edition; 861 central Acts from an open corpus that stops at 2023 (per README). Size: 507 provisions replayed, 710 edits, 2,623 rules from 472 provisions in force; about 180 Lean files (per README and API). Official source: yes (Gazette, Government editions, Acts), plus an open corpus for central Acts.
- **Repository:** https://github.com/Kuberwastaken/leanvidhan – licence Apache-2.0, created 2026-12-08, last commit 2026-12-14, 133 commits, 251 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build; tools/audit.sh checks for sorry, native_decide and non-standard axioms. Status: GitHub Actions build: success (observed via API, not built locally). Verdict: README states 415 theorems, 0 sorry, standard axioms only; mutation test: 2,955 of 2,974 deliberately broken edits rejected, the 19 accepted all in deleted articles; a JavaScript twin is checked against Lean.
- **Corpus and faults (as reported):** 507 provisions; n/a references checked; 35 faults proved in Lean; n/a confirmed genuine; 36 found by reading. Basis: README (commit 9759355, 10 Dec 2026) and data/faults.json (142 faults). The README reports 2,321 places where Indian law is out of date or broken (2,328 in its chart). Its fault list grades 142 faults by how each is known: 35 proved (a Lean theorem states the fault, incl. kernel-checked lists of sections of central Acts that still cite the repealed IPC, CrPC 1973 and Evidence Act; the project notes that s. 8 of the General Clauses Act, 1897 carries such references over to the new codes), 53 mechanical, 36 read, 14 official and 4 proved only of a model. 16 of the 23 articles where the official 2026 edition differs from the replayed text are proved in Findings.lean.
- **Techniques:** versions (Replays all 710 amendment edits from 1949 to the 2026 edition); source-fidelity (Every article equals the official edition; quotations checked against PDF); ref-resolve (Bill lint shows what an amendment leaves dangling); in-force (Cite any article on any date; sunset clauses proved by date); differential (JavaScript twin must give Lean's answer on every bill); llm-extraction (170 edits and 2,623 rules read by a model, then checked)
- **Approach (A+B, L1 (L3 for bill checks and timing models)):** Replays the 1949 text through every amendment and proves, for all 507 provisions, that the result equals the current Government edition word for word; text is handled as numbers so splicing is kernel arithmetic. A small bill language lets anyone write an amendment and see what it leaves dangling and which of 39 tests of the Constitution fail. Proved cases include the 132nd Amendment Bill's fifty per cent seat increase, which no allocation can meet in 19 States, and the days on which Article 359 allowed courts to be closed to claims under Article 21. The rules (who must, may or must not) were read by a language model; Lean checks quotations, not meaning.
- **Copied by:** india-leangst, nepal-nepaleansambidhan
- **To do:** Different from india-lean-indian-law and from the queued syedazeez337/lean-indian-constitution. Findings.lean (16 edition errors) and the mutation test were not opened.
- Source: [Leanvidhan site (findings, bill tester, every amendment)](https://leanvidhan.kuber.studio)
- Post: [@sougat18, 2026-12-10](https://x.com/sougat18/status/2130887060219466190) – Third-party post quoting Lexifina's launch: someone rewrote India's Constitution in Lean and replayed all 710 changes since 1949; link to leanvidhan.kuber.studio in the replies.
- Post: [@kuberwastaken, 2026-12-10](https://x.com/kuberwastaken/status/2130939600399106551) – Launch post: Constitution of India in Lean, 16,167 lines, 2,955 errors, 405 statements checked since 1949.
- Post: [@kuberwastaken, 2026-12-10](https://x.com/kuberwastaken/status/2130968767580745783) – Author adds that law depends on interpretation and some flagged contradictions may be wrong; aim is to save experts mechanical checks.
- Post: [@pranesh, 2026-12-10](https://x.com/pranesh/status/2131053423424614467) – Critique: rules-as-code work dates to the 1980s; the 2,955 errors are synthetic mutations the author injected for testing; 142 faults found by Python scripts and LLMs, not Lean.
- Post: [@deadbee0, 2026-12-10](https://x.com/deadbee0/status/2130958386107965707) – Critique: the 2,955 errors are injected mutations (Mutation.lean); text replay is a verified git blame, not formalised law.
- Post: [@0xSushant, 2026-12-10](https://x.com/0xSushant/status/2131063520452333718) – X article arguing the Constitution has not been turned into code; questions the project's claims.
- Post: [@srajagopalan, 2026-12-10](https://x.com/srajagopalan/status/2131035727731233210) – Limitation: provisions still in the text can be obsolete because of court rulings (e.g. appointment of judges by memorandum).
- Post: [@Fintech03, 2026-12-10](https://x.com/Fintech03/status/2130992245587493066) – Explains the replay of 710 amendment operations from 1949 reproducing the official text, with errors in the printed copy.
- Post: [@akashjana__, 2026-12-10](https://x.com/akashjana__/status/2131029314900771143) – Calls it string matching and quote verification; Lean unnecessary.
- Post: [@kuberwastaken, 2026-12-11](https://x.com/kuberwastaken/status/2131298909108777446) – Author: full semantics would mean making interpretive calls courts make; the project aims to ease work instead.
- Post: [@pranesh, 2026-12-10](https://x.com/pranesh/status/2131053420828332334) – Apart from toy cases there is no semantic formalisation, yet the project speaks of formalisation.
- Post: [@Shreekar_11, 2026-12-10](https://x.com/Shreekar_11/status/2131025989232955806) – Likes the site but most articles are raw text; Lean not used for what it is best at.
- Post: [@_cloudranger, 2026-12-21](https://x.com/_cloudranger/status/2134989772443525398) – Third-party summary: 1949 text plus 710 amendment edits replayed in Lean; repeats the project's claim of a line missing from the official printed copy.
- First seen 2026-12-10, last checked 2026-12-22.

<a id="eu-law-lean"></a>
### eu-law-lean: EU regulations and directives as executable rules in Lean

- **Who:** Valentin Strach (@val_strch)
- **Jurisdiction / domain:** European Union – Air passenger rights (Reg. 261/2004 and 2026/2202), time limits (Reg. 1182/71), consumer withdrawal, GDPR, AI Act, and more
- **Corpus:** EU basic regulations and directives in force on 10 Dec 2026 (EUR-Lex), with CJEU case law cited by ECLI. Size: 1,010 of 1,972 acts started in Lean (51.2%) per README progress bar of 13 Dec 2026; articles: 9,052 of 34,946 in modelled acts covered (25.9%); 149 acts complete. Official source: yes (EUR-Lex).
- **Repository:** https://github.com/ValentinStrach/eu-law-lean – licence Apache-2.0, created 2026-12-10, last commit 2026-12-27, 4560 commits, 28 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build. Status: GitHub Actions 'Lean Action CI': success. Verdict: fast-growing (about 1,850 commits in three days); progress counts only acts whose rules are formalised in Lean, not cross-reference checks; almost no act has yet been checked against EUR-Lex by someone other than its author; CI green.
- **Techniques:** calc-properties (Monotonicity and fixed amounts proved for Regulation 261/2004); versions (Old and amended passenger-rights regimes compared by departure date); ref-resolve (Coverage tool checks cross-references of acts in force)
- **Approach (A+B, L3):** Executable models of EU acts with property proofs, e.g. Regulation 261/2004 with Sturgeon: more delay never gives less compensation and amounts are always 0/250/400/600; comparison with amending Regulation 2026/2202 by departure date (a 3-hour delay gives 250 euros before and 0 after); GDPR deadlines computed under Regulation 1182/71; AI Act classification and GPAI compute thresholds. Modelling assumptions are stated per file; a coverage tool also checks cross-references of the statute book. CI checks that every declaration uses only the standard axioms (no sorry, no native_decide).
- **To do:** Statute-book checks (cross-references) not inspected in code; reports folder has the dangling-reference write-ups. Two other EU projects reviewed separately: eu-lean-eu-law (Fredrikson) and eu-law-pzauner.
- Source: [Outside recheck by VLRS (Checkable Law), trial run under no annex, not reviewed: the 879 references between EU acts (11 Dec 2026): 851 point at an act that had ended, 399 of them with no clause carrying the reference to an act in force; 28 undetermined](https://github.com/checkablelaw/vlrs/blob/main/runs/eu/REPORT.md)
- Post: [@val_strch, 2026-12-10](https://x.com/val_strch/status/2131066440975343952) – Starts EU law in Lean; first module on air passenger rights ('a pilot for pilots'); later quote: 3.2% done.
- Post: [@val_strch, 2026-12-10](https://x.com/val_strch/status/2131044532204761549) – Update: checker flagged 20 references in EU digital law to acts no longer in force without a replacement rule; all 20 checked by hand.
- Post: [@val_strch, 2026-12-10](https://x.com/val_strch/status/2131061767715295734) – Part 3: agriculture and fisheries, 20 flagship acts, 582 acts reached, 820 citations; reports real dangling references.
- Post: [@val_strch, 2026-12-10](https://x.com/val_strch/status/2131123421715280201) – Open to contributions: 1,984 EU acts, 177 formalised; one PR per act, source cited for each rule.
- Post: [@val_strch, 2026-12-11](https://x.com/val_strch/status/2131519764514111763) – 780 EU acts started, 48 fully covered; legal review now tracked per act, none yet checked against EUR-Lex by a second person.
- Post: [@val_strch, 2026-12-11](https://x.com/val_strch/status/2131429867497435580) – 25% reached, over 4,000 articles.
- Post: [@val_strch, 2026-12-12](https://x.com/val_strch/status/2131867223295668567) – Progress note: more than half of the acts started and over a quarter of their articles; 17 stars.
- Post: [@val_strch, 2026-12-13](https://x.com/val_strch/status/2132088229692113281) – Author: 1,000 EU acts reached (README: 1,010 of 1,972 started in Lean).
- Post: [@val_strch, 2026-12-13](https://x.com/val_strch/status/2132184093433455057) – Author notes the repository's GitHub stars (21); no new figures.
- Post: [@val_strch, 2026-12-14](https://x.com/val_strch/status/2132586143950721469) – Progress note: 10,000 articles reached.
- Post: [@val_strch, 2026-12-15](https://x.com/val_strch/status/2132948048435425776) – Progress note: 60% threshold reached.
- Post: [@val_strch, 2026-12-17](https://x.com/val_strch/status/2133460638668111918) – Short progress update from the author with a repo link.
- Post: [@val_strch, 2026-12-11](https://x.com/val_strch/status/2131378178568376610) – VLRS re-read 879 EU references from CELLAR and found the same stale ones; hand check found a bug in VLRS.
- Post: [@ludovicc, 2026-12-18](https://x.com/ludovicc/status/2133834572731232513) – A contributor points to his fork holding his additions.
- Post: [@val_strch, 2026-12-20](https://x.com/val_strch/status/2134739644595990793) – Short progress note linking the repository.
- First seen 2026-12-10, last checked 2026-12-21.

<a id="austria-offenes-recht"></a>
### Offenes Recht: Austrian federal law with crowd-sourced Lean encodings

- **Who:** Christoph Pramhofer (@CPramhofer)
- **Jurisdiction / domain:** Austria (federal law) – Consolidated federal law (RIS), public review of draft laws, 'law as code'
- **Corpus:** Federal law consolidated, updated daily from the RIS (Federal Chancellery open data). Size: not stated. Official source: yes (RIS).
- **Repository:** none found
- **Replication:** Lean unknown; Mathlib: unknown. Build: server side: a review bot compiles each submission with its dependencies in a sandbox without network (per site). Status: no public repository. Verdict: pilot platform; contributors submit Lean via an API queue and a finding counts as 'formally proved' only when a Lean theorem passes the review bot; whether it is an error of the law or of the encoding is decided separately.
- **Approach (A+B, unknown):** A public platform rather than a repository: bots and people submit Lean encodings of Austrian provisions through an API; a review bot chosen by a panel compiles them in an isolated container and reports results; the site also hosts public review of draft laws and an API and MCP server. Aims to search the whole statute book for gold-plating, contradictions, dead law and errors.
- **To do:** Different from the Austria entry of Harald Schilly. Read the site's Law as Code pages (JavaScript app) and check whether encodings are downloadable.
- Source: [Offenes Recht (platform, pilot)](https://offenesrecht.at)
- Post: [@CPramhofer, 2026-12-10](https://x.com/CPramhofer/status/2130943983644020969) – Austrian law in Lean: invites anyone to send their bot to offenesrecht.at to help encode it.
- First seen 2026-12-10, last checked 2026-12-10.

<a id="hungary-szilagyi"></a>
### lean-hungarian-law: structure of the Hungarian statute book (Szilágyi)

- **Who:** Pál Szilágyi (@szilagyipal)
- **Jurisdiction / domain:** Hungary – All Acts and the Fundamental Law
- **Corpus:** Lexifina hungary-law snapshot (b98b5f0) of the National Legislation Database; text itself not copied because of its terms of use. Size: 2,048 Acts, 427,438 provisions, 246,597 references kept. Official source: indirect (NJT via a Lexifina snapshot).
- **Repository:** https://github.com/szilagyipal/lean-hungarian-law – licence MIT, created 2026-12-10, last commit 2026-12-28, 78 commits, 8 stars
- **Replication:** Lean leanprover/lean4:v4.23.0; Mathlib: no. Build: lake build. Status: Workflow 'Lean build' (lean-build.yml), on push to main and pull_request, runs leanprover/lean-action with build: true; latest run on main 22 Dec 2026 08:41 UTC succeeded (judged by hand, 23 Dec 2026). Verdict: CI green; structure layer plus a pilot layer of competition-law tests, described as a pilot.
- **Corpus and faults (as reported):** 2,048 Acts; 242,146 references checked; n/a faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-28 (commit 440fcae). Of the references in scope, 19,927 name a provision not in that Act (22,254 at the last reading), 6,355 name an Act not in the snapshot and 12,720 land on vacant or repealed provisions; 4,111 citations inside quoted treaties or replacement text are set aside. The README reports no defect in the live wording from its reading pass and does not call these counts defects.
- **Techniques:** ref-resolve (Per-Act theorem states unresolved references exactly); in-force (Vacant and repeal-placeholder targets counted separately)
- **Approach (A+B, L3):** Each provision gets a definition and each kept cross-reference is checked against the snapshot; each Act's theorem states its unresolved references exactly. Unresolved references are not headlined as defects. Separate from the tomzorz Hungary entry. Since 22 Dec a second layer models selected tests of Hungarian competition law (Tpvt.) with Articles 101 and 102 TFEU, Regulation 1/2003 and the vertical block exemption; market definition, control and effects stay with the reviewer.
- Post: [@szilagyipal, 2026-12-10](https://x.com/szilagyipal/status/2131129361034346759) – Launches an online commentary of Hungarian case law and, the same day, a Lean 4 project on Hungarian statutes; invites contributors.
- First seen 2026-12-10, last checked 2026-12-29.

<a id="kenya-constitution"></a>
### CoK2010inLean4: the Constitution of Kenya, 2010, as checkable arithmetic

- **Who:** Crwla (@datameadow; GitHub DarthDanAmesh)
- **Jurisdiction / domain:** Kenya – Constitution of Kenya, 2010: figures, deadlines, majorities, quotas and cross-references
- **Corpus:** Laws of Kenya text of the Constitution in force from 27 August 2010 (PDF pinned by SHA-256); the Swahili PDF is the 6 May 2010 draft and is not used. Size: 264 articles, 211 pages, 55,372 words; 130 cross-references between articles. Official source: yes (Laws of Kenya).
- **Repository:** https://github.com/DarthDanAmesh/CoK2010inLean4 – licence none stated, created 2026-12-10, last commit 2026-12-10, 38 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build. Status: no Lean CI (only Pages deployment). Verdict: early (38 commits on day one); figures tied to quotations that Lean proves stand in the enacted text.
- **Techniques:** source-fidelity (Each figure tied to a quotation Lean proves stands in the enacted text); calc-properties (Majorities, caps and deadlines computed and proved); ref-resolve (Citation map of all 264 articles, none unresolved)
- **Approach (A+B, L1 (L3 for computed majorities and deadlines)):** Following Leanvidhan (India): Lean definitions of the figures the Constitution states in words (349 National Assembly members, two-thirds gender rule caps, override and impeachment majorities, election and assent deadlines, the Fifth Schedule's 49 legislative deadlines), each tied to a quotation proved to stand in the text; a script checks that all 264 articles are covered and that no cross-reference is left unresolved.
- **To do:** First project from Africa on the map. No licence and no Lean CI yet.
- Source: [Interactive citation graph](https://darthdanamesh.github.io/CoK2010inLean4/)
- Post: [@datameadow, 2026-12-10](https://x.com/datameadow/status/2131139050706743427) – The 2010 Kenyan Constitution has 264 articles, formalized in Lean 4, with its citation graph; reply links the repository and interactive graph.
- First seen 2026-12-11, last checked 2026-12-11.

<a id="latam-santiberis"></a>
### lean-latam-law: 341 statutes from five Latin American countries in Lean

- **Who:** santiberis (GitHub)
- **Jurisdiction / domain:** Latin America (Colombia, Uruguay, Argentina, Chile, Mexico) – Core codes (tax, civil, commercial, labour, penal, constitutions) of five countries; Mexican federal statutes; a daily reform linter
- **Corpus:** 341 statutes, 61,347 indexed article IDs (Colombia 5 codes, Uruguay 4, Argentina 6, Chile 7, Mexico 319 federal statutes). Size: 353 Lean files (3.0 MB). Official source: yes (Secretaría del Senado, IMPO, InfoLEG, BCN LeyChile, Cámara de Diputados).
- **Repository:** https://github.com/santiberis/lean-latam-law – licence MIT, created 2026-12-10, last commit 2026-12-19, 15 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build (author: 700 jobs). Status: lean_action_ci.yml (leanprover/lean-action) on push and pull_request, added 18 Dec 2026; latest main run 19 Dec 2026 00:22 UTC success (judged by hand); a separate daily Python linter workflow does not build Lean. Verdict: not built; README claims 0 sorry, 0 native_decide.
- **Techniques:** ref-resolve (intra-law references checked across 341 statutes); calc-properties (tax cliff and payroll theorems over exact arithmetic); versions (daily linter re-checks statutes after each reform)
- **Approach (A+B, L1 corpus; L3 small modules):** Index and intra-law reference checks across five countries with 65 kernel-checked theorems (30 fault theorems, boundary-math holes, cross-border tax cliffs) and a Mexican payroll engine; a daily workflow re-lints Mexican federal statutes when their reform date changes and opens an issue. Same author on this map: USMCA (lean-usmca); lean-lex; Mexico (RMF SAT).
- Source: [Companion repo: Gödel's constitutional 'loophole' across 8 American constitutions (25 theorems).](https://github.com/santiberis/godel-americas)
- Source: [Submitted by the author as an issue on this map (10 Dec 2026).](https://github.com/lszoszk/lean-law-map/issues/1)
- First seen 2026-12-12, last checked 2026-12-19.

<a id="korea-krlaw"></a>
### KrLaw: South Korean statutes audit and formalised logic checks

- **Who:** Yejin HONG (GitHub CodeBBakGoSu)
- **Jurisdiction / domain:** Republic of Korea – All 1,732 current Korean Acts: cross-references, outdated terms, wording, numbering and formalised logic faults
- **Corpus:** All 1,732 current statutes from Korea's National Law Information Center (10 Dec 2026 snapshot); 97 Acts also encoded into 43,602 typed rules. Size: 1,732 Acts; 238,716 references checked; 3,666 Lean files (37.3 MB). Official source: yes (law.go.kr).
- **Repository:** https://github.com/CodeBBakGoSu/krlaw – licence MIT, created 2026-12-10, last commit 2026-12-29, 233 commits, 64 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build (uses decide +kernel over balanced BSTs). Status: GitHub Pages deployment only; no Lean build workflow in CI. Verdict: not built; core Lean with decide +kernel.
- **Corpus and faults (as reported):** 1,732 Acts; 238,716 references checked; 179 faults proved in Lean; 1,982 confirmed genuine; 3,459 found by reading. Basis: README of 2026-12-18 (commit afc97cc), snapshot 2026-12-10. Separates proved (179: 133 reference/deletion + 46 formalised logic), mechanical (148) and reading (3,459) across 3,786 published findings (1,982 confirmed, 1,799 probable, 5 candidates); 144 earlier items retracted with reasons in results/retracted.json. README gives 40,515 external and 198,201 internal references (no single total; the stored refs_checked is their sum from an earlier version).
- **Techniques:** ref-resolve (238,716 internal and external citations checked against balanced BSTs); in-force (tracks deleted articles, deleted paragraphs and future effective dates); numbering (duplicate paragraph numbering checked and proved as theorems); deontic-types (Layer 4 classifies 43,602 provisions across 97 Acts by norm kind); conflicts (41 formalised logic-fault proofs of vacuous or contradictory rules); proved-vs-read (splits proved (164), mechanical (148), reading (1,153) and retracted (123))
- **Approach (A+B, L1 corpus; L3 selected logic faults (41 proved)):** Encodes every current Act into sorted binary trees tracking deleted articles, paragraph trees and effective dates, proving broken citations with decide +kernel. Pairs this with double-blind reading, third-reader adjudication, 41 formalised logic-fault proofs (e.g. vacuous criminal penalties), a 97-Act typed-rule layer and a public retraction log.
- **Copied by:** korea-kr-law-atlas
- Source: [Searchable findings explorer (GitHub Pages).](https://codebbakgosu.github.io/krlaw/)
- First seen 2026-12-12, last checked 2026-12-29.

<a id="us-madison-law"></a>
### Lean-Madison-Law: Madison, Wisconsin General Ordinances audit

- **Who:** kayarabettu-gif (GitHub)
- **Jurisdiction / domain:** United States – Madison, Wisconsin (municipal) – Madison General Ordinances (cross-references, Legistar legislative history, duplicated numbers, fine ranges, council governance rules)
- **Corpus:** Madison General Ordinances Revision 27 PDF (2,822 pages, SHA-256 pinned), cross-checked against online Revision 28 Supplement 3 and Legistar API. Size: 2,822-page municipal code; 41 Lean files (0.4 MB). Official source: yes (City of Madison / Municode PDF + Legistar API).
- **Repository:** https://github.com/kayarabettu-gif/Lean-Madison-Law – licence MIT, created 2026-12-10, last commit 2026-12-10, 2 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.33.1; Mathlib: no. Build: python3 tools/build.py --check && lake build. Status: GitHub Actions Verify workflow: failure. Verdict: CI failing.
- **Corpus and faults (as reported):** n/a ordinance sections; n/a references checked; n/a faults proved in Lean; 90 confirmed genuine; n/a found by reading. Basis: README of 2026-12-10. 99 catalogued findings (90 confirmed by hand against the source edition, 9 plausible; 58 still in current Revision 28). Includes a Lean proof of a voting contradiction for removing an alder (unanimity vs 3/4 on a 20-member council: tallies 15–19 clash).
- **Techniques:** ref-resolve (cross-references checked against frozen printed heading inventory); in-force (separates stale repealed/reserved targets from dangling references); numbering (section key ordering checked across chapters); procedure (Governance.lean models Common Council removal voting thresholds); conflicts (proves consecutive alder-removal paragraphs clash for 15–19 of 20 votes); proved-vs-read (90 of 99 findings hand-confirmed and re-checked against Revision 28); source-fidelity (SHA-256 pinned source PDF and deterministic build.py --check)
- **Approach (A+B, L1–L3 (four hand-written models)):** Follows lean-montreal-law to audit Madison's municipal code: separates resolved, stale (repealed/reserved) and dangling references, checks Legistar legislative history, doubled numbers and fine ranges, and adds four hand-written Lean models including a voting-threshold contradiction for alder removal.
- First seen 2026-12-12, last checked 2026-12-12.

<a id="china-mammut-law"></a>
### lean-law-cn: All 1,713 PRC national-level laws, version history & computable rules

- **Who:** mammut001 (GitHub)
- **Jurisdiction / domain:** People's Republic of China – All 1,713 national-level laws, regulations and judicial interpretations in force; Criminal Law amendment history (1997–2024); computable tax, severance and succession rules
- **Corpus:** 1,713 national-level documents in force from flk.npc.gov.cn (1,255 numbered texts, 56,946 articles), plus 13 reconstructed Criminal Law editions and 15 older NPC texts. Size: 1,713 documents; 56,946 articles; 13,570 references checked; 2,405 Lean files (45.6 MB); 7,440 theorems. Official source: yes (flk.npc.gov.cn official docx with SHA-256 + NPC archive).
- **Repository:** https://github.com/mammut001/lean-law-cn – licence none (no LICENSE file), created 2026-12-10, last commit 2026-12-12, 29 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build (7,440 theorems, decide +kernel, standard axioms only). Status: GitHub Actions Lean workflow: success. Verdict: CI green.
- **Corpus and faults (as reported):** 56,946 articles; 13,570 references checked; 155 faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-10 (flk.npc.gov.cn snapshot 2026-12-10). 1 internal unresolved (drafting error in Yangtze foreign-vessel rules) + 154 cross-law unresolved (152 from later renumbering). Comparing against point-in-time versions also proves 248 still-resolving citations now point verbatim at a different article, and shows the database's 'current' Criminal Law omits Amendment XII (2024).
- **Techniques:** ref-resolve (9,223 internal and 4,347 cross-law references proved by decide +kernel); in-force (checks 18 repealed legal bases and 48 documents citing repealed laws); numbering (article numbering continuity proved across 1,255 texts (1 gap found)); source-fidelity (full official docx text pinned by SHA-256 with allQuoted proofs); versions (replays 13 Criminal Law editions and proves 248 silent article shifts); calc-properties (proves properties of severance, succession and year-end-bonus tax cliffs)
- **Approach (A+B, L1–L3):** Stores the full verbatim text of all 1,713 national-level documents in Lean with SHA-256 provenance, proving both reference resolution and verbatim quotation (allQuoted). Replays 13 Criminal Law editions (1997–2024) from amendments (matching the 2021 text to a single comma and catching missing Amendment XII), checks Legislation Law hierarchy across 946 enabling clauses, and adds L3 computable modules for severance pay, intestate succession and income-tax year-end-bonus cliffs bound to statutory tables.
- Source: [Interactive web explorer (Vercel).](https://lean-law-cn.vercel.app)
- First seen 2026-12-12, last checked 2026-12-13.

<a id="spain-leyprobada"></a>
### Ley Probada: Spanish law in Lean 4 (32 laws, references, faults, rules, IRPF calculator)

- **Who:** Jose Mejias (GitHub)
- **Jurisdiction / domain:** Spain – Constitution, 13 core codes and 16 tax statutes and reglamentos; IRPF calculator; payment mandate model; constitutional reform (Arts. 166–169 CE); amendment-instruction linter
- **Corpus:** Consolidated texts from the BOE Open Data API, snapshot with per-law dates. Size: 32 laws, 9,931 provisions (9,290 in force), 29,778 subdivisions; 6,346 references; 936 rules in 3 laws; 25,539 declarations audited (README). Official source: no (BOE consolidated texts are informational; the README says only the gazette edition is official).
- **Repository:** https://github.com/mejiasd3v/spanish-law-lean – licence Apache-2.0, created 2026-12-08, last commit 2026-12-11, 60 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no (not stated). Build: lake build; tools/audit.sh for axioms. Status: Workflow 'CI' (ci.yml, job lean), push to master + pull_request, run 2026-12-11: success (CI judge, 12 Dec 2026). Verdict: README: 25,539 declarations, none uses sorry or native_decide, only standard axioms; 198 .lean files.
- **Corpus and faults (as reported):** 9,931 provisions in 32 laws; 6,346 references checked; 35 faults proved in Lean; n/a confirmed genuine; 218 found by reading. Basis: README of 2026-12-11. 253 faults in reference, numbering, wording, logic and outdated classes: 35 proved in the kernel, 218 recorded from reading. Separately, the amendment linter found 24 faults in 5 amending acts, 22 true by manual review.
- **Techniques:** ref-resolve (6,346 cross-references proved to reach provisions in force); numbering (duplicate designations proved, e.g. two apartados numbered 1); in-force (references must reach provisions in force); calc-properties (IRPF calculator in euro cents with proved properties); deontic-types (Hohfeld-style norm records per subdivision); proved-vs-read (faults split into kernel-proved and recorded)
- **Approach (A+B, L1 for the corpus; L3 for the IRPF calculator and rule models):** Lexifina-style structure and reference layer over 32 Spanish laws (each reference proved to reach an existing provision in force), a fault list (253 faults: 35 proved in the kernel, 218 recorded), Hohfeld-style norm records with verbatim quotes for 3 laws, an executable IRPF calculator in exact euro cents, a model of when IRPF or IVA payment is required, two readings of constitutional reform, and a linter that replays 5 amending acts (24 faults, 22 true by manual review). The README states what a proof shows and does not show.
- **To do:** No X post found yet.
- Source: [Ley Probada – project site](https://leyprobada.mejiasdev.com)
- First seen 2026-12-12, last checked 2026-12-12.

<a id="canada-evengrey-tax"></a>
### canadian-tax-lean: Income Tax Act sections, a drafting-fault audit and Tax Court recreations in Lean with Mathlib

- **Who:** evengrey (GitHub)
- **Jurisdiction / domain:** Canada (federal) – Income Tax Act (767 sections), Income Tax Regulations and Excise Tax Act (GST/HST); residency, employment, capital gains, RRSP, TFSA, pensions, family benefits, GAAR, CRA T1 return lines, five Tax Court of Canada recreations
- **Corpus:** Consolidated federal tax statutes and Tax Court of Canada cases extracted from a local database of Canadian law that is not in the repository. Size: 767 ITA sections coded; 11,232 sections of ITA, ITR and ETA scanned; 124 tax statutes and 8,149 Tax Court cases extracted (README). Official source: not stated in the README (extracted from a local database).
- **Repository:** https://github.com/evengrey/canadian-tax-lean – licence Apache-2.0, created 2026-12-12, last commit 2026-12-21, 15 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: yes (rev v4.36.0). Build: lake build; lake exe canadian-tax; Python scripts need a local database that is not in the repository. Status: Workflow 'Lean Action CI' (lean_action_ci.yml) on push and pull_request uses leanprover/lean-action and lake exe; latest completed run on main 15 Dec 2026 10:44 UTC succeeded (run 49521687586). Verdict: README: zero sorry, zero warnings; 26 .lean files in the tree; the CI run passed.
- **Corpus and faults (as reported):** n/a units; n/a references checked; n/a faults proved in Lean; 63 confirmed genuine; n/a found by reading. Basis: README of 2026-12-17 (commit d6c59f4). v0.2.0 proof-carrying engine. 63 drafting faults re-derived from the official Justice Canada XML (30 unbalanced parentheses, 5 malformed labels, 28 references to repealed provisions), with quotes found word for word; the README marks these records as raw, not yet checked by hand, and says 7 repealed-provision references may stay alive for earlier years. The earlier 63-of-67 line is marked superseded. No Lean-proved fault count or scan size is stated. The README says Lexifina maintainers checked all 63 records against the XML and recorded them, while the records stay marked raw in this repository.
- **Techniques:** ref-resolve (binary-search cross-reference closure over 767 coded sections); in-force (33 active references to [Repealed] provisions listed); conflicts (61 'notwithstanding' sections; collision impossibility theorem); calc-properties (integer-cent currency, rounding and proration proofs; s. 69(1) double taxation)
- **Approach (A+B, L3 (tax computation, T1 line evaluation, GST telescoping); L1 for the section registry):** A typed registry of 767 ITA sections with cross-reference closure, exact integer-cent currency with rounding and proration proofs, executable models of tax computation, registered plans, pensions, family benefits, GST/HST and the GAAR, a CRA T1 line specification, and recreations of five Tax Court cases. A Python audit of 11,232 sections lists drafting defects (unclosed parentheses, references to repealed provisions), recorded in Lean. Proved items include a double-taxation result for discounted sales to a non-arm's-length child (s. 69(1)), a divergence between T1 line 15000 and the statutory order for loss carryforwards, and that no single-valued evaluator satisfies colliding 'notwithstanding' provisions. The README calls the defects real but does not separate parsing artefacts from errors in the law.
- **To do:** Source database is not in the repository, so the audit cannot be rerun from it. Check whether the unclosed-parenthesis defects are artefacts of extraction. Other Canadian entries: canada-federal, canada-federal-lean-law. No X post found yet.
- First seen 2026-12-12, last checked 2026-12-22.

<a id="thailand-phisite"></a>
### thai-law-lean: Thai Civil and Commercial Code and Penal Code as data, with parser agreement, reference faults and pilot rules

- **Who:** Phisit Siprasatthong (GitHub phisite)
- **Jurisdiction / domain:** Thailand – Civil and Commercial Code (1,849 sections) and Penal Code (448 sections); rule pilots for capacity (ss. 15-21), juristic acts (ss. 149-151), prescription (ss. 193/9-193/30) and penalty bounds
- **Corpus:** Official v3 corpora captured from Krisdika web pages on 12 Dec 2026; 2021 CSV snapshots kept only as diff baselines; a non-official mirror used to recover paragraph breaks. Thai is the only authoritative text. Size: Civil and Commercial Code 1,849 sections, Penal Code 448 sections; parser agreement proved for 228 Book I sections; 299 penalty-bound records (README). Official source: yes for the v3 corpora (Krisdika); full comparison with the Gazette PDFs is listed as future work (README).
- **Repository:** https://github.com/phisite/thai-law-lean – licence CC0-1.0, created 2026-12-12, last commit 2026-12-13, 21 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no (README: core only, no Mathlib). Build: build.sh or build.ps1: extract, lint, generate, Python tests, audit, lake build. Status: Workflow 'CI' (ci.yml), push and pull_request, run 12 Dec 2026 11:06 UTC: success; uses leanprover/lean-action and runs scripts/audit.py (CI judge, 12 Dec 2026). Verdict: scripts/audit.py fails on sorry, axiom, native_decide, implemented_by or extern in ThaiLaw/ (script read, not run); README states no count; 13 .lean files in the tree.
- **Corpus and faults (as reported):** 1,849 sections of the Civil and Commercial Code (corpus v3); Penal Code 448 sections; n/a references checked; n/a faults proved in Lean; n/a confirmed genuine; 47 found by reading. Basis: README of 2026-12-13 (commit fc75367). README: mechanical findings proved by decide on the 2021 snapshots (a header number differing from its row id, duplicate ids, header typos, one malformed header); no dangling or cancelled intra-code references among 457 Civil and Commercial Code and 411 Penal Code body references. 47 reading-tier item-sequence candidates, mostly artefacts of flattened paragraphs. Later paragraph-level check on official corpus v3 (both codes): 171 paragraph and 3,267 section references, 0 mechanical findings; 23 reading-tier item anomalies remain.
- **Techniques:** source-fidelity (rules carry exact quotes; Lean parser agrees with extractor for 228 sections); ref-resolve (section references in both codes checked for dangling or cancelled targets); proved-vs-read (mechanical findings kernel-decided; reading-tier candidates kept separate); open-texture (public order and good faith left as input facts); procedure (prescription periods, interruption, suspension and holiday rollover)
- **Approach (A+B, L1 for corpus and reference faults; L3 for the capacity, juristic-act and prescription pilot rules):** Modelled on lexifina/lean-us-law and taiwan-law-lean. Statute text is kept as data, a Lean parser is proved to agree with the Python extractor section by section for Book I, and a linter checks references and headers in both codes, with findings stated as kernel-decided theorems and reading-tier candidates kept apart. A pilot of hand-written rules is anchored to exact quotes: age of majority, who may act on their own, void or voidable acts, and prescription periods with interruption and suspension. Open-textured predicates such as public order and good faith stay inputs. The README says theorems concern the encoding of a frozen snapshot, not the correctness of any reading.
- **To do:** Early (Phase 2 pilot); README figures changed during the day (193 then 228 agreement theorems), so re-read the numbers. Contributor count is 0 in the API (commits not linked to an account). Check later for Penal Code rules. No X post found yet.
- First seen 2026-12-12, last checked 2026-12-13.

<a id="macau-kingsley1116"></a>
### macau-law-lean: Macao Gazette catalogue, Basic Law rules and bilingual reference checks in Lean

- **Who:** Kingsley (GitHub Kingsley1116)
- **Jurisdiction / domain:** China, Macao Special Administrative Region – Basic Law (145 articles, 220 explicit rules); catalogue of laws, decree-laws, administrative regulations, dispatches and notices before and after 1999; models of nomination thresholds, quorum and majorities, terms, residency, deadlines, minimum wage and instalments
- **Corpus:** Chinese and Portuguese texts from the Legal Affairs Bureau gazette catalogue and Basic Law pages, with a snapshot round-trip proved in Lean; full local text is rebuilt by scripts, not stored in the repository. Size: Basic Law 145 articles and 220 explicit rules; catalogue size is not stated in the README. Official source: yes (Legal Affairs Bureau gazette); the project is independent and not certified by the government (README).
- **Repository:** https://github.com/Kingsley1116/macau-law-lean – licence none (no LICENSE file), created 2026-12-12, last commit 2026-12-12, 80 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no (lakefile has no Mathlib dependency). Build: scripts/bootstrap-lean.sh, then scripts/check.sh (lake build, leanchecker replay, Python and Node tests). Status: Workflow 'Check Macau Law' (check.yml), push and pull_request; scripts/check.sh runs lake build MacauLaw and leanchecker; latest run on main 12 Dec 2026 21:03 UTC: success (CI judge, 13 Dec 2026). Verdict: check.sh fails on sorry, admit, axiom or native_decide in MacauLaw/*.lean (script read, not run); README states no count; 18 .lean files in the tree.
- **Techniques:** source-fidelity (stored bytes proved to round-trip; length and SHA-256 compared); ref-resolve (explicit article and Basic Law links looked up by Lean); multilingual (Chinese and Portuguese reference targets compared by Python); procedure (quorum, majorities, nomination thresholds and terms modelled)
- **Approach (A+B, L1 for catalogue and references; L3 for the voting, nomination and deadline models):** Independent implementation, after the method of Hong Kong Law in Lean, of a processor for Macao's Chinese and Portuguese gazette texts. Lean proves that stored bytes round-trip, checks the index and parent-child structure and looks up each explicit article reference and Basic Law link, while Python compares references across the two languages and lists candidates. Typed models cover nomination thresholds (50 of 300 against 66 of 400), quorum and majority arithmetic and instalment sums. The README says counts have different units, that a hint is not a legal error, and that each record's current validity must be checked separately.
- **To do:** CI failing at the offline step; no LICENSE file; the catalogue and local text are not in the repository. Macao is already on the map as macau (Witmanyin/lean-macau-law): compare corpora. README names reowszer/hong-kong-law-lean as its method source. No X post found yet.
- First seen 2026-12-12, last checked 2026-12-13.

<a id="ecuador-constitution-ec-kaijin7"></a>
### CONSTITUTION.EC: formal verification of the Constitution of Ecuador with Lean 4 and Python

- **Who:** kaijin7 (GitHub)
- **Jurisdiction / domain:** Ecuador – Constitution of 2008 and its amendments: history of reforms 2014 to 2018, electoral seat allocation, identity of subdivisions across editions, deadlines, references and procedures
- **Corpus:** Primary PDFs and editions of the Constitution and its reforms, with hashes and locators; the source PDFs are not in the repository. Size: 289 audited theorems, 126 automated tests, 45 PDF sources hashed by SHA-256 (local), 304 subdivision paths reviewed, 67 historical operations, 17 detector families (README); 47 .lean files. Official source: yes for the sources used, but not distributed (README).
- **Repository:** https://github.com/kaijin7/constitution-ec – licence None, created 2026-12-10, last commit 2026-12-11, 31 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no (README: not required). Build: lake build; Python unit tests; scripts/verify.py; mutation benchmark check. Status: Workflow 'Verificación' (check.yml), push and pull_request, leanprover/lean-action with build: true; run of 2026-12-11: success (CI judge, 12 Dec 2026). Verdict: CI green; the README says controls needing the source PDFs are skipped in a copy without them.
- **Techniques:** ref-resolve (detector family for missing or time-incompatible references); versions (history ledger of provisions and 67 documented historical operations); source-fidelity (45 source PDFs verified by SHA-256 manifests); procedure (2014-2018 amendment procedure and block-voting threshold checked); proved-vs-read (results separate evidence, extraction, interpretation, proof, legal review)
- **Approach (A+B, L1 for provenance, versions and references; L2 to L3 for deadlines, seat conservation and amendment procedure models):** An audit engine of 17 detector families (missing or time-incompatible references, dates and deadlines, structure, textual anomalies, deontic and competence conflicts, hierarchy, procedures, case law, effect of reforms), run over a version-aware model of the text. Three bounded studies: the 2014-2018 amendment history (17 proposals, 15 amendments, threshold against block voting), conservation of seats under independent rounding, and identity of subdivisions across editions. A synthetic benchmark of 54 cases matches its labels, which the README says is not an estimate of precision or recall. Every result separates documentary evidence, extraction, interpretation, mathematical hypothesis, proof and legal review. The README states 0 certified constitutional errors and no completed independent legal review.
- **To do:** No licence file: the README says no general licence has been adopted. Check for licence and for first certified findings. Separate from ecuador-montecristi (different author and approach).
- First seen 2026-12-12, last checked 2026-12-12.

<a id="germany-leanrecht-graeber"></a>
### leanrecht.de: date-based verification of German federal law in Rust and Lean 4 (reference faults, bill CI, deadlines, benefit withdrawal rates)

- **Who:** FelixGraeber (GitHub)
- **Jurisdiction / domain:** Germany – Federal law in the Gesetze im Internet (GII) corpus: cross-reference and sanction-chain checks; draft bills of the 21st Bundestag checked against all federal law; deadline calculation (§§ 187–193 BGB, § 108 AO, § 222 ZPO, § 31 VwVfG) in all 16 Länder; 2026 transfer withdrawal rates (income tax, solidarity surcharge, social insurance, basic income support, housing benefit, child supplement, child benefit)
- **Corpus:** GII XML of federal law fetched by a Rust importer with a SHA-256 manifest; the corpus itself is not in the repository; draft bills from the DIP API; BR-Drs. 692/26 wording pinned by URL and SHA-256. Size: 6,153 federal laws (README); 54 Lean modules, 515 theorems from the sources plus 303 generated certificate theorems (README). Official source: partly (GII text; confirmed findings are checked by hand against GII and the promulgated version, README).
- **Repository:** https://github.com/FelixGraeber/leanrecht – licence none stated (no LICENSE file), created 2026-12-09, last commit 2026-12-14, 67 commits, 1 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no (lake manifest lists no packages). Build: cd lean && lake build && ./scripts/audit.sh; Rust workspace built with cargo; the GII corpus (about 290 MB) is fetched separately and full-corpus tests run only locally. Status: Workflow 'ci-pages' (ci-pages.yml), job 'Lean (lake build, audit)' runs lake build and audit.sh on push to main and pull_request, run 48343629541 of 2026-12-09: success (CI judge, 12 Dec 2026); the separate scheduled 'dip-watch' workflow failed on its last three runs and does not build Lean. Verdict: README: no sorry, no native_decide, no own axioms; audit.sh checks axioms for every theorem; 98 .lean files in the tree.
- **Corpus and faults (as reported):** 6,153 federal laws; n/a references checked; n/a faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-09. Sanction-chain scan: 116 findings after the second audit round (128 before). Independently checked audit register: 31 cases. One bill finding is confirmed by hand (BT-Drs. 21/8866 Art. 6). The README says the remaining findings are unchecked and that some are formally correct but practically moot.
- **Techniques:** ref-resolve (Lean certificate per finding re-proves the Rust verdict with decide); versions (amending articles applied atomically per effective date to the corpus); three-valued (four-valued status; no 'missing' without proof the document is complete); calc-properties (95 deadline edge cases, 43 transfer-withdrawal traps proved in Lean); source-fidelity (SHA-256 manifest of fetched GII files; bill text pinned by SHA-256)
- **Approach (A+B, L1 for the reference checks and certificates; L3 for the deadline and transfer-withdrawal models):** A Rust engine finds faulty references in current federal law and in draft bills (amending articles applied by effective date, forward and backward), and emits one small Lean certificate per finding; a four-valued status (target exists, repealed, missing in a complete document, data open) means a target is never called missing without proof the document is complete. Lean modules also prove deadline rules (95 edge cases, differences between Länder) and 43 transfer-withdrawal traps. Only 31 cases are in the independently checked audit register; the other findings are marked unchecked on the site. The README states that sentence-level references are not verified.
- **To do:** No X post found yet. Watch the failing scheduled dip-watch workflow, and the missing licence file and the site's imprint and privacy notice, which the README says are still absent. New Munich city-law scan (28 findings, register of 14 Dec 2026) outside the federal counts; decide whether to note it.
- Source: [leanrecht.de – project site (Befund-Explorer, live bill CI, deadline calculator)](https://leanrecht.de)
- First seen 2026-12-12, last checked 2026-12-14.

<a id="usa-constitution-hamley241"></a>
### We the Provers: the United States Constitution in Lean 4, with text collation, amendment language and historical replay

- **Who:** hamley241 (GitHub)
- **Jurisdiction / domain:** United States – US Constitution and its amendments: dated operative text, rules per paragraph, models of veto timing, Electors, Article V, 22nd and 27th Amendments
- **Corpus:** 53 provisions; 142 paragraphs read into 473 rules; text voted across 10 copies; 60 elections, 27 ratifications, 47 presidencies as replay data. Size: 130 Lean files (508 KB); 268 theorems and 110 examples (README); 657 files in all. Official source: yes (National Archives, GPO House Manual, Library of Congress copies compared).
- **Repository:** https://github.com/hamley241/we-the-provers – licence Apache-2.0, created 2026-12-14, last commit 2026-12-15, 12 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: bash tools/reproduce.sh (about two minutes, per README). Status: Workflow 'check' on push runs tools/reproduce.sh, which runs tools/verify.sh with lake build --wfail; success on main, run of 2026-12-14. Verdict: CI green; not built here; history is a single v1.0.0 snapshot.
- **Techniques:** source-fidelity (every rule quotes exact words; 10 copies collated, outliers justified); versions (each provision's operative text on any day, via dated supersession edits); procedure (ten-day veto clock, Electors, Article V and amendment-timing models); differential (Lean model agrees with Python mirror on 99,400 inputs); open-texture (contested readings made inputs or named as disclosed deviations)
- **Approach (A+B, L3):** Constitution held as dated text with a supersession map, rules read from each paragraph, and small Lean models (veto clock, Electors, Article V, 22nd Amendment) with theorems. A bill language, mutation tests and a replay of 18 historical events check them; contested readings are named.
- **To do:** No human legal expert has reviewed the readings yet (README). Development history unpublished; one commit.
- First seen 2026-12-14, last checked 2026-12-14.

<a id="ontario-rta-simistern"></a>
### Ontario Residential Tenancies Act 2006, its 8 regulations and the LTB Rules in Lean (Stern)

- **Who:** simistern (GitHub)
- **Jurisdiction / domain:** Ontario, Canada – Residential tenancy law: notices, rent increases, exemptions, entry, Landlord and Tenant Board procedure
- **Corpus:** RTA 2006 (S.O. 2006, c. 17), 8 regulations, LTB Rules of Procedure; companion LTB guidelines, practice directions and forms (not in Lean). Size: 725 sections, 3,138 subdivisions, 96 defined terms; 27 typed rules. Official source: yes (Ontario e-Laws, currency date 27 Nov 2026; Tribunals Ontario).
- **Repository:** https://github.com/simistern/lean-ontario-rta – licence MIT, created 2026-12-14, last commit 2026-12-19, 9 commits, 3 stars
- **Replication:** Lean leanprover/lean4:v4.23.0; Mathlib: no (core only). Build: lake build; Python tools regenerate Gen/ from the parsed corpus. Status: Workflow 'Lean 4 Verification' (lean.yml) on push and pull_request runs lake build; latest run on main 14 Dec 2026 18:00 UTC succeeded (run 49354835732) (CI judge, 14 Dec 2026). Verdict: small (18 .lean files); generated structural modules plus a hand-written typed rule layer.
- **Corpus and faults (as reported):** 725 sections; 1,329 references checked; n/a faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-14 (results/summary.json). The README lists the kernel-proved findings by kind without a total: no Act-reference faults, no duplicate numbers, one reference to an omitted section, and 24 unresolved internal references that it says are mostly compound regulation citations.
- **Techniques:** ref-resolve (Gen/ modules: 1,329 references checked by decide); in-force (Sections typed live, repealed or not yet in force; one omitted target found); numbering (Duplicate section numbers checked per Part (none found)); source-fidelity (27 rule records with quotations checked against e-Laws HTML); conflicts (Rules/Catalog.lean: override edges with proved resolution and unique ids)
- **Approach (A+B, L3):** Follows the Lexifina and Richardson template for one statute family: generated Lean modules hold sections and references, and `decide` proofs check 1,329 references (internal, regulation-to-Act and external). On top sits a hand-written layer of 27 typed rules with override edges and quotations checked against e-Laws, and executable validators for notices (N4 to N13), rent increases, exemptions and entry, with 12 theorems, mostly on specific scenarios. A local web page answers questions from a prebuilt bundle and can query LTB orders.
- Post: [@SimiStern, 2026-12-21](https://x.com/SimiStern/status/2135066260140654708) – Launch thread: Residential Tenancies Act (725 sections, 10 instruments) with 1,329 cross-references kernel-checked; the author reports 24 unresolved internal references and a regulation citing a repealed section, and a plain-English query site (ontario-rta.codes) with 27 typed rules and 12 proved theorems. A reply argues that a proof cannot show an interpretation is legally authoritative.
- First seen 2026-12-14, last checked 2026-12-22.

<a id="australia-45ck"></a>
### Lean Australian Law: Commonwealth and NSW sources, commencement and amendment rules as checked programs (45ck)

- **Who:** 45ck (GitHub)
- **Jurisdiction / domain:** Australia (Commonwealth and New South Wales) – Legislation: editions, commencement of provisions, amendment replays, reference replay, a sample of constitutional inconsistency issues
- **Corpus:** Historical source texts and current Act editions (Commonwealth and NSW), with hashes and readback receipts. Size: 34,359 historical texts; 448 current editions; 175 commencement profiles; 204,407 reference replay checks (README). Official source: yes (captured official editions, hashed).
- **Repository:** https://github.com/45ck/lean-australian-law – licence none, created 2026-12-13, last commit 2026-12-15, 10 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.35.0; Mathlib: no (core only). Build: lake build LexAustralis.ProvisionsData; Python modules for queries and checks. Status: no CI runs (inspect_repo, 14 Dec 2026). Verdict: 67 .lean files; full-text Lean volumes stay in local caches, the repo keeps generators, hashes and receipts.
- **Techniques:** source-fidelity (Hashes and byte readback receipts for captured editions); versions (Commencement profiles and selected amendment replays by date); differential (103,031 Lean–Python provision comparisons); three-valued (Missing inputs withhold a date instead of answering)
- **Approach (A+B, L3):** Keeps source texts with hashes and readback, then models selected rules as programs: conditional original commencement dates with exceptions and missing inputs, selected amendment replays with savings conditions, and reference replay over Commonwealth law. Lean and Python outputs are compared (103,031 outputs, 17 audited proofs). Eight constitutional inconsistency issues are encoded with explicit premises as a research sample. The README separates its measurements, says they must not be added up, and records zero independent professional reviews.
- Source: [docs/coverage.md: coverage and open gaps](https://github.com/45ck/lean-australian-law/blob/main/docs/coverage.md)
- First seen 2026-12-14, last checked 2026-12-14.

<a id="uruguay-lexigrafo-ventura"></a>
### Uruguay: all laws since 1826 as Lean 4 tables (Lexigrafo formal audit)

- **Who:** Oscar N. Ventura (Lexigrafo)
- **Jurisdiction / domain:** Uruguay – National statutes (laws and decree-laws) 1826–2026: cross-references, dates, numbering, amounts and units, conflicts between laws
- **Corpus:** Texts published by IMPO (official gazette service); main model 1985–2026 on IMPO texts, full-period model on the site's own database; transcription errors checked against Diario Oficial page images. Size: 11,045 norms, 87,523 articles (1826–2026); 5,299 norms, 62,861 articles (1985–2026). Official source: yes (IMPO / Diario Oficial).
- **Repository:** none found
- **Replication:** Lean not stated; Mathlib: not stated. Build: no public repository; results published on the project site only. Status: not observable. Verdict: site only; theorems, negative controls and axiom counts reported but code not published.
- **Corpus and faults (as reported):** 11,045 norms (1826–2026); 15,619 references checked; 1,173 faults proved in Lean; n/a confirmed genuine; 13 found by reading. Basis: project site, state of 2026-12-15. 1,518 findings for 1826–2026: 1,173 proved by the kernel, 332 detected mechanically without formalisation, 13 by reading; 15,619 is the count of live references proved, not of all references examined. The 1985–2026 model on IMPO texts gives 669 findings (515 proved, 150 mechanical, 4 read). The site says most findings are small.
- **Techniques:** ref-resolve (each live reference a kernel theorem; broken references proved as faults); in-force (references dated by the wording in force of the citing article); numbering (skipped and repeated designations reported (mechanical)); source-fidelity (IMPO text checked against Diario Oficial images; 15 transcription errors listed); conflicts (incompatible article pairs resolved by hierarchy, later and special law); proved-vs-read (findings split into kernel-proved, mechanical and reading)
- **Approach (A+B, L2):** Each law in force is loaded as Lean tables; each live reference is a theorem checked by the kernel and each fault a theorem stating it exists. A second layer cross-checks money amounts against indexation units over time; a third resolves conflicting pairs of articles by hierarchy, later and special law. The site separates kernel-proved, mechanically detected and read findings, and reports 14 false control claims rejected by the kernel.
- **To do:** No public repository found by GitHub search (16 Dec); check whether code is published.
- Source: [Audit page with figures by layer and type of finding (state 15 Dec 2026)](https://lexigrafo.com/proyectos/leyes/auditoria/)
- Post: [@ONVentura, 2026-12-16](https://x.com/ONVentura/status/2133137216280899619) – Announcement (Spanish): 11,045 laws converted to Lean tables, each law a theorem; about 1,220 findings, mostly small; text and graph views of the audit.
- Post: [@ONVentura, 2026-12-16](https://x.com/ONVentura/status/2133152242840547478) – Points to the audit and project pages as a Lean project covering 11,045 Uruguayan laws.
- Post: [@ONVentura, 2026-12-16](https://x.com/ONVentura/status/2133168131350651298) – Author says his current interest is causal chains between laws and invites collaborators.
- Post: [@ONVentura, 2026-12-20](https://x.com/ONVentura/status/2134448107949564213) – Site update (Spanish article): the Lean audit now also runs on bills still before the chambers; adds state-structure and budget views and a constitutional reform draft. Still no public code.
- First seen 2026-12-16, last checked 2026-12-20.

<a id="belgium-guustgoossens"></a>
### Belgian law and accounting in Lean 4 (belgian-law-formal): bilingual references, tax cliffs, double entry

- **Who:** guustgoossens (GitHub)
- **Jurisdiction / domain:** Belgium – Federal codes (company law WVV, income tax WIB 92, VAT WBTW), Flemish decrees, EU and accounting rules; Dutch and French texts
- **Corpus:** Pacium lawdb corpus plus co-authentic Dutch and French federal codes (Justel, Fisconet+) and Vlaamse Codex decrees. Size: 202 instruments; 11,916 articles (6,383 NL+FR pairs); 80 .lean files. Official source: partly (Justel, Fisconet+, Vlaamse Codex; also a commercial database).
- **Repository:** https://github.com/guustgoossens/belgian-law-formal – licence MIT, created 2026-12-16, last commit 2026-12-16, 1 commits, 0 stars
- **Replication:** Lean Lean 4.36.0 (lean/lean-toolchain); Mathlib: no. Build: lake build in lean/; README reports 162 of 162 jobs. Status: only a Pages deploy workflow for the dashboard; no Lean CI; not built. Verdict: single commit; findings not yet reviewed by a Belgian lawyer (README).
- **Corpus and faults (as reported):** 202 instruments; 8,078 references checked; 53 faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-16. 53 statutory defects after an automated adversarial refutation pass (13 high, 32 medium, 8 low), plus 35 database copy findings kept apart; about 260 candidates refuted. The README says no Belgian lawyer has reviewed the findings yet.
- **Techniques:** ref-resolve (8,078 references checked to paragraph level in generated modules); multilingual (Dutch and French article pairs compared; bilingual mismatches listed); calc-properties (tax cliffs at statutory thresholds proved in Lean); proved-vs-read (database copy faults separated from enacted defects; refuted candidates logged); llm-extraction (AI adversarial refutation pass over candidate findings)
- **Approach (A+B, L3):** Generated reference lists are checked down to paragraph level, and Dutch and French versions are compared; findings went through an automated adversarial refutation pass, with database copy faults kept apart from defects in enacted law. Hand-written tax models (corporate, personal, VAT, regional duties) prove threshold cliffs, and a double-entry module covers accounting.
- **To do:** Single commit; check for Lean CI and lawyer review.
- First seen 2026-12-16, last checked 2026-12-16.

<a id="hong-kong-salvaluslaw-education"></a>
### Lean4HK_Law: Hong Kong education and privacy legislation, bilingual checks and executable rules

- **Who:** salvaluslaw (GitHub)
- **Jurisdiction / domain:** China, Hong Kong Special Administrative Region – Education ordinances (Cap. 279 and 279A–279F, Cap. 1, Cap. 221 fine levels) and the Personal Data (Privacy) Ordinance (Cap. 486): English/Chinese alignment, references, numeric rules
- **Corpus:** Hong Kong e-Legislation open-data XML (English and Traditional Chinese), verified against official hashes and file sizes. Size: 10 chapters (phase 1); 7 .lean files; 88 theorems. Official source: yes (Department of Justice open data).
- **Repository:** https://github.com/salvaluslaw/lean4hk-law – licence MIT, created 2026-12-16, last commit 2026-12-21, 16 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build (14 jobs per README); scripts regenerate Lean files from XML. Status: CI green: lean.yml on push (path filter) and pull_request, leanprover/lean-action plus regeneration diff and axiom audit; latest main run 21 Dec 2026 success (run 50737507211) (judged by hand). Verdict: small, reproducible pipeline; generated files must match committed ones in CI.
- **Corpus and faults (as reported):** 10 chapters (phase 1); n/a references checked; n/a faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-21 (commit 7fc0048). 282 review candidates (279 numeric, 3 reference-set) and 102 more dismissed by automatic classification; no confirmed legal defect. The 51 current candidates for Cap. 486 were reviewed one by one and are differences of translation style with no numeric difference. The project says the candidates were not reviewed by a lawyer and are not counts of legal defects. In an earlier hand sample 4 of 12 numeric items were genuine text differences.
- **Techniques:** multilingual (English and Chinese texts aligned; numeric and paragraph differences flagged); source-fidelity (corpus XML checked against official SHA-256 and file size); in-force (date and repeal status of citation targets checked by decide); calc-properties (fine levels, deadlines and quorums encoded as executable rules); proved-vs-read (detectors give review candidates; sample re-read by hand)
- **Approach (A+B, L3):** Generated Lean data from the official XML with theorems over dates, status and English/Chinese alignment; hand-written rules for fine levels, deadlines and quorums in education law. Full section detail and the citation graph cover Cap. 279, 279A and 486, while the other chapters have section-count and status checks only. Detectors report review candidates, not verdicts: 282, with 102 more dismissed automatically. Design borrowed from earlier Polish, Korean, Mexican and Macau projects.
- Source: [Correction by the author (issue #15)](https://github.com/lszoszk/lean-law-map/issues/15)
- First seen 2026-12-16, last checked 2026-12-28.

<a id="brazil-lean-br-law-leolca"></a>
### lean-br-law: Brazilian federal law linted in Python, with selected rules proved in Lean

- **Who:** Antonio Evangelista de Freitas, João Pedro Hallack Sansão, Leonardo Carneiro Araujo, Michel Carlo Rodrigues Leles (GitHub leolca)
- **Jurisdiction / domain:** Brazil – Federal Constitution of 1988 and ADCT, Civil Code 2002, Penal Code 1940, Labour Consolidation 1943, National Tax Code 1966, pension reform EC 103/2019, tax reform LC 214/2025, Law 8,213/1991
- **Corpus:** Planalto HTML snapshots collected on 9 and 16 December 2026, parsed into canonical ASTs following LC 95/1998; findings and a 100-item recall sample in data/. Size: 11 .lean files (0.5 MB); counts not stated in the README. Official source: yes (Planalto).
- **Repository:** https://github.com/leolca/lean-br-law – licence none, created 2026-12-16, last commit 2026-12-19, 20 commits, 0 stars
- **Replication:** Lean Lean 4.36.0 (per README; no lean-toolchain at repo root); Mathlib: no. Build: cd lean && lake build; Python parser and linter in src/. Status: a lean-action workflow sits under lean/.github, which GitHub does not run; no CI runs. Verdict: not built.
- **Techniques:** numbering (Python linter checks numbering per LC 95/1998); calc-properties (pension and penalty rules as functions with decide theorems); procedure (Cf88.ProcessoLegislativo module models the legislative procedure)
- **Approach (A+B, L3):** Two layers. A Python parser and deterministic linter check numbering, references (plural, ranges, relative) and obsolescence; this is where the corpus-wide findings come from, not Lean. A small Lean project models selected rules (legislative procedure, competences, ADCT transitions, penalty periods, pension transition rules of EC 103/2019, LC 214/2025) as functions over Nat with theorems closed by decide, e.g. that the EC 103 benefit coefficient at minimum contribution time is 90 percent. A technical report and a law-journal paper are in the repo.
- **To do:** No licence file. README gives no counts of findings; check the paper for figures and whether a recall estimate is stated.
- First seen 2026-12-17, last checked 2026-12-17.

<a id="singapore-pinchen"></a>
### singapore-law-lean: Singapore's Constitution and 551 other laws, with proofs of what follows if they are read word for word

- **Who:** Pin Chen Chong (pinchen147, GitHub; @pinchenchong)
- **Jurisdiction / domain:** Singapore – Constitution and 551 Acts (among them the Penal Code, Income Tax Act, Companies Act, CPF Act and Employment Act)
- **Corpus:** 2020 Revised Edition as at 31 December 2021, from the eGazette; Acts passed 2022-2026 checked only for changes to each finding. Regulations and case law are not covered, and the README says at least 23 Acts are missing. Size: 552 laws; 1,106 .lean files for structure and 372 for cases. Official source: yes (eGazette; not an official product).
- **Repository:** https://github.com/pinchen147/singapore-law-lean – licence MIT (code, proofs, notes); statute text is Government of Singapore copyright, created 2026-12-23, last commit 2026-12-24, 26 commits, 2 stars
- **Replication:** Lean leanprover/lean4:v4.37.1; Mathlib: no. Build: ./check.sh cases/*.lean and scripts/check_acts.sh (about two minutes, per the script); no lakefile. Status: Judged by hand: lean.yml 'Lean build' on push to main and pull_request compiles every law and every finding with the pinned Lean and replays the proofs through the kernel; main run of 24 Dec 2026 success. Verdict: not built; scripts reject sorry, native_decide and extra axioms and compile with warnings as errors.
- **Corpus and faults (as reported):** 552 laws; 117,945 references checked; 29 faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-23. 29 broken references in 12 laws, proved absent from the 2021 text. After a reply on X the author said two of the targets, Articles 5A and 5B of the Constitution, were enacted but never brought into force. The 344 odd results (314 with a Lean proof) are not counted as faults: the README says many are deliberate.
- **Techniques:** ref-resolve (each reference proved to have a target; 29 listed ones proved absent); conflicts (export and re-export definitions proved to admit no consistent answer); proved-vs-read (314 of 344 findings have a proof; rejected candidates kept with reasons); source-fidelity (law text hash-pinned; script rebuilds the Lean files from it)
- **Approach (A+B, L3):** Two layers. For every law, provisions and cross-references are data, and Lean proves that each reference has a target except the listed ones, which are proved absent. For selected findings, a short hand-sized model states the rule as propositions with its assumptions listed, and proves the odd result, sometimes with a repaired wording that removes it. The README says a result is not a mistake, that many are deliberate, that courts read for purpose (Interpretation Act s. 9A), and that no lawyer has reviewed the work.
- **To do:** Check whether the missing Acts or a lawyer's review appear, and whether the count of 29 changes after the Article 5A/5B correction.
- Source: [Project site (English, Chinese, Malay, Tamil)](https://singapore-law-lean.pinchen.me)
- Post: [@pinchenchong, 2026-12-23](https://x.com/pinchenchong/status/2135647134766825695) – Launch thread: 552 laws, 29 broken references in 12 of them (21 to repealed or deleted provisions, 8 to absent ones), 344 odd results kept after a second reading, 314 with a Lean theorem; lists inverted penalties, sudden cut-offs, contradictions, gaps and circular definitions.
- Post: [@fleetingbits, 2026-12-23](https://x.com/fleetingbits/status/2135650003364520112) – Critique: the legal interpretation ends up hard-coded in such exercises. The author agrees that Lean cannot say whether the law was read correctly, only what follows once a rule is written down.
- Post: [@chiajy2000, 2026-12-23](https://x.com/chiajy2000/status/2135712104451891427) – Disputes the reported contradiction in the Constitution. The author concedes the word was wrong: Articles 5A and 5B were passed in 2016 but never brought into force.
- Post: [@storjays, 2026-12-24](https://x.com/storjays/status/2136113567611207873) – Someone who tried the same corpus says the hard part is deciding what may be hard-coded, since some ambiguity in statutes is deliberate.
- First seen 2026-12-23, last checked 2026-12-25.

<a id="uruguay-uylaw-cambre"></a>
### UyLaw (lean-uruguayan-law): citations of 4,807 Uruguayan norms and four slices of the Constitution as rules

- **Who:** Pablo Cambre (GitHub pcambre)
- **Jurisdiction / domain:** Uruguay – Constitution, codes, laws, decree-laws and 3,210 decrees; constitutional majorities, eligibility for office, veto and amendment routes
- **Corpus:** Texts and link notes from the open data of IMPO, the official publication service, downloaded 10–17 December 2026 and kept in the repository. Size: 4,807 of 5,180 catalogued norms; 98,938 structural elements; 24,145 generated theorems, 34 on constitutional rules and 26 on subdivisions. Official source: yes (IMPO open data; the README says the project itself is not an official publication).
- **Repository:** https://github.com/pcambre/lean-uruguayan-law – licence MIT (LICENSE file; IMPO texts under the Uruguayan open data licence), created 2026-12-24, last commit 2026-12-25, 2 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build (15 minutes or more, several GB of memory, per the README); all source downloads are in the repository. Status: Workflow 'Lean' (lean.yml), on push and pull_request, regenerates the data, runs lake build on every module and audits axioms; latest run on main 24 Dec 2026 13:39 UTC: success. Verdict: CI green; no sorry or native_decide by its own source scan; one commit, so no history to judge.
- **Corpus and faults (as reported):** 4,807 norms; 41,437 references checked; 156 faults proved in Lean; 10 confirmed genuine; n/a found by reading. Basis: README of 2026-12-24 (commit 22c8989). Figures are for citations found in the text. Of the 156 failing ones, 10 cite something absent from the text IMPO publishes (still to be compared with the official gazette), 58 come from the way IMPO publishes, 28 are ambiguous and 60 are errors of the parser. Another 178 text citations point at repealed articles. Separately, of 44,032 links marked by IMPO, 71 fail, all in amendment notes, and 69 point at repealed articles. One AI model judged all samples; no lawyer reviewed them.
- **Techniques:** ref-resolve (exact list of failing citations proved for each norm); in-force (citations to repealed articles listed, earlier ones set apart); source-fidelity (IMPO downloads in the repository, constitutional articles pinned by hash); procedure (veto, special majorities and four constitutional amendment routes); proved-vs-read (kernel, publisher data and sampled accuracy reported separately)
- **Approach (A+B, L3):** Two sets of citations are kept apart: the links IMPO already marks in its notes, and the citations a parser finds in the wording of each article. For each norm Lean proves that the list of failing citations is exact. The parser is measured on two samples (97.6% of 600 citations read correctly; 86.2% of the citations in 300 articles found), judged by one AI model without a lawyer. All 156 failing text citations were then sorted by cause: 10 point at something missing from the published text, 58 come from how IMPO numbers or publishes, 28 are valid but ambiguous and 60 are reading errors of the parser. A small hand-written layer models special majorities, eligibility (with the rule on re-election of a president), the veto and the four amendment routes; CI fails if one of its 22 source articles changes.
- **To do:** Second Uruguayan project next to uruguay-lexigrafo-ventura (no public code there); check whether the 10 confirmed faults are compared with the official gazette.
- Source: [Data source: IMPO open data](https://www.impo.com.uy/datos-abiertos/)
- Source: [LeyAbierta: search and citation check](https://leyabierta.uy)
- Post: [@pcambreuy, 2026-12-25](https://x.com/pcambreuy/status/2136536862218916135) – The author presents the project and the site LeyAbierta (search, citation check), crediting the Dutch and Canadian projects as inspiration.
- First seen 2026-12-25, last checked 2026-12-26.

<a id="indonesia-kuhp-pasalid"></a>
### indonesia-law-lean: Indonesia's new Criminal Code (KUHP) in Lean 4, with 45 findings

- **Who:** Pasal.id (GitHub organisation Aturio)
- **Jurisdiction / domain:** Indonesia – Criminal Code (Law 1/2023 as amended by Law 1/2026): cross-references, fines, limitation, parole and sentencing thresholds, overlaps with the Electronic Information and Transactions Law, three Constitutional Court rulings
- **Corpus:** The Criminal Code of 2023, the amending law of 2026 applied to it as structural operations, and the effect of three Constitutional Court rulings. Size: 623 articles after the 2026 amendment; 669 internal references; 44 theorems. Official source: yes (signed texts shown on Pasal.id).
- **Repository:** https://github.com/Aturio/indonesia-law-lean – licence MIT, created 2026-12-24, last commit 2026-12-25, 4 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build, then lake env leanchecker IndonesiaLaw. Status: Workflow 'Lean 4.36.0 Build' (verify.yml), on push to main and pull_request, runs lake build, an axiom check over 44 theorems and leanchecker; latest run on main 25 Dec 2026 09:35 UTC: success. Verdict: CI green; standard axioms only; the Python check of 730 fine-conversion rows is outside the repository.
- **Corpus and faults (as reported):** 623 articles (Criminal Code as amended in 2026); 669 references checked; n/a faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-25 (commit 41c66ce). 45 findings: 36 include a calculation or rule checked in Lean, 9 were checked in the official text only. The project calls them findings, not faults, and many are sharp thresholds or overlaps, so no number of faults is given here. No review by a lawyer is stated.
- **Techniques:** ref-resolve (every internal reference of the Code checked in both versions); versions (2026 amendment applied as operations; court rulings laid over the result); calc-properties (parole and theft thresholds, partly proved over a whole range); conflicts (overlapping offences and penalties compared across articles and laws); proved-vs-read (36 findings with a Lean part, 9 read in the text)
- **Approach (A+B, L3):** The reference layer proves that the 2023 text had three dangling references, all in Article 622(18), that the 2026 amendment repairs them, and that the same amendment leaves one reference to an annex without a target. The rule layer writes selected thresholds as small functions and compares neighbouring cases: a sentence of 405 days meets the time requirement for parole at day 270 while one of 404 days never does, and theft of one rupiah above 500,000 moves from a fine to years in prison. Some theorems cover a whole range, others are checked examples. The README keeps apart 36 findings with a part checked in Lean and 9 read in the text only, and says that the proof does not show what the legislator intended.
- **To do:** Second Indonesian project next to indonesia (thoriqakbar0). Check whether lawyers answer the 45 findings and whether other codes follow.
- Source: [Article on the study, with each finding beside the signed pages](https://pasal.id/en/riset/verifikasi-formal-kuhp)
- Source: [Index of the 45 findings](https://github.com/Aturio/indonesia-law-lean/blob/main/FINDINGS.md)
- First seen 2026-12-25, last checked 2026-12-26.

<a id="ghana-constitution-dotaziz"></a>
### Ghana's 1992 Constitution: checked text, references, amendment rules and a linter for bills

- **Who:** Abdul Aziz Ali (GitHub dotaziz)
- **Jurisdiction / domain:** Ghana – Constitution of 1992 as amended by Act 527 of 1996; bills that would amend it
- **Corpus:** The text from the Constitute Project, corrected against other copies in 247 places, as data and as Lean values. Around it: ten amendment bills or planned bills, 250 proposals of the 2025 review, and saved copies of ordinary laws.. Size: 349 provisions, 1,857 text units; 40 .lean files (1.5 MB). Official source: no (no copy proven to be the Gazette print was found; the README says the text is unofficial).
- **Repository:** https://github.com/dotaziz/lean-ghana-constitution – licence MIT (code); text of the Constitution under CC BY-NC 3.0 (Constitute Project), created 2026-12-28, last commit 2026-12-28, 4 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build; python -m unittest discover -s tests. Status: Workflow 'Verify' (verify.yml) on push to main and pull_request runs lake build; latest run on main 28 Dec 2026 succeeded (run 52309565794). Verdict: CI green; no sorry, axiom or native_decide according to the README; sources pinned by SHA-256.
- **Corpus and faults (as reported):** 349 provisions; 1,229 references checked; n/a faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-28. All targets but the three of one reference exist: Article 218(d) speaks of a clause that the article does not have. 27 consistency findings (8 of substance, 19 notes), of which 10 have their central claim proved in Lean; the README does not call them faults, and 18 end in a question for a Ghanaian lawyer. No lawyer has reviewed them.
- **Techniques:** ref-resolve (1,229 targets; quoted words of each reference proved to stand in the text); procedure (amendment routes, thresholds and months in 124 theorems); open-texture (open questions on amendment are parameters of the model); versions (bills encoded as operations and checked by a linter); proved-vs-read (four evidence tiers; refuted reports kept with reasons)
- **Approach (A+B, L3):** A reference layer (428 printed references with 1,229 targets) joined to a model of the amendment procedure: which articles need the referendum route, vote thresholds, months, and open readings as parameters. A linter reads a bill written as operations and reports what cannot be carried out as printed. The README states what a proof does not show, grades evidence in four tiers and keeps eight refuted reports so that nobody repeats them.
- **To do:** Check for the Gazette text, for a review by a Ghanaian lawyer, and whether the linter is used on a live bill.
- Source: [Website with the results (separate repository)](https://github.com/dotaziz/open-constitution-ghana)
- First seen 2026-12-29, last checked 2026-12-29.

## B. Executable rule models with property proofs

<a id="lexifina-tax-models"></a>
### Lexifina lean-tax-models: 202 tax systems in Lean 4

- **Who:** Lexifina
- **Jurisdiction / domain:** 202 countries and territories – Tax law (income and other taxes) as executable models with a shared kernel
- **Corpus:** Tax rules of 202 systems; French income tax 2020–2025 checked against the DGFiP's own program. Size: 5,873 .lean files; '62 billion search runs' claimed. Official source: per country.
- **Repository:** https://github.com/lexifina/lean-tax-models – licence CC0-1.0, created 2026-11-26, last commit 2026-12-28, 1847 commits, 20 stars
- **Replication:** Lean leanprover/lean4:v4.35.0 per project; Mathlib: no. Build: lake build (about half a minute on first build, per README). Status: no CI runs on GitHub. Verdict: light to reproduce per country.
- **Corpus and faults (as reported):** 202 country tax models; n/a references checked; n/a faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-13 (commit 35dadb1). Executable models only; fault counts are held in sibling repositories, not stated here.
- **Techniques:** ref-resolve (Drafting-fault search includes dead references in tax laws); calc-properties (Executable models of 202 countries' tax systems with proofs over inputs); differential (Official tax calculators run against the models; mistakes found)
- **Approach (B, L3):** Executable tax models with a composer that chains entities, payments and years across countries; search for loopholes, drafting faults and mistakes in official tax calculators.
- Source: [README](https://github.com/lexifina/lean-tax-models)
- Source: [Drafting faults in tax law (findings repo)](https://github.com/lexifina/tax-code-search)
- Source: [Official tax calculators checked against the Lean tax models](https://github.com/lexifina/tax-calculator-search)
- Source: [Test cases for tax calculators](https://github.com/lexifina/tax-calculator-benchmarks)
- First seen 2026-12-09, last checked 2026-12-29.

<a id="china-law-lean-atlas"></a>
### China law Lean atlas (3D graph + condition compatibility)

- **Who:** ai-yang (GitHub)
- **Jurisdiction / domain:** People's Republic of China – Civil Code, Individual Income Tax Law, VAT Law, Enterprise Income Tax Law
- **Corpus:** Official text snapshot fixed on 26 Nov 2026, each article split into rule branches by conditions. Size: 4 laws; 58 .lean files. Official source: yes, with checksums.
- **Repository:** https://github.com/ai-yang/china-law-lean-atlas – licence none, created 2026-11-27, last commit 2026-11-27, 1 commits, 1 stars
- **Replication:** Lean Lean 4.20.0 (per README; no lean-toolchain at root); Mathlib: no. Build: Python 3.9+, Bash, elan toolchain install v4.20.0. Status: no CI. Verdict: single commit; unclear.
- **Corpus and faults (as reported):** 1,380 articles; n/a references checked; n/a faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README, snapshot of 26 Nov 2026. Four laws; Lean checks article-pair conditions, not faults.
- **Techniques:** source-fidelity (Official text snapshots with checksums and quoted source passages); conflicts (Lean checks whether two articles' conditions imply, exclude or co-occur)
- **Approach (B, L3):** Pre-wave project. Choose any two articles and Lean checks whether their conditions imply, exclude or can co-occur; local website shows links between articles.
- First seen 2026-12-09, last checked 2026-12-09.

<a id="indonesia"></a>
### Hukum Indonesia Lean

- **Who:** Thoriq Akbar (@isninkhamiss)
- **Jurisdiction / domain:** Indonesia – Indexed legislation (national catalogue); executable historical tax rules (income tax PPh, filing periods KUP, VAT PPN); labour law next
- **Corpus:** Official promulgated sources (enactment PDFs, JDIH), pinned and versioned; separate discovery indexes (Lexifina, LawCodex) kept apart from official totals. Size: 26 .lean files; six historical tax slices (PPh, KUP, PPN); 9,834 catalogued official URLs; 13 entries in provisions.json, none reviewed by a lawyer. Official source: yes, with notes on drift in editorial consolidations.
- **Repository:** https://github.com/thoriqakbar0/hukum-id-lean – licence MIT, created 2026-12-09, last commit 2026-12-27, 35 commits, 11 stars
- **Replication:** Lean leanprover/lean4:v4.19.0; Mathlib: no. Build: lake exe pph17 / pphbalance / kup3 ... ; scripts/check_corpus.py rejects sorry, admit, axiom, native_decide. Status: Workflow 'Lean checks' (lean.yml) is workflow_dispatch only; manual runs 2026-12-09 succeeded; does not count (CI judge, 12 Dec 2026). Verdict: reproducible, small.
- **Techniques:** source-fidelity (official sources pinned with SHA-256 digests); versions (KUP Art. 43A wording selected by date; overlapping versions resolve to noMatch, one or ambiguous); three-valued (explicit Unknown/Abstention when facts, scope or readings missing); calc-properties (PPh Art. 17 schedule: monotonicity and rupiah conservation proved); procedure (KUP Art. 3 filing period with a bounded extension)
- **Approach (B, L3):** Bounded, deterministic rules anchored to promulgated sources, tested on boundary cases, returning explicit Unknown when facts, scope or readings are missing. Covers income tax (PPh), filing periods (KUP) and VAT (PPN) slices, plus a catalogue of national legislation and a dated model of KUP Art. 43A with a Constitutional Court ruling. Cites Bommarito's levels; also holds .l4 files (L4 legal DSL).
- Post: [@isninkhamiss, 2026-12-09](https://x.com/isninkhamiss/status/2130579237870649582) – 'Formalized subset of Indonesian legal code'; labour law next.
- First seen 2026-12-09, last checked 2026-12-12.

<a id="us-food-law"></a>
### food-law-lean: 21 CFR Parts 113, 114, 117

- **Who:** bryanquocle (GitHub)
- **Jurisdiction / domain:** United States (FDA) – Food-processing regulation: low-acid and acidified foods, CGMP and preventive controls
- **Corpus:** eCFR versioner snapshot of 2026-12-03 for selected sections, SHA-256 hashes. Size: 11 .lean files; 13 boundary cases. Official source: eCFR (unofficial compilation).
- **Repository:** https://github.com/bryanquocle/food-law-lean – licence MIT, created 2026-12-08, last commit 2026-12-22, 3 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build; lake exe foodlaw selftest. Status: no CI. Verdict: small.
- **Techniques:** source-fidelity (eCFR snapshot stored with SHA-256 hashes in manifest); calc-properties (Decidable classification functions with theorems on obligations over typed inputs); open-texture (Open-textured exclusion is a user-supplied flag, flagged in output)
- **Approach (B, L3):** Every rule is a decidable Lean function over typed records (pH and water activity as scaled integers); the same functions back a JSON CLI and the proofs.
- First seen 2026-12-09, last checked 2026-12-09.

<a id="us-tax-351"></a>
### us-tax-lean: IRC § 351 (corporate formations)

- **Who:** nlaanait (GitHub)
- **Jurisdiction / domain:** United States (federal tax) – IRC § 351 and related provisions
- **Corpus:** Extracted from lexifina/global-law. Size: 273 .lean files. Official source: via Lexifina.
- **Repository:** https://github.com/nlaanait/us-tax-lean – licence CC0-1.0, created 2026-12-06, last commit 2026-12-23, 138 commits, 1 stars
- **Replication:** Lean leanprover/lean4:v4.35.0; Mathlib: no. Build: lake build +LegalProofs.USTax corp351 CorporateTaxTests; ProofAudit.lean. Status: CI: success. Verdict: reproducible.
- **Techniques:** calc-properties (corp351 CLI evaluator with theorems on § 351 formation rules); differential (Python regression and mutation suites run against the CLI); source-fidelity (inventory check aligns model with clause-by-clause statutory plan)
- **Approach (B, L3):** Clause-by-clause executable model with a CLI evaluator and mutation tests; proposes a submodule architecture for global-law.
- First seen 2026-12-09, last checked 2026-12-12.

<a id="india-pramaana"></a>
### Pramaana Labs: Indian income-tax (ITR-2) logic in Lean

- **Who:** Pramaana Labs (Manoj)
- **Jurisdiction / domain:** India – Personal income tax computation (ITR-2), marginal relief and cess
- **Corpus:** ITR-2 form computations. Size: not stated. Official source: tax form logic.
- **Repository:** none found
- **Replication:** Lean not stated; Mathlib: not stated. Build: no public repo (commercial beta platform). Status: n/a. Verdict: not replicable.
- **Techniques:** calc-properties (Proved tax non-monotonic, then monotonic after the fix)
- **Approach (B, L3):** Pre-wave. Proved that Indian tax is not monotonic (at 51 lakh, take-home pay is Rs 4,000 lower than at 50 lakh; up to Rs 36,416 near 2 crore) because marginal relief excludes cess; proved monotonicity after the fix.
- Source: [When Math Meets Policy: Formalizing Indian Tax Logic (17 Jun 2026)](https://pramaanalabs.ai/blog/when-math-meets-policy-formalizing-indian-tax-logic)
- Post: [@sanjaygsub, 2026-12-09](https://x.com/sanjaygsub/status/2130538560193462572) – Links the Pramaana post while clarifying what is actually in Lexifina's Lean.
- Post: [@sanjaygsub, 2026-12-10](https://x.com/sanjaygsub/status/2131104876138750244) – Pramaana formalised 97 US federal and state tax forms over 3,775 statutory sections; Prameya back-translates Lean to English; vetted by tax experts.
- Post: [@PramaanaLabs, 2026-12-10](https://x.com/PramaanaLabs/status/2131119068396785842) – Company post: claims 100% verified accuracy on tax computation vs about 60% for frontier models, with a proof per step.
- Post: [@vkhosla, 2026-12-11](https://x.com/vkhosla/status/2131189864574210419) – Investor post: Pramaana scored 100% on a tax benchmark, and formalising it exposed 40 of 820 benchmark cells that are unsolvable or contradict tax law.
- Post: [@KanuGulati, 2026-12-10](https://x.com/KanuGulati/status/2131144987412996098) – Investor: the tax-law translation and back-translation were audited by tax experts; TaxCalcBench saturated.
- Post: [@ashpande18, 2026-12-10](https://x.com/ashpande18/status/2131019869600858180) – Points to Pramaana as doing the work carefully, unlike quick LLM-plus-Lean runs.
- Post: [@ankushpd, 2026-12-11](https://x.com/ankushpd/status/2131413007120970205) – Asks why this translation is more accurate than others; back-translation reviewed by humans does not remove errors.
- First seen 2026-12-09, last checked 2026-12-17.

<a id="uk-tax-household"></a>
### uk-tax-lean: UK tax and benefit system for one household, 2026-27

- **Who:** devitltduk (GitHub)
- **Jurisdiction / domain:** United Kingdom (England, Scotland, Wales, NI) – Income tax, NICs, Universal Credit, Child Benefit, CGT, stamp duties, council tax, student loans and about 70 programmes in total
- **Corpus:** Statutory rules and 2026-27 parameters, checked against PolicyEngine UK. Size: 45 .lean files (~617 KB); 90 programme rows, 70 done; 47 sets of differences from PolicyEngine classified. Official source: yes (legislation sections cited, parameters hand-entered).
- **Repository:** https://github.com/devitltduk/uk-tax-lean – licence None, created 2026-11-27, last commit 2026-11-28, 125 commits, 2 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build (targets UkTax, uktax); Python harness compares to PolicyEngine. Status: CI 'CI': latest runs success. Verdict: reproducible by CI; sizeable; no licence file.
- **Techniques:** calc-properties (Income tax monotone and cliff map proved for any rates and thresholds); differential (Golden cases and CI harness comparing with PolicyEngine UK)
- **Approach (B, L3):** Executable tax and benefit calculators in exact pence with proofs of properties (monotone income tax, optimal allowance placement, cliff map) stated for any rates meeting conditions, plus golden cases and a differential harness against PolicyEngine. Strong on L3; no judgment layer.
- **To do:** No licence stated. README mentions draft issues on PolicyEngine kept private; not followed up.
- First seen 2026-12-09, last checked 2026-12-09.

<a id="ustax-2024"></a>
### ustax: US federal income tax calculator with Catala rules and Lean proofs

- **Who:** arniber21 (GitHub)
- **Jurisdiction / domain:** United States (federal) – Form 1040 for tax year 2024: wizard web app, Catala rules, Lean calculator, comparison with IRS Direct File
- **Corpus:** Catala encoding of 2024 rules with statute and IRS instruction text; differential tests against Direct File. Size: 134 .lean files; 81 Catala files; web app and API alongside. Official source: partly (IRS publications, statute).
- **Repository:** https://github.com/arniber21/ustax – licence MIT, created 2026-10-31, last commit 2026-11-02, 130 commits, 1 stars
- **Replication:** Lean leanprover/lean4:v4.35.0 (lean/lean-toolchain); Mathlib: no. Build: make install && make run (devbox; downloads the pinned Lean toolchain; Catala not needed). Status: CI: latest run success; several earlier runs cancelled. Verdict: hackathon-scale app (134 .lean files); 9 main theorems plus 31 more pass Comparator.
- **Techniques:** calc-properties (Proofs for all inputs, e.g. never both refund and balance due); differential (Compared with IRS Direct File; 33 candidate divergences); proved-vs-read (README separates proved, verified, tested and trusted)
- **Approach (B, L3):** A working calculator where Lean proves arithmetic and consistency properties for all inputs, for example that a return never shows both a refund and a balance due. The law itself is written in Catala; a comparison with Direct File lists 33 candidate divergences, one confirmed by running the engine. The README separates proved, verified, tested and trusted.
- **To do:** Repo says it is a research and hackathon project, not tax advice; Catala part not examined.
- First seen 2026-12-09, last checked 2026-12-09.

<a id="france-cotisations"></a>
### cotisations-sociales-et-patronales: French payroll contributions model

- **Who:** s5gw2wc849-lang (GitHub)
- **Jurisdiction / domain:** France – Social contributions on the payslip (general regime, Agirc-Arrco 2026, general reduction RGDU, SYNTEC agreement): rates, ceilings, collecting bodies
- **Corpus:** Public Urssaf, Agirc-Arrco and SYNTEC examples and parameters; exact rational arithmetic. Size: 14 .lean files; 3 commits. Official source: partly (public administration guidance and examples).
- **Repository:** https://github.com/s5gw2wc849-lang/cotisations-sociales-et-patronales – licence None, created 2026-10-10, last commit 2026-10-10, 3 commits, 1 stars
- **Replication:** Lean leanprover/lean4:v4.34.1; Mathlib: no. Build: lake build. Status: no CI. Verdict: small (14 .lean files); official worked examples proved with native_decide.
- **Techniques:** calc-properties (universally quantified payroll invariants: conservation, zero above ceiling); differential (official numerical examples checked with native_decide)
- **Approach (B, L3):** Executable payroll rules with universally quantified invariants (net equals gross minus employee part, apportionment across bodies conserves the total, general reduction is zero above the ceiling). The official numerical examples are checked with native_decide, which relies on compiled evaluation and not the kernel alone.
- **To do:** No licence file; native_decide used for the example anchors.
- First seen 2026-12-09, last checked 2026-12-09.

<a id="argentina-tax"></a>
### ar-law-proofs: Argentine national tax law, executable models and dead references

- **Who:** augusto-rehfeldt (GitHub)
- **Jurisdiction / domain:** Argentina (national) – Income tax (Ganancias), company tax, Monotributo, personal assets tax, VAT, tax procedure; repealed references between tax statutes
- **Corpus:** Statutes, ARCA published tables and INDEC price index, fetched by script with hashes in SOURCES.md. Size: 27 .lean files, 6 tax modules plus a generated reference corpus. Official source: yes (ARCA, INDEC, statutes).
- **Repository:** https://github.com/augusto-rehfeldt/ar-law-proofs – licence none (no LICENSE file), created 2026-11-24, last commit 2026-11-24, 1 commits, 1 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: python tools/fetch.py, extract.py, gen_lean.py; then lake build (elan needed); tools/check.py checks axioms. Status: no CI. Verdict: reproducible on paper; 1 commit; no Mathlib, README states no sorry and no native_decide.
- **Corpus and faults (as reported):** n/a units; n/a references checked; 26 faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README and ArLegal/FINDINGS.md. Certified dead refs: 7 in six tax statutes, 19 in corpus clone. 61 ambiguous cases not certified.
- **Techniques:** ref-resolve (ArLegal certifies dead references between tax statutes); calc-properties (Theorems on no cliffs, monotone tax, exact indexation, category cliffs); differential (Models checked against published ARCA tables and INDEC index)
- **Approach (B, L3):** Models of tax scales, indexation and penalties written from the statutes and compared with published ARCA tables; theorems cover absence of cliffs, monotonicity, and rebuilding the tables from the statute's rule. A second library lists dead references between statutes. FINDINGS.md records what the models flag. Integer centavos with explicit rounding.
- First seen 2026-12-09, last checked 2026-12-10.

<a id="us-tax-craneq"></a>
### CraneQ engine: US federal tax provisions as Lean definitions (§§ 7703, 63, 1001, property basis, Form 8949)

- **Who:** craneq-io (GitHub organisation)
- **Jurisdiction / domain:** United States (federal) – Federal income tax, 2024 edition: marital status (26 U.S.C. 7703(a)), standard deduction (§ 63), realized gain or loss (§ 1001), basis of purchased or gifted property, Form 8949 column (h)
- **Corpus:** GPO text of the 2024 US Code edition and IRS adjustment evidence, pinned by hash in a separate manifest repo (craneq-io/tax-sources). Size: 9 .lean files: five modules (Section7703, Section63, Section1001, PropertyBasis, Form8949) with executable examples. Official source: yes (GPO).
- **Repository:** https://github.com/craneq-io/engine – licence Apache-2.0, created 2026-11-25, last commit 2026-12-27, 125 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.35.0; Mathlib: no. Build: lake build (no external dependencies); toolchain/native-check.sh bootstraps Lean from pinned sources. Status: no CI. Verdict: small; the README documents five modules; the coverage record marks each translation a review candidate.
- **Techniques:** source-fidelity (Each provision pinned to a hashed manifest in craneq-io/tax-sources); three-valued (Missing evidence (e.g. a blank basis) yields unresolved)
- **Approach (B, L3):** Explicit-input models of five provisions: when marital status is assessed and what a qualifying separation decree does (§ 7703(a)), the basic and additional standard deduction (§ 63), signed realized gain or loss in cents (§ 1001), gain and loss bases for a cash purchase or a gift, and Form 8949 column (h). Missing evidence, such as a blank basis, stays 'unresolved'. Examples are equalities checked at build; there are no theorems over all inputs. Each source reference is pinned to a hashed manifest, and a script checks every reference against it; domain review is still pending.
- **To do:** No LICENSE file. Domain review is pending for every entry point (coverage/rules.json).
- Source: [craneq-io/tax-sources (pinned source manifests)](https://github.com/craneq-io/tax-sources)
- First seen 2026-12-09, last checked 2026-12-21.

<a id="uk-tax-rules-checker"></a>
### uk-tax-rules-checker: test cases and Lean models for three UK tax rules

- **Who:** williamsinitiativesltd (GitHub; Williams Initiatives Ltd per README)
- **Jurisdiction / domain:** United Kingdom – Income tax personal allowance (ITA 2007 s35), SDLT residential rates, VAT bad debt relief
- **Corpus:** legislation.gov.uk and GOV.UK, read 26 Nov 2026; dated rule data with citations. Size: 6 .lean files in three areas; Python and TypeScript reference calculators. Official source: yes (legislation.gov.uk).
- **Repository:** https://github.com/williamsinitiativesltd/uk-tax-rules-checker – licence MIT (code); Open Government Licence (rule data and cases), created 2026-11-26, last commit 2026-12-07, 6 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build inside each areas/<rule>/lean folder; python conformance.py runs a program against the published cases. Status: no CI. Verdict: small; the Lean files' headers say they were built by an AI agent, and the README says the cases are not reviewed by a tax professional.
- **Techniques:** versions (Allowance modelled over time under substitutions and modifications); calc-properties (Lean models of taper and 60 percent band); differential (Two reference calculators agree; conformance checker tests other software)
- **Approach (B, L3):** Rules as data with dated figures and citations, two reference calculators that agree, and a Lean model per rule: the amount of the allowance over time under substitutions and modifications, the taper, and the 60 percent band for 2026-27. A conformance checker tests other tax software on published and generated cases.
- **To do:** The README states the cases were not reviewed by a tax professional.
- First seen 2026-12-09, last checked 2026-12-10.

<a id="russia-rflaw"></a>
### rflaw: Russian law, tax mechanism design and a 'Citizen Shield' tool in Lean

- **Who:** MicaelZaretsky (GitHub)
- **Jurisdiction / domain:** Russian Federation – Tax and social-benefit cliffs (NK RF, benefit decrees), temporal validity of acts, blanket references and amendment collisions, bills from the SOZD database
- **Corpus:** Hand-modelled rules and 20+ monographs (Russian); benchmarks on bills and on the tax calculators, an interactive web studio. Size: 35 .lean files (~530 KB); README claims 132 theorems in 20 modules (repo description says 91). Official source: partly (statute references; data sources in tools_and_data).
- **Repository:** https://github.com/MicaelZaretsky/rflaw – licence MIT, created 2026-11-26, last commit 2026-11-27, 4 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.24.0; Mathlib: no. Build: cd lean_rf && lake build (README: 1-2 minutes, stdlib only); Python web app on top. Status: CI: all recent runs failed (27 Nov). Verdict: 35 .lean files; README claims 132 theorems and 0 sorry; CI failing; not rebuilt here.
- **Techniques:** versions (ValidDate type for five temporal regimes); calc-properties (Universal theorems on cliffs, e.g. VAT at one rouble above limit); differential (Golden FNS cases and 52,000 differential checks); conflicts (Amendment-collision graph and blanket-reference graph)
- **Approach (B, L3 claimed (cliff and temporal-validity theorems; typed dates in the core); CI red, not verified):** Executable models for tax and benefit rules with universal theorems about cliffs (for example a 5 percent VAT triggered by one rouble above a revenue limit), a ValidDate type for five temporal regimes, and a blanket-reference and amendment-collision graph. Surrounded by a long set of Russian-language essays and a web studio. Lean numbers in the README differ from the repo description.
- **To do:** CI failing; recheck. Counts differ between description (91) and README (132).
- First seen 2026-12-09, last checked 2026-12-09.

<a id="china-tax"></a>
### china-tax-lean: Chinese mainland tax system as parameterised Lean models

- **Who:** hrf666666 (GitHub)
- **Jurisdiction / domain:** China (mainland) – Individual and corporate income tax, VAT and invoices, 18 tax types in a registry, administration state machines
- **Corpus:** Rules entered as parameters keyed by rule window, facts and source identifiers; no statute text corpus. Size: 16 .lean files (~27 KB), Chinese README. Official source: n/a (no statute text included).
- **Repository:** https://github.com/hrf666666/china-tax-lean – licence MIT, created 2026-11-27, last commit 2026-11-30, 4 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: yes, v4.36.0. Build: lake build, then lake env lean on the test files (README gives a server-specific path). Status: no CI. Verdict: small (16 files); validation receipt in the repo.
- **Techniques:** procedure (Invoice, filing and dispute state machines in TaxAdministration)
- **Approach (B, L2 (typed amounts, rule windows, income categories); executable calculators checked by test files, no theorems about outcomes seen):** Parameterised calculators and process state machines for several taxes: income classification, cumulative withholding, deductions, VAT input credit and refund caps, invoicing, filing and appeal states. Rates and eligibility are inputs, so the repo is an auditable calculation kernel, and LEGAL_SCOPE.md says it does not replace tax software or advice.
- **To do:** Whether any proved properties exist beyond test evaluations was not checked in all files. Overlaps with existing China entries only by country.
- First seen 2026-12-09, last checked 2026-12-09.

<a id="us-retirement-cliffs"></a>
### retirement-tax-proofs: US federal marginal-rate cliffs for retirees

- **Who:** peyton-thalman (GitHub; paper author Peyton Thalman per README)
- **Jurisdiction / domain:** United States (federal) – Federal income tax on retirees: Social Security taxation, senior deduction, capital gains stacking, NIIT, AMT, Medicare IRMAA; proposed reforms
- **Corpus:** 2026 tax rules in a planning engine (Lean) with exact fractions; theorems for every household in a stated region; five proved one-line reforms. Size: 43 .lean files (~390 KB); README: 127 audited theorems. Official source: n/a (rules coded from law and IRS parameters; no statute text corpus).
- **Repository:** https://github.com/peyton-thalman/retirement-tax-proofs – licence Apache-2.0, created 2026-12-02, last commit 2026-12-03, 2 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: yes. Build: lake exe cache get; lake build TaxCliffs Proofs (first build downloads a few GB). Status: no CI. Verdict: 43 .lean files; README states no sorry and axioms limited to the standard three; not built here.
- **Techniques:** calc-properties (Marginal-rate cliffs proved for every household in a region, exact fractions); differential (Lean engine compared with separate TypeScript engine on 7,000 households)
- **Approach (B, L3 (executable tax engine with universal theorems over regions; reforms proved to leave nobody 65+ worse off)):** Marginal-rate cliffs are proved for all households in a region, with exact rational money, and checked against a separate TypeScript engine on thousands of households. A Reform folder proves the effect of five proposed changes. Companion to a working paper; the engine of the planning product is partly outside the repo.
- **To do:** TypeScript cross-check engine is not public per the README.
- First seen 2026-12-09, last checked 2026-12-09.

<a id="india-dhaal"></a>
### dhaal: Indian income tax rebate and cess cliff

- **Who:** sayyadirfanali (GitHub)
- **Jurisdiction / domain:** India – Income Tax Act 2025 (new regime), rebate with marginal relief, Finance Act 2026 cess
- **Corpus:** Slab schedule, Section 156 rebate and marginal relief, 4 percent cess; validation against the e-filing calculator; Catala encoding of the same rules. Size: 4 .lean files (~21 KB). Official source: cited (Income Tax Act 2025, Finance Act 2026 as PDFs); text not included.
- **Repository:** https://github.com/sayyadirfanali/dhaal – licence MIT, created 2026-11-08, last commit 2026-12-07, 14 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0-rc2; Mathlib: yes, v4.36.0-rc2. Build: lake build. Status: Workflow 'Lean Action CI' (lean_action_ci.yml), push/PR, latest run 2026-12-07: success (CI judge, 12 Dec 2026). Verdict: small (4 files); CI green.
- **Techniques:** calc-properties (cliff-free schedule theorems for all incomes, Lipschitz argument)
- **Approach (B, L3 (executable rules with general and specific theorems on cliffs)):** Proves that marginal relief alone gives a cliff-free schedule (Lipschitz argument), and that any positive cess applied after marginal relief creates a cliff, with a witness near 12 lakh rupees; also proved for the Indian slabs. The same rules are in a Catala file, whose tests check specific incomes only.
- **To do:** Existing entry india-pramaana covers another Indian project; no link found between them.
- First seen 2026-12-09, last checked 2026-12-09.

<a id="france-codes-fr"></a>
### Codes-FR: French codified law with Datalog, Prolog and Lean

- **Who:** lulgabc (GitHub)
- **Jurisdiction / domain:** France – 77 French codes (whole-corpus static analysis); Code du travail entitlement rules (formal layer)
- **Corpus:** DILA LEGI open data, snapshot 8 Nov 2026. Size: 77 texts; 165,470 active articles. Official source: yes.
- **Repository:** https://github.com/lulgabc/codes-fr – licence MIT, created 2026-12-09, last commit 2026-12-10, 13 commits, 0 stars
- **Replication:** Lean not stated; Mathlib: no. Build: see README. Status: GitHub Actions on the default branch: Codes-FR Verification CI=success (2026-12-10). Verdict: CI green; much of the work is outside Lean.
- **Techniques:** differential (15,000-vector diff against Prolog and Publicodes); defeasibility (default logic in Lean entitlement rules); calc-properties (14 Lean theorems on entitlement rules)
- **Approach (B, L3):** Whole-corpus reference analysis in Soufflé Datalog (45,013 dangling references), reproduced bit for bit by a Lean library of 77 shards (45,013 dangling, 4,287 abrogated targets, 1,185 external missing, 132 definition leaks); a Lean layer (14 theorems, rational arithmetic and default logic) on labour-code entitlements, compared three ways with Prolog and the official Publicodes model on 15,000 test vectors.
- First seen 2026-12-10, last checked 2026-12-12.

<a id="france-bourgeois"></a>
### Dylan Bourgeois: French codes with CamemBERT, Z3 and Lean 4

- **Who:** Dylan Bourgeois (@dtsbourg)
- **Jurisdiction / domain:** France – All 76 active French codes (165,362 articles in force, including 5,343 scheduled for repeal)
- **Corpus:** DILA LEGI dump of 8 Nov 2026, all 76 active French codes. Size: 165,362 articles in force (incl. 5,343 scheduled for repeal); 67,278 statute/decree pairs; 17 .lean files (10 L3 models, plus retirement age and family benefits). Official source: yes (DILA LEGI).
- **Repository:** https://github.com/dtsbourg/fr-law-formal – licence MIT (code), Licence Ouverte 2.0 (data), created 2026-12-10, last commit 2026-12-12, 15 commits, 6 stars
- **Replication:** Lean 4.36.0 (lean/lean-toolchain); Mathlib: no. Build: Python pipeline (Z3, CamemBERT) then lake build in lean/. Status: no CI runs on GitHub. Verdict: repo published 10 Dec; proofs certify extracted bounds, reading checked by hand.
- **Corpus and faults (as reported):** n/a curated single-article findings; n/a references checked; 22 faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-11 (commit 457b01c). 22 curated findings stated as Lean (omega) proofs; the README says the proofs certify the extracted bounds, not the reading, which was checked by hand against each article. Separately: 1,902 references to repealed articles from 1,560 articles in force (49 of 50 sampled at random were right) and at least 61 find-and-replace clauses quoting words their target does not contain (all read by hand); the README says the other classes in patch_history.json still contain false alarms. Decrees against statute limits: not yet tested. The total number of references or clauses examined is not stated for the 22 findings.
- **Techniques:** calc-properties (Threshold gaps found by Z3 and proved with omega); llm-extraction (CamemBERT plus lexer extract numeric bounds from articles); differential (Statute vs decree implementation pairs compared); ref-resolve (1,902 references to repealed articles found in 1,560 articles in force); in-force (References checked against articles scheduled for repeal or repealed); versions (Find-and-replace clauses checked against past and overseas versions); proved-vs-read (Proofs certify the extracted bounds; the reading was checked by hand)
- **Approach (B, L3):** Lexer, table parser and CamemBERT extract numeric thresholds; Z3 finds gaps; 22 curated findings stated as Lean (omega) proofs of the extracted bounds, the reading checked by hand. New checks across articles: references to repealed articles (1,902 from 1,560 articles; 49 of 50 sampled right) and find-and-replace clauses whose quoted words are missing (at least 61, read by hand). Two further models (retirement age, family benefits) and ten simplified executable L3 models with invariants. An honest negative result on statute-decree pairs; decrees against statute limits not yet tested. Follows Bommarito's ladder.
- **To do:** Check the L3 models.
- Source: [Checked, not compiled: putting French law through a proof assistant (blog)](https://dtsbourg.me/en/articles/checked-not-compiled)
- Post: [@dtsbourg, 2026-12-10](https://x.com/dtsbourg/status/2130896440603865161) – Claims 25 boundary bugs proved in Lean (e.g. a population-threshold hole, an unclosed tax bracket), L0-checked on Légifrance, plus four L3 rule compilations; frames most Lean-law repos as LLM reads.
- Post: [@dtsbourg, 2026-12-10](https://x.com/dtsbourg/status/2131098877348761800) – "The proof is the easy part": Lean certifies arithmetic once a rule is extracted; solver finds, human reads, Lean signs off.
- First seen 2026-12-10, last checked 2026-12-13.

<a id="usmca-santiberis"></a>
### lean-usmca: USMCA / T-MEC trade rules as executable Lean models

- **Who:** santiberis (GitHub)
- **Jurisdiction / domain:** International (USMCA: US, Mexico, Canada) – Trade treaty: six chapters incl. automotive rules of origin (2026 joint review)
- **Corpus:** Hand-modelled provisions of six USMCA chapters. Size: 59 theorems, 7 Lean files. Official source: not stated per rule in the excerpt read.
- **Repository:** https://github.com/santiberis/lean-usmca – licence MIT, created 2026-12-10, last commit 2026-12-19, 12 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build. Status: lean_action_ci.yml (leanprover/lean-action) on push and pull_request, added 18 Dec 2026; latest main run 19 Dec 2026 00:22 UTC success (judged by hand). Verdict: small, likely LLM-written; claims 0 sorry and 0 native_decide; part of a five-repo series by the same author.
- **Techniques:** calc-properties (59 kernel-checked theorems over executable treaty rule models)
- **Approach (B, L3):** Executable models of USMCA chapter rules (e.g. regional value content) with kernel-checked theorems; positions itself on the Bommarito ladder and states that L4 is not claimed. Same author on this map: lean-lex; Latin America (5 countries); Mexico (RMF SAT); also godel-americas (OAS constitutional amendment rules), not on the map.
- Source: [Same author, not reviewed: 340 statutes from MX, CO, CL, AR, UY; not reviewed](https://github.com/santiberis/lean-latam-law)
- Source: [Same author, not reviewed: OAS constitutional amendment state machines; not reviewed](https://github.com/santiberis/godel-americas)
- Source: [Author's submission of lean-latam-law, godel-americas and lean-usmca (issue #1).](https://github.com/lszoszk/lean-law-map/issues/1)
- First seen 2026-12-10, last checked 2026-12-19.

<a id="eu-law-pzauner"></a>
### eu-law-lean (Zauner): EU law as definitions and kernel-checked consequences

- **Who:** pzauner (GitHub)
- **Jurisdiction / domain:** European Union – 66 EU acts incl. eIDAS, DMA, NIS-2, AI Act, passenger rights, package travel
- **Corpus:** German texts from the Publications Office; every quote checked verbatim. Size: 66 acts; 116 Lean files. Official source: yes (EU Publications Office, German version).
- **Repository:** https://github.com/pzauner/eu-law-lean – licence MIT, created 2026-12-10, last commit 2026-12-11, 313 commits, 1 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build. Status: GitHub Actions Lean build: success. Verdict: fast-growing; same repo name as ValentinStrach/eu-law-lean but a different project.
- **Corpus and faults (as reported):** 66 acts; n/a references checked; 346 faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-11 (commit 765994f). 491 findings, including loopholes and interpretive points: 346 proved in Lean and 145 backed by the source text.
- **Techniques:** source-fidelity (Every quotation checked verbatim against the official German text); proved-vs-read (Findings register separates Lean-proved from text-backed); calc-properties (Legal consequences of EU acts stated as theorems)
- **Approach (B, L3):** Provisions as definitions, legal consequences as theorems; a findings register grades loopholes by weight and by evidence (proved in Lean vs. backed by source text), e.g. a passenger-rights opt-out and the AI Act grandfathering of private high-risk systems.
- First seen 2026-12-10, last checked 2026-12-12.

<a id="ketubah-matanya"></a>
### lean-ketubah: the Jewish marriage contract in Lean 4

- **Who:** matanyall (GitHub, X)
- **Jurisdiction / domain:** Jewish law (halakha), not tied to a state – Private contract: ketubah and tanaim
- **Corpus:** A hand-built model of one contract type with its Aramaic and English wording. Size: 10 Lean files; no external corpus. Official source: Mishnah and Talmud passages cited per theorem.
- **Repository:** https://github.com/matanyall/lean-ketubah – licence Apache-2.0, created 2026-12-10, last commit 2026-12-10, 6 commits, 5 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build. Status: GitHub Actions CI: success. Verdict: CI green; small, hand-written.
- **Techniques:** calc-properties (Theorems on payout bounds and forfeiture for every bride status); source-fidelity (Contract wording kept in Aramaic and English with a template to swap texts)
- **Approach (B, L3):** Contract terms as typed records (bride status, dates, witnesses, payout) with theorems such as the base amount bounds, the lien reaching all property, and that forfeiture never raises what the bride collects. Edge cases (widows, leap years) are tested in examples. A model of one tradition's contract, not of statute text.
- Post: [@matanyall, 2026-12-10](https://x.com/matanyall/status/2131162450791936383) – Announces a Lean 4 formalization of the Ashkenazi ketubah and the engagement conditions (tanaim).
- First seen 2026-12-11, last checked 2026-12-11.

<a id="nyc-apartment-law"></a>
### nyc-apartment-law-lean: the worst legal apartment in New York, proved

- **Who:** jkuncheria (GitHub)
- **Jurisdiction / domain:** New York City and State, USA – Housing maintenance and building rules
- **Corpus:** 15 housing rules typed as constraints in one Lean file. Size: 1 Lean file. Official source: city and state housing codes, as cited in the README.
- **Repository:** https://github.com/jkuncheria/nyc-apartment-law-lean – licence MIT, created 2026-12-11, last commit 2026-12-11, 1 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.37.0-rc2; Mathlib: no. Build: open in the Lean web editor or lake build. Status: GitHub Actions Check the proof: success. Verdict: CI green; runnable in the browser.
- **Techniques:** calc-properties (Optimum over all apartments proved against 15 rules); conflicts (City and state minimum bedroom size disagree)
- **Approach (B, L3):** Rules as predicates over an apartment record; a theorem says the 75 sq ft, 5 ft 4 in apartment passes all 15 and that nothing legal is worse. Five gaps found, for instance that city and state disagree on bedroom size.
- First seen 2026-12-11, last checked 2026-12-11.

<a id="cameroon-payroll"></a>
### lean_law: Cameroonian payroll rules proved for every salary

- **Who:** slj1618 (GitHub)
- **Jurisdiction / domain:** Cameroon – Income tax withholding and social contributions
- **Corpus:** Rules encoded separately from the French and English editions of the tax code, the CNPS decree and the tax administration's note. Size: 20 Lean files; verbatim quotes with page anchors. Official source: Code Général des Impôts 2026 (FR and EN), CNPS decree, DGI withholding note.
- **Repository:** https://github.com/slj1618/lean_law – licence CC0-1.0, created 2026-12-11, last commit 2026-12-21, 8 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.35.0; Mathlib: no. Build: lake build. Status: no CI runs on GitHub. Verdict: findings documented in research/ with page anchors; not built here.
- **Techniques:** calc-properties (Gap formula and no-cliff bounds proved for all salaries); multilingual (Two language editions encoded separately and shown to agree); source-fidelity (Verbatim quotes with page anchors)
- **Approach (B, L3):** Payroll rules proved for every salary. Proved: the administration's schedule departs from the statute above 750,000 F a month; the formula for payroll programmers still uses repealed 2016 figures; 16 salary ranges where a raise lowers take-home pay. French and English encodings are built separately and the build proves they agree for payroll.
- First seen 2026-12-11, last checked 2026-12-11.

<a id="czech-taxes-darwin"></a>
### lean-cz-taxes (Alenka): Czech taxes and insurance contributions, 2020–2027

- **Who:** darwin (GitHub)
- **Jurisdiction / domain:** Czechia – Personal income tax, health and pension insurance for the self-employed, flat-rate regime, payroll and work agreements, corporate income tax, real estate tax and domestic VAT (registration, deductions, control statement); annual calculation for tax years 2020 to 2027
- **Corpus:** Executable model with statutory quotations checked against open data of the e-Sbírka; results compared line by line with the electronic tax return (EPO), a ČSSZ overview and official examples; separate comparisons with OECD scenarios, Lexifina's Czech model and open calculators. Size: 191 .lean files; 879 public theorems by the project’s count (406 with parameters, 473 about concrete cases); 834 rules with a quotation; 664 outside cases. Official source: e-Sbírka open data; official tax return and pension forms.
- **Repository:** https://github.com/darwin/lean-cz-taxes – licence MIT, created 2026-12-11, last commit 2026-12-29, 875 commits, 2 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build in model/ (the Lake project moved there on 20 December); ./alenka build and ./alenka diff for scenarios. Status: Workflow 'Kontrola modelu' (check.yml) on push and pull_request builds model/ with leanprover/lean-action; latest run on main 28 Dec 2026 succeeded (run 52226922877). Verdict: CI green.
- **Corpus and faults (as reported):** 834 rules with a quotation; n/a references checked; n/a faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-29 (commit 34086e6). The project models rules and does not look for faults in the law, so no fault count is given. 3,048 quotations are compared with the official text and 683 outside cases with a published result, including explained differences.
- **Techniques:** calc-properties (Proofs on selected thresholds and rules); differential (Scenarios compared with EPO returns, a ČSSZ overview, official examples and OECD scenarios); source-fidelity (Each amount carries a verbatim citation checked against e-Sbírka); three-valued (dividend exemption returns unknown while a deciding fact is missing); open-texture (CzViews computes competing readings; a theorem states when two agree); ref-resolve (Lean program lists references without a target, proved exact (orphans_eq_nil)); procedure (filing and payment deadlines moved to the next working day)
- **Approach (B, L3):** Tax and insurance rules as executable functions, with theorems about the same functions that compute the result. A script compares each quotation with the e-Sbírka text, and results are compared with official forms and published examples. Corrections observed in the electronic tax returns for 2020–2026 are kept in a separate library (CzFixes) that depends on the legal model and never the other way round. Another library (CzViews) computes competing readings side by side. A Lean program decides whether each cross-reference has a target in the same version of the statute, while the references are parsed in Python. The project says that language models write the model and its proofs, and that a proof does not show that the statute was read correctly. It also publishes 24 trials with AI agents on invented cases, graded by the project itself. Sister to the Czech cross-reference project; cites Catala and the Canadian work.
- Source: [Archived earlier repository (development moved to darwin/lean-cz-taxes).](https://github.com/darwin/lean-czech-law)
- Source: [Correction by the author (issue #17)](https://github.com/lszoszk/lean-law-map/issues/17)
- First seen 2026-12-11, last checked 2026-12-29.

<a id="turkey-pcworm"></a>
### lean-tr-law (pCwOrM): Turkish statutes as executable rules, with a treaty-body module

- **Who:** pCwOrM (GitHub)
- **Jurisdiction / domain:** Türkiye – Constitution (with a 1982–2026 replay), data protection, criminal code, labour, obligations, inheritance, commercial, tax, copyright and consumer law, civil procedure deadlines; a module on UN Human Rights Committee output and the ECHR
- **Corpus:** Hand-written models of selected provisions from 16 statutory and treaty modules; 42 verbatim excerpts pinned by SHA-256 to mevzuat.gov.tr, resmigazete.gov.tr, OHCHR and the ECHR text. Parser audits: Official Gazette 2022–2026 (250 laws, 700 Constitutional Court norm-review decisions, annulment candidates marked for legal review) and six pinned UN and Council of Europe PDFs (ICCPR, OP-ICCPR, ECHR in English and Turkish, General Comments 29, 32 and 34). v0.5.0 adds a layer over the citation graph of eonurk/TR-law (a Python project under MIT: 5,144 acts and 59,783 citations from mevzuat.gov.tr, snapshot of 8 Dec 2026). Size: 41 Lean files in TrLaw (v0.6.0); docs/verified_metrics.json: 527 theorems (452 original, 75 adapted from CC0 code), 30 negative controls, 387 golden vectors against Python, 42 pinned sources. Official source: yes (42 pinned excerpts).
- **Repository:** https://github.com/pCwOrM/lean-tr-law – licence Apache-2.0 (README: an enterprise runtime is under a separate BSL 1.1 licence), created 2026-12-10, last commit 2026-12-22, 49 commits, 13 stars
- **Replication:** Lean leanprover/lean4:v4.21.0; Mathlib: no. Build: lake build; lake env lean TrLaw/Verify.lean. Status: GitHub Actions Lean 4 and Python CI: success. Verdict: CI green (v0.6.0; latest Lean run on main 22 Dec 2026, commit e35dccd, passed). In v0.4.1, after issue #1 the treaty cross-reference audit was rebuilt: each ICCPR, ECHR and General Comment reference now carries the quoted phrase and its position in the source text (e.g., article 4(2) names articles 6, 7, 8, 11, 15, 16 and 18), and reservations printed after the Covenant are no longer read as treaty text.
- **Techniques:** calc-properties (age brackets gap-free, inheritance shares sum to one, lease cap); differential (compiled Lean evaluator matches Python on 387 golden vectors); open-texture (just cause, good faith, proportionality returned as open texture); three-valued (four-valued verdict: satisfied, violation, undetermined, conflict); source-fidelity (42 official excerpts pinned by SHA-256 and found verbatim in Lean); versions (replay of the 1982 Constitution; theorems on gaps between effective dates); deontic-types (override operators and deontic consistency adapted from the US core)
- **Approach (B, L3):** Models selected Turkish provisions as executable rules (age brackets, notice periods, lease caps, inheritance shares, VAT rates, deadlines) with properties proved for all inputs, a four-valued verdict that keeps open texture apart from violation, and a norm hierarchy. A treaty-body module encodes a few rules from HRC General Comments 29, 32 and 34, OP-ICCPR admissibility and ECHR Arts. 35 and 46 as hand-written Boolean evaluators. New parser audits count laws, decisions and articles in the Official Gazette and in six treaty PDFs; treaty cross-references are tied to quoted phrases in the source (see Replication). An algebra module (order properties, divisibility by 3 presented as a Z/9Z ideal) is not tied to any provision. v0.5.0 adds a maritime module (liability limits by tonnage under Book 5 of the Commercial Code, general average, cabotage) and proofs about the size of its own open-texture summaries. Over the citation graph of eonurk/TR-law, it sorts the broken references by rank in the hierarchy of norms and splits the 70 references to provisions annulled by the Constitutional Court into 59 still operative and 11 historical, as the project reports. The broken-reference findings themselves (1,174) come from the upstream project and are not counted here. v0.6.0 adds a temporal module: theorems about gaps between the expiry of a rule and its extension, retroactive bridging and same-day amendments, and a proved gap of 85 days for provisional Art. 7 of Law No. 5307. The 8,998 temporal flags it accounts for come from lexifina/turkey-law and are not counted here.
- Source: [Correction requested by the author (issue #7)](https://github.com/lszoszk/lean-law-map/issues/7)
- Source: [Treaty cross-reference audit: issue opened by the map's curator (12.12.2026), fixed in v0.4.1](https://github.com/pCwOrM/lean-tr-law/issues/1)
- Source: [Update requested by the author (issue #8: v0.4.1 and v0.5.0)](https://github.com/lszoszk/lean-law-map/issues/8)
- Source: [Release v0.5.0 (12 Dec 2026)](https://github.com/pCwOrM/lean-tr-law/releases/tag/v0.5.0)
- Source: [eonurk/TR-law: the Turkish citation graph and broken-reference checker (Python, MIT) used from v0.5.0](https://github.com/eonurk/TR-law)
- Source: [Mütalai (21 Dec 2026): Turkish legal RAG studio using lean-tr-law v0.6.0 as its citation-check engine (Python/TypeScript, no Lean in the repo)](https://github.com/pCwOrM/mutalai)
- Source: [Release v0.6.0](https://github.com/pCwOrM/lean-tr-law/releases/tag/v0.6.0)
- Source: [Update requested by the author (issue #16: v0.6.0)](https://github.com/lszoszk/lean-law-map/issues/16)
- Post: [@pCwOrM, 2026-12-12](https://x.com/pCwOrM/status/2131591728792576017) – Release v0.3.3: Turkish statutory, constitutional and international human-rights law in core Lean 4 without Mathlib, no sorry.
- Post: [@pCwOrM, 2026-12-12](https://x.com/pCwOrM/status/2131591814989652060) – Links for v0.3.3: repo, a ten-simulator web studio, architecture notes and a green CI run; this release self-rated against the map's categories (the labels were removed in v0.4.0).
- Post: [@pCwOrM, 2026-12-12](https://x.com/pCwOrM/status/2131711459079901243) – Release v0.4.0: self-rating labels removed; parser audits of the Official Gazette 2022–2026 and of six UN and Council of Europe PDFs added; credits other Turkish and Lean law projects.
- Post: [@pCwOrM, 2026-12-12](https://x.com/pCwOrM/status/2131835406840639602) – Release v0.5.0 after a day of outside review: tight bounds proved for combining four-valued readings; another author's citation graph of 5,144 Turkish acts (59,783 citations, 1,174 broken references) wired in; the treaty module re-done after an outside issue, with 205 cross-references in six UN and Council of Europe PDFs checked and page furniture stripped from the text layer.
- Post: [@pCwOrM, 2026-12-21](https://x.com/pCwOrM/status/2135061094292934993) – Release v0.6.0, as linked by the author in issue #16.
- First seen 2026-12-11, last checked 2026-12-28.

<a id="germany-kreh"></a>
### gesetz-lean: German law as definitions and theorems

- **Who:** KarstenKreh (GitHub)
- **Jurisdiction / domain:** Germany – German statutes, legal consequences as checked theorems
- **Corpus:** German statutes. Size: 9 Lean files (0.1 MB). Official source: yes.
- **Repository:** https://github.com/KarstenKreh/gesetz-lean – licence Apache-2.0, created 2026-12-10, last commit 2026-12-10, 31 commits, 1 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: see README. Status: Workflow 'CI' (ci.yml) on push, pull_request and schedule runs leanprover/lean-action; latest run on main 14 Dec 2026 (schedule, run 49411846199) failed; earlier push runs passed (checked 16 Dec 2026). Verdict: CI failing on scheduled check (earlier push runs passed).
- **Techniques:** calc-properties (consequences as checked theorems)
- **Approach (B, L3 (small)):** Different from the corpus-wide German audits: norms as definitions and legal consequences as checked theorems (route B/C style, small scale).
- First seen 2026-12-11, last checked 2026-12-16.

<a id="philippines-rpc"></a>
### ph-law-lean: the Revised Penal Code of the Philippines as a Lean program

- **Who:** lxsmnsyc (GitHub)
- **Jurisdiction / domain:** Philippines – Revised Penal Code (Act No. 3815, 1930) with 83 amending laws; penalty rules and the Indeterminate Sentence Law; 1987 Constitution
- **Corpus:** 78 dated versions of the Penal Code 1932–2022, 379 articles; amendments replayed. Size: 74 Lean files (1.3 MB). Official source: no (Lawphil and Wikisource; the README says the repository is not an official edition).
- **Repository:** https://github.com/lxsmnsyc/ph-law-lean – licence MIT, created 2026-12-11, last commit 2026-12-15, 344 commits, 2 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build; uv run pytest; tools/audit.sh (no sorry, no native_decide, no custom axioms). Status: no CI runs. Verdict: not built; no CI.
- **Corpus and faults (as reported):** 379 articles (2022 version); n/a references checked; 138 faults proved in Lean; n/a confirmed genuine; 105 found by reading. Basis: README of 2026-12-15 (commit 82658e7), findings summary. 243 findings in 29 files: 138 proved by a Lean theorem and 105 by human reading, now including model and history categories; the README says no lawyer reviewed the readings.
- **Techniques:** versions (kernel replays 83 amending laws from 1930 text); calc-properties (penalty and indeterminate-sentence functions with proved properties); source-fidelity (quotes checked against dated article text); proved-vs-read (findings table separates Lean from human reading)
- **Approach (B, L3):** Amendment replay proved in the kernel, plus penalty computation as functions with proved properties; a cite checker fails the build on a wrong quote. Findings split into proved (47) and read (38).
- First seen 2026-12-12, last checked 2026-12-15.

<a id="us-san-francisco"></a>
### Lean San Francisco Law: audit of municipal code sources and citations

- **Who:** CyrusNuevoDia (GitHub)
- **Jurisdiction / domain:** United States (San Francisco) – San Francisco municipal code and Board of Supervisors ordinances; election digest rules
- **Corpus:** Municipal code index and body text, compiled locally from downloaded sources. Size: 88 Lean files (1.3 MB). Official source: yes (publisher and Board register).
- **Repository:** https://github.com/CyrusNuevoDia/lean-san-francisco-law – licence none stated, created 2026-12-09, last commit 2026-12-09, 14 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.33.1; Mathlib: no. Build: lake build; lake exe sf-law case .... Status: no CI runs. Verdict: not built; no CI.
- **Corpus and faults (as reported):** n/a source disagreements; n/a references checked; n/a faults proved in Lean; n/a confirmed genuine; 2 found by reading. Basis: AUDIT.md of 2026-12-09. Two confirmed disagreements between sources and 14 unresolved heading and anchor mismatches.
- **Techniques:** differential (ordinance numbers checked against publisher and Board register); in-force (effective versus operative dates of ordinances); calc-properties (selected clauses as executable rules on facts)
- **Approach (B, L3 (small)):** Separates index, body compiler and executable rules; checks ordinance numbers together with Board file numbers and effective dates, and models selected clauses as executable rules on facts. Same author on this map: lean-toronto-law.
- **To do:** No LICENSE file.
- First seen 2026-12-12, last checked 2026-12-12.

<a id="germany-normvm"></a>
### NormVM: German federal statutes, Lean proofs and Rust evaluators

- **Who:** KhalilouKarl (GitHub)
- **Jurisdiction / domain:** Germany – All German federal statutes (structure); tax, transfer, insolvency, corporate, regulatory and state-holiday rules modelled
- **Corpus:** 6,153 federal statutes, 102,333 active norms. Size: 43 Lean files (1.4 MB). Official source: yes (gesetze-im-internet XML).
- **Repository:** https://github.com/KhalilouKarl/normvm – licence EUPL-1.2 (code), CC-BY-4.0 (data), created 2026-12-10, last commit 2026-12-24, 472 commits, 0 stars
- **Replication:** Lean not stated; Mathlib: no. Build: see README; CI also runs Z3 checks. Status: Workflow 'NormVM Public CI' (ci.yml), push to main, run 2026-12-12: success incl. lean-kernel job (blind-verify.yml failing is manual-only and separate) (CI judge, 12 Dec 2026). Verdict: CI green.
- **Techniques:** ref-resolve (reference graph of 6,153 statutes audited); calc-properties (tax and transfer rules with Lean proofs); differential (Lean models paired with Rust/WebAssembly evaluators); open-texture (abstains on balancing norms, listed explicitly)
- **Approach (B, L3 (selected domains)):** Whole-corpus XML diagnostics of the reference graph plus Lean proofs paired with integer Rust/WebAssembly evaluators for selected domains; explicitly abstains on judicial balancing norms (28.87%).
- First seen 2026-12-12, last checked 2026-12-12.

<a id="ecuador-montecristi"></a>
### Montecristi.lean: Ecuador's 2008 Constitution as executable rules

- **Who:** Daniel Sánchez (GitHub dsanchezp18)
- **Jurisdiction / domain:** Ecuador – Constitution of 2008 (ages, majorities, deadlines, seat formulas, amendment procedures); Labour Code
- **Corpus:** All 444 articles of the Constitution in a coverage ledger: 241 formalised, 203 marked as having no computable rule; text rebuilt from 22 Registro Oficial amendments. Size: 61 Lean files (0.6 MB). Official source: yes (Registro Oficial).
- **Repository:** https://github.com/dsanchezp18/montecristi-lean – licence MIT, created 2026-12-10, last commit 2026-12-26, 483 commits, 10 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build. Status: GitHub Actions: Build = success. Verdict: CI green.
- **Techniques:** calc-properties (articles as definitions with theorems over all inputs); source-fidelity (486 quotes checked word for word, mutation-tested); open-texture (65 interpretive choices numbered and cited in code); versions (current text rebuilt from 22 official amendments)
- **Approach (B, L3):** Each article with a computable rule is a Lean definition carrying the verbatim text in its docstring, with theorems over all inputs; 346 theorems, quotes checked word for word with a mutation test of the comparator, and 65 interpretive choices numbered in a log and cited in the code. Checked against reality: the seat formula gives 128 for the 2025 Assembly where the electoral authority assigned 130.
- **To do:** Repo renamed from leyes-ecuador-lean to montecristi-lean (old URL redirects).
- Source: [Write-up in Spanish.](https://danielstats.io/posts/spa/leyes-ecuador-lean/leyes-ecuador-lean.html)
- Source: [Submitted by the author as an issue on this map (11 Dec 2026).](https://github.com/lszoszk/lean-law-map/issues/3)
- First seen 2026-12-12, last checked 2026-12-17.

<a id="india-evidence-explorer"></a>
### Indian Laws in Lean: Constitution & RTE Act in Akoma Ntoso, LegalRuleML and Lean 4

- **Who:** Prajwal DSouza (GitHub prajwalsouza)
- **Jurisdiction / domain:** India – Selected provisions of the Constitution of India (parliamentary quorum, citizenship, equality, freedoms, GST) and Right to Education Act s. 4
- **Corpus:** Selected articles of the Constitution of India (10 Sept 2026 PDF) and Right to Education Act s. 4, each aligned across Akoma Ntoso, LegalRuleML and Lean 4. Size: 54 Lean files (0.6 MB); source-linked three-format explorer. Official source: yes (Legislative Department PDF page citations in SOURCES.md).
- **Repository:** https://github.com/prajwalsouza/indian-laws-in-lean – licence none (no LICENSE file), created 2026-12-10, last commit 2026-12-11, 8 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.19.0; Mathlib: no. Build: standalone Lean modules under examples/checked-formats/. Status: GitHub Pages deployment only; no Lean build workflow in CI. Verdict: not built; no Lean CI.
- **Techniques:** procedure (models Art. 100 parliamentary quorum, casting votes and seat vacancy); three-valued (Finding.unknown and QuorumFinding.unresolved prevent silent defaults); source-fidelity (links each rule to official PDF page and Akoma Ntoso XML)
- **Approach (B, L3):** Links each modelled provision across three side-by-side representations — Akoma Ntoso source text, LegalRuleML conditions and Lean 4 executable functions — with explicit three-valued Finding (yes / no / unknown) and unresolved authority states so missing facts or statutory overrides are never defaulted silently.
- Source: [Interactive Evidence Explorer (GitHub Pages).](https://prajwalsouza.github.io/indian-laws-in-lean/)
- First seen 2026-12-12, last checked 2026-12-12.

<a id="korea-kr-law-atlas"></a>
### kr-law-atlas: Korean Capital Markets Act 3-tier graph & dual-model Lean 4 rules

- **Who:** rnlwpql0928-ui (GitHub)
- **Jurisdiction / domain:** Republic of Korea – Financial Investment Services and Capital Markets Act (Act, Enforcement Decree and Enforcement Rule)
- **Corpus:** 3-tier statute graph (12,803 nodes, 12,435 edges, 0 unparsed) from law.go.kr; 524 provisions encoded as L3 conditions across Act, Decree and Rule. Size: 12,803 graph nodes; 524 L3 provisions; 129 Lean files (1.6 MB). Official source: yes (National Law Information Center law.go.kr).
- **Repository:** https://github.com/rnlwpql0928-ui/kr-law-atlas – licence MIT (code) / CC0-1.0 (Lean files and data), created 2026-12-10, last commit 2026-12-20, 5 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.35.0; Mathlib: no. Build: cd tools/lawgate && cargo test && cd slice/lean && lake build. Status: no GitHub Actions workflow. Verdict: not built; Rust gate checks SHA-256, numbers and examples.
- **Corpus and faults (as reported):** n/a articles (layers counted separately); n/a references checked; n/a faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-14. The README now has three layers: a Capital Markets Act depth layer (1,020 places moved across three tiers, 12,435 edges), a central breadth layer (5,254 laws, 196,492 articles) and local ordinances (1,466, from 245 local governments). All findings are review-pending candidates: 5,023 central (2,498 proved, 2,525 mechanical) and 1,400 in ordinances (1,249 proved, 151 mechanical); no single total. Samples: misreading 5 of 350 in the depth layer, false positives 1 of 30 (central) and 0 of 30 (ordinances). Central-law Lean compilation is not complete; no conclusions of illegality are drawn.
- **Techniques:** source-fidelity (Rust lawgate verifies SHA-256, every number and qualifier excerpt per article); differential (two independent LLM families formalise each article and compare outputs); proved-vs-read (keeps build consistency apart from reading fidelity (sample error 2/170)); llm-extraction (dual-model rule extraction gated by Rust verifier and source excerpts)
- **Approach (B, L3):** Combines a Rust 3-tier statute-delegation graph with a 7-gate verification pipeline (lawgate): zero sorry/axioms, per-article SHA-256 against law.go.kr, verbatim number/period checks, positive and negative examples, qualifier excerpts, independent dual-model Lean formalisation (Alt/*.lean) to catch misreadings, and ≤5% sample error rate. Credits lexifina/lean-us-law and CodeBBakGoSu/krlaw.
- First seen 2026-12-12, last checked 2026-12-21.

<a id="israel-matanpaul"></a>
### lean-israel-law: Israeli legislation citation checks and four benefit and tax calculators

- **Who:** matanpaul (GitHub)
- **Jurisdiction / domain:** Israel – 6,239 Israeli instruments: citation checks; calculators for child allowance, pension seniority, income support, tax credits; pension reform bill model
- **Corpus:** Open law book on Hebrew Wikisource (revision 2026-12-01) cross-checked with the Knesset registry; mostly Hebrew. Size: 6,239 instruments; 130,628 numbered sections; 71 .lean files. Official source: no (volunteer Wikisource text, registry used for status).
- **Repository:** https://github.com/matanpaul/lean-israel-law – licence MIT, created 2026-12-12, last commit 2026-12-29, 18341 commits, 6 stars
- **Replication:** Lean leanprover/lean4:v4.23.0; Mathlib: no. Build: lake build IlLaw; lake env lean on calculator checks; 64 reference proof files. Status: CI: success on latest runs (earlier failure the same morning). Verdict: medium size; CI green; site and Hebrew/English reader.
- **Corpus and faults (as reported):** 6,239 instruments; 185,252 references checked; n/a faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-16 (commit 1743472). Of 88,795 internal and 96,457 title lookups, Lean flags 87 unmatched sections and 4,610 unresolved citations; Python-checked lists add other counts. The README calls failed lookups leads for review, not confirmed errors; 811 ambiguous references are excluded. Update 23 Dec: a separate Z3 search leaves 13 rule pairs open as possible conflicts; the author does not call them confirmed.
- **Techniques:** ref-resolve (Lean kernel checks section and title lookups with schedule-aware matching); in-force (citations to repealed or expired laws listed from registry status); calc-properties (child allowance and pension seniority proved monotone and capped); differential (browser calculator compared with a table checked by Lean); numbering (repeated section numbers under one heading reported); conflicts (Z3 searches rule pairs for opposite outcomes; Lean checks the examples)
- **Approach (B, L3):** Lean checks citation lookups (section and location) over the whole collection and proves properties of four 2026 calculators, such as monotonicity and caps. Further reference checks are in Python. Wikisource source is unofficial; mismatches are leads.
- **To do:** Old-age pension model is an AI-written draft awaiting human review (per README). Text source is Wikisource, not the official database.
- Source: [Project site (Hebrew and English)](https://matanpaul.github.io/lean-israel-law/)
- Source: [Z3 rule-discovery report](https://matanpaul.github.io/lean-israel-law/discovery.html)
- Post: [@shareyourgold, 2026-12-12](https://x.com/shareyourgold/status/2131777624276193340) – Outside contributor proposes a pull request with a read-only MCP server so that agents can search the laws and findings with a link to the source.
- Post: [@lederman_nadav, 2026-12-16](https://x.com/lederman_nadav/status/2133142271570903164) – Contributor (Hebrew) points to the Open Law Book project by kaminskypavel and asks what this one adds.
- Post: [@MatanPaul, 2026-12-16](https://x.com/MatanPaul/status/2133061026560229606) – Community growth: 17 more laws and 821 new contributor tasks (1,095 open); in one day drafts rose from 112 to 402 rules and 22 laws.
- Post: [@MatanPaul, 2026-12-17](https://x.com/MatanPaul/status/2133353171234021711) – Request for comments before adding case law: when should a court ruling change a computed outcome, and how to separate binding holdings from minority opinions.
- Post: [@MatanPaul, 2026-12-17](https://x.com/MatanPaul/status/2133454228400308317) – Thread on a contributed Sale Law s. 29 rule: the proof passed although the rule conflated not yet refused with time to refuse expired; a pilot on a Supreme Court ruling found 18 matches, one of them the petitioners argument.
- Post: [@MatanPaul, 2026-12-18](https://x.com/MatanPaul/status/2133800280567447883) – Daily summary: 475 community pull requests merged; rules grew from 737 to 1,191 across 38 laws; a parser fix recovered 31 valid references.
- Post: [@MatanPaul, 2026-12-21](https://x.com/MatanPaul/status/2134902286585569615) – Update thread: 306 more pull requests (305 from the community); rule drafts grew from 1,191 to 1,418, 227 of them from 36 laws (57 from the Consumer Protection Act); 799 new tasks on insolvency, court fees and workers' rights; one pull request can now cover several consecutive sections.
- Post: [@MatanPaul, 2026-12-21](https://x.com/MatanPaul/status/2134902289261535252) – Same thread: a contributor fixed a tenancy rule that ignored whether the defect still existed after a late repair; all Lean checks had passed before the fix. 9,756 examples are checked in Lean; the author asks which examples are missing and invites lawyers.
- Post: [@MatanPaul, 2026-12-22](https://x.com/MatanPaul/status/2135245548487942407) – Day summary (in Hebrew): 166 pull requests merged, 540 sections modelled that day, 24 contributors, 1,958 section drafts checked in Lean; contributors can now take batches of 1, 5 or 10 sections; local MCP extended so agents can claim and submit tasks; 1,966 new tasks on land and planning law; human review still needed to match the statutory text.
- Post: [@MatanPaul, 2026-12-23](https://x.com/MatanPaul/status/2135588751900639664) – Thread (in Hebrew): a web workspace lets volunteers contribute without Git, and a Z3 search over 1,958 section drafts found 83 rule pairs with opposite outcomes: 38 cannot apply together, 32 are settled by coded priority rules, 13 stay open on 7 legal questions. The author asks lawyers whether these are real contradictions or modelling errors.
- Post: [@MatanPaul, 2026-12-24](https://x.com/MatanPaul/status/2135963920875889041) – Day summary (in Hebrew): 252 pull requests merged, 249 more sections modelled, 2,397 section drafts. A boundary test showed the severance rule for a parent who resigns within nine months of birth counted only whole months; it was one of 44 modelling errors fixed that day, after 13,350 examples and 9,449 one-fact comparisons with Z3 and Lean.
- Post: [@MatanPaul, 2026-12-25](https://x.com/MatanPaul/status/2136359264612757572) – Thread on the nine-month resignation rule: the proofs were valid, yet the model missed a day because it counted whole months. Reports 1,594 more modelled sections in a day and 3,991 section drafts in all.
- First seen 2026-12-12, last checked 2026-12-29.

<a id="china-yezilong"></a>
### china-law-lean (Yezilong11): Chinese statutes as linter with proof certificates and a norm inventory

- **Who:** Yezilong11 (GitHub)
- **Jurisdiction / domain:** China – 107 versions of national laws (Constitution, Criminal Law, Civil Code, Company Law, Legislation Law and others): numbering, cross-references, dates, versions; norm inventory; administrative-penalty procedure study
- **Corpus:** Official law DOCX files from the national database, converted to structured data with source hashes. Size: 107 versions; 9,069 articles; 222 .lean files. Official source: yes (official DOCX).
- **Repository:** https://github.com/Yezilong11/china-law-lean – licence MIT, created 2026-12-11, last commit 2026-12-15, 273 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.35.0; Mathlib: no. Build: Python 3.11 pipeline plus lake build (see README). Status: no CI runs; not built. Verdict: early MVP; 858 data theorems and 7 mutation tests per README.
- **Corpus and faults (as reported):** 107 law versions; 946 references checked; 0 faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-12 (commit c929f1c). 934 of 946 explicit references resolved; 79 items flagged for review and none counted as errors; a later redesign reports 0 data-consistency errors and 40 old artefact examples no longer reproducing.
- **Techniques:** numbering (handles inserted article numbers as separate keys; continuity proved); ref-resolve (934 of 946 explicit references resolved; unresolved ones proved missing); versions (several dated versions of major laws held and compared); procedure (penalty procedure state machine with 13 theorems); llm-extraction (18,046 extracted norms all marked pending)
- **Approach (B, L2):** Linter with Lean certificates for numbering, references, dates and versions, plus an extracted norm inventory marked pending. A state machine for the administrative-penalty procedure carries 13 theorems. Project states that proofs do not cover legal correctness.
- **To do:** Re-audit after semantic redesign on 2026-12-12; 67 files had no article tree (flagged).
- First seen 2026-12-12, last checked 2026-12-15.

<a id="switzerland-finma-jyrki"></a>
### SwissLaw: Swiss federal law in Lean, deep on financial-market supervision with calculators and test vectors

- **Who:** jyrkialakuijala (GitHub)
- **Jurisdiction / domain:** Switzerland (federal) – Federal Constitution plus 37 acts, FINMA ordinances and 32 FINMA circulars: capital, liquidity, client segmentation, double majority, citation checks, dated phase-ins for 2027 and 2029
- **Corpus:** Fedlex consolidated texts (German cited verbatim in doc comments); texts under 10 MB kept in the repo, structural XML downloaded. Size: 37 acts; 32 circulars; 151 .lean files. Official source: yes (Fedlex).
- **Repository:** https://github.com/jyrkialakuijala/swiss-law-lean – licence Apache-2.0, created 2026-12-09, last commit 2026-12-15, 187 commits, 4 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build; tools/audit.sh (no sorry, admit or native_decide; standard axioms only); README says library checks in seconds. Status: Workflow 'CI' (ci.yml), push and pull_request, runs lake build and an audit; latest completed run on main 15 Dec 2026: failure (run 49445588210; the run of 14 Dec succeeded) (29 Dec 2026). Verdict: calculators checked against about 2,000 generated vectors; last CI run failed.
- **Techniques:** calc-properties (capital, liquidity and majority rules as decidable calculators); differential (JavaScript calculators compared with Lean on about 2,000 cases); ref-resolve (circular citations checked against the law they apply); versions (rules as in force and as on 1 January 2027 and 2029); source-fidelity (every quotation checked to occur in the source texts)
- **Approach (B, L3):** Independent of the whole-statute audits: depth in one field. Decidable rules as calculators, JavaScript versions tested against Lean-generated vectors, mutation tests, dated future versions, a citation checker for documents and circulars. Legal assessments are inputs, not decided.
- **Copied by:** italy-jyrki, spain-jyrki
- **To do:** Repository renamed from swisslaw-lean to swiss-law-lean. README also names mancap314/swiss-law-audit, logged as a separate entry.
- Source: [Project site: explorer, calculators, findings](https://jyrkialakuijala.github.io/swisslaw-lean/)
- Source: [Related project, covered by entry switzerland-federal](https://github.com/swissspidy/lean-ch-law)
- Post: [@jyzg, 2026-12-12](https://x.com/jyzg/status/2131574439221633273) – Points to two Swiss repos (lean-ch-law and the author's own swisslaw-lean) in a thread on the Legalese list.
- First seen 2026-12-12, last checked 2026-12-29.

<a id="korea-ntfa-krlaw-verify"></a>
### krlaw-verify: Korean Framework Act on National Taxes (with decree and rules) accounted article by article, with calendar and cross-article theorems

- **Who:** hediwg13 (GitHub)
- **Jurisdiction / domain:** Republic of Korea – National Tax Framework Act, its Enforcement Decree and Enforcement Rules: time limits, additional taxes, refund claims, rewards
- **Corpus:** Three-tier bundle of the Act, Decree and Rules, pinned to a dated commit of an open Korean statute repository. Size: 357 articles (964 paragraphs, 909 items); 5 Lean files. Official source: indirect (community statute repository, not the official portal).
- **Repository:** https://github.com/hediwg13/krlaw-verify – licence none stated, created 2026-12-10, last commit 2026-12-16, 26 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build in lean/; Python (uv) needed for inventory and tests. Status: only a GitHub Pages workflow runs; no Lean build in CI; not built here. Verdict: small and plausible to build; not built; no Lean CI.
- **Corpus and faults (as reported):** 357 articles (Act, Decree, Rules); n/a references checked; n/a faults proved in Lean; n/a confirmed genuine; 2 found by reading. Basis: README of 2026-12-10. README reports two surviving reference defects found by the structure and reference audit (a citation of a deleted provision and an outdated statute title); it does not say Lean proves them. Only 4 articles are formalised in full and 13 in part.
- **Techniques:** calc-properties (calendar, penalty caps and reward bands proved for all inputs); differential (Lean oracle against JavaScript calculator, 16 vectors); conflicts (competing penalty rules in Art. 48(2) shown disjoint or confluent); source-fidelity (text pinned to one dated commit of the source repository)
- **Approach (B, L3):** Executable rule models for 17 of 357 articles: Civil-Code style calendar arithmetic, deadline roll-over, penalty caps and reward bands, 29 theorems; a Lean oracle is compared with a JavaScript simulator on 16 vectors. The other articles are only inventoried.
- **To do:** No LICENSE file; the 234 articles marked structure-and-delegation audit and the 106 out of scope have no Lean model.
- Source: [Web report](https://hediwg13.github.io/krlaw-verify/)
- First seen 2026-12-12, last checked 2026-12-16.

<a id="brazil-tax-reform-kalbornoz"></a>
### br-tax-lean: formal audit of Brazilian federal tax law, starting from the consumption tax reform (LC 214/2025), 315 theorems

- **Who:** kalbornoz-vibe (GitHub)
- **Jurisdiction / domain:** Brazil (federal) – Consumption tax reform: non-cumulative credit, split payment, presumed credit, transition from PIS/COFINS, real estate, fuels, health plans, free-trade zones, financial services
- **Corpus:** Consolidated Planalto HTML parsed into stable-ID nodes; selected articles extracted by theme. Size: 763 federal norms, 155,582 nodes; 315 theorems. Official source: yes (Planalto consolidated texts).
- **Repository:** https://github.com/kalbornoz-vibe/br-tax-lean – licence MIT, created 2026-12-09, last commit 2026-12-26, 7 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.16.0; Mathlib: no. Build: cd lean && lake build (12 modules). Status: Workflow 'ci' (ci.yml) on push and pull_request runs lake build and an axiom check; latest run on main 26 Dec 2026 succeeded (run 51960863952). Verdict: CI green.
- **Corpus and faults (as reported):** 155,582 provision nodes (763 norms); n/a references checked; n/a faults proved in Lean; n/a confirmed genuine; 1 found by reading. Basis: README of 2026-12-26. The first version listed 101 drafting defects. After a parser review the project says almost all were extraction artefacts, which the language model had explained as defects of the law; the repeated triage of the first 14 norms leaves 1 finding in the legal text and 32 artefacts. The other norms were not triaged. The 315 theorems hold for the model, and the legal review is in progress.
- **Techniques:** calc-properties (315 theorems over credit, split payment and rounding for all inputs); conflicts (five loophole theorems on interacting articles); llm-extraction (defect candidates triaged by a language model in Python)
- **Approach (B, L3):** Integer (cents and basis-point) models of credit, split payment and transition rules, scanned exhaustively by #eval and then proved for all values as theorems. Defect hunting in the corpus uses rules plus LLM triage in Python, outside Lean.
- **To do:** README notes reference rates are illustrative and several premises lie outside the corpus.
- First seen 2026-12-12, last checked 2026-12-27.

<a id="el-salvador-tax-jnmarti"></a>
### Legislación tributaria de El Salvador en Lean 4: Tax Code, Income Tax Law and regulations, with fault audit, date queries and rule models

- **Who:** jnmarti (GitHub)
- **Jurisdiction / domain:** El Salvador – Tax Code (D.L. 230), Income Tax Law (D.L. 134), VAT, and the Code's implementing regulation; historical 2009 compilations plus later reforms to 2025
- **Corpus:** PDF compilations sent to the OAS, transcribed with page and line, hash recorded; later reforms added by decree. Size: 324 Code articles with 1,572 clauses; 151 Income Tax Law entries; 64 Lean files (0.6 MB). Official source: partly (official compilations via the OAS; reforms from decrees).
- **Repository:** https://github.com/jnmarti/lean-tax-sv – licence none stated, created 2026-12-08, last commit 2026-12-11, 73 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build and lake exe auditar, revisar, actualizar, reglamentos. Status: GitHub Actions 'Lean tax audit' succeeded and compares output with a frozen report; not built here. Verdict: CI green.
- **Corpus and faults (as reported):** 324 Code articles; n/a references checked; n/a faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-10. README lists 22 historical findings, re-checked against later decrees in a second phase, and says Lean checks the formalised reasoning while the findings still need legal review. It does not state how many are proved faults. Coverage is partial and does not certify current law.
- **Techniques:** ref-resolve (express references to Code articles and lettered items checked); versions (queries select the table in force on a date); conflicts (search for opposing mandates and differing fine bands); three-valued (fact evaluation returns true, false or none); source-fidelity (PDF hash and line-level transcript for each clause)
- **Approach (B, L3):** Propositional rule models with explicit unknown outcomes, deadline and penalty calculators in exact rationals, and executables that audit references and search for conflicting mandates and fine amounts. Reforms are compared by date; coverage is stated as partial.
- **To do:** No LICENSE file; the post-2009 corpus is incomplete.
- First seen 2026-12-12, last checked 2026-12-13.

<a id="japan-atlassupport-jp-law-lint"></a>
### Japanese law inspection: e-Gov references, pairwise rule conflicts and a bill-lint model for the Labour Standards Act break rule

- **Who:** andoseiryu-atlassupport (GitHub)
- **Jurisdiction / domain:** Japan – e-Gov statutes: reference targets, definition differences, numeric and duty conflicts; draft-amendment check on Labour Standards Act Art. 34 (breaks)
- **Corpus:** e-Gov bulk XML as of 10 Dec 2026; articles, paragraphs and items indexed in Python. Size: 3 Lean files; results in JSON. Official source: yes (e-Gov).
- **Repository:** https://github.com/andoseiryu-atlassupport/jp-law-lean – licence none stated, created 2026-12-10, last commit 2026-12-24, 6 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.19.0; Mathlib: no. Build: python run.py report, which calls Lean. Status: only a Pages workflow rendering the report; no Lean CI; not built here. Verdict: small; not built; no Lean CI.
- **Techniques:** ref-resolve (reference target present, missing or deleted in index); conflicts (pairs of norms checked for a shared fact set); deontic-types (duty, prohibition, permission norm kinds); defeasibility (requires and exceptIf facts switch a rule off)
- **Approach (B, L3):** Small Lean core: reference existence and deleted-status check, and a rule-pair checker (duty, prohibition, permission, numeric bounds, with preconditions and exceptions). The demonstrated case is a fictional cap of 55 minutes that conflicts with the 60-minute break floor. Extraction is Python pattern matching.
- **To do:** Rule extraction is limited to fixed phrases; most provisions with provisos are deferred. Licence not stated; borrowed Lexifina code is CC0.
- Source: [Public inspection report](https://andoseiryu-atlassupport.github.io/jp-law-lean/)
- First seen 2026-12-12, last checked 2026-12-12.

<a id="bangladesh-statemachinebd"></a>
### StateMachineBD: the Constitution of Bangladesh as a two-track state machine with product-automaton conflict checks, tax cliffs and print defects

- **Who:** Farhan Zarif (GitHub Faustus-Faber)
- **Jurisdiction / domain:** Bangladesh – Constitution 1972 to 2026: gazette text and court-in-force text as two tracks, judicial overrides, a hypothetical July Charter reform, central statutes cited by the Constitution, Finance Ordinance 2025 minimum tax
- **Corpus:** Official PDF and bdlaws portal text anchored by verbatim quotes; Bengali Act 957 consulted for Art. 153(3). Size: 173 provisions; 106 footnotes; 46 Lean files (1.5 MB). Official source: yes (bdlaws portal, official PDF; hashes given).
- **Repository:** https://github.com/Faustus-Faber/StateMachineBD – licence Apache-2.0 (LICENSE file; GitHub shows NOASSERTION), created 2026-12-10, last commit 2026-12-10, 7 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: reproduce.ps1 runs eight stages (Lean, Z3, TLA+, CUDA, Node); lake project in lean/. Status: no CI runs; README claims are self-reported. Verdict: not built; no CI.
- **Corpus and faults (as reported):** 173 provisions (dual track); 62 references checked; 25 faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-12. 62 landing cross-references with none dangling; 25 verbatim print defects (22 in the body, 3 in footnotes); drifts split into 10 judicial overrides, 13 print typos and 1 stayed appeal. Not checked by a lawyer.
- **Techniques:** conflicts (six product automata for provision collisions, emptiness proved after reform); versions (gazette versus court-in-force tracks and a compiled reform bill); multilingual (Art. 7A(3) Bengali wording compared with English text); source-fidelity (quote anchors tie automata to verbatim constitutional bytes); calc-properties (tax cliffs and 233/350 supermajority arithmetic proved)
- **Approach (B, L3):** Constitutional pairs compiled into product automata whose emptiness is proved before and after a reform. Tracks model gazette and court-in-force text; cases prove tax cliffs, a supermajority trap and 25 verbatim print defects.
- **To do:** Strong self-reported claims (five-engine parity, mutation kill rate, GPU simulation) not checked here; the non-Lean engines are outside scope. The quote anchors use a date of 2026-12-16.
- Source: [Live studio (web app)](https://statemachinebd.vercel.app)
- First seen 2026-12-12, last checked 2026-12-12.

<a id="austria-devskale-bvergg"></a>
### AustrianLegalLean: public procurement thresholds of BVergG 2018 proved against archived RIS text, with reference checks in four federal laws

- **Who:** devskale (GitHub)
- **Jurisdiction / domain:** Austria (federal) – BVergG 2018 sections 12 to 16 (thresholds, value estimation, lots) with threshold notices; structure and references of BVergG 2018, BVergGKonz 2018, BVergGVS 2012 and the Civil Code (ABGB)
- **Corpus:** Consolidated federal law from the RIS open data API, archived with SHA-256 manifest; quotes checked against the XML. Size: 4 laws and 5 notices; 3,641 RIS XML documents; 77 statements (55 modelled, 22 documented only); 18 Lean files (0.6 MB). Official source: yes (RIS, informative consolidated version).
- **Repository:** https://github.com/devskale/lean4austrianlaw – licence Apache-2.0, created 2026-12-10, last commit 2026-12-28, 64 commits, 1 stars
- **Replication:** Lean leanprover/lean4:v4.19.0; Mathlib: no. Build: lake build, then scripts/verify.sh (axioms, sources, inventories, reports). Status: Pages workflow runs the full verify script and passed on the last runs. Verdict: CI green.
- **Corpus and faults (as reported):** 16 laws checked for structure and references; 4,518 references checked; 6 faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-25 (commit 4514661). 4,518 inner references in 15 laws checked; six have no target in force, proved: three in the Civil Code (sections 870, 904, 953), two in the Tenancy Act (37, 59) and one in the Carinthian building code (7). Of 180 recorded statements on procurement and tenancy law, 148 are modelled and 32 only documented. A sixteenth law was added on 25 Dec; the README still gives the reference count for 15.
- **Techniques:** calc-properties (range exhaustive, exclusive and monotone in the estimated value); three-valued (results are sure or open when readings are unsettled); source-fidelity (SHA-256 manifest; every quote checked against archived XML); ref-resolve (3,652 internal references checked in four laws); versions (thresholds change on the day each notice applies)
- **Approach (B, L3):** Threshold table, upper or lower range, estimation rules and lots proved for all values; 36 cases and 10 lot cases checked by decide, with sure and open verdicts. Source quotes and numbers are cross-checked in Python.
- **To do:** Content coverage is narrow (sections 12-16). Axioms used: propext, Quot.sound and Classical.choice. No LICENSE file.
- Source: [Project website generated from the reports](https://devskale.github.io/lean4austrianlaw/docs/site/)
- First seen 2026-12-12, last checked 2026-12-29.

<a id="mexico-fiscalisto"></a>
### Fiscalisto: Mexican tax and labour law formulas and a corpus audit, proved in Lean 4

- **Who:** fiscalisto (GitHub; the README names the company Fiscalisto)
- **Jurisdiction / domain:** Mexico (federal and the 32 states) – Income tax tariff and employment subsidy 2026, payroll and social security contributions, VAT, dividends, severance and bonuses, 40-hour week reform, CFDI rounding; audit of state tax laws
- **Corpus:** Calculators mirrored from the authors' web app, plus a table audit of 180 official legal texts including 32 state tax laws and codes. Size: 18 Lean files (0.1 MB); 16 modules, 105 theorems per README. Official source: partly (official texts audited; formulas copied from the authors' own app code).
- **Repository:** https://github.com/fiscalisto/leyes-mexico-lean – licence MIT, created 2026-12-10, last commit 2026-12-10, 6 commits, 1 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build (seconds); lake env lean Audit.lean prints axioms. Status: CI green: Lean build plus a script rejecting sorry, native_decide and axiom. Verdict: CI build passes (5 recent runs successful).
- **Corpus and faults (as reported):** 180 official legal texts covered (README); n/a references checked; n/a faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-12. README says 180 texts and 105 theorems; the repo description says 122 laws and 91 theorems and a code comment says 108 instruments, so counts differ between places. Findings are stated as dead zones and rule contradictions, no fault count given.
- **Techniques:** calc-properties (a one-centavo raise cuts net pay; proved for tariff tables); conflicts (40-hour week reform vs transitional provision, contradiction in 2028-2029); source-fidelity (audit table of official instruments with article counts)
- **Approach (B, L3):** Tax tables and payroll rules in exact centavo integer arithmetic with theorems on cliffs, dead zones and monotonicity; a corpus-audit module holds per-state counts; one module contrasts two statutory regimes in a transition period.
- **To do:** Counts inconsistent between description, README and code comments; formulas mirror the authors' app code, not an independent calculator.
- First seen 2026-12-12, last checked 2026-12-12.

<a id="lawdiff-hhr2449"></a>
### LawDiff: semantic diff of two versions of a calculable rule set, with Lean-checked change reports

- **Who:** hhr2449 (GitHub)
- **Jurisdiction / domain:** China (income tax cases) and France (disability allowance case); synthetic benefit case; not tied to one jurisdiction – Amendments to computable rules: how a change alters outcomes per case. Cases: China 2018 wage income tax, 2023 infant-care deduction (date audit), French AAH 2023 transition, synthetic subsidy
- **Corpus:** Rule trees written by hand from cited legal sources per case, with case source notes in the repo. Size: 30 Lean files (0.2 MB); 22 commits. Official source: yes (sources cited per case in cases/real).
- **Repository:** https://github.com/hhr2449/LawDiff – licence None, created 2026-12-10, last commit 2026-12-11, 22 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.24.0; Mathlib: no. Build: lake build; lawdiff-eval executable for the evaluation batch. Status: no CI runs; not built here. Verdict: not built; no CI.
- **Techniques:** versions (old and new rule sets compared case by case); calc-properties (report proved to cover all changed inputs, unbounded integers); defeasibility (priority head rules and protective rules masked in diff)
- **Approach (B, L3):** Old and new rules are decision trees over integer inputs; Lean proves the generated change report covers exactly the cases where the outcome changes, and that simplifications keep content. Case audits show where a date error changes tax or benefit amounts.
- **To do:** Research prototype; README marks several stages as awaiting sources (final rounding rules, French household resource data). README is in Chinese. No licence.
- First seen 2026-12-12, last checked 2026-12-12.

<a id="india-leanita"></a>
### LeanITA: the Income-tax Act 2025 against the 1961 Act, with a threshold fault proved in Lean

- **Who:** allthingssecurity (GitHub)
- **Jurisdiction / domain:** India – Income-tax Act, 2025 and Income-tax Act, 1961: five pairs of sections for a resident individual under the default new regime (slabs, rebate, standard deduction, short- and long-term gains on listed equity)
- **Corpus:** Ten section texts read from the Income Tax Department's side-by-side utility on 11 Dec 2026, each pinned with sha256; not the Gazette PDF. Size: 10 section texts in five pairs; 11 .lean files (README, API). Official source: no (department web utility, not the Gazette; README).
- **Repository:** https://github.com/allthingssecurity/leanita – licence Apache-2.0, created 2026-12-12, last commit 2026-12-12, 2 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no (README: no Mathlib). Build: python3 tools/gen_texts.py; lake build; lake env lean Audit.lean; tools/break.sh. Status: No GitHub Actions workflow in the repository (CI judge, 12 Dec 2026). Verdict: README: axioms at most propext, Classical.choice and Quot.sound; worked examples use none; no sorry, no native_decide; 11 .lean files in the tree.
- **Techniques:** source-fidelity (each text carries sha256; every quoted rate checked byte for byte); calc-properties (tax difference and one-rupee cliff proved for every income and gain); open-texture (literal and purposive readings of s. 198 both modelled)
- **Approach (B, L3):** Work in progress, first chapter. The tax under each Act is a function of income, and every rate and threshold must be tied to the section's words by a quotation that the kernel checks byte for byte. Theorems cover every income and gain. Reading section 198(3) of the 2025 Act as written, the Rs 1,25,000 threshold on long-term listed-equity gains is lost for residents whose other income is below Rs 4,00,000 (up to Rs 15,625 a year, and a one-rupee cliff); the purposive reading restoring the 1961 result is also proved, and agreement on slabs, rebate and short-term gains is proved. Nine wrong claims are shown rejected. The README lists what is left out: surcharge, cess, the old regime, losses and how a court would read the text. Same author on this map: India (CGST Act).
- **To do:** Work in progress by its own account; re-check for more section pairs. No CI. Same author as india-leangst; the README says its kernel comes from LeanGST, which comes from leanvidhan. No X post found yet.
- First seen 2026-12-12, last checked 2026-12-12.

<a id="germany-sy-d-arithmetic"></a>
### lean-german-law (Sy-D): German statutory arithmetic in Lean (ErbStG, EStG § 32a, GKG § 34, EnWG § 95) and a linter for federal law

- **Who:** Simon Doba (GitHub)
- **Jurisdiction / domain:** Germany – Inheritance and gift tax (ErbStG), income tax tariff (EStG § 32a, 2026), court fees (GKG § 34 and Anlage 2), fine caps in energy law (EnWG § 95) and weapons law (AWaffV § 34); cross-reference linting of federal statutes
- **Corpus:** Consolidated federal XML from gesetze-im-internet.de, kept as snapshots in the repository and pinned with SHA-256 (ErbStG, EStG, GKG; live audit snapshot of 10 Dec 2026). Size: ErbStG §§ 10, 13c, 15–17, 19; EStG § 32a; GKG § 34 with all 42 rows of Anlage 2; EnWG § 95 before and after the November 2026 renumbering; AWaffV § 34 Nr. 11 (README). Official source: no (consolidated text from gesetze-im-internet.de; the README does not say it is the authentic text).
- **Repository:** https://github.com/Sy-D/lean-german-law – licence none (no LICENSE file in the repository), created 2026-12-09, last commit 2026-12-13, 6 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no (lake manifest lists no packages). Build: cd lean && lake build (library GermanLaw and executable germanlaw_eval); scripts/z3_audit_and_benchmark.py for the Z3 audit and differential checks. Status: No GitHub Actions workflow in the repository (CI judge, 12 Dec 2026). Verdict: README states zero sorry, zero custom axiom, zero native_decide; an AxiomCheck file prints axioms; 11 .lean files in the tree.
- **Techniques:** calc-properties (fee formula equals Anlage 2 at every cent; tariff monotone, 75% marginal bound); differential (Lean binary against lexifina/lean-tax-models (1,200) and Decimal (500)); versions (EnWG § 95 modelled across the March and November 2026 renumbering); in-force (fine citing repealed AWaffV § 12 Abs. 2 S. 2 shown with a witness)
- **Approach (B, L3 (executable tariff, fee and fine-cap rules with proofs over every input or every cent; not a model of the legal meaning)):** The README limits Lean to the 'mechanical fringe' where the legislator writes a function, and says a proof checker cannot settle interpretation. Lean proves that the GKG § 34 fee formula agrees with all 42 rows of Anlage 2 at every cent from 0.01 to 500,000.00 (50,000,000 values), that the ErbStG § 19 tariff is non-decreasing with a 75% marginal bound, a cliff at the § 13c exemption limit, and monotonicity of the EStG § 32a tariff in all 5 zones. The compiled Lean binary is compared with lexifina/lean-tax-models (1,200 of 1,200 cases) and with Decimal arithmetic (500 of 500). A model of the EnWG § 95 renumbering shows a fine cap lost between the March 2026 and November 2026 versions. A separate Python linter scans federal XML for dead fines and missing paragraphs, and reports record candidate defects after review by two LLM judges.
- **To do:** No X post found yet. No LICENSE file and no CI. The flags.csv that scripts/full_scan_658_flags.py reads is not in the repository; check where it comes from (possibly the fault lists of germany-federal). Same country as germany-federal, germany-julibd and germany-kreh, but different work (tariff arithmetic), so a separate entry.
- First seen 2026-12-12, last checked 2026-12-12.

<a id="japan-hourei-baxter"></a>
### hourei: the Japanese Banking Act in Lean article by article, with amendments as change sets and an interpreter that runs the rules

- **Who:** Andrew Baxter (GitHub)
- **Jurisdiction / domain:** Japan – Banking Act (銀行法), its enforcement Cabinet Order (銀行法施行令) and enforcement Ordinance (銀行法施行規則), with placeholders for terms from the Civil Code, Companies Act, Certified Public Accountants Act and Nationality Act
- **Corpus:** e-Gov law XML snapshots pinned by law ID and revision ID (snapshots/ directory); each Lean module cites provisions by e-Gov article numbers. Size: Banking Act: 269 .lean modules; Cabinet Order: 75; Ordinance: 442; about 790 test modules; 1,604 .lean files in all (file counts from the tree; the repository has no README). Official source: no (e-Gov consolidated text; the repository does not claim it is the authentic text).
- **Repository:** https://github.com/andrewbaxter/hourei – licence 0BSD, created 2026-12-04, last commit 2026-12-24, 93 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.35.0; Mathlib: no (lake manifest lists no packages). Build: nix-build -A checks (Lean library, encodings, decide cases, theorems, linters, axiom checks, export; interpreter against every Lean test vector; clippy). Status: Workflow 'ci' (ci.yml) runs on push to main and pull_request; job 'check' runs lake build (Lean from nix); latest run 2026-12-14 success. Verdict: No README. The workflow comments and Horei/Check.lean describe linters for citations and IR, and a check that every cited constant uses only the three standard axioms; 1,604 .lean files in the tree.
- **Techniques:** source-fidelity (e-Gov XML pinned by revision ID; every declaration cites an article); versions (amendments as dated change sets that produce views of the law); deontic-types (duties with deadlines and sanctions encoded in a shared vocabulary); open-texture (judgement terms marked status open; open-textured deadlines named); differential (Rust interpreter checked against Lean on test vectors)
- **Approach (B, L3 (executable article-level rules checked by test vectors; open terms marked, not decided)):** Each article of the Banking Act and its two subordinate instruments is encoded as typed facts and cited definitions whose attributes name the e-Gov article, paragraph and item. Linters require a citation on every declaration and a form the interpreter can run, and a check requires standard axioms only. Terms the statute leaves to judgement carry status 'open'. A shared vocabulary covers duties with deadlines (including open-textured ones such as 遅滞なく and 速やかに) and sanctions. Amendments are change sets that produce dated views of the law, with bills as undated change sets. A Rust interpreter runs the compiled IR for web forms and an MCP server, and is tested against Lean on test vectors. Encoding is delegated to agents under a written guide (agents/GUIDE.md).
- **To do:** No X post found yet. No README, so the project's own claims and counts are unknown; re-check when one appears. The latest CI run (12 Dec) failed without running jobs; re-check the CI judge after a fix. Check whether the placeholders for the Civil Code and Companies Act get encoded.
- Source: [法令 in Lean – explorer site](https://hourei.isandrew.com/)
- First seen 2026-12-12, last checked 2026-12-12.

<a id="japan-ritsulint-conao3"></a>
### ritsulint: a linter for Japanese statutes, with its reading rules written in Lean 4 and compiled to Rust

- **Who:** Naoya Yamashita (GitHub conao3)
- **Jurisdiction / domain:** Japan – Japanese statutes in e-Gov XML: read-as clauses (読み替え), references by position, numbering, tables of contents, brackets and defined terms
- **Corpus:** e-Gov law XML (bulk download of laws in force on a date, and per-revision API files); the README says this is consolidated text, not the Official Gazette. Size: 4,854 provisions read under two or more read-as clauses of one paragraph, as of 2026-11-17 (README); the number of laws is not stated. Official source: no (e-Gov consolidated text; the README says whether a warning is an error of the law is settled by the amending law in the Official Gazette).
- **Repository:** https://github.com/conao3/rust-ritsulint – licence Apache-2.0, created 2026-11-16, last commit 2026-12-29, 77 commits, 1 stars
- **Replication:** Lean leanprover/lean4:v4.37.1; Mathlib: no (lake manifest lists no packages). Build: nix develop --command make check (cargo clippy and test, cd lean && lake build --wfail); make audit for the leanassay audit; make check-generated regenerates Rust from Lean. Status: Workflow 'CI' (ci.yml), push to master + pull_request, run 2026-12-11: success; the workflow calls make check, whose test target runs lake build --wfail (CI judge, 12 Dec 2026). Verdict: README: theorems proved for every input, a mutation audit (54 of 54 broken versions told apart) and 36 kernel-checked certificates; 9 .lean files in the tree (7 in lean/, 2 in audit/).
- **Corpus and faults (as reported):** 4,854 provisions read under two or more read-as clauses (as of 2026-11-17); n/a references checked; 35 faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-24 (commit 6964ea5). 35 high-confidence read-as-quote warnings have kernel-checked certificates (36 certificates); the README says these describe the consolidated e-Gov text and a warning is not a finding of error in the law. Of the 4,854 provisions, 4,602 read the same in both orders and 219 differ. The README of 29 Dec 2026 no longer states the number of certificates.
- **Techniques:** ref-resolve (positional references to missing paragraphs or items reported); numbering (duplicate paragraph or item numbers and item gaps reported); versions (history command traces each warning to the revision that introduced it); conflicts (read-as-overlap: two clauses whose quoted words run into each other); proved-vs-read (README lists what is proved, what is trusted and what is heuristic)
- **Approach (B, L3 for the reading semantics (kernel-checked functions and certificates); the statutes themselves are not formalised):** A linter whose rules for reading a provision (kanji numerals, splitting a paragraph into read-as clauses, resolving the words before 中 to provisions) are written in Lean 4 and compiled to Rust by leanfran, while Rust reads the XML and decides most of the 13 rules. A theorem shows that replacing clause by clause equals reading all clauses at once whenever the clauses are independent, and two further theorems show cases where they differ. Of 4,854 provisions read under two or more clauses, 4,602 are independent, 219 read differently in the two orders and 12 get a read-as-overlap warning. Each high-confidence read-as-quote warning whose quoted words are absent gets a kernel-checked certificate (36 for 35 warnings). The README lists what is trusted and not proved, and says a warning is not a finding of error in the law. Same author on this map: Japan (lean-ritsuryo).
- **To do:** No X post found yet. Same author has conao3/lean-ritsuryo (now entry japan-conao3-lean-ritsuryo) (Japanese period and age computations in Lean with proofs) and the tools leanfran and leanassay; lean-ritsuryo (now entry japan-conao3-lean-ritsuryo) is not on the map and should be triaged next.
- Source: [ritsulint – warnings for the laws in force on a date](https://ritsulint.conao3.com/)
- First seen 2026-12-12, last checked 2026-12-29.

<a id="japan-conao3-lean-ritsuryo"></a>
### lean-ritsuryo: Japanese period, age, holiday and tax computations in Lean 4 with proofs, and a CLI

- **Who:** Naoya Yamashita (GitHub conao3)
- **Jurisdiction / domain:** Japan – Periods (Civil Code Arts. 140-143, Age Computation Act, National Tax General Act Art. 10, Code of Civil Procedure), national holidays, income tax, inheritance tax, consumption tax, delinquent tax and interest, additional taxes, rounding
- **Corpus:** Provisions encoded by hand as specs with faster implementations and proofs; a basis table (docs/basis.md) maps each provision to spec, implementation and theorems; holiday data generated by script. Size: provisions listed in the README (periods, holidays, five tax groups, rounding); 61 .lean files in the tree; nine kernel-checked theorems in the read-as experiment and eight reversals rechecked (README). Official source: no (hand encoding with a basis table; the source of the holiday data is not read).
- **Repository:** https://github.com/conao3/lean-ritsuryo – licence Apache-2.0, created 2026-11-02, last commit 2026-12-28, 72 commits, 8 stars
- **Replication:** Lean leanprover/lean4:v4.35.0; Mathlib: no (lake manifest lists no packages). Build: nix develop --command make check (lake build, lake test, CLI tests, basis-report check); nix build; release binaries for three platforms. Status: Workflow 'CI' (ci.yml), push to master + pull_request, run 2026-12-11: success; make check runs lake build and lake test (read 12 Dec 2026). Verdict: README: library functions come with proofs (equivalence of spec and fast implementation with @[csimp], monotonicity, rounding bounds); no statement on sorry or axioms was read; 61 .lean files in the tree.
- **Techniques:** calc-properties (monotonicity and rounding-bound theorems for tax calculations); differential (bracket-sum spec proved equal to NTA quick formula); procedure (expiry rollover over holidays and period counting proved); source-fidelity (source fixtures and a checked encoding step in the read-as experiment)
- **Approach (B, L3 (executable rules with proved properties)):** A library and CLI that compute periods, ages, holidays and several taxes under Japanese law. Each provision is first written as a spec following its structure; where the spec is too slow a separate implementation is proved equal, or the spec fixes a condition that the result is proved to meet. Examples are the bracket-by-bracket income tax agreeing with the NTA quick formula for every amount, holiday rollover of expiry dates, and a 2025 basic-deduction experiment that rechecks eight reversals. A separate experiment reproduces a spelling mismatch across two Immigration Act revisions and an order-dependent substitution chain in a read-as clause. docs/interpretation.md records how provisions were read. Same author on this map: Japan (ritsulint).
- **To do:** Same author as japan-ritsulint-conao3 (rust-ritsulint); consider cross-linking the two entries and the tools leanfran and leanassay. Check the source of the holiday data and the paper.
- Source: [Paper linked from the README](https://aixiv.online/abs/2611.00464)
- First seen 2026-12-12, last checked 2026-12-12.

<a id="brazil-cendar-lab-cf88"></a>
### Constituição Federal de 1988 em Lean 4 (Cendar Lab): definitions, theorems and conjectures on the Constitution's content

- **Who:** Cendar Lab (GitHub organisation)
- **Jurisdiction / domain:** Brazil – Federal Constitution of 1988: Permanent Part (278 articles) and ADCT (150 articles); focus on the legislative process (arts. 59 to 69), amendment limits (art. 60), deadlines with recess and fiscal and tax rules
- **Corpus:** Official snapshots from the Chamber (1988 original and text in force up to EC 142) and the Senate (ADCT original), locked by SHA-256; index of 3,498 provisions with LexML identifiers. Size: 278/278 articles and 150/150 ADCT articles tagged; 390 theorems (203 quantified, 187 closed checks), 568 definitions, 167 types, 10 conjectures (README); 40 .lean files. Official source: yes (Chamber of Deputies and Senate snapshots, hash-locked).
- **Repository:** https://github.com/Cendar-Lab/constituicao-1988-lean – licence MIT, created 2026-12-09, last commit 2026-12-22, 26 commits, 1 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no (no dependencies in the manifest; README says core Lean only). Build: bash scripts/ci.sh (C11 tools, ASan/UBSan, SHA-256, Lean 4, audit); Linux with gcc, make and elan. Status: No GitHub Actions workflow in the repository; the README's CI is a local script (CI judge, 12 Dec 2026). Verdict: README: 0 sorry, 0 axiom beyond propext, Quot.sound and Classical.choice, 0 Python files; not built here.
- **Techniques:** deontic-types (Nucleo/Deontica: deontic modalities for constitutional norms); procedure (Marco 2: arts. 59 to 69, quorums, deadlines with recess); versions (proofs relating the 1988 text and EC 142/2026); source-fidelity (official snapshots locked by SHA-256 manifest)
- **Approach (B, L2 to L3 (typed definitions and executable rules with theorems); coverage tags reach all articles, many by range only):** Formalises the content of the Constitution rather than its references, which the README says other projects already cover. Layers: a normative ontology, deontic modalities, entrenched clauses, deadlines with recess; theorems for article 60, a cross-title consistency audit and a diachronic proof between the 1988 text and EC 142/2026. Conjectures are stated and left to the kernel (3 proved, 6 refuted, 1 open). Auxiliary tools are in C11, not Python. The README says the proofs check the declared model, not the fidelity of the legal reading, and that every tag is 'formalizado' and none yet 'revisado'.
- **To do:** No CI workflow on GitHub; check later. Same Constitution as brazil-constitution and brazil-lei-br-schneider (different method). Check whether tags move from formalizado to revisado.
- First seen 2026-12-12, last checked 2026-12-12.

<a id="mexico-rmf-sat-santiberis"></a>
### lean-rmf-sat-mx: SAT Resolución Miscelánea Fiscal 2026 against the statutory hierarchy in Lean 4

- **Who:** santiberis (GitHub)
- **Jurisdiction / domain:** Mexico – Federal tax: hierarchy of the Resolución Miscelánea Fiscal 2026 under LISR, LIVA and CFF (CPEUM art. 31 fr. IV; CFF art. 33 fr. I inc. g)), RESICO monthly payments, CSD restriction and CFDI 4.0 export invoices
- **Corpus:** Hand-modelled provisions: RMF rules against LISR 113-E and 113-F, CFF 17-H and 17-H Bis, LIVA 29 fr. IV inc. i); the README does not say which texts the models were taken from. Size: 30 theorems in 3 modules (README); 5 .lean files; an HTML checker. Official source: not stated.
- **Repository:** https://github.com/santiberis/lean-rmf-sat-mx – licence MIT, created 2026-12-10, last commit 2026-12-19, 10 commits, 1 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no (README: zero dependencies). Build: lake build; lake env lean RmfSatMx/VerifyAxioms.lean. Status: lean_action_ci.yml (leanprover/lean-action) on push and pull_request, added 18 Dec 2026; latest main run 19 Dec 2026 00:22 UTC success (judged by hand). Verdict: README: 30 theorems, 0 sorry, 0 native_decide, no custom axioms, with a printed axiom audit; not built here.
- **Techniques:** conflicts (rule of the resolution against the statute: ultra vires proved); calc-properties (RESICO tax under monthly and annual rules compared, with a witness); procedure (CSD restriction state machine with a 40-business-day window)
- **Approach (B, L3):** Executable models with kernel-checked theorems. A tax rule of the miscellaneous resolution is lawful only if it creates no heavier burden and no stricter disqualification than the statute; the model proves when it is ultra vires. A RESICO example shows a taxpayer with uneven income paying 15,000 MXN under the resolution against 6,600 MXN under the statute's annual reconciliation. A state machine for CSD restriction with a 40-business-day window, and CFDI 4.0 export invoices that lose the 0% rate if one attribute is wrong. The README states its modelling assumptions and that no L4 claim is made. Same author on this map: USMCA (lean-usmca); lean-lex; Latin America (5 countries).
- **To do:** Same author as latam-santiberis, usmca-santiberis and lean-lex, each already a separate entry; decide whether to link them as one series. Check for a Lean CI workflow and the source texts of the models.
- Source: [Same author, companion repo: lean-latam-law (see entry latam-santiberis)](https://github.com/santiberis/lean-latam-law)
- Source: [Same author, companion repo: lean-lex (see entry lean-lex)](https://github.com/santiberis/lean-lex)
- First seen 2026-12-12, last checked 2026-12-19.

<a id="philippines-nirc-certificate-aaronher"></a>
### Verified core of the Philippine tax code in Lean 4: income tax schedule, EOPT tiers, 8% regime and a certificate checker for tax engines

- **Who:** Aaron Hernandez (GitHub aaronher1030-glitch)
- **Jurisdiction / domain:** Philippines – National Internal Revenue Code: individual income tax schedule (TRAIN, §24(A)(2)(a)), penalties and VAT threshold, taxpayer tiers (§21(b) as amended by RA 11976), 8% optional regime and percentage tax; replay of the BIR withholding calculator
- **Corpus:** Seven NIRC sections in their computational parts, written by hand as Lean definitions; statute text (RA 8424) ships in data/ra8424.html; a section index and citation graph of the whole Code. Size: 7 Lean files, 1,024 lines, 59 theorems, 82 kernel-checked examples; 292 NIRC sections parsed, about 2.4% formalised (README). Official source: no (README: statute texts are public documents of the Republic of the Philippines and the BIR; the model is not the BIR's).
- **Repository:** https://github.com/aaronher1030-glitch/Lean-Formalization-Tax-code-of-the-Philippines – licence MIT (ph-tax-code-lean/LICENSE; no LICENSE file at the repository root), created 2026-11-26, last commit 2026-11-29, 14 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.35.0; Mathlib: no (README: Lean core library only, no Lake). Build: cd ph-tax-code-lean && bash lean/run_demo.sh (builds all seven files); benchmarks need Python 3 only. Status: No GitHub Actions workflow in the repository, no workflow runs (CI judge, 12 Dec 2026); README badges are static. Verdict: README states 0 sorry and no native_decide; 34 .lean files in the tree include harness, scratch and a copy of the seven files.
- **Techniques:** calc-properties (59 theorems and 82 checked examples on schedule, penalties, tiers, 8% regime); differential (BIR calculator replayed on 34 cases; Python and Lean ground truth compared); proved-vs-read (kernel key (arithmetic) separated from unsigned practitioner key (reading))
- **Approach (B, L3 (executable rules with proved properties and a proved certificate checker)):** Seven NIRC sections in part are exact arithmetic in Lean with 59 theorems. A small checker, proved sound and complete against the specification, accepts a tax engine's line-by-line certificate only if every line follows the statute; 766 certificates from 16 engines were judged with 0 false accepts. The BIR withholding calculator was replayed on 34 cases: 27 identical to the centavo, 7 divergences (two arithmetic, the rest readings of the form). The README says the specification awaits a Philippine tax practitioner (review packet unsigned), soundness is relative to the specification, inputs are not guarded and coverage is small. Same author on this map: Philippines (Lexifina layer).
- **To do:** Same author as philippines-lexifina-layer-aaronher (lean-ph-law, different approach and corpus). No CI; check whether a workflow is added and whether the practitioner review is signed.
- First seen 2026-12-12, last checked 2026-12-12.

<a id="india-parisiman"></a>
### PARISIMAN: India's 2026 delimitation laws in Lean 4, with seat arithmetic and rounding ambiguity

- **Who:** GitHub williamtheconqueror48-art
- **Jurisdiction / domain:** India – Constitution (107th Amendment) Act 2026, Delimitation Act 2026, Union Territories Laws (Amendment) Act 2026: Lok Sabha and assembly seat totals, SC/ST and women's reservation, integral-multiple proviso
- **Corpus:** Provisions read from the three Gazette texts, Census 2011 populations, the reported government and PRS seat tables, and community constituency polygons. Size: 36 States/UTs, 543 constituencies; 9 .lean files. Official source: partly (Gazette texts; geometry is community data, not a certified survey).
- **Repository:** https://github.com/williamtheconqueror48-art/parisiman – licence MIT (geometry CC BY-SA 2.5 India), created 2026-12-12, last commit 2026-12-12, 7 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: cd formalisation && lake build; site via npm run ingest / build. Status: no CI runs; status.json says checked with decide, no native_decide. Verdict: not built; status.json labels proved and pending theorems.
- **Techniques:** calc-properties (seat totals and ceiling proved over state data by decide); conflicts (integral-multiple proviso incompatible with uniform +50% shown); open-texture (unstated rounding rule kept as an explicit parameter); source-fidelity (premises labelled confirmed primary versus reported)
- **Approach (B, L3):** Seat arithmetic as executable Lean over the state data: totals, a uniform +50% increase, the constitutional ceiling of 850 and counterfactual apportionments, all checked by decide. The Acts state no rounding rule, so rounding is a parameter and each scenario (government 816, PRS 824, exact 814.5) is computed rather than derived. It also shows that the section 8 integral-multiple proviso cannot hold together with a uniform +50% for some States (Rajasthan). Premises are listed with claim-strength labels.
- Source: [PARISIMAN – live site](https://parisiman.vercel.app)
- Post: [@whovansh, 2026-12-12](https://x.com/whovansh/status/2131832291982750183) – Says the Delimitation Bill is now law and restates the project: 543 constituencies, 640 districts, each formula of the 2026 Acts proved in Lean; the Acts fix no house size.
- First seen 2026-12-12, last checked 2026-12-13.

<a id="india-ita2025-somala"></a>
### Individual-tax core of India's Income-tax Act, 2025 with the Finance Act 2026 rates, in plain Lean 4

- **Who:** Surendra Nadh Somala (X @snsomala)
- **Jurisdiction / domain:** India – Personal income tax: residence, five heads of income, main deductions, old and new regimes, rebates, surcharge with marginal relief, cess
- **Corpus:** Hand-written model of the individual-tax provisions of the Income-tax Act, 2025 and the Finance Act 2026 rates. Size: about 1,100 lines, 7 modules, 63 theorems (author's figures). Official source: not stated.
- **Repository:** none found
- **Replication:** Lean 4.36.0 (author's statement); Mathlib: no. Build: single file opened in the Lean web editor (link in the post). Status: no repository; nothing to observe. Verdict: not built; code only as a web-editor link.
- **Techniques:** calc-properties (theorems on tax outcomes over all incomes and ages, per the author)
- **Approach (B, L3):** An executable model of the personal income-tax computation with theorems over all incomes, proved mostly by decide, omega and simp according to the author. Results reported: regime comparison without deductions, and non-monotonic bands caused by the order of marginal relief and cess. No repository or licence; the code is shared through the Lean web editor.
- **To do:** No repository yet; check whether one appears. Compare with india-leanita, which treats the same Act.
- Post: [@snsomala, 2026-12-12](https://x.com/snsomala/status/2131601053334516145) – Thread opener: equal total income can bear different tax (a salary-only case pays nothing, the same total with short-term share gains pays tax); one of five results the proofs are said to show.
- Post: [@snsomala, 2026-12-13](https://x.com/snsomala/status/2131962405324485016) – Describes the model: about 1,100 lines in 7 modules, 63 theorems, no sorry, core Lean 4.36.0 without Mathlib; results include that without deductions the new regime is never worse than the old one, and bands where earning more leaves less because cess is added after marginal relief. Code shared as a link to the Lean web editor.
- First seen 2026-12-13, last checked 2026-12-13.

<a id="china-sinolex-fuyh314"></a>
### SinoLex: Lean 4 formalisation and multi-step loophole search for mainland Chinese securities regulation

- **Who:** GitHub Fuyh314
- **Jurisdiction / domain:** People's Republic of China (mainland) – Securities regulation: Securities Law arts. 44, 63, 65; CSRC Order 224 on share reduction; Company Law, fund, futures and bankruptcy law interactions; judicial interpretations; five business areas (equity changes, governance and insider trading, IPO fees, fraud remedies, funds and derivatives)
- **Corpus:** Provisions written by hand as Lean definitions, article by article; the sources (laws, regulations, judicial interpretations, CSRC orders) are listed in docs/STATUTES_SOURCES.md, text not embedded. Size: 16 Lean files; 58 theorems (README); 48 listed sources. Official source: partly (official sources listed; Lean models are hand-written).
- **Repository:** https://github.com/Fuyh314/SinoLex – licence Apache-2.0, created 2026-12-13, last commit 2026-12-13, 2 commits, 1 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build (README: 10-30 seconds), python3 scripts/check_proofs.py, lake exe sinolex --all. Status: Lean 4 Formal Verification CI (lean_action_ci.yml): push and pull_request on main, leanprover/lean-action plus a no-sorry script; latest run on main succeeded 2026-12-13 (run 49080523030). Verdict: not built locally; CI green.
- **Corpus and faults (as reported):** 48 listed sources (laws, regulations, judicial interpretations and CSRC orders); n/a references checked; 16 faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-13. The project reports 16 cross-law loopholes and norm conflicts proved in the Lean model (4+3+3+3+3 across five business areas) and six classes of false positive filtered by its triage. Proved relative to the encoded readings; it does not say they were checked against official practice.
- **Techniques:** conflicts (cross-law gaps and hierarchy conflicts between laws, regulations and CSRC orders proved in Lean); deontic-types (Core/Deontic.lean: legislative hierarchy, deontic modalities and norm conflict); calc-properties (theorems on thresholds and trigger conditions over basis-point holdings)
- **Approach (B, L3):** Provisions are written as Lean propositions and functions, not strings: shareholdings are integer basis points (no floats), and Securities Law arts. 44, 63 and 65 and Order 224 have theorems on triggers and thresholds. A bounded breadth-first search over multi-step transaction states, with a proof that every trace it returns obeys each single-step rule and reaches the goal, looks for sequences of individually permitted steps that reach an outcome a rule seems meant to block. Candidates are then triaged with an economic ledger and by adding higher-ranking rules; the README reports six classes filtered out and 16 cross-law gaps or conflicts left, plus two proofs that a given defence (art. 16 divorce or division, art. 29 para. 2 hierarchy) holds in the model. Results hold only under the encoded readings; the README itself notes that catch-all anti-evasion provisions or exchange rules may block a path.
- **To do:** Check each reported gap against the official texts and enforcement practice; none is stated as confirmed. Only 2 commits so far.
- First seen 2026-12-13, last checked 2026-12-13.

<a id="romania-coerent-coerent-ro"></a>
### coerent: the Romanian Fiscal Code in Lean 4, with checked tax calculations and an MCP server

- **Who:** GitHub coerent-ro
- **Jurisdiction / domain:** Romania – Fiscal Code (Law 227/2015): income tax and social contributions (D212 annual return, CAS, CASS, dividends), microenterprise and profit tax, VAT, payroll, capital gains, procedure and sanctions; cross-references between articles
- **Corpus:** Fiscal Code as captured from legislatie.just.ro on 2026-12-10, plus the 11 December 2026 ordinance; dated versions are rebuilt from archived publications and their digests pinned in Lean. Size: 256 .lean files (19.7 MB) in the republished repo. Official source: yes (legislatie.just.ro).
- **Repository:** https://github.com/coerent-ro/coerent-lean – licence Apache-2.0, created 2026-12-17, last commit 2026-12-29, 737 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: cd lean-poc && lake build RoFiscal; pytest and uvicorn for the Python app (Python 3.14). Status: 'Check' (check.yml) on push to main and pull_request runs lake build RoFiscal in lean-poc plus a catalog-vs-Lean check; main run of 17 Dec success (judged by hand, 17 Dec 2026). Verdict: not built.
- **Techniques:** calc-properties (theorems over D212, CAS and CASS engines with exact rational arithmetic); differential (blind specifications proved equivalent; ANAF published D212 examples reproduced); source-fidelity (cited paragraphs pinned to SHA-256 digests of their text); versions (dated lookup rebuilds Fiscal Code texts by evaluation date from archived publications); ref-resolve (reference census and Lean cross-reference checks over Fiscal Code articles)
- **Approach (B, L3):** Tax rules are Lean programs with exact rational arithmetic and verdict trees that can return unknown or blocked. A Python service lets a language model propose inputs; Lean evaluates the rule and the kernel checks a certificate for that run. Several engines were written twice by independent specifications and proved equivalent on a shared domain, with counterexample witnesses where they differ; the gold D212 engine lists five statutory bugs found this way. Example results from published ANAF cases are reproduced in theorems. A registry pins each cited paragraph to a SHA-256 of its text so that an amending ordinance turns the check red, and a census resolves cross-references between articles. A hosted calculator and an MCP endpoint expose the engines.
- **To do:** Original repo coerent-ro/coerent returns 404 since 17 Dec; the same organisation republished the code as coerent-lean with one commit (earlier history not carried over). No CI workflow; README gives no counts of articles, rules or findings.
- First seen 2026-12-13, last checked 2026-12-17.

<a id="korea-kr-ip-law-lean-jyjung"></a>
### kr-ip-law-lean: citation errors and logic issues in Korean intellectual property law (Pine Patent Law Office)

- **Who:** GitHub jyjung-pineipfirm (Pine Patent Law Office)
- **Jurisdiction / domain:** Republic of Korea; PCT and treaty rules read alongside – Patent, utility model, trademark, design and copyright statutes and related rules: citation check across 47 instruments, 22 logic issues (deferred examination, domestic priority, PCT fees, trademark cancellation, copyright term), treaty comparison
- **Corpus:** Enforced texts of 47 Korean statutes and rules from law.go.kr, with SHA-256 sums and extraction scripts; tables of references, mirror provisions and logic cases in TSV. Size: 47 instruments, 3,288 articles; 10,365 domestic and 145 PCT references; 4,188 logic cases. Official source: yes (law.go.kr, WIPO texts).
- **Repository:** https://github.com/jyjung-pineipfirm/kr-ip-law-lean – licence none (no LICENSE file), created 2026-12-13, last commit 2026-12-22, 5 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.24.0; Mathlib: no. Build: lake build; lake env lean --run LogicAudit.lean; lake env lean --run Audit.lean (PASS means expected result). Status: no workflows; no CI runs. Verdict: not built.
- **Corpus and faults (as reported):** 47 statutes and rules; 10,365 references checked; n/a faults proved in Lean; 4 confirmed genuine; n/a found by reading. Basis: README of 2026-12-13 (commit 4ba0331), version 1.1. 10,365 domestic references were compared; 145 PCT references were checked separately. Four citation issues at five places are stated as confirmed against the provisions; five warnings about Copyright Act art. 105-4 were dropped after reading the amending text. The 22 logic issues are items reviewed, not faults, and the firm says it found no case where two incompatible decisions must follow. Update 22 Dec: two further reviews dated 22 December list 11 domestic provisions that do not fit each other and 15 types of drafting correction as candidates; not counted here.
- **Techniques:** ref-resolve (10,365 domestic citations and 145 PCT citations checked against targets); in-force (citations to provisions deleted in 2010 and 2012 identified); differential (4,188 logic cases computed separately in Python and Lean, results compared)
- **Approach (B, L3):** A law firm's two-part study. First, a script extracts internal and PCT citations from 47 instruments and checks them against the target provisions; the report names four citation issues at five places. Second, 22 logic issues are modelled in Lean as small decidable predicates over abstract time values (for example the date window in which a third party's use is restricted after a right is restored, or the deferral date allowed for utility models versus patents), with theorems saying exactly when two readings or two regimes give different results. 4,188 cases were computed in Python and in Lean and compared. The firm says it did not find any pair of provisions that must give incompatible decisions on the same facts, and that Lean checks only the stated definitions; the step from text to formula needs separate review. Generative AI was used in collection, analysis, code and drafting.
- **To do:** No LICENSE; no CI. This is version 1.1; version 1.0 is kept as release v1.0.0. Re-check the figures on the next edition.
- First seen 2026-12-13, last checked 2026-12-23.

<a id="spain-constitution-78-checkers-aureliusf"></a>
### leanformalization-constitution-78: five Lean 4 amendment checkers for the Spanish Constitution compared

- **Who:** GitHub Aureliusf
- **Jurisdiction / domain:** Spain – Spanish Constitution of 1978: constitutional reform procedures (arts. 167 and 168), majorities, protected parts, and invariants such as seat ranges and court size that an edit may break
- **Corpus:** Consolidated BOE text (BOE-A-1978-31229) as retrieved on 2026-12-10, kept as XML in the repo; each run encodes it differently. Size: entries recorded as formalized per run: 526 of 543, 343 of 426, 554 of 568, 356 of 551, 414 of 570 (the README says counts cannot rank the runs). Official source: yes (BOE).
- **Repository:** https://github.com/Aureliusf/leanformalization-constitution-78 – licence none (no LICENSE file), created 2026-12-11, last commit 2026-12-14, 15 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build on main (starter model of arts. 167 and 168); each of the five runs is built from its own revision, e.g. lake exe ce78 hallazgos. Status: Lean Action CI (lean_action_ci.yml): push and pull_request, leanprover/lean-action on a runner labelled 'boat'; latest completed run on main succeeded 2026-12-12 (run 49043024879). It builds the starter model on main only; the five checkers are on separate branches. Counted as none: the workflow covers the starter model only, on a self-hosted runner, and the compared checkers are not built on main (CI judge, 13 Dec 2026). Verdict: not built.
- **Techniques:** procedure (reform procedure of arts. 167 or 168 selected from the edit, with majorities); conflicts (cross-article checks, e.g. court size against seat allocation after an edit); source-fidelity (one run checks 207 quotations against the BOE text); differential (same test edits run through five independent checkers and compared)
- **Approach (B, L3):** A starter module decides which reform procedure applies to an amendment and which majorities it needs. The repository then compares five checkers built from the same BOE file and Lean project by five AI models, named in the README as GPT-6.3-Astra, Fable 5.2, Kimi K3.1 Pro, Savant 1.4 and DeepSeek V4.1 Flash 1017. Each takes an edit, selects the procedure and reports which invariants break. In the README's test, switching off male preference in art. 57 labelled 57 gave the stricter procedure in all four checkers with a label field. Labelled 69, three of them gave the ordinary procedure with no warning and one kept the stricter one and flagged the missing 57; the fifth takes no label. The authors read this as a design difference (derive the article from the edit or compare before and after values). All five caught an impossible Congress seat range. The README says the runs differ in assistance and review, so counts do not rank the models.
- **To do:** No LICENSE. Results and per-run reports live on branches and pull requests #3-#7; re-check which revision becomes canonical. Repo also contains AGENTS.md and CLAUDE.md (not read).
- Post: [@aurelioflorez, 2026-12-13](https://x.com/aurelioflorez/status/2131941289067442671) – Author links the repository in a reply, saying he has the frontier models formalising the Constitution in Lean.
- First seen 2026-12-13, last checked 2026-12-13.

<a id="us-california-doomdag"></a>
### lean-california-law: California statutes as small executable Lean rules, one section per file

- **Who:** doomdagadiggiedahdah (GitHub)
- **Jurisdiction / domain:** United States (California) – California codes: Civil, Vehicle, Labor, Civil Procedure, Commercial, Business and Professions, Penal (7 of 30 codes started)
- **Corpus:** Section texts from the official California legislative information files, quoted in each Lean file with the date the wording took effect. Size: 3,010 of 162,801 sections tried, 2,647 passed all checks, 41,323 worked examples (README, 13 Dec 2026). Official source: yes (downloads from leginfo.legislature.ca.gov).
- **Repository:** https://github.com/doomdagadiggiedahdah/lean-california-law – licence MIT, created 2026-12-13, last commit 2026-12-13, 2 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build (lakefile.toml, library CaliforniaLaw). Status: Workflow 'check' (check.yml), on push and pull_request, greps for sorry/native_decide/axiom then runs leanprover/lean-action; latest run on main 13 Dec 2026 19:10 UTC: success (CI judge, 13 Dec 2026). Verdict: CI green; rules are Bool functions checked by #guard examples, not theorems over all inputs.
- **Techniques:** source-fidelity (official section text with effective date quoted in every file); differential (41,323 known answers as #guard checks, mostly written before the rule); llm-extraction (AI writes rules; paragraph ids tie each part to the quoted text); proved-vs-read (status table: passed, with doubts, not a rule, gave up)
- **Approach (B, L3 (executable rules checked on worked examples; no general theorems)):** Each statute section becomes a Lean file: the official text with numbered paragraphs, a structure of facts, a Bool rule and #guard examples (known answers) that make the build fail if the rule disagrees. Sections are read one at a time, so interactions between sections enter only as facts; case law and open terms such as 'reasonable' are left as facts. AI wrote and checked the rules; the README says no lawyer reviewed them and that Lean confirms the answers, not fidelity to the law. A status table separates passed, with doubts, not a rule and gave up.
- **To do:** No X post found yet. Watch progress beyond 1.8% of sections.
- First seen 2026-12-13, last checked 2026-12-13.

<a id="india-sc-filing-scrutiny-yogkshem"></a>
### filing-scrutiny-formalisation: five Supreme Court of India filing-scrutiny rules in Catala and Lean 4

- **Who:** Yogkshem Technology (nyave.in)
- **Jurisdiction / domain:** India – Supreme Court of India Registry scrutiny of Special Leave Petitions: Supreme Court Rules 2013, Registry check lists and circulars, Limitation Act 1963 s. 5
- **Corpus:** Five scrutiny rules (vernacular documents, custody certificate, Advocate-on-Record checklist, vakalatnama, condonation of delay) with excerpts of the rules and circulars shipped in sources/. Size: 5 rules; 14 substantive and 6 design theorems plus structural facts (README). Official source: yes (excerpts of the Supreme Court Rules and Registry circulars).
- **Repository:** https://github.com/yogkshem-technology/filing-scrutiny-formalisation – licence Apache-2.0, created 2026-12-13, last commit 2026-12-23, 9 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0 (lean_slice/lean-toolchain); Mathlib: no. Build: lake build in lean_slice/; Catala 1.3.2 clerk test in encoding/. Status: Workflow 'CI' (ci.yml), on push, runs leanprover/lean-action in lean_slice plus a sorry/native_decide grep and an axiom audit, and a Catala job; latest run on main 13 Dec 2026 19:50 UTC: success (CI judge, 13 Dec 2026). Verdict: CI green; README states constructive proofs, no sorry, no native_decide, axioms limited to propext and Quot.sound, audited in CI.
- **Techniques:** procedure (Registry scrutiny steps and limitation-period condonation modelled); defeasibility (default-with-exceptions rules in Catala, suppression layers in Lean); three-valued (condonation rule returns suppress, establish or refer); source-fidelity (quoted provisions traced in SOURCES.md, excerpts shipped)
- **Approach (B, L3):** Each rule is encoded twice: in Catala, with the statutory text beside a default-with-exceptions encoding, and in Lean, where the rules' obligations are stated as universally quantified theorems (a fired finding implies every condition held, out-of-domain filings never fire, the condonation rule's suppress/establish/refer split). The README tiers its theorems into substantive invariants, design facts recorded as theorems and definitional facts, and says the proofs cover only this slice and the model, not any production system; agreement with recorded outputs is called evidence, not proof.
- **To do:** Exhibits (public defect sheets) announced, not yet added.
- Post: [@nyave_in, 2026-12-23](https://x.com/nyave_in/status/2135728252996243464) – The firm announces the repository: 49 of 55 comparisons with its production engine agreed, the other six showed the engine being more cautious, and the exercise exposed an inconsistency in one of its own rules.
- Post: [@nyave_in, 2026-12-25](https://x.com/nyave_in/status/2136370865273200852) – The author, an engineer, asks the Lean and computational law communities for comments; the exercise showed two parts of their own custody-certificate rule disagreeing on bail cancellation.
- Post: [@nyave_in, 2026-12-28](https://x.com/nyave_in/status/2137645062901342505) – Presents the filing checker in a thread on legal AI tools; five Supreme Court rules are said to be proven in Lean.
- First seen 2026-12-13, last checked 2026-12-25.

<a id="egypt-essamgouda97"></a>
### lean-egyptian-law: Egyptian constitution, income tax, labour and social-insurance rules as Lean 4 beside the official text

- **Who:** essamgouda97 (GitHub)
- **Jurisdiction / domain:** Egypt – Constitution of 2014 (work, pay, social insurance, tax, spending floors), Income Tax Law 91/2005, Labour Law 14/2025, Social Insurance Law 148/2019
- **Corpus:** Four instruments; 11, 4, 4 and 4 rules; each rule has article, quote and number mapping in JSON. Size: 12 Lean files (30 KB); 89 files in all. Official source: yes (State Information Service, Official Gazette via tax and labour authorities, social insurance authority).
- **Repository:** https://github.com/essamgouda97/lean-egyptian-law – licence MIT, created 2026-12-14, last commit 2026-12-14, 11 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build; python3 tools/check.py (needs elan, pdftotext, Node for the calculator test). Status: Workflow 'check' (lake build, then grep for sorry, axiom, native_decide), on push and pull_request; success on main, run of 2026-12-14. Verdict: CI green; not built here.
- **Techniques:** calc-properties (raise is exactly 3% of insured wage; leave at least 15 days, all inputs); source-fidelity (quotes matched to article text; official PDF pinned by SHA-256); differential (browser calculator must reproduce Lean results; second-model verdicts per rule); llm-extraction (scanned law transcribed from page images by two models that must match)
- **Approach (B, L3):** Egyptian provisions written as Lean functions beside hash-pinned official copies and quoted articles. Theorems hold for every input (raise, leave, hours); a payslip chains the rules and a browser calculator is tested against Lean's answers. A second model reads each rule blind.
- **To do:** README states the aim is every Egyptian law (about 165,000 index entries); only four instruments so far. Executive regulations and court rulings not encoded.
- First seen 2026-12-14, last checked 2026-12-14.

<a id="islamic-law-quran-inheritance-solarity-ai"></a>
### quran-in-lean: Qur'anic inheritance shares (4:11, 4:12, 4:176) for five legal schools, proved to divide the estate exactly

- **Who:** Solarity-AI (GitHub)
- **Jurisdiction / domain:** Islamic law (Qur'an; Hanafi, Maliki, Shafi'i, Hanbali and Ja'fari readings), not tied to a state – Inheritance shares (faraid) of Surah an-Nisa; typed readings, tensions and abrogation lists for further topics; Qur'anic text counts
- **Corpus:** Surah an-Nisa 4:11, 4:12, 4:176 over 8 heir classes (1,944 family cases); Arabic text of 114 surahs and 6,236 verses, SHA-256 pinned. Size: 145 Lean files (2.8 MB); 232 files in all. Official source: no official body; Tanzil Uthmani text and Pickthall English, hash-pinned.
- **Repository:** https://github.com/Solarity-AI/quran-in-lean – licence Solarity AI Use License (proprietary: free use, no redistribution or modified versions), created 2026-12-13, last commit 2026-12-23, 23 commits, 2 stars
- **Replication:** Lean leanprover/lean4:v4.35.0; Mathlib: no. Build: lake build; bash tools/ci.sh. Status: Workflow 'Lean proofs' (lean-action): the only run on main was manual and failed (13 Dec); PR-branch runs passed; counted as none (doubt). Verdict: not built; no qualifying CI run on main.
- **Techniques:** calc-properties (shares sum to the whole in all 1,944 cases; awl only when over); differential (12 Hanafi and school-specific textbook cases evaluated); open-texture (readings, tensions and resolutions typed; school differences exported side by side); conflicts (no reading demands opposite things; abrogation lists acyclic, verses exist); source-fidelity (Arabic text byte-identical, SHA-256 pinned; Lean values compared by script)
- **Approach (B, L3):** Executable inheritance rules for five schools, with Lean proving the shares sum to exactly one for every combination of heir classes and 'awl only when fixed shares exceed the estate. Textbook cases are checked; readings, tensions and abrogation lists are typed.
- **To do:** Draft, not checked by scholars (README). Only the main-branch Lean run is a failed manual one; no push trigger. Non-open licence.
- First seen 2026-12-14, last checked 2026-12-14.

<a id="jewish-law-torah-inheritance-solarity-ai"></a>
### torah-in-lean: Torah inheritance law (Numbers 27:8-11, 36:6-9, Deuteronomy 21:15-17) with two readings side by side

- **Who:** Solarity-AI (GitHub)
- **Jurisdiction / domain:** Biblical and rabbinic law, not tied to a state – Order of heirs, heiresses marrying within the tribe, firstborn's double portion; Mishnah Bava Batra 8:2 as second reading
- **Corpus:** Three passages of the Torah; two readings of the order of heirs and two of the double portion; verse text pinned. Size: 9 Lean files (45 KB); 30 theorems and 11 checked examples (README). Official source: yes (JPS 1917 and World English Bible, public domain, SHA-256 pinned).
- **Repository:** https://github.com/Solarity-AI/torah-in-lean – licence Solarity AI Use License (proprietary: free use, no redistribution or modified versions), created 2026-12-13, last commit 2026-12-23, 10 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.35.0; Mathlib: no. Build: lake build; bash tools/ci.sh. Status: Workflow 'Lean proofs' (lean-action): only a manual run on main; workflow triggers on pull_request and manual dispatch, no push run on main; re-judged 22 Dec 2026 after a workflow change: still only manual runs on main (pull_request runs are on feature branches), stays none; 23 Dec 2026: unchanged. Verdict: not built; no qualifying CI run on main.
- **Techniques:** calc-properties (shares add to the whole estate for any number of heirs); conflicts (exactly one clause applies for every family; no two classes collide); open-texture (two readings encoded together; theorem states when they differ); source-fidelity (verse text hash-pinned; script fails on any quote not in verses)
- **Approach (B, L3):** The order of heirs and the firstborn's portion as executable rules in two readings each. Lean proves, for every family of any size, that exactly one class of heirs is named and shares sum to the estate, and where the readings agree or differ.
- **To do:** Draft, not checked by scholars (README). The green run is manual; there is no push trigger. One model assumption: a nearest kinsman exists.
- First seen 2026-12-14, last checked 2026-12-14.

<a id="jewish-law-kinin"></a>
### Kinnim in Lean: Mishnah Kinnim (Jewish law on bird offerings)

- **Who:** ashebson
- **Jurisdiction / domain:** Jewish law (Mishnah) – Mishnah tractate Kinnim: pairs of bird offerings, mixing and loss, liability and replacement under uncertainty
- **Corpus:** All sixteen units of Kinnim in Koppel's 4+6+6 division, theorems named mishnah_<chapter>_<unit>. Size: 10 Lean files (99 KB). Official source: no (follows Koppel's commentary; Mechon Mamre and Sefaria texts cited for numbering).
- **Repository:** https://github.com/ashebson/kinin-lean – licence MIT, created 2026-08-14, last commit 2026-08-22, 25 commits, 2 stars
- **Replication:** Lean leanprover/lean4:v4.33.0; Mathlib: yes (v4.33.0). Build: lake build. Status: Workflow 'Lean' (leanprover/lean-action, build: true) on push and pull_request; latest run on main 2026-08-22 success. Verdict: CI green; not built locally.
- **Techniques:** calc-properties (Optimal-guarantee and no-better bound theorems over all owner lists (Majority.lean)); open-texture (Opinions kept separate; README says Lean does not fix the Hebrew reading)
- **Approach (B, L3):** Executable models of the tractate's cases with theorems for all inputs: maximin guarantees under hidden ownership, flight recurrences, replacement covers, and a proved smallest-majority bound attained by a concrete construction.
- **To do:** Fidelity of the Hebrew-to-model step is unverified (README states this boundary); also submitted to the Palomar registry as Challenge/Solution.
- First seen 2026-12-14, last checked 2026-12-14.

<a id="israel-pension-assafch"></a>
### Israeli pension and retirement tax law in Lean, with a retirement optimiser (assafch)

- **Who:** assafch (GitHub)
- **Jurisdiction / domain:** Israel – Pension and tax law: mandatory pension extension order, tax credits, Form 161d exemption, withdrawals, owner-managers
- **Corpus:** Mandatory pension extension order, Income Tax Ordinance provisions (ss 3(e3), 8(c), 9A, 45A, 125C and others), related regulations and National Insurance provisions. Size: 6 instruments, 29 cross-references; 28 theorems (README). Official source: not stated in the README.
- **Repository:** https://github.com/assafch/lean-israel-pension – licence MIT, created 2026-12-14, last commit 2026-12-29, 173 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.23.0; Mathlib: no (core only). Build: lake build; tools/make-site.py builds the static site. Status: only Pages, sitemap-check and daily-growth-bot workflows; no Lean step (23 Dec 2026). Verdict: small (15 .lean files); executable rules with concrete figures.
- **Techniques:** calc-properties (Theorems on drawdown order, Form 161d and couples' ceilings); open-texture (MandatoryPension.lean: Reading switches for contested interpretations); ref-resolve (Gen/Instruments.lean: 29 references across 6 instruments)
- **Approach (B, L3):** Executable models of Israeli pension and retirement tax rules: contribution rates and the wage ceiling of the mandatory pension order, the 35% credit and income imputation, the Form 161d exemption schedule for 2025 to 2028, withdrawal order, couples and owner-managers. Interpretive choices appear as Reading switches. Theorems are mostly about fixed figures and comparisons between options. A small reference layer checks 29 references across 6 instruments. The browser optimiser runs locally on a user's pension clearing-house file. README in Hebrew; it says the project is not legal, pension or tax advice.
- Source: [Project site and optimiser (GitHub Pages)](https://assafch.github.io/lean-israel-pension/)
- First seen 2026-12-14, last checked 2026-12-16.

<a id="france-legi-milei-v3"></a>
### Legi-Milei V3: French codes screened for simplification, with a small Lean proof file on rule gaps (anonyme2704)

- **Who:** anonyme2704 (GitHub)
- **Jurisdiction / domain:** France – Codified French law (labour, planning, consumer, road, public procurement, tax, criminal, electoral, health, local government, transport)
- **Corpus:** Official LEGI snapshot (DILA); LLM classification of sections in force in 8 codes; a linter over 69 codes; Lean proofs on provisions of 11 codes. Size: 7,201 sections classified (27,814 articles); linter over 159,121 articles; 21 theorems in Lean. Official source: yes (LEGI, DILA).
- **Repository:** https://github.com/anonyme2704/legi-milei-V3 – licence MIT, created 2026-11-27, last commit 2026-12-22, 94 commits, 2 stars
- **Replication:** Lean not pinned (no lean-toolchain or lakefile); Mathlib: no (core only). Build: not given for Lean; scripts/prove_french_law.py runs SymPy and Lean. Status: only GitHub Pages deployments; no Lean CI (14 Dec 2026). Verdict: Lean is a side layer: two files, no Lake project; the main output is an LLM classification of whether provisions are needed.
- **Techniques:** calc-properties (DroitFrancaisPreuves.lean: gaps and cliffs in thresholds proved by omega); differential (Same theorems checked again with SymPy); llm-extraction (Classifications and logic findings produced with Claude via Batch API)
- **Approach (B, L3):** Mostly an LLM screening of French codes against a political simplification grid (each section rated indispensable, optional or to repeal, with the legal vehicle needed). A linter in the Lexifina style scans 69 codes for dead references, outdated institutions, numbering and wording slips. The Lean part is one file of 21 theorems, checked by omega and decide, that state numeric gaps, cliffs and inconsistencies in specific provisions (e.g. labour-law scales, probation periods, thresholds in tax and transport rules), mirrored by SymPy checks. The rule readings come from the author and an LLM; Lean checks the arithmetic of those readings.
- Source: [Listed in legalese/legal-formalization-resources](https://github.com/legalese/legal-formalization-resources)
- Source: [Proof page of the project site](https://anonyme2704.github.io/legi-milei-V3/proofs.html)
- First seen 2026-12-14, last checked 2026-12-14.

<a id="uk-cpr-lean-hughbe"></a>
### cpr-lean: the Civil Procedure Rules 1998 (England and Wales) in Lean 4, with a QA note

- **Who:** Hugh Bellamy (hughbe)
- **Jurisdiction / domain:** United Kingdom (England and Wales) – Civil procedure: time limits, service, default judgment, costs, appeals, judicial review, closed material procedure
- **Corpus:** SI 1998/3132, Parts 1–89 and Schedules, from legislation.gov.uk, compared word for word with the justice.gov.uk rules pages. Size: all 89 Parts; 144 Lean files, about 74,000 lines. Official source: yes (legislation.gov.uk, up to date to 10–14 Dec 2026).
- **Repository:** https://github.com/hughbe/cpr-lean – licence none (no LICENSE file), created 2026-12-14, last commit 2026-12-22, 37 commits, 1 stars
- **Replication:** Lean leanprover/lean4:v4.37.0; Mathlib: no. Build: lake build --wfail; lake env lean scripts/CheckAxioms.lean (only standard axioms). Status: GitHub Actions 'Build and check' on push/PR with leanprover/lean-action plus an axiom check; run on main 15 Dec success. Verdict: reproducible as described (core Lean only, pinned toolchain, CI green).
- **Corpus and faults (as reported):** 89 Parts of the CPR; n/a references checked; n/a faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: QA page (qa/entries.json, site) of 2026-12-18. The QA page now gives 840 places where the text is wrong, out of date or unclear: 674 in the official text (381 drafting slips, 237 stale references, 56 anomalies in effect), 40 editorial issues on legislation.gov.uk and 126 on justice.gov.uk (46 out of date, 80 errors). Rules checked 14-15 December, practice directions on justice.gov.uk 17-18 December. Entries carry a confidence rating; a Lean definition is named only where the model shows the point. README of 22 Dec: 3,634 theorems and 2,697 worked examples; no change to the findings total stated there.
- **Techniques:** procedure (Time limits, service, default judgment and appeal conditions proved); calc-properties (Fixed-costs tables shown non-monotone across complexity bands); differential (Worked examples printed in r 2.8 replayed as checked examples); open-texture (About 500 contested readings marked as modelling choices)
- **Approach (B, L3):** Each rule written as a checked definition, with 2,192 theorems and 1,373 worked examples (calendar arithmetic, deemed service, default judgment, costs bands, appeals). About 500 contested readings marked as modelling choices in the source. Findings go to a QA note sorted by who can act on them (rule committee, legislation.gov.uk, justice.gov.uk); the Lean definition is named where the model shows the point.
- First seen 2026-12-15, last checked 2026-12-23.

<a id="portugal-pt-lean-todobom"></a>
### pt_lean: Portuguese legislation formalised article by article in Lean 4

- **Who:** Luis Todo-Bom (luistodobom)
- **Jurisdiction / domain:** Portugal – Constitution, civil, criminal and administrative procedure, Penal Code, tax codes, labour, road traffic, public procurement, elections
- **Corpus:** Consolidated texts of the Diário da República (DRE), snapshot of 9 Dec 2026, held in a SQLite database. Size: 45,060 in-force articles with formal content; 11,180 done (10,657 formalised, 523 found to have nothing to compute) as of 13 Dec. Official source: yes (DRE consolidated text).
- **Repository:** https://github.com/luistodobom/pt_lean – licence MIT, created 2026-12-09, last commit 2026-12-17, 18 commits, 21 stars
- **Replication:** Lean leanprover/lean4:v4.23.0; Mathlib: no. Build: lake build Law; the article-by-article modules under Law/Acts are named in the build command (README). Status: no GitHub Actions workflow. Verdict: large (978 Lean files); build commands given, not run in CI.
- **Corpus and faults (as reported):** 45,060 in-force articles with formal content (11,180 done); n/a references checked; n/a faults proved in Lean; 19 confirmed genuine; n/a found by reading. Basis: README of 2026-12-16 (4766068). The review has covered 75 of the 391 new modules: 19 issues confirmed against the official text, 129 that depend on the reading and 8 rejected; the other modules are unreviewed and may hold transcription errors. Update 17 Dec: the README says all 45,060 in-force articles with formal content are done (36,316 formalised in Lean, 1,606 reviewed as having nothing to compute); independent review covers 75 of 2,224 batches, and 1,058 of 1,207 claims are not reviewed.
- **Techniques:** calc-properties (Tax rates, fines and penalty frames proved over all inputs); procedure (Majorities, D'Hondt seat allocation and deadline counting modelled); ref-resolve (Separate linter layer over the citation graph for dead references); proved-vs-read (Review splits findings into confirmed, reading-dependent and rejected)
- **Approach (B, L3):** Two layers: Law/ writes rates, formulas, deadlines and conditions as Lean definitions in integer cents and milli-percent, so omega and decide settle the linear facts, with theorems over all inputs (monotonicity, cliffs, table consistency, which reading is coherent); PtLaw/ is a citation-graph linter whose proofs only restate Python lookups, as the README says. An independent review re-checks batches against the official text.
- **To do:** No CI; check for a full build log (results/) under the second path.
- First seen 2026-12-15, last checked 2026-12-17.

<a id="lean4terms-cn-law"></a>
### Lean4Terms: terms of service, licences and platform rules in China and the US checked with Lean 4 and Z3 (LEAN-CHINA-LAW)

- **Who:** LEAN-CHINA-LAW community (lead maintainer Yichuan Wang)
- **Jurisdiction / domain:** China (mainland) and United States – Contracts: user agreements, software licences, privacy policies and platform rules (ByteDance, Baidu Netdisk, Volcengine, Microsoft, Taobao, Douyin)
- **Corpus:** Public editions of company agreements, with an evidence file per clause. Size: 92 catalogue editions, 18 standalone models, 522 rules in cross-agreement studies, 186 theorems cited by 9 reports. Official source: company-published texts.
- **Repository:** https://github.com/lean-cn-law/lean4terms – licence Apache-2.0, created 2026-12-11, last commit 2026-12-29, 88 commits, 2 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: uv sync --frozen; python scripts/clean_gate.py --require-no-private-cache (README). Status: GitHub Actions ci.yml on push and PR with lean-action; runs on main 15 Dec success. Verdict: builds in CI.
- **Techniques:** conflicts (Asks whether a right in one agreement survives the others); differential (Revisions tested against the original counterexample and other permissions); source-fidelity (Evidence file ties each model to edition and clause); open-texture (Competing readings of a clause modelled separately)
- **Approach (B, L3):** Selected clauses become small state models; Z3 searches for counterexamples, an independent step replays each candidate, then Lean proves the argument (e.g. that no rule using only balance and arrears can tell whether all usage has been billed). Competing readings are modelled separately and proposed revisions are tested for which rights they keep. The README calls the reports research drafts awaiting independent review and says a proof cannot show how a platform behaves.
- Source: [Community project LEAN-CHINA-LAW (statutes); this repo studies rules written by companies](https://github.com/lean-cn-law/lean-cn-law)
- First seen 2026-12-15, last checked 2026-12-15.

<a id="finland-alakuijala"></a>
### finnish-law-lean: core Finnish statutes as executable rules (Finlex consolidated texts)

- **Who:** Jyrki Alakuijala (GitHub jyrkialakuijala)
- **Jurisdiction / domain:** Finland – Several hundred Finnish Acts across constitutional, procedural, civil, corporate, labour, social, criminal and tax law; ten Supreme Court contract precedents
- **Corpus:** Rules and parameters from Finlex consolidated statutes (Akoma Ntoso / ELI), Bank of Finland reference rates and the 2026 income tax scale; each module names the consolidated expression it was taken from. Size: 118 Lean files (1.0 MB). Official source: yes (Finlex Open Data API).
- **Repository:** https://github.com/jyrkialakuijala/finnish-law-lean – licence Apache-2.0, created 2026-12-15, last commit 2026-12-24, 26 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.37.0; Mathlib: no. Build: lake build (no external dependencies; README says zero sorry). Status: no CI. Verdict: broad but shallow per Act; no fault list yet.
- **Techniques:** source-fidelity (each module names its Finlex consolidated expression and date); procedure (statutory time-limit counting, D'Hondt seat allocation modelled)
- **Approach (B, L3):** Hand-shaped executable rules: thresholds, periods, notice times and tax scales as Lean functions returning Bool or numbers, with a shared core for the norm hierarchy, calendar arithmetic and the Finnish statutory time-limits Act. Coverage is wide (hundreds of Acts grouped by field) but each Act contributes a few provisions. A separate, earlier Finnish cross-reference project is logged as finland-docceri.
- First seen 2026-12-16, last checked 2026-12-16.

<a id="australia-liubosdzl33"></a>
### lean4-au-law: source-pinned Commonwealth provisions as reviewed Lean rule records

- **Who:** liubosdzl33 (GitHub); same README and plan as web3jenks/lean4-au-law, which stopped at 4 Lean files on 14 Dec
- **Jurisdiction / domain:** Australia (Commonwealth; small South Australian and Western Australian pilots) – Selected provisions: Income Tax Assessment Act ss 6-5, 6-10, 6-15, 8-1; NDIS Act access, plans and revocation; Migration Act s 46; Interpretation Acts
- **Corpus:** Ten-document benchmark cohort of Commonwealth Acts and instruments, each pinned by version and SHA-256; 921 source-reviewed rule records across 267 title-section pairs. Size: 19 Lean files (4.9 MB, mostly generated snapshots). Official source: yes (Federal Register of Legislation).
- **Repository:** https://github.com/liubosdzl33/lean4-au-law – licence none, created 2026-12-15, last commit 2026-12-20, 725 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: see docs/REPRODUCE.md; tools/audit_lean_axioms.py checks for sorry, native_decide and project axioms after lake build. Status: Workflow 'Lean and Python checks' (lean-checks.yml) on push and pull_request runs leanprover/lean-action, lake env lean and tools/audit_lean_axioms.py; latest completed run on main 16 Dec 2026 20:29 UTC succeeded (run 49897500721). Verdict: early; method documented in detail.
- **Techniques:** source-fidelity (each source pinned by version, date, URL and SHA-256); llm-extraction (local Qwen3 8B drafts rules; person reviews against source); proved-vs-read (model output kept as proposal until source reading is checked)
- **Approach (B, L3):** A local model (Qwen3 8B) proposes structured rules with citations; a person reviews them against the source, and Lean checks exhaustive truth tables of each predicate (881 of 882 in Lean, one too large and enumerated in Python). The report records where the model draft dropped conditions that review restored, and treats any candidate conflict as unconfirmed until the wording is checked.
- Source: [Preliminary Australian law logic conflict check (16 Dec 2026)](https://github.com/liubosdzl33/lean4-au-law/blob/main/reports/logic_conflict_report.md)
- First seen 2026-12-16, last checked 2026-12-16.

<a id="philippines-ph-compliance-raphaelmans"></a>
### ph-compliance-lean: bounded Philippine digital-business compliance rules (proof of concept for balaod.ph)

- **Who:** Raphael Mans (GitHub raphaelmans), balaod.ph
- **Jurisdiction / domain:** Philippines – Digital economy: BIR registration and invoicing, digital-services VAT, e-marketplace withholding, data privacy (NPC), e-contracts, Internet Transactions Act, BSP payments, IP, remote hiring
- **Corpus:** 18 issue scopes, each tied to pinpointed statutes, revenue regulations and circulars; a separate inventory of 225 tax questions not yet modelled. Size: 22 Lean files (0.3 MB). Official source: yes (.gov.ph texts mapped in SOURCES.md).
- **Repository:** https://github.com/raphaelmans/ph-compliance-lean – licence Apache-2.0, created 2026-12-15, last commit 2026-12-18, 31 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.37.0; Mathlib: no. Build: lake build; #print axioms audit per module. Status: no CI. Verdict: proof of concept; not yet reviewed by counsel.
- **Techniques:** three-valued (unresolved and approval-pending states kept distinct from false); source-fidelity (every citation ID mapped to a .gov.ph source in SOURCES.md)
- **Approach (B, L3):** Bounded deterministic rules for small digital businesses, each input tagged as law, provider policy, example, assumption or unresolved, with explicit unknown and approval-pending states. Proofs are labelled as internal consistency of the model only; a further tier (review by a lawyer and an accountant) is tracked separately and still open.
- Source: [balaod.ph companion research guides (draft)](https://balaod.ph/research)
- First seen 2026-12-16, last checked 2026-12-16.

<a id="ireland-seanc818"></a>
### lean-irish-law: Irish Constitution, 2026 tax and selected Acts in Lean, plus a Revised Acts reference check

- **Who:** SeanC818 (GitHub)
- **Jurisdiction / domain:** Ireland – Bunreacht na hÉireann (all 52 Articles), 2026 income tax, USC, PRSI and Local Property Tax, employment and housing Acts, court limits and limitation periods, cross-references in the Law Reform Commission's Revised Acts, 2026 Bills
- **Corpus:** 587 Revised Acts (35,809 body sections) for the reference check; hand-written models for the Constitution in both languages and 2026 tax and employment rules; first 25 current Bills. Size: 93 Lean files (5.4 MB). Official source: yes (electronic Irish Statute Book, Oireachtas API, LRC Revised Acts).
- **Repository:** https://github.com/SeanC818/lean-irish-law – licence MIT, created 2026-12-11, last commit 2026-12-15, 94 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build; lake env lean --run tools/ci_check_all_axioms.lean (only the three standard axioms, no sorry). Status: verify.yml on push/PR to main: lake build and axiom check, run of 15 Dec 2026 success. Verdict: CI green.
- **Corpus and faults (as reported):** 587 Revised Acts (35,809 body sections); n/a references checked; n/a faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-15 (commit of 15 Dec). Sections in force cite a repealed section 419 times (343 within the same Act, 76 across Acts), plus 61 possible repeated-word slips; the README calls all of them candidates for review by a lawyer, since a repealed reference can keep legal effect. Excluded records (transitional savings, re-enactments, uncommenced targets, unresolved sections) are listed separately.
- **Techniques:** calc-properties (take-home pay cliffs proved across all whole-euro incomes); ref-resolve (Revised Acts citation graph checked at both ends); in-force (citations of repealed or uncommenced sections flagged); multilingual (Irish and English constitutional texts compared, Irish prevails); differential (PRSI model reproduces Department of Social Protection figures)
- **Approach (B, L3):** Two layers. Hand-written models compute 2026 tax, USC, PRSI, redundancy, leave and notice rules and prove properties over whole input ranges, which surfaces cliff edges where a one-euro raise lowers take-home pay. Generated shards check that Revised Act cross-references resolve and are in force; citations of repealed sections are listed as candidates for a lawyer, with transitional savings and re-enactments kept apart. A different Irish project is logged as ireland-kirwan.
- Source: [Live report](https://seanc818.github.io/lean-irish-law/)
- First seen 2026-12-16, last checked 2026-12-16.

<a id="india-taxlean-akhil"></a>
### TaxLean: India's Income-tax Act, 2025 and Rules, 2026 in Lean 4 (tax engine, regime break-even, cross-references)

- **Who:** Pakala Akhil and Gaddam Srivarsha (GitHub akhil-619)
- **Jurisdiction / domain:** India (Union) – Personal income tax: slabs, s.156 rebate, surcharge with marginal relief, cess, rounding; old vs new regime; equity capital gains; internal cross-references of the Act and Rules
- **Corpus:** Income-tax Act, 2025 as amended by the Finance Act, 2026, and the Income-tax Rules, 2026 (Gazette text). Size: 8,191 provisions; 3,742 internal references in the Act, 1,539 in the Rules; 12 Lean files. Official source: yes (Gazette of India, see SOURCES.md).
- **Repository:** https://github.com/akhil-619/taxlean – licence Apache-2.0, created 2026-12-17, last commit 2026-12-17, 5 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.37.0; Mathlib: no. Build: lake build; tools/audit.sh (no sorry, no native_decide, standard axioms only). Status: build.yml on push and pull_request runs tools/audit.sh (lake build + axiom audit); main run of 17 Dec success (judged by hand). Verdict: small, CI green, audit script forbids native_decide.
- **Corpus and faults (as reported):** 8,191 provisions; 3,742 references checked; n/a faults proved in Lean; 4 confirmed genuine; n/a found by reading. Basis: README of 2026-12-17. 3,742 internal references in the Act checked, plus 1,539 in the Rules, 443 table-row references and 2,497 website links; three slips in the Act and one in the Rules, all confirmed in the Gazette text, none changing the tax due; one further website-only link error.
- **Techniques:** calc-properties (Monotonicity of total tax proved for every income and category); ref-resolve (Internal references of Act and Rules resolved to clause level); open-texture (Two readings of s.156(2)(b) computed side by side)
- **Approach (B, L3 (executable tax engine with universal theorems); L1 for the cross-reference check):** Tax on a given total income for six individual categories is a Lean function; theorems prove that tax never falls as income rises, exact break-even deductions between the two regimes, and cliffs where an extra rupee costs more than a rupee. A separate check of the Act's internal references found four citation slips, confirmed in the Gazette, none of which changes the tax due.
- First seen 2026-12-17, last checked 2026-12-17.

<a id="japan-lawascode-muratataturo"></a>
### Japan Law as Code (条文ラボ): 36 rule models from 24 Japanese statutes in TypeScript, with 57 Lean theorems on thresholds and monotonicity

- **Who:** muratataturo (GitHub)
- **Jurisdiction / domain:** Japan – Labour (breaks, notice, annual leave, minimum wage), daily life, public law, inheritance, tax, contracts, company law; 36 narrowly scoped rules
- **Corpus:** 257 provisions excerpted from 24 Japanese statutes (law reference date 18 Dec 2026), plus a name index of 9,592 laws for search; worked examples from ministry and National Tax Agency materials. Size: 257 provisions, 36 rules, 286 public cases; 2 Lean files (57 theorems). Official source: yes (e-Gov / ministry texts linked per case).
- **Repository:** https://github.com/muratataturo/japan-law-as-code – licence none, created 2026-12-16, last commit 2026-12-27, 782 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.37.0; Mathlib: no (Std only). Build: npm ci && npm run verify; Lean proofs compiled with a pinned Lean binary in CI. Status: verify.yml on push and pull_request has a job 'Lean proofs and differential tests'; latest runs success (judged by hand). Verdict: main engine is TypeScript; Lean holds arithmetic specifications whose results are compared with the TypeScript output; CI green.
- **Techniques:** calc-properties (Exact boundaries and monotonicity of break and leave thresholds proved); differential (Lean results compared with TypeScript engine on 547,046 rows); three-valued (Missing input yields 'insufficient information', not a default zero); open-texture (Contested facts routed to individual review instead of computed)
- **Approach (B, L3 for the arithmetic specifications (universal theorems over naturals); the legal reading itself is in TypeScript and not proved):** A browser tool answers narrow legal questions (for example whether a break is long enough) with TypeScript rule functions, decision logs with sources and hashes, and a 'needs individual review' outcome instead of guessing. Lean files restate the thresholds as functions on natural numbers and prove exact boundaries, minimality and monotonicity (57 theorems, no sorry); proof results are diffed against the TypeScript engine over 547,046 rows. Mutation tests (42 of 42 seeded changes caught) check the example set.
- First seen 2026-12-18, last checked 2026-12-18.

<a id="croatia-nn-ingest-nibzard"></a>
### nn-ingest: Narodne novine crawler with a Lean, Catala and L4 prototype of Croatia's special tax on motor vehicles (NN 136/2002)

- **Who:** nibzard (GitHub)
- **Jurisdiction / domain:** Croatia – Special tax on motor vehicles and vessels: rate tables, base, exemptions, deadlines, fines; successive tables of 2000, 2001 and 2002; corrigendum NN 44/2003
- **Corpus:** Metadata crawler and act graph of the Croatian official gazette (Narodne novine, 1990 onwards); one prototype formalises the consolidated Act NN 136/2002 with its corrigendum. Size: 1 act in Lean (2 files, ~30 theorems); crawler covers the whole gazette archive as metadata. Official source: yes (Narodne novine API, ELI and yearly exports).
- **Repository:** https://github.com/nibzard/nn-ingest – licence none, created 2026-03-29, last commit 2026-12-09, 9 commits, 1 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build in prototypes/special-tax-nn-136-2002/lean; a run log (lean-main.log) is committed. Status: no CI; committed log shows the example evaluations. Verdict: small prototype inside a larger crawler; not built here.
- **Techniques:** calc-properties (Monotonicity and 10-45 % bounds of car tax proved); open-texture (Three readings of surcharge rule, disagreement sets proved); versions (Tables of 2000, 2001, 2002 selected by day, monotone over time); source-fidelity (Printed text versus corrigendum compared for vessel amounts)
- **Approach (B, L3 (universal theorems on the tax tables and on which table applies on a day)):** Tax amounts are Lean functions in exact units; theorems prove that the car tax never falls with price, stays between 10 % and 45 %, did not decrease across the 2000-2002 tables, and that the 2002 table equals the December 2000 table plus 5 % of the price. Three readings of the 100 % surcharge are modelled side by side with proofs of exactly where they disagree; the printed text and the corrigendum are compared. The same act is also written in Catala and L4 in the same folder, which makes it a direct comparison point.
- First seen 2026-12-18, last checked 2026-12-18.

<a id="south-africa-uniform-rules-zharia"></a>
### legal-za-uniform-rules-of-court: the South African High Court Uniform Rules of Court as Lean propositions

- **Who:** Craig Peacock (zharia, GitHub), Cape Town
- **Jurisdiction / domain:** South Africa – Civil and criminal procedure in the High Court: deadlines, service, pleadings, evidence, execution, appeals, curatorship, tariffs
- **Corpus:** Consolidated Uniform Rules of Court (SAFLII text, base of 4 July 2025) with a Gazette amendment register and selected overlays to July 2026. Size: 91 rule identifiers, 45 Schedule forms, 123-instrument amendment chronology. Official source: partly (SAFLII consolidation and Government Gazette notices; base snapshot not the current consolidation).
- **Repository:** https://github.com/zharia/legal-za-uniform-rules-of-court – licence none, created 2026-12-18, last commit 2026-12-29, 3390 commits, 0 stars
- **Replication:** Lean leanprover/lean4:stable; Mathlib: no. Build: lake update && lake build (seven modules). Status: lean.yml (Lean formalisation) on push/pull_request runs lake build and a guard against sorry, admit and unapproved axioms; latest main run 18 Dec 2026 success (judged by hand; several failing runs earlier the same day). Verdict: small core-Lean model with CI; coverage partial per README, not independently legally validated.
- **Techniques:** procedure (Pleadings, service, appeals and execution encoded as procedural requirements); versions (Base text plus dated Gazette amendment and tariff overlays); source-fidelity (Rule-by-rule source index and amendment register with unresolved gaps listed)
- **Approach (B, L2–L3 (deadlines and procedural requirements as predicates)):** Procedural requirements are typed structures with validity predicates (notice periods, leave and good cause, joinder) and theorems that state their consequences; a deadline model counts court days with recess and public-holiday calendars. The README says a proof establishes a property of the encoded model, not that it is a complete or correct reading of the Rules.
- **To do:** No LICENSE file. Created 18 Dec with imported history; re-check coverage ledger and whether CI stays green.
- Source: [Public guide and searchable Rules](https://zharia.github.io/legal-za-uniform-rules-of-court/)
- First seen 2026-12-18, last checked 2026-12-18.

<a id="comparative-five-jurisdictions-renjie"></a>
### Multi-Jurisdictional Formal Legal Reasoning: constitutional amendment procedure and theft in Germany, France, China, England and Wales and New York

- **Who:** Renjie Li (renjie22122-maker, GitHub)
- **Jurisdiction / domain:** Comparative: Germany, France, China, United Kingdom (England and Wales), United States (New York) – Constitutional amendment procedure, choice of law across time (China/US contracts), criminal law pilot (age of responsibility, theft, attempt), a toy legislative-reform model
- **Corpus:** 115 cited sources with versions (mostly indexes, Chinese summaries and short excerpts), 25 synthetic procedure scenarios, 5 partial checks of real records, 68 synthetic criminal scenarios. Size: 30 Lean files. Official source: partly (links to official texts; summaries are the author's).
- **Repository:** https://github.com/renjie22122-maker/Multi_Jurisdictional_Formal_Legal_Reasoning – licence Apache-2.0, created 2026-12-18, last commit 2026-12-18, 1 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.24.0; Mathlib: no. Build: lake build (one Lake workspace). Status: no GitHub Actions workflow. Verdict: single commit, core Lean, no CI; pilot scope stated in README.
- **Techniques:** three-valued (Screens return met, not met or needs facts (Option Bool)); calc-properties (Threshold and age conditions proved by iff-theorems for all inputs); differential (Counterexample search compares five jurisdictions under one shared assumption); versions (Cross-temporal choice of law before and after the Civil Code)
- **Approach (B, L2–L3 (vote thresholds, ages, elements as checks)):** Shared Lean types for sources, time, evidence and checks; each jurisdiction defines its actors, procedures and exceptions. Screens return met, not met or undetermined, with iff-theorems for thresholds, and a counterexample search shows where a uniform assumption (for example a voting age of 18) fails per country. The README credits lean-cn-law for the layering and counterexample method and says it cannot be used to decide guilt or sentence.
- **To do:** Single commit; check whether CI and real-record coverage grow.
- First seen 2026-12-18, last checked 2026-12-18.

<a id="south-africa-dva-zharia"></a>
### legal-za-domestic-violence-act: South Africa's Domestic Violence Act 116 of 1998 and its 2022 Regulations in Lean 4

- **Who:** Craig Peacock (zharia, GitHub), Cape Town
- **Jurisdiction / domain:** South Africa – Domestic violence: protection orders, warrantless arrest and entry, reporting duties, prosecution limits, penalties, regulations and forms
- **Corpus:** Consolidated Act as amended to 2021 and 2024, Domestic Violence Regulations 2022 with Forms 1–42 and Form 6A (2025), delegated instruments and commencement notices from the Government Gazette. Size: 15 Lean files; 92 anchored statutory rules, 37 regulations, 43 forms. Official source: partly (supplied consolidated text and Gazette sources; README calls the formalisation partially complete).
- **Repository:** https://github.com/zharia/legal-za-domestic-violence-act – licence none, created 2026-12-18, last commit 2026-12-29, 15400 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.19.0; Mathlib: no. Build: make setup && make verify (lake update, lake build, lake exe dvaFormalisation). Status: lean.yml (Lean formalisation) on push/pull_request touching Lean files runs lake build and lake exe; latest main run 18 Dec 2026 success (judged by hand; two failing runs minutes earlier). Verdict: core-Lean model with CI; partial coverage stated in README; no licence.
- **Techniques:** procedure (Case stages, service, return dates, variation and appeal as a transition relation); versions (Amendment history incl. 2021 Act, 2024 offence and 2025 Form 6A); source-fidelity (Section and form inventory with coverage index tied to Gazette sources)
- **Approach (B, L2–L3 (thresholds, deadlines and offence elements as predicates)):** Same author and layout as the Uniform Rules of Court model. Actors, relationships, orders, arrest thresholds and deadlines are typed structures with predicates; a case-stage transition relation covers procedure, and an inventory module lists every section, rule and form with counts proved by decide. Preamble principles are kept as interpretive context, not decisive rules.
- **To do:** No LICENSE file; check coverage growth and whether CI stays green.
- First seen 2026-12-19, last checked 2026-12-19.

<a id="india-kerala-police-manual-rkever"></a>
### Kerala Police Manual Lean 4 audit seed: superseded citations, cross-references and custody deadlines

- **Who:** rkever2000 (GitHub)
- **Jurisdiction / domain:** India (Kerala) – Police administration and criminal procedure (Kerala Police Manual 1969 against Kerala Police Act 2011, BNS and BNSS 2023)
- **Corpus:** Synthetic sample orders standing in for the Kerala Police Manual (the README says no Manual text is copied), plus a repeal map from the old to the new statutes and a few BNSS provisions. Size: 2 Lean files; sample corpus. Official source: no (synthetic placeholders; statutes cited by section).
- **Repository:** https://github.com/rkever2000/kerala-police-manual-lean – licence MIT, created 2026-12-18, last commit 2026-12-18, 6 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build && lake exe kpm-audit. Status: ci.yml (CI) on push/pull_request runs lake build, lake exe kpm-audit and an axiom check; latest main run 18 Dec 2026 success (judged by hand). Verdict: small seed with CI; sample data only, open call for reviewers.
- **Techniques:** in-force (Repeal map flags citations to superseded IPC, CrPC and 1960 Act); ref-resolve (Decide checks internal cross-references between sample orders); open-texture (Open-textured orders tagged as needing human legal judgement)
- **Approach (B, L1–L2 (citation status and one custody deadline)):** A Lean enumeration of statutes with a superseded flag and a repeal map flags citations to the Kerala Police Act 1960, IPC and CrPC; decide checks unique order IDs, broken internal references and undefined glossary terms, and one theorem states a 24-hour custody gate after BNSS. Open-textured orders are tagged for human review. Data are synthetic, so no findings about the real Manual are claimed.
- **To do:** Synthetic data only; check whether real Manual orders are added.
- First seen 2026-12-19, last checked 2026-12-19.

<a id="canada-bill-c22-mikechong"></a>
### Bill C-22 in short: a sourced brief on Canada's Lawful Access Act, 2026 with a Lean 4 model of the bill and Charter section 8 tests

- **Who:** Mike Chong (@realMikeChong; GitHub MikeChongCan)
- **Jurisdiction / domain:** Canada – Lawful access and metadata retention (Bill C-22, 45th Parliament) and the Charter right against unreasonable search and seizure (s. 8, s. 1 justification)
- **Corpus:** Text of Bill C-22 as passed by both chambers (awaiting royal assent on 16 Dec 2026), the CSIS Act, and Supreme Court of Canada decisions summarised as assumptions (Spencer, Bykovets, Reeves, Collins, Oakes and others). Size: 12 Lean files. Official source: yes (LEGISinfo and Justice Laws links); case law as the author's summaries.
- **Repository:** https://github.com/MikeChongCan/lean-bill-c22 – licence none, created 2026-12-16, last commit 2026-12-16, 18 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.37.0; Mathlib: no. Build: lake build; lake env leanchecker C22 C22.Audit. Status: lean.yml (Lean) on push/pull_request uses leanprover/lean-action and runs leanchecker; latest main run 16 Dec 2026 success (judged by hand). Verdict: small model of one bill with CI; constitutional outcomes stated as assumptions; no licence.
- **Techniques:** open-texture (Court findings on privacy and proportionality left as explicit assumptions); procedure (Commencement by order, order expiry and burden of proof modelled); in-force (Proves the day-180 start of Part 1 need not trigger retention)
- **Approach (B, L2–L3 (commencement and order duration; burden of proof under s. 8 and s. 1)):** Checks two public claims about the bill against its text: a theorem shows that the 180-day start of Part 1 does not by itself start metadata retention, and another that cabinet can still require it by day 180. Charter tests are modelled with the court's findings as explicit assumptions, so the proofs show which findings decide each outcome and who bears the burden, not how a court will rule.
- **To do:** No LICENSE file; bill awaiting royal assent on 16 Dec; check updates after assent.
- Post: [@realMikeChong, 2026-12-17](https://x.com/realMikeChong/status/2133528469971820916) – Looks for partners to challenge Bill C-22 and cites his own Lean formalisation of the bill.
- First seen 2026-12-19, last checked 2026-12-19.

<a id="denmark-simo-lawlib"></a>
### Lawlib: a small layered library of Danish law in Lean 4 (Criminal Code general part, Road Traffic Act, Copyright Act) used to check an AI agent's legal answer

- **Who:** simo899t (GitHub; AI student at SDU per profile)
- **Jurisdiction / domain:** Denmark – Criminal law general part (Straffeloven §§ 15, 19), road traffic (Færdselsloven § 4, § 118; signal rules), copyright offences (Ophavsretsloven § 76)
- **Corpus:** A handful of hand-written provisions with section citations and short quotations; consolidated acts cited by LBK number and retsinformation.dk ELI links. Size: 6 Lean files (about 4 KB). Official source: cited (retsinformation.dk ELI); not hash-pinned.
- **Repository:** https://github.com/simo899t/legal_lean – licence none stated, created 2026-11-10, last commit 2026-12-19, 5 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.35.0; Mathlib: no. Build: lake build. Status: lean_action_ci.yml (lean-action) on push and pull_request; all three runs failed, latest 19 Dec 2026. Verdict: early sketch; CI failing; README empty, the rest of the repo is a course presentation.
- **Techniques:** defeasibility (special act overrides the Criminal Code's default negligence standard); differential (an AI agent's stated answer is checked step by step against the rules)
- **Approach (B, L3 (a few decidable rules)):** Provisions are Bool functions or Offence records named by section; a special act overrides the Criminal Code's default fault standard. An example records an AI agent's wrong answer (a 14-year-old fined for a red light) and shows decide rejecting the faulty step, then proves the corrected answer.
- **To do:** Re-check whether CI turns green and a README appears; separate from the three other Denmark entries.
- First seen 2026-12-19, last checked 2026-12-19.

<a id="italy-osservatorio-spesa"></a>
### Osservatorio Spesa Pubblica: Italian municipal accounts checked against D.Lgs. 118/2011 and TUEL rules in Lean 4

- **Who:** Jacoposchenetti (GitHub)
- **Jurisdiction / domain:** Italy – Public finance law for municipalities: harmonised accounting (D.Lgs. 118/2011) and TUEL limits (cash advances art. 222, borrowing art. 204); procurement red flags (non-Lean)
- **Corpus:** Municipal financial statements (rendiconti) and SIOPE cash data; ANAC BDNCP procurement data and MEF-RGS payment-delay data are used only in the non-Lean dashboard. Size: README: 242 theorems; 333 Lean files generated per municipality and year. Official source: yes (SIOPE, MEF-RGS, ANAC open data).
- **Repository:** https://github.com/Jacoposchenetti/osservatorio-spesa-pubblica – licence none stated, created 2026-12-19, last commit 2026-12-28, 18 commits, 0 stars
- **Replication:** Lean v4.24.0 (README); Mathlib: no. Build: lean/ subproject with lakefile.toml; Lean files generated by scripts/gen_lean.py. Status: only GitHub Pages deployment runs; no Lean CI. Verdict: generated decide checks on data; not built here.
- **Techniques:** calc-properties (statutory accounting identities checked in exact cents for each statement)
- **Approach (B, L1 (arithmetic identities on reported figures)):** A small rules file defines accounting identities and thresholds over integer cents (residues, totals as sums of parts, cash balance, result composition, minimum bad-debt provision); a generator writes one file per municipality and year whose theorems apply these rules to the published figures, each closed by decide. The law appears as the source of the identities rather than as modelled provisions.
- **To do:** README counts (242 theorems) vs 333 generated files not reconciled; re-check for Lean CI and licence.
- Source: [Project web app](https://jacoposchenetti.github.io/osservatorio-spesa-pubblica/)
- First seen 2026-12-20, last checked 2026-12-20.

<a id="usa-massachusetts-reaganm99"></a>
### Massachusetts Law in Lean: Constitution, General Laws and CMR with a provision-to-theorem register

- **Who:** reaganm99 (GitHub)
- **Jurisdiction / domain:** United States (Massachusetts) – Massachusetts Constitution, General Laws and Code of Massachusetts Regulations: selected propositions and worked examples (deadlines, age limits, unit conversions)
- **Corpus:** Statewide inventory of the Constitution, General Laws and CMR with source links; generated Lean candidate rules tested on synthetic facts; registered topic proofs. Size: README: 45,338 inventory records (42,986 with text); 1,395 of 2,336 units with at least one registered proof; 1,274 registered theorems; 650 .lean files. Official source: yes (mass.gov and malegislature.gov texts, linked per result).
- **Repository:** https://github.com/reaganm99/Massachusetts-Law-in-Lean – licence none stated, created 2026-12-21, last commit 2026-12-28, 18 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.24.0; Mathlib: no. Build: per-file `lean` on proof modules; VERIFY.md describes a rebuild with checksums. Status: no GitHub Actions runs. Verdict: large generated layer plus hand-registered proofs; not built here.
- **Techniques:** source-fidelity (each result tied to source text, page link and assumptions); procedure (filing deadlines with business-day extension proved feasible iff a bound holds); proved-vs-read (coverage counts kept apart from whole-provision semantic review, none passed)
- **Approach (B, L3 (selected provisions)):** Each registered result links a provision to a Lean theorem with stated assumptions; e.g. a proof that a review decision can meet both a 60-day minimum and a 30-day limit exactly when receipt day plus the business-day extension reaches 30. The README says 3.4% of text records have a direct proof link, no provision has passed whole-provision review, and no all-pairs conflict search was done. Notes in the code are mostly in Chinese. Same owner as the China local-rules entry.
- **To do:** No licence; check whether CI or a build log appears and whether coverage grows past batch 22.
- Source: [Repository (spotted list, 21 Dec 2026)](https://github.com/reaganm99/Massachusetts-Law-in-Lean)
- First seen 2026-12-21, last checked 2026-12-21.

<a id="netherlands-nl-tax-evgastap"></a>
### nl-tax-lean: Dutch income tax 2026 and toeslagen as a Lean model with theorems on cliffs and marginal rates

- **Who:** Evgastap (GitHub)
- **Jurisdiction / domain:** Netherlands – Wet inkomstenbelasting 2001 (boxes 1, 2 and 3, heffingskortingen, own home) and the four toeslagen, tax year 2026
- **Corpus:** Hand-written model of the 2026 income tax and allowances; each definition cites its article and quotes the Dutch text; tests from Belastingdienst worked examples and case law. Size: 52 .lean files. Official source: yes (statute text quoted per definition; official examples as tests).
- **Repository:** https://github.com/Evgastap/nl-tax-lean – licence MIT, created 2026-12-20, last commit 2026-12-25, 21 commits, 1 stars
- **Replication:** Lean leanprover/lean4:v4.37.1; Mathlib: yes. Build: lake build; the build fails on sorry, native_decide, extra axioms or an unmarked definition. Status: no GitHub Actions runs. Verdict: small, carefully scoped model; not built here.
- **Techniques:** calc-properties (marginal-rate bounds, non-monotone table and cliffs proved over income ranges); source-fidelity (each definition cites its article and quotes the Dutch text); open-texture (open points marked as model choices; build fails on unmarked definitions); differential (tests replay Belastingdienst worked examples and court cases)
- **Approach (B, L3):** Rules are functions over exact rationals; theorems quantify over income ranges, e.g. an employee's top marginal rate is 56.01% (tax plus lost labour credit), the 2026 table is not monotone, a 40-cent window has a negative marginal rate, and one day of birth changes tax by about 2,545 euros. Open questions in the law are marked as model choices. The README says no tax adviser or lawyer has reviewed it.
- **To do:** Check for CI and outside review.
- Source: [Repository (spotted list, 20 Dec 2026)](https://github.com/Evgastap/nl-tax-lean)
- First seen 2026-12-21, last checked 2026-12-21.

<a id="usa-ecra-juanaroig"></a>
### lean-electoral-count-reform-act: the US Electoral Count Reform Act of 2022 as an executable Lean model

- **Who:** Juan Andres Roig (GitHub JuanARoig)
- **Jurisdiction / domain:** United States (federal) – Electoral Count Reform Act of 2022 (Title I of Division P, Pub. L. 117-328; 3 U.S.C. §§ 5–15): certification, objections, joint session, majority calculation
- **Corpus:** One federal act modelled by hand, with a statutory crosswalk per section and a replay of the 2024 count. Size: 71 named theorems in four modules; 8 .lean files. Official source: yes (govinfo and uscode.house.gov, linked).
- **Repository:** https://github.com/JuanARoig/lean-electoral-count-reform-act – licence MITNC-1.0 (custom: MIT terms plus a no-Claude clause; GitHub reports NOASSERTION), created 2026-12-20, last commit 2026-12-20, 2 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.37.1; Mathlib: no. Build: lake build; lake test; verify.sh also runs leanchecker and replays proofs. Status: CI judged by hand: ci.yml on push/pull_request runs verify.sh (lake build, lake test, leanchecker); latest main run 20 Dec 2026 success. Verdict: small, self-contained, CI green.
- **Techniques:** procedure (objections, joint-session order and certification deadlines modelled with proofs); calc-properties (adjusted majority proved exact for any number of seats); three-valued (review-required result kept apart from a count with no majority); differential (replays the 2024 totals for all states and D.C.)
- **Approach (B, L3):** Counting rules, objection thresholds, session order and certificate timing are typed functions with theorems; the headline result shows that the ground of a sustained objection (unlawful certification vs irregular vote) changes whether 269 votes is a majority, and gives the exact condition for any count. An audit function distinguishes an incomplete record from a completed count with no majority.
- Source: [Repository (GitHub search, 21 Dec 2026)](https://github.com/JuanARoig/lean-electoral-count-reform-act)
- First seen 2026-12-21, last checked 2026-12-21.

<a id="chile-transmigrado"></a>
### leyes-chile-lean (Transmigrado): Chilean Labour Code and other statutes as defeasible rules in Lean 4

- **Who:** Transmigrado (GitHub)
- **Jurisdiction / domain:** Chile – Código del Trabajo (holidays, fixed-term contracts, dismissal and severance, working hours, Ley Karin, Ley 21.561), with smaller modules on succession, constitutional quorums, consumer guarantees and second-category income tax
- **Corpus:** Articles imported from the official Ley Chile XML (BCN) by a script, each Lean module declares the articles it covers; a weekly workflow re-imports to catch reforms. Size: 48 .lean files (0.8 MB); coverage report counts structural reading and proved semantics per article (e.g. Constitution 5 of 168 with theorems). Official source: yes (BCN Ley Chile XML).
- **Repository:** https://github.com/Transmigrado/leyes-chile-lean – licence none stated (no LICENSE file), created 2026-12-21, last commit 2026-12-28, 163 commits, 1 stars
- **Replication:** Lean leanprover/lean4:v4.15.0; Mathlib: no. Build: lake build. Status: Judged by hand: ci.yml 'Verificación Lean' runs lake build and a no-sorry check on push and pull_request; latest main run 22 Dec 2026 success (one failure earlier the same day). Verdict: CI green; no licence, so read only.
- **Techniques:** defeasibility (rules carry priority: special over general, later, higher); conflicts (antinomy and gap detectors in Nucleo/Regla.lean); calc-properties (floors, caps and monotonicity of holiday and severance proved); open-texture (ambiguous phrases parametrised; open legal concepts left as input facts); in-force (references to repealed articles detected and proved)
- **Approach (B, L3):** Each article is a Regla with a factual condition, a consequence, a priority (special, later, higher) and its source article, so apparent antinomies between general and special rules are resolved rather than reported. Calculators for holidays, severance and working hours carry general theorems over all inputs (omega proofs, not only decide). Ambiguous phrases are parameters, and a findings file lists open readings, references to repealed articles and misdirected references. A reform checker lists which stated properties a changed parameter set breaks; an experiment compares an LLM's settlement checks with the Lean validator on 60 synthetic cases.
- First seen 2026-12-22, last checked 2026-12-22.

<a id="canada-merger-control-mohitsethi"></a>
### canada-merger-control-lean: Canadian merger notification and Investment Canada Act review rules

- **Who:** Mohit Sethi (mohitsethi1, GitHub; @_MohitSethi)
- **Jurisdiction / domain:** Canada – Competition Act Parts VIII and IX, Notifiable Transactions Regulations, Investment Canada Act and its regulations, national security review periods
- **Corpus:** Selected provisions of two Acts and four regulations, quoted in source/ and compared with the Justice Department's XML. Size: 30 .lean files; 345 worked examples. Official source: yes (Justice Laws XML; Investment Canada Act current to 2026-12-07, the rest to 2026-11-29).
- **Repository:** https://github.com/mohitsethi1/canada-merger-control-lean – licence MIT (code); statute text under the Reproduction of Federal Law Order, created 2026-12-23, last commit 2026-12-23, 13 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.23.0; Mathlib: no. Build: lake build; lake env lean Local.lean for own facts. Status: Workflow 'build' (build.yml), on push and pull_request, runs leanprover/lean-action with build: true and an index check; latest run on main 23 Dec 2026 00:12 UTC succeeded (judged by hand, 23 Dec 2026). Verdict: CI green; worked examples fail the build if an answer changes; usable as a library.
- **Techniques:** procedure (waiting periods, holiday rules and review timelines computed from dates); three-valued (judgment tests entered as met, not met or undetermined); open-texture (chosen readings of open wording listed in a separate file); source-fidelity (index quotations checked word for word against official XML)
- **Approach (B, L3):** Facts of a deal go in; the code says whether it must be notified or reviewed, when it may close, and which sections it used. Tests that need judgment (substantial lessening of competition, control in fact) are supplied by the user as met, not met or undetermined. A separate file lists the reading chosen where the wording is open. The checks are mainly worked examples rather than theorems over all inputs.
- **To do:** No outside review; check for theorems over all inputs and new yearly thresholds in 2027.
- Post: [@_MohitSethi, 2026-12-23](https://x.com/_MohitSethi/status/2135530448914964533) – Launch: after seeing others put law into Lean, the author did it for their own area, merger notification and foreign investment review.
- First seen 2026-12-23, last checked 2026-12-23.

<a id="peru-lexverify-pinedo"></a>
### LexVerify-PE: 29 Peruvian laws and resolutions modelled in Lean 4, with 35 catalogued inconsistencies

- **Who:** Alejandro Pinedo (AlejandroPinedo, GitHub)
- **Jurisdiction / domain:** Peru – Selected articles on administrative procedure, income tax and VAT, labour, consumer protection, data protection, public procurement, the Constitution (dissolution, censure, vacancy), elections, banking, pensions, civil and criminal limitation periods
- **Corpus:** Numeric and procedural rules of 29 instruments, usually a few articles of each, held as JSON records with a cited source and modelled by hand-sized Lean modules. Size: 29 instruments; 102 .lean files (0.2 MB). Official source: partly (README names SPIJ, El Peruano and SUNAT; the articles are summarised, not reproduced in full).
- **Repository:** https://github.com/AlejandroPinedo/lexverify-pe – licence none stated (no LICENSE file), created 2026-12-17, last commit 2026-12-23, 9 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.37.0; Mathlib: no. Build: cd lean && lake build. Status: Judged by hand: ci.yml 'LexVerify-PE CI' runs lake build and a no-sorry check on push to main and pull_request; latest main run 23 Dec 2026 success. Verdict: CI green; no licence, so read only.
- **Corpus and faults (as reported):** 29 laws and resolutions (selected articles); n/a references checked; 35 faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-23. 35 catalogued inconsistencies, each with a Lean theorem about the model on a concrete case. Many are sharp thresholds or unequal time limits that the legislator may have intended. The README does not say that a lawyer has reviewed them.
- **Techniques:** calc-properties (deadlines, fines, tax and benefit functions with proved invariants); conflicts (empty fine ranges and clashing time limits proved on concrete cases); procedure (dissolution and censure of Congress, electoral seats, administrative deadlines); versions (23 simulated amendments re-run against the existing proofs); differential (parity tests between the web calculators and Lean values)
- **Approach (B, L3):** Each instrument becomes small executable functions (deadlines, fines, thresholds, tax bands) with amounts in integer cents; theorems state some general properties, and a concrete case checked by decide shows each reported inconsistency. The 35 entries mix empty fine ranges and overlapping deadlines with sharp thresholds and unequal time limits, which may be deliberate policy. A tool re-runs the proofs against 23 simulated amendments, and tests compare the web calculators with the Lean values.
- **To do:** No LICENSE file; re-check licence, and whether a lawyer reviews the 35 findings.
- Source: [Public explorer with calculators (Spanish)](https://alejandropinedo.github.io/lexverify-pe/)
- First seen 2026-12-24, last checked 2026-12-24.

<a id="harvey-lab-audit-pramaana"></a>
### Pramaana Labs: 100 tasks of Harvey's Legal Agent Benchmark formalised in Lean, 29 with contradictions

- **Who:** Pramaana Labs (Kishan Jani, Sanjay Ganapathy, Arnav Mehta)
- **Jurisdiction / domain:** none (benchmark of simulated client matters, mostly US commercial practice) – Contract review and redlining tasks: collateral and master agreements, bond indentures, SEC settlement, fund terms, software contracts
- **Corpus:** 100 tasks drawn at random from the public Legal Agent Benchmark 1.0 (over 1,200 tasks): instructions, client documents and pass/fail rubric; quotations linked to a pinned commit of the benchmark. Size: 100 tasks; 38 issues in 29 of them. Official source: n/a (benchmark files, not legislation).
- **Repository:** https://github.com/pramaana-labs/harvey-lab-contradictions – licence MIT, created 2026-12-23, last commit 2026-12-23, 2 commits, 2 stars
- **Replication:** Lean not stated; Mathlib: unknown. Build: none: the four worked examples are in Prameya, a controlled-English layer over Lean, and are described as excerpts for reading, not for running. Status: no .lean files and no GitHub Actions workflow (24 Dec 2026). Verdict: the findings can be checked by hand against the quoted passages; the Lean proofs cannot be re-run from the repository.
- **Corpus and faults (as reported):** 100 benchmark tasks; n/a references checked; n/a faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-23. 38 issues in 29 of 100 tasks: 18 errors carried over from task documents, 13 rubric against instructions, 7 rubric against documents (index table). The project says each contradiction was found by formalising the task in Lean, but publishes worked proofs for four examples only and no Lean code, so no count of proved faults is given here.
- **Techniques:** conflicts (rubric criteria shown incompatible with playbook, instructions or arithmetic); source-fidelity (both conflicting passages quoted and linked to a pinned commit)
- **Approach (B, L3):** Two passes per task. The first writes the facts, rules and sums in the client documents as Lean statements and looks for conflicts among them; the second adds the draft, the partner's instructions and the grading rubric and asks whether all criteria can be met together. The conflicts are sorted into rubric against instructions, rubric against documents, and errors carried over from the documents. The object checked is a benchmark and its paperwork, not the law itself.
- **To do:** Check whether the Lean code behind the 38 issues is published and whether Harvey corrects the tasks.
- Source: [Auditing Frontier Legal Benchmarks With Formal Methods (23 Dec 2026)](https://pramaanalabs.ai/blog/auditing-frontier-legal-benchmarks-with-formal-methods)
- Post: [@sanjaygsub, 2026-12-24](https://x.com/sanjaygsub/status/2135888642128404498) – Launch post: 29 of 100 benchmark tasks contain contradictions between rubric, instructions and documents; in one, a model met 59 of 60 criteria and failed because the rubric banned what the playbook allows. In replies the author says the conflicts are about meaning, not missing references, and that a tax benchmark was audited earlier.
- Post: [@PramaanaLabs, 2026-12-24](https://x.com/PramaanaLabs/status/2135971535194398902) – Company post on the same audit: a correct answer can fail when instructions, documents and rubric disagree.
- Post: [@jinulee_v, 2026-12-24](https://x.com/jinulee_v/status/2135991809025134865) – Reply asking for the raw Lean code of at least one example instead of the controlled-English layer, to see the actual definitions and theorems.
- First seen 2026-12-24, last checked 2026-12-24.

<a id="taiwan-traffic-xunhaoz"></a>
### taiwan-traffic-law-lean: road traffic rules in Taiwan Province of China as small models, with 53 families of flaws

- **Who:** Xunhaoz (GitHub)
- **Jurisdiction / domain:** Taiwan Province of China – Road traffic: penalty act, safety rules, signs and signals rules, motorway rules, and one article of the uniform penalty standards
- **Corpus:** Four road traffic instruments read article by article, with source excerpts and a ledger of every article in docs/. Size: 626 articles plus one article of the penalty standards; 192 theorems in 9 Lean modules. Official source: yes (Laws & Regulations Database, texts up to 18 December 2026).
- **Repository:** https://github.com/Xunhaoz/taiwan-traffic-law-lean – licence none stated (no LICENSE file), created 2026-12-25, last commit 2026-12-25, 2 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.37.1; Mathlib: no. Build: lake build. Status: no Lean workflow; GitHub Actions only publishes the site. Verdict: not built; the audit logs in docs/ were written by AI agents of the project, not by an outside reviewer.
- **Corpus and faults (as reported):** 626 articles (four instruments); n/a references checked; 53 faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-25 (commit 978eea1). 53 families of flaws backed by 192 theorems (22 families in the first version, on the same day). They are flaws of the modelled rules under stated physical assumptions, not broken references. The review logs are by AI agents; no lawyer or traffic engineer is named.
- **Techniques:** conflicts (situations in which no lawful action remains, proved as deadlocks); calc-properties (yellow-light, stopping-distance and penalty thresholds compared); deontic-types (shared predicates for lawful action and normative deadlock); source-fidelity (statutory excerpts and an article-by-article ledger in docs/)
- **Approach (B, L3):** Distances, speeds, times and duties from the rules become small models, and theorems show situations where the rules cannot all be followed or give odd results: a turning vehicle that entered lawfully on a green light shared with pedestrians is left with no lawful move when the signal changes, a yellow light too short to stop or clear, penalties that make refusing a test cheaper than taking it. The result depends on physical assumptions written into each model. Every article was read, but only those behind a flaw are modelled.
- **To do:** No LICENSE file and no Lean CI; check whether they appear and whether anyone outside the project reviews the 53 families.
- Source: [Interactive site with the flaws as playable scenes](https://xunhaoz.github.io/taiwan-traffic-law-lean/)
- Source: [Report (Traditional Chinese)](https://github.com/Xunhaoz/taiwan-traffic-law-lean/blob/main/REPORT.md)
- First seen 2026-12-25, last checked 2026-12-26.

<a id="delaware-dgcl-govlean"></a>
### GovLean: Delaware General Corporation Law as 355 checks that answer yes, no or open

- **Who:** goodvernance (GitHub)
- **Jurisdiction / domain:** Delaware (US state) – Corporate law: stock and options, dividends, board and stockholder votes, written consents, charter amendments, mergers, dissolution
- **Corpus:** The Delaware General Corporation Law with acts enacted as of 1 October 2026, plus 22 rules from court rulings; the statute is fetched from the official site and not redistributed. Size: 163 of 204 sections have rules; 1,381 rules, 355 checks; 71 Lean files (2.0 MB). Official source: yes (delcode.delaware.gov, compared by checksum).
- **Repository:** https://github.com/goodvernance/govlean – licence Apache-2.0, created 2026-12-24, last commit 2026-12-28, 7 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.37.1; Mathlib: no. Build: lake build; scripts/verify.sh. Status: Workflow 'Tests' (tests.yml) on push to main and pull_request builds the library, tests and tools with leanprover/lean-action; latest run on main 26 Dec 2026 succeeded (run 51885169235). Verdict: CI green; packaged for Python with an MCP server.
- **Corpus and faults (as reported):** 204 sections of the statute (163 with rules); n/a references checked; n/a faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README and docs/testing.md of 2026-12-26 (commit 596d62e). The project looks for defects in corporate acts, not in the statute, so no fault count is given. On 67 questions from 2026 court decisions it reports 49 right, 13 without a check, 3 open and 2 wrong; the program was frozen before the cases were read.
- **Techniques:** procedure (votes, quorums, consents and order of steps, with general theorems); three-valued (answers yes, no or open when facts or law are unsettled); source-fidelity (every quote compared word for word with the official text); differential (tested on 67 court-decided questions and filings of 2,328 meetings)
- **Approach (B, L3):** A corporate act is described as facts and checked against rules that each quote one sentence of the statute or a ruling. The answer is open when a fact is unknown or the law leaves the point to a judge. Lean proves that the checker agrees with its rules, and a set of theorems covers every company at once, for example that half the votes never remove a director unless a class elects that seat. Whether a rule says what the law says is not proved: AI wrote most rules and other AI readers compared them with the statute, and the README expects that some are wrong.
- **To do:** Check for an outside review by a Delaware lawyer and for the announced rules of other states.
- Source: [SPEC.md: each rule beside the sentence it comes from](https://github.com/goodvernance/govlean/blob/main/SPEC.md)
- Source: [How it is checked](https://github.com/goodvernance/govlean/blob/main/docs/testing.md)
- Source: [Python package](https://pypi.org/project/govlean/)
- First seen 2026-12-26, last checked 2026-12-29.

<a id="china-sizhi-king-ty"></a>
### Sizhi: a workbench that tests legal arguments of AI agents against the lean-cn-law models

- **Who:** King-ty (GitHub)
- **Jurisdiction / domain:** China – National laws and regulations, through the models and texts of lean-cn-law
- **Corpus:** A pinned version of lean-cn-law, used as a submodule: its models are compiled for the browser and its text corpus is used to check quotations. Size: 23,984 of 24,503 public models can be run, across 439 laws (v0.3.0, README); 3 Lean files of its own. Official source: indirect (texts of lean-cn-law).
- **Repository:** https://github.com/King-ty/sizhi – licence MITNC-1.1 (source available; excludes some parties), created 2026-12-25, last commit 2026-12-29, 46 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: npm run build:models (calls lake build on the upstream models); npm run verify. Status: Workflow 'CI' (ci.yml) on push to main succeeded on 26 Dec 2026 (run 51966939291), but Lean is compiled inside a Node script with restored caches and prebuilt files, so it does not count as a verified Lean build. Verdict: not built; no theorems of its own, the Lean part runs models and evaluates formulas.
- **Techniques:** three-valued (formula evaluator with an undetermined value; undetermined never counts as proved); source-fidelity (quotations matched word for word against a pinned corpus); conflicts (draft rules compared with existing models for counterexamples, using Z3)
- **Approach (B, L3):** An agent submits a conclusion with the models it relies on, a formula joining them, quotations and extracts from the case file. The tool runs the models, evaluates the formula in three-valued logic written in Lean, compares each quotation word for word with the pinned text and requires an extract for each fact; one failure rejects the whole package. It then sets each fact to unknown in turn to show which ones decide the result. The README says that this is not a proof that the models match the meaning of the law. A second mode searches for conflicts between a draft rule and existing models with Z3.
- **To do:** Check whether the Lean compilation gets its own CI step and whether other corpora are supported.
- Source: [Web version](https://king-ty.github.io/sizhi/)
- First seen 2026-12-26, last checked 2026-12-26.

<a id="ecuador-codigo-trabajo-aguiar"></a>
### ecu_lean-law: Ecuador's Labour Code article by article, with cost estimates from survey data

- **Who:** Víctor Aguiar, Hugo Aguiar and Cindy Aguiar (GitHub vaguiarl)
- **Jurisdiction / domain:** Ecuador – Labour Code (Código del Trabajo), with linked constitutional, social-security and profit-sharing rules
- **Corpus:** All 663 articles of the Labour Code as amended to 18 May 2026: one typed record per article (status, category, a summary, monetary unit, threshold, internal citations) and executable functions for the rules with numbers. The full text is not in the repository.. Size: 663 articles, 371 executable rules, 290 theorems and 96 numerical examples (README); 31 .lean files (0.7 MB). Official source: partly (consolidated text published by the public defender's library, prepared by a private legal publisher; not redistributed).
- **Repository:** https://github.com/vaguiarl/ecu_lean-law – licence MIT, created 2026-12-27, last commit 2026-12-27, 2 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.37.1; Mathlib: no. Build: lake build; lake exe ecuador-labor-law. Status: Workflow 'Lean 4 Verification CI' (lean_ci.yml) on push to main and pull_request scans for sorry and added axioms, then runs lake build and the audit program; latest run on main 27 Dec 2026 succeeded (run 52052687057). Verdict: CI green; core Lean only; two commits, so no history to judge; the statistical part needs microdata downloaded separately.
- **Corpus and faults (as reported):** 663 articles; n/a references checked; n/a faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-27 (commit e2322a5) and its audit document in docs/. The README lists defects by category and gives no total. Lean proves that two articles in force cite repealed ones (148 to 146, 180 to 181); the audit document names further outdated citations without a theorem. Several of the collisions depend on how the model rounds or reads a rule. The README mentions no review by a lawyer.
- **Techniques:** calc-properties (theorems on thresholds, reversals and jumps in pay, severance and quotas); conflicts (apprentice minimum against apprentice cap; ministerial overtime agreement against the Code); in-force (status recorded per article; two citations of repealed articles proved)
- **Approach (B, L3):** Rules with numbers (overtime, severance, quotas, fines, time limits) are Lean functions, and theorems show jumps, reversals and collisions between them. Examples: 26 articles set thresholds by headcount and not by hours worked, and for a firm of five workers one article requires an apprentice while another allows none. The second result depends on rounding the 10% cap down, which is a choice of the model. The article records hold short summaries and not the text, so Lean checks the model and not its match with the text. Outside Lean, the authors estimate the cost of five of these defects from national survey and company data.
- **To do:** Check for a lawyer's review, for the text or hashes of the source in the repository, and for a comparison with ecuador-montecristi, which also covers the Labour Code.
- Source: [Online explorer of the articles (EN/ES)](https://vaguiarl.github.io/ecu_lean-law/)
- First seen 2026-12-27, last checked 2026-12-27.

<a id="cuba-luba-reyneill"></a>
### Luba: Cuba's Constitution and Penal Code (and the Communist Manifesto) sentence by sentence

- **Who:** Rey Neill (GitHub ReyNeill)
- **Jurisdiction / domain:** Cuba – Constitution of 2019 and Penal Code (Law 151 of 2022)
- **Corpus:** Every paragraph and list item of the two laws in Spanish and English, with who it binds and what it does. The same repository treats the Communist Manifesto separately; the README says that nothing compares the two.. Size: 3,367 paragraphs and items (88,677 words); 19 .lean files (1.7 MB). Official source: partly (official texts, with sources, dates and hashes listed; the 2019 constitution, before the July 2025 reform).
- **Repository:** https://github.com/ReyNeill/Luba – licence MIT, created 2026-12-28, last commit 2026-12-28, 1 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.37.1; Mathlib: no. Build: lake build; lake exe report. Status: No GitHub Actions workflow in the repository (29 Dec 2026). Verdict: builds with core Lean only according to the README; no CI and one commit.
- **Corpus and faults (as reported):** 3,367 paragraphs and list items (Constitution and Penal Code); n/a references checked; n/a faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-28. 214 findings, each with its best answer: 38 clashes, 6 rules that can hardly apply, 46 gaps, 94 things out of proportion, 9 wrong references and 21 drafting slips. The README marks examples as proved or read but gives no total for either. An AI did the reading; about a quarter of the findings were removed after other AI readers tried to break them. No lawyer has reviewed it.
- **Techniques:** conflicts (rules on 37 topics searched for clashes, each with the reading it needs); open-texture (unclear phrases listed as readings which a clash depends on); source-fidelity (build fails if Lean text differs from corpus or a quote is misplaced); proved-vs-read (examples marked proved or read)
- **Approach (B, L3):** Prison terms are read out of the quoted Spanish text when the file compiles, and theorems compare them: for instance, the range for killing another person's cattle equals the range for deliberately blinding someone. A search looks for rules that could meet head-on in 37 topics; none clashes under every reading, so each clash is tied to the reading it needs. The translation from the text to conditions was made by an AI and is, as the source file says, the part to review.
- **To do:** Check for a licence of the texts, a CI build, a lawyer's review, the 2025 constitutional reform, and a comparison with Open World Laws, which also covers Cuba.
- Post: [@reyneill_, 2026-12-28](https://x.com/reyneill_/status/2137620049611428033) – Launch post with a film: Cuba's law and the Communist Manifesto in Lean; the repository is linked in a reply.
- First seen 2026-12-29, last checked 2026-12-29.

<a id="us-eagle-naturalintell"></a>
### Eagle: a programming language for US law, with answers certified by a checker proved in Lean

- **Who:** Natural Intelligence (GitHub naturalintell)
- **Jurisdiction / domain:** United States (federal and states) – US Code, CFR and state codes; 86 laws worked out in detail (work and pay, startups and investors, AI and privacy, courts)
- **Corpus:** Sections of federal and state law turned into programs in the Eagle language, with rules tied to the words of the text. 86 laws combine statute, regulation and decided cases to compute amounts, deadlines and thresholds. The clone holds the 86 laws; a script downloads federal law and 27 states.. Size: 3,212,155 sections in force, 25,006,825 rules, 311 theorems (README and docs/COVERAGE.md); 43 .lean files (0.9 MB). Official source: partly (US Code release point 119-162 and eCFR of 27 Dec 2026; the official words of the sections and 23 states are not in the download).
- **Repository:** https://github.com/naturalintell/eagle – licence none stated (no LICENSE file), created 2026-12-29, last commit 2026-12-29, 2 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.35.0; Mathlib: no. Build: lake build; python3 tests/run.py. Status: Workflow 'build' (release.yml) on pull_request and push to main runs lake build and the test suite; run on main 29 Dec 2026 succeeded (run 52499459238). Verdict: CI green; no licence, so the code may be read but not reused; published on the day of the scan.
- **Corpus and faults (as reported):** 3,212,155 sections in force (federal and state); n/a references checked; 35 faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README and docs/FINDINGS.md of 2026-12-29 (commit f70d1b7). 35 faults in federal law, each with a worked case, a proof and a proposed repair; 7 more are listed as surprising but not mistakes. The document says that a fault in the words does not mean that anybody is treated wrongly. 6,361,475 links between provisions are recorded, but no count of failed links is given. The benchmark (91% right with Eagle, 29% with search alone) is run by the authors on tasks selected for the tool.
- **Techniques:** calc-properties (amounts, deadlines and thresholds; no-cliff theorem for rate schedules); three-valued (missing facts give a proved range and the next question); defeasibility (exceptions and otherwise-clauses are part of the language); source-fidelity (each rule carries the words of its provision); conflicts (35 federal faults shown with a case and a repair)
- **Approach (B, L3):** The law is not written as Lean theorems: it is written in a separate language whose engine is in Lean. An untrusted search writes a certificate, and a checker proved sound in Lean accepts or refuses it. Missing facts give a proved range and the next question to ask; decided cases set a floor and a ceiling where a statute leaves a question to judges. The programs for the 3.2 million sections are generated, and Lean does not check that they match the text.
- **To do:** Check for a licence, for an outside test of the generated programs against the text, and whether agencies answer the 35 faults.
- Source: [Live demo](https://natural.inc/eagle/)
- First seen 2026-12-29, last checked 2026-12-29.

<a id="andorra-l3wi"></a>
### lean-ad: rule models, references between acts and dated amendments for Andorra

- **Who:** l3wi (GitHub)
- **Jurisdiction / domain:** Andorra – All primary legislation (Constitution, qualified and ordinary laws), 69 regulations, 19 bilateral tax treaties
- **Corpus:** Extends lean-dret-andorra (pinned commit) with rule models, references between acts, dated reconstructions and amendments published after the snapshot. Law texts are not included; hashes and short quotations are.. Size: 348 of 881 instruments modelled; 367 Lean files and 18,605 theorems (README); 374 .lean files in the repository (27.1 MB). Official source: partly (Portal jurídic snapshot of 16-17 Dec 2026; 89 defects compared with official BOPA PDFs pinned by SHA-256).
- **Repository:** https://github.com/l3wi/lean-ad – licence none for the project's own additions (Provenance.md); reused parts under MIT and CC BY 4.0, created 2026-12-28, last commit 2026-12-28, 2 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: ./run.sh (with the upstream checkout) or lake build. Status: No GitHub Actions workflow in the repository (29 Dec 2026). Verdict: no CI and two commits; run.sh needs the pinned upstream repository; own additions carry no licence.
- **Corpus and faults (as reported):** 881 instruments (348 modelled); 6,047 references checked; n/a faults proved in Lean; 83 confirmed genuine; n/a found by reading. Basis: README and BOPA_VERIFICATION.md of 2026-12-28. 4,918 of 6,047 citations of other acts are bound to a target. The ledger lists 2,612 deduplicated defects; 89 headline defects were compared with official gazette PDFs and 83 confirmed there, 2 were errors of the unofficial consolidation, 2 had been repealed, 1 amended and 1 concerned a guide. The remaining defects are not confirmed. No review by a lawyer is mentioned in the README.
- **Techniques:** ref-resolve (citations between acts bound to targets and checked by the kernel); versions (pre- and post-amendment texts for December 2026 changes); calc-properties (income tax, social security, rent and minimum wage models); in-force (repealed or superseded wording flagged by date); source-fidelity (defects compared with hash-pinned gazette PDFs)
- **Approach (B, L3):** The widest rule coverage claimed so far for one legal order: every act of primary legislation has a Lean model, produced by an AI maker, an AI auditor and the kernel. Many of the guides are careful about dates: publication, entry into force and applicability are kept apart, and the README shows a page that matches its hash but holds superseded wording. The size of the output and the lack of a build in CI make it hard to assess from outside.
- **To do:** Check for a licence, a CI build, a lawyer's review and the confirmation of the defects beyond the 89.
- Source: [Project it extends](https://github.com/IvanPayan/lean-dret-andorra)
- First seen 2026-12-29, last checked 2026-12-29.

<a id="italy-jyrki"></a>
### italian-law-lean: selected rules of Italian law, tested blind on fictional contracts

- **Who:** jyrkialakuijala (GitHub)
- **Jurisdiction / domain:** Italy (national) – Constitution, civil, tax, family, company, financial and criminal law; catalogue of all acts on Normattiva
- **Corpus:** Three layers: a catalogue of all 205,153 acts since 1861, citations between acts, and rules written by hand or model with the words quoted from the text.. Size: 149 modules, 2,246 theorems, 8,611 checked quotations; 358 .lean files (38 MB). Official source: yes (Normattiva; the README recalls that only the Gazzetta Ufficiale is authentic).
- **Repository:** https://github.com/jyrkialakuijala/italian-law-lean – licence Apache-2.0, created 2026-12-28, last commit 2026-12-29, 2 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.37.0; Mathlib: no. Build: lake build; python3 -I scripts/audit.py --axioms. Status: No GitHub Actions workflow in the repository (29 Dec 2026). Verdict: no CI yet; core Lean only; the author reports an axiom audit script.
- **Corpus and faults (as reported):** 2,965 articles quoted by the rules (468,265 in force); 220,031 references checked; 3,589 faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-29. 3,589 of 220,031 different citations between acts name an act that the catalogue does not have under that kind, date and number; the slip can lie in the law or in the transcription, and single false reports may remain. Apart from these, FINDINGS.md lists 321 gaps, cliffs and conflicts. One language model wrote rules, tests and verdicts; no lawyer has reviewed them.
- **Techniques:** calc-properties (rent, tax and interest rules with cliffs proved); three-valued (answer is none where the text leaves the question open); source-fidelity (8,611 quotations looked up in the official text); ref-resolve (cited acts looked up in the catalogue by kind, date and number); differential (blind verdicts on fictional documents compared with their labels)
- **Approach (B, L3):** Rules are executable functions that answer none where the text is open. Fictional contracts and procedures, half of them illegal, were judged blind against the rules. In the test over every field of law, the README reports 22 of 50 illegal documents caught, 8 of 50 legal ones cleared and no wrong verdict. The limit is coverage: the rules quote about 2,965 of 468,265 articles in force. Second readings found invented rules and missed exceptions in nearly all the modules they covered, although every proof was in order.
- **To do:** Check for a CI build and for a comparison of its 3,589 wrong citations with italy-lorenzo, which reports citations by a wrong date.
- First seen 2026-12-29, last checked 2026-12-29.

<a id="spain-jyrki"></a>
### spanish-law-lean: selected rules of Spanish law, tested blind on fictional documents

- **Who:** jyrkialakuijala (GitHub)
- **Jurisdiction / domain:** Spain (state) – Constitution, civil, company, tax, labour, financial and procedural law; catalogue of acts in the BOE
- **Corpus:** Three layers: a catalogue of 98,938 acts, citations between the 10,044 consolidated acts in force, and rules with the words quoted from the text.. Size: 363 modules, 4,729 theorems, 22,836 checked quotations; 529 .lean files (34.7 MB). Official source: yes (BOE consolidated texts of 29 Dec 2026, which are for information only).
- **Repository:** https://github.com/jyrkialakuijala/spanish-law-lean – licence Apache-2.0, created 2026-12-29, last commit 2026-12-29, 1 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.37.0; Mathlib: no. Build: lake build; python3 -I scripts/audit.py --axioms. Status: No GitHub Actions workflow in the repository (29 Dec 2026). Verdict: no CI yet; core Lean only; the author reports an axiom audit script; one commit.
- **Corpus and faults (as reported):** 8,551 provisions quoted by the rules (354,983 in force); 148,216 references checked; 882 faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-29. 882 of 148,216 full citations name an act that exists only under another date, kind or number; for 804 more the gazette has no act that surely fits, and these claim nothing. Single false reports may remain. FINDINGS.md lists 767 gaps, cliffs and conflicts. One language model wrote rules, tests and verdicts; no lawyer has reviewed them.
- **Techniques:** calc-properties (mortgage fees, company votes and tax cliffs as functions with theorems); three-valued (answer is none where the text leaves the question open); source-fidelity (22,836 quotations looked up in the official text); ref-resolve (cited acts looked up by kind, date and number); differential (450 blind verdicts on fictional documents compared with their labels)
- **Approach (B, L3):** The design of the Italian project on a larger scale. 450 fictional documents were judged blind. On common subjects 24 of 25 illegal agreements were caught and all 25 legal ones cleared, while on acts drawn at random only 3 of 25 illegal documents were caught, since the rules are mostly silent there. The README also names what the text does not tell: the consolidated text keeps printing words annulled by the Constitutional Court.
- **To do:** Check for a CI build and for overlap with the other Spanish projects.
- First seen 2026-12-29, last checked 2026-12-29.

## C. Legal-reasoning frameworks and semantic rule models

<a id="austria"></a>
### austrian-law-lean: Austrian law with supreme-court case law

- **Who:** Harald Schilly (@Ha_Sch)
- **Jurisdiction / domain:** Austria – Civil law (ABGB: inheritance, property, adoption, adult protection), criminal law (StGB), deadlines, amounts, legal consequences, OGH/VfGH/VwGH case law
- **Corpus:** RIS (Rechtsinformationssystem) text in force on 4 Dec 2026, with RIS document numbers per provision; OGH legal-rule numbers (RS...). Size: ~14,200 theorems (14,194); 4,313 norms with a cited RIS document number from 603 legal instruments; 1,324 RIS Justice legal-rule numbers; 1,406 Lean files (counted at commit 01b55a1, 11 Dec 2026, in the generated paper figures). Official source: yes (RIS), cited per provision.
- **Repository:** https://github.com/haraldschilly/austrian-law-lean – licence Apache-2.0, created 2026-12-03, last commit 2026-12-29, 10133 commits, 10 stars
- **Replication:** Lean leanprover/lean4:v4.37.0-rc1; Mathlib: no. Build: lake build AustrianLawLean --wfail; lake env lean verify/Axioms.lean (only propext, Classical.choice, Quot.sound). Status: CI 'Lean build': success. Verdict: reproducible; no sorry, no axiom, no native_decide.
- **Corpus and faults (as reported):** 4,313 norms with a cited RIS document number; n/a references checked; n/a faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-13 (commit 16313a0); counts from paper/zahlen-en.tex, still generated at commit 01b55a1 (11 Dec 2026). Units are the norms the project counts with a cited RIS document number, not all provisions of Austrian law (the paper says this is a tiny fraction). Modelling project, no corpus-wide fault count; the README's page of suspected errors in current law gives no total.
- **Techniques:** deontic-types (Hand/LLM models of conditions and ownership-transfer theorems per topic); open-texture (Discretion and court interpretation left as parameters); three-valued (Grundlagen.Wertung with ja, nein, offen)
- **Approach (C, L3 (semantic rules and properties)):** Hand/LLM-written semantic models per topic: predicates for conditions (e.g., unworthiness to inherit under §§ 539–542 ABGB) and theorems about properties ('a non-owner cannot transfer ownership except under § 367 ABGB'). Discretion and court interpretation are parameters, not decided; a three-valued assessment type (yes, no, open) is used for new modules, with older modules converted step by step. Selected OGH, VwGH, VfGH and ECtHR decisions are cited with their reference numbers. Models deliberately simplified, with a strong disclaimer. Started 3 Dec, before the Lexifina wave.
- Source: [Österreichisches Recht in Lean 4 (aixiv) – not yet read](https://aixiv.online/abs/2612.02726)
- Post: [@Ha_Sch, 2026-12-09](https://x.com/Ha_Sch/status/2130720260542046312) – Hobby project; Claude delivered 10,500 proved theorems on 3,500 provisions, incl. case law of the highest courts.
- Post: [@Ha_Sch, 2026-12-09](https://x.com/Ha_Sch/status/2130720910378422350) – Technical details: aixiv.online/abs/2612.02726; PDF in repo.
- Post: [@Ha_Sch, 2026-12-09](https://x.com/Ha_Sch/status/2130759027940266400) – RIS is the source; notes odd contradictions found (e.g. digital motorway toll vs vignettes already bought).
- Post: [@Ha_Sch, 2026-12-11](https://x.com/Ha_Sch/status/2131427309676597705) – English technical paper: about 377k lines of Lean, about 14.2k proved theorems, fundamental-rights map, obligation workflows with 3-valued logic.
- Post: [@Ha_Sch, 2026-12-14](https://x.com/Ha_Sch/status/2132561643918045467) – First round of the site redesign done, with more content and examples; no new figures.
- Post: [@EliasKunnas, 2026-12-15](https://x.com/EliasKunnas/status/2132922559289012621) – Reply asking whether the source layer is right: compiling amendments into consolidated text found many errors (Estonia, Finland); only official consolidated texts avoid this.
- First seen 2026-12-09, last checked 2026-12-29.

<a id="japan-tax"></a>
### Japan Tax Law in Lean 4 (tax-law inventory, structural audit and rule models)

- **Who:** Unjuno (GitHub)
- **Jurisdiction / domain:** Japan – 327 Japanese tax acts, cabinet orders and ministerial ordinances (inventory and structural audit); rule models from residency (Income Tax Act arts. 2–3, Enforcement Order arts. 13–15) and taxable persons to special tax measures
- **Corpus:** e-Gov law API; 325 of 327 tax instruments pinned to the versions in force on 2026-11-15, with a SHA-256 hash of each raw text. Size: 327 instruments (325 pinned); 42,584 articles audited; 3,224 .lean files (incl. generated audits). Official source: yes.
- **Repository:** https://github.com/Unjuno/japan-tax-law-lean – licence MIT, created 2026-11-14, last commit 2026-12-26, 2610 commits, 2 stars
- **Replication:** Lean leanprover/lean4:v4.35.0; Mathlib: no. Build: see README. Status: GitHub Actions on the default branch: Lean & Audit verification=success (2026-12-10). Verdict: CI green.
- **Corpus and faults (as reported):** 42,584 articles (325 pinned tax instruments); n/a references checked; n/a faults proved in Lean; 0 confirmed genuine; n/a found by reading. Basis: README, Phase B (versions in force on 2026-11-15). Structural audit: 0 verified anomalies; 3,438 candidates (1,492 bracket mismatches, 914 missing items, 362 missing articles and others) await legal review and are not counted as faults. The README does not say the audit is proved in Lean.
- **Techniques:** differential (Implementation kept next to an independent formal spec with soundness theorems); three-valued (Four-valued Verdict: yes, no, unknown, conflict; unknown never false)
- **Approach (C, L3):** Began as a residency proof of concept: a four-valued Verdict (yes / no / unknown / conflict) in which unknown is never treated as false, with an implementation and an independent formal spec, and soundness and consistency theorems. It has grown into an inventory of 327 tax instruments (325 pinned by hash), a structural audit of 42,584 articles that reports 0 verified anomalies and 3,438 unreviewed candidates, and about 180 modules the README lists as rule models (taxable persons, special measures, rates). Explicit disclaimer that Lean proves only propositions inside the model.
- First seen 2026-12-09, last checked 2026-12-27.

<a id="poland-polishlawlean"></a>
### PolishLawLean (built on LegalLean)

- **Who:** Marek Kowalczyk (GitHub marekkowalczyk)
- **Jurisdiction / domain:** Poland – Civil procedure (k.p.c. art. 598^15 and related case law), planned k.c., k.r.o., administrative and tax law
- **Corpus:** Selected k.p.c. provisions and published case law (orzecznictwo); hypothetical parties. Size: 5 .lean files. Official source: statute text.
- **Repository:** https://github.com/marekkowalczyk/polish-law-lean – licence MIT, created 2026-11-13, last commit 2026-11-13, 2 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.29.1; Mathlib: yes, v4.29.1 (via a fork of LegalLean on a 'cursor/fix-lake-build-and-ci' branch). Build: lake exe cache get; lake build; scripts/check_axioms.sh. Status: CI 'PolishLawLean CI': success. Verdict: reproducible but depends on an unmerged fork branch.
- **Techniques:** procedure (Decidable prerequisites and deadlines such as six-month rule as Bool predicates); open-texture (Vague concepts and discretion marked via VaguePL and opaque propositions); defeasibility (LegalRule with Defeats for constitutional and doctrinal defeaters)
- **Approach (C, L3):** Pre-wave. Decidable formal prerequisites (enforceable title, standing, deadlines such as the 6-month rule in art. 598^20 k.p.c.) as Bool predicates; vague concepts (pojęcia nieostre, VaguePL) and judicial discretion marked as explicit open texture; zero sorry, standard axioms only.
- First seen 2026-12-09, last checked 2026-12-09.

<a id="legallean"></a>
### LegalLean: Verified Legal Reasoning in Lean 4

- **Who:** edu-ap (GitHub)
- **Jurisdiction / domain:** Case studies: US (IRC §163(h), O-1 visa), Australia (TCP Code), compliance controls – General framework for legal rules with deontic modality, defeasibility and evidence
- **Corpus:** Hand-built case studies; accompanying monograph 'Verified Legal Reasoning: From Natural Language to Formal Proof'. Size: 18 .lean files. Official source: n/a.
- **Repository:** https://github.com/edu-ap/legal-lean – licence MIT, created 2026-03-24, last commit 2026-06-11, 12 commits, 12 stars
- **Replication:** Lean leanprover/lean4:v4.29.1; Mathlib: yes, v4.29.1. Build: lake build (Mathlib cache); Dockerfile provided; VERIFICATION.md. Status: CI: last run 'action_required' (awaiting approval), previous success. Verdict: reproducible with Mathlib download; small.
- **Techniques:** deontic-types (Deontic type: permitted, prohibited, obligatory); open-texture (FormalisationBoundary and Vague types encode Hart's open texture); defeasibility (LegalRule with defeasibility metadata and DefeasiblyHolds entailment)
- **Approach (C, L3):** Three layers: Lean types and proofs, a JSON claim-evidence graph with defeat relations, and prose. Core types: Deontic (permitted/prohibited/obligatory), LegalRule with defeasibility metadata, EvidenceFor (propositions as types), FormalisationBoundary (Hart's open texture as a type). A pipeline sends 'sorry' stubs to Perplexity for legal research shaped to these types, and Aristotle (Harmonic) fills the stubs with proofs; Lean checks.
- **Copied by:** poland-polishlawlean
- **To do:** Check opencompliance-foundation/lean4-controls (uses FormalisationBoundary).
- Post: [@borgerntendies, 2026-12-10](https://x.com/borgerntendies/status/2131109866601365834) – Notes LegalLean source is not public; the only public code with FormalisationBoundary found is opencompliance-foundation/lean4-controls.
- First seen 2026-12-09, last checked 2026-12-10.

<a id="contract-law-student"></a>
### MATH 157 final project: contract law in Lean vs Z3

- **Who:** Samarth Ghodke (GitHub samarthg123)
- **Jurisdiction / domain:** Common-law contract doctrine (generic) – Contract validity, capacity, duress, statute of frauds, breach
- **Corpus:** Textbook doctrine. Size: 6 .lean files. Official source: n/a.
- **Repository:** https://github.com/samarthg123/math157-finalproject-law-lean – licence none, created 2026-04-29, last commit 2026-06-06, 40 commits, 1 stars
- **Replication:** Lean not pinned; Mathlib: no. Build: not documented. Status: no CI. Verdict: teaching toy.
- **Techniques:** differential (Same theorems rerun in Z3 for comparison); conflicts (Proves void and voidable, performance and breach mutually exclusive)
- **Approach (C, L3 (toy)):** Hand-encoded doctrine as types and theorems, compared with Z3 in Python.
- First seen 2026-12-09, last checked 2026-12-10.

<a id="brazil-leandro"></a>
### LeanDRO: auditable formalisation of Brazilian law

- **Who:** franklinbaldo (GitHub)
- **Jurisdiction / domain:** Brazil – Constitution art. 60 para. 2 (amendment quorum) and LINDB art. 2 para. 3 (no tacit repristination)
- **Corpus:** Hand transcription of Planalto texts, marked as fixture in the type. Size: 14 .lean files (~42 KB); two slices. Official source: no (fixture; the companion legislation crawler is not yet covering federal law).
- **Repository:** https://github.com/franklinbaldo/leandro – licence MIT, created 2026-09-24, last commit 2026-12-10, 18 commits, 7 stars
- **Replication:** Lean leanprover/lean4:v4.34.0; Mathlib: no. Build: lake build; uv run scripts/verify.py (sorry, axiom, hypothesis-consumption gates). Status: no CI. Verdict: small; core only (the inspection flagged Mathlib mention, but the lakefile says none yet).
- **Techniques:** open-texture (premises labelled interpretive, kept explicit in theorems); proved-vs-read (premises tagged textual, interpretive or institutional; unused hypotheses rejected)
- **Approach (C, L2):** Two small slices built to test a chain from source provision to theorem to audit. Premises are labelled textual, interpretive or institutional, and a checker rejects theorems that do not use a hypothesis. A first finding showed the model claimed more than the text said. Little legal content, strong method.
- **To do:** Inspection says Mathlib used; lakefile comment says no external dependencies. Recheck.
- First seen 2026-12-09, last checked 2026-12-09.

<a id="korea-labour-ext"></a>
### lean-law-ext: what Lean can check in Korean labour rules

- **Who:** seungmiyoon (GitHub; README names Mia Yoon)
- **Jurisdiction / domain:** Republic of Korea (labour standards; treaty hierarchy example) – Experiment with three-valued verdicts, case-law boundary assumptions, version by effective date, norm hierarchy
- **Corpus:** None; the README describes an existing site's Lean code and the example case-law boundaries are illustrations. Size: 1 .lean file (~26 KB). Official source: n/a.
- **Repository:** https://github.com/seungmiyoon/lean-law-ext – licence None, created 2026-09-10, last commit 2026-09-10, 2 commits, 1 stars
- **Replication:** Lean leanprover/lean4:v4.33.1; Mathlib: no. Build: lean LeanLawExt.lean (core only). Status: no CI. Verdict: tiny; one file; case law is placeholder, not real citations.
- **Techniques:** versions (Version type picks latest rule effective on or before date); open-texture (Evaluative requirements as assumptions bounded by case-law patterns); three-valued (Kleene Verdict with undetermined; monotonicity theorem when evidence is added); conflicts (Treaty and statute ranking with prevails_total ordering theorem)
- **Approach (C, L2):** A one-file experiment: Kleene three-valued verdict (satisfied, violated, undetermined), evaluative requirements as assumptions bounded by case law, application date as a parameter and treaty-versus-statute ordering with a self-executing flag. Notes also analyse another site's pipeline.
- **To do:** Case-law boundaries are examples, not real citations (per the README).
- First seen 2026-12-09, last checked 2026-12-09.

<a id="charter-institutions"></a>
### charter: institutional specification and verification language

- **Who:** thecharter (GitHub)
- **Jurisdiction / domain:** General (constitutions, governance protocols, contracts); no single jurisdiction – Institutional rules: acts, duties, powers, immunities, deadlines, verbatim clause provenance
- **Corpus:** Example institutions in .charter and .eflint files (wills, deeds, bylaws, powers of attorney, etc.); the Protocol of Sovereign Agency, for which Charter was first built, is formalised in a separate repository (thecharter/psa). Size: 105 .lean files (~2 MB); 208 .charter and 337 .eflint files; 196-file eFLINT regression corpus. Official source: n/a.
- **Repository:** https://github.com/thecharter/charter – licence MIT, created 2026-10-15, last commit 2026-11-19, 122 commits, 5 stars
- **Replication:** Lean leanprover/lean4:v4.24.0; Mathlib: no. Build: lake build (targets Charter, charter, charter-server). Status: CI 'Differential Target Verification': latest runs success. Verdict: large; claims a superset of eFLINT 4.1 with 39 documented tolerances.
- **Techniques:** source-fidelity (rules bound to verbatim clauses; SHA-256 span reconstruction checked); procedure (Time, Duration, expiry and Due within deadlines evaluated); deontic-types (Hohfeldian Power, Duty and Immunity as first-class constructs); three-valued (Open facts and four-valued Evidenced findings); defeasibility (Default, Exception, Priority and Conflict constructs); proved-vs-read (assurance levels proved, decided, checked, assumed kept distinct)
- **Approach (C, L3):** A domain-specific language with a Lean evaluator and proof toolchain for institutions. It separates whether an act occurred, was lawful and took effect, adds Hohfeldian immunities, expiring facts and deadlines, and binds rules to verbatim clauses. Properties of traces and the evaluator are discharged in Lean.
- **To do:** README claims are not independently run.
- First seen 2026-12-09, last checked 2026-12-10.

<a id="legalean-preemption"></a>
### legalean: conflict and preemption checks between statutes

- **Who:** mehdievaltimes (GitHub)
- **Jurisdiction / domain:** United States (federal vs. state immigration law) – Federal immigration law and the Constitution compared with state statutes (e.g. Arizona S.B. 1070, Alabama H.B. 56): deontic conflict and field preemption
- **Corpus:** Hand-made markdown excerpts with the formalisation in the frontmatter; 24 excerpts across six jurisdictions, 15 pairings compared with court outcomes. Size: 2 core .lean files plus generated conflict files; Python pipeline. Official source: partly (excerpts of statutes and cases).
- **Repository:** https://github.com/mehdievaltimes/legalean – licence MIT, created 2026-09-06, last commit 2026-09-07, 32 commits, 0 stars
- **Replication:** Lean leanprover/lean4:stable (floating); Mathlib: no. Build: Python pipeline plus lake build of the lean/ folder; no API key or network needed. Status: CI: success (recent runs). Verdict: very small Lean part; deontic predicates are declared as axioms.
- **Techniques:** deontic-types (Rules typed allowed, prohibited, required); conflicts (Lean derives contradiction from exclusion or field-preemption axioms)
- **Approach (C, L2 (thin)):** Statute excerpts are formalised by hand in markdown frontmatter (allowed, prohibited or required, with conditions). A stdlib-only Python pipeline reads them, pre-filters candidate pairs and generates a Lean file that derives a contradiction from two declared exclusion axioms, or from a field-preemption axiom. The Lean step is a one-line derivation over placeholder propositions, and jurisdiction checks happen in Python, so the verification claim is narrow. An optional LLM drafter (extract.py) is not part of the verification and was never run on the corpus. The README compares tool output with the court outcomes for each pairing.
- **To do:** Uses custom axioms by design; the dedicated Lean build was not inspected beyond Deontic.lean.
- Source: [Legalean project page](https://mehdievaltimes.github.io/legalean/)
- First seen 2026-12-09, last checked 2026-12-10.

<a id="vietnam-lexproof"></a>
### LexProof: logical consistency check of a Vietnamese law

- **Who:** muahahaha55 (GitHub); graduation-thesis project per description
- **Jurisdiction / domain:** Viet Nam – Law 44/2019/QH14 on the prevention of harm from alcohol (36 articles): norms with conditions, exceptions and open-textured parameters, checked for conflicts and drafting faults
- **Corpus:** AI translates provisions into norm data, a human reviews each line, the kernel checks, a Vietnamese report is produced. Size: 15 articles coded (77 norms), 21 out of scope, 36/36 with a status; 117 .lean files. Official source: one official law text.
- **Repository:** https://github.com/muahahaha55/LexProof – licence None, created 2026-10-22, last commit 2026-12-24, 233 commits, 1 stars
- **Replication:** Lean leanprover/lean4:v4.35.0; Mathlib: no. Build: lake build (about 5-6 min first time; axiom audit included); python pipeline/demo.py. Status: Repository returned 404 on 25 Dec 2026; earlier state: CI 'Lean Action CI': success (recent runs). Verdict: medium (117 .lean files); one reviewer; seeded-conflict test caught 23/23.
- **Corpus and faults (as reported):** 15 articles; n/a references checked; n/a faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-16 (commit 1cad6fa). Only 15 of the 36 articles of Law 44/2019 are coded (77 norms). Update 17 Dec: 86 norms coded (previously 77); 21 articles marked out of scope with the reviewer's agreement; a single reviewer is a stated limit.
- **Techniques:** deontic-types (Prohibition, obligation, permission norms with conditions and exceptions); open-texture (Open concepts are parameters the system does not decide); three-valued (Result is conflict, consistent on coded part, or unknown); conflicts (Lean checks conflict, entailment and drafting faults across 77 norms); proved-vs-read (Reviewer-checked candidate conflicts kept apart from kernel verdicts)
- **Approach (C, L3 (one law, 77 norms)):** Deontic norms (prohibition, obligation, permission) with conditions as syntax trees and open concepts as parameters. Lean checks consistency and drafting signs such as dead or non-subsuming norms; results are three-valued (conflict, consistent on the coded part, unknown). A candidate conflict was rejected by the human reviewer. Only standard axioms; a statement of what is not proved goes with each result.
- **To do:** Repository returned 404 on 25 Dec 2026 (deleted, private or moved); re-check. No licence file; Level 2 (several documents, hierarchy) not done; one reviewer only. Notes in the repo are in Vietnamese.
- First seen 2026-12-09, last checked 2026-12-25.

<a id="eu-ai-act-gdpr"></a>
### konflikt-lesarten: AI Act Art. 26(6) against GDPR Art. 17(1), as interpretations

- **Who:** MaCeeeee (GitHub)
- **Jurisdiction / domain:** European Union – Interaction of the AI Act log-retention duty and the GDPR right to erasure (log design)
- **Corpus:** Two provisions, with four interpretive questions encoded as Boolean readings. Size: 1 .lean file (11 KB), plus a Python recomputation and check script. Official source: n/a.
- **Repository:** https://github.com/MaCeeeee/konflikt-lesarten – licence MIT, created 2026-12-05, last commit 2026-12-05, 1 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.12.0; Mathlib: no. Build: bash check.sh (downloads the pinned Lean release on Linux x86_64; compile, axiom check, counter-examples, independent recount). Status: CI 'Lean-Beweis': success. Verdict: tiny and reproducible; 1 commit; README says it is a release gate in the author's platform build.
- **Techniques:** open-texture (16 readings of four interpretive questions parametrise open points); conflicts (Proves no admissible reading leaves a collision of two provisions)
- **Approach (C, L3):** Models the collision of two provisions across 16 readings of four interpretive questions. Proves that no admissible reading leaves an unresolved collision, that precedence cannot be decided from the text, and that a pseudonymised log with a separately erasable mapping is the only robust design if one stated assumption holds. Adds a Banzhaf-style influence measure over readings.
- **To do:** Check the 'admissible readings' definition (V and A true) as a modelling choice before citing it.
- First seen 2026-12-09, last checked 2026-12-09.

<a id="spain-et"></a>
### boe2lean: Spanish Estatuto de los Trabajadores formalised by an LLM pipeline

- **Who:** alektebel (GitHub)
- **Jurisdiction / domain:** Spain – Labour law (Estatuto de los Trabajadores), with sensitivity analysis of open-textured terms
- **Corpus:** Consolidated statute from the BOE open-data API, split into apartados, atoms extracted, each article formalised as a Lean file on a small hand-built library LexBOE. Size: 438 apartados; 134 .lean files (1 hand-calibrated article plus generated files per model run). Official source: yes (BOE API).
- **Repository:** https://github.com/alektebel/boe2lean – licence none (no LICENSE file), created 2026-12-08, last commit 2026-12-08, 1 commits, 2 stars
- **Replication:** Lean leanprover/lean4:v4.36.0 (README badge; no lean-toolchain file seen in inspection); Mathlib: no. Build: uv-managed Python pipeline plus Lean project under lean/ (per README). Status: no CI. Verdict: 134 .lean files; README claims 125/125 ET articles compile; research pilot, gold annotations still 'silver'.
- **Corpus and faults (as reported):** 125 articles; n/a references checked; 1 faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README (research pilot). 125 ET articles compile; 438 apartados extracted. One proved conflict (art. 52 a)) from sampled anomaly search.
- **Techniques:** ref-resolve (dead references detected); deontic-types (norms with deontic modality extracted); open-texture (Bool reading per vague phrase; verdicts quantify over readings); conflicts (pipeline finds conflicts and dead rules); llm-extraction (LLM extracts atoms; spans must appear verbatim in source)
- **Approach (C, L3 (per-article executable models with test cases; LLM-generated, compile-checked, not lawyer-reviewed)):** Each article becomes a Lean structure of facts plus a record of 'readings' for open terms (Bool per vague phrase); verdicts quantify over the readings, so the result shows which open terms decide the outcome. Pipeline then looks for conflicts, dead rules and dead references. Research question is how much law resists formalisation. Pilot stage: one commit, silver annotations, aimed at a JURIX 2027 paper.
- **To do:** No licence file. Check later whether CI and the case-law layer ('veredictoBajo') appear.
- First seen 2026-12-09, last checked 2026-12-09.

<a id="deontic-flecart"></a>
### deontic: defeasible deontic logic reasoner with abduction

- **Who:** Flecart (GitHub)
- **Jurisdiction / domain:** none (general framework) – Normative rules: obligations, permissions, remedies, rule superiority, violations; example clauses
- **Corpus:** Reasoner for rules written in a small .ddl language following Governatori (2018); examples include licence and disclosure-awareness clauses; Python tooling, evaluation runs and a paper folder. Size: 14 .lean files (~110 KB) plus Python, TypeScript and eval material. Official source: n/a.
- **Repository:** https://github.com/Flecart/deontic – licence none (no LICENSE file), created 2026-05-26, last commit 2026-07-03, 123 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.30.0; Mathlib: no. Build: lake build deontic; CLI check, query, abduce. Status: no CI. Verdict: small Lean core (14 files); the repo is mostly tooling and evaluation.
- **Techniques:** deontic-types (directed Hohfeldian obligations, permissions, compensatory duties); defeasibility (defeaters and superiority between rules); conflicts (unresolved conflicts reported when no priority stated)
- **Approach (C, L3 (executable defeasible-deontic engine); no theorems about any particular statute seen):** Lean implementation of a defeasible deontic calculus with directed (Hohfeldian) obligations, compensatory chains, defeaters, superiority, violations and unresolved conflicts, plus abduction of which fact sets make a goal hold. Positioned as a reasoning layer for LLM legal workflows. Rules are written by hand in .ddl; Lean files include proof-condition and tagging modules.
- **To do:** No licence file. Not examined whether the engine itself is proved sound in Lean.
- First seen 2026-12-09, last checked 2026-12-09.

<a id="tollens"></a>
### Tollens: arguments from ethics, philosophy and law checked in Lean

- **Who:** marcodelpin (Marco Del Pin, per LICENSE)
- **Jurisdiction / domain:** none (multi-topic; includes Italian constitutional-court rulings) – Argument validity on abortion, end of life, animal ethics, free will, economics, social choice, vagueness, editorials; court-ruling reasoning (Corte costituzionale, Cappato case)
- **Corpus:** Each argument is a theorem with declared premises and a conclusion, with a countermodel or inconsistency proof where it fails; every row has a negative control and a source note. Size: 360 .lean files; README: 147 standalone snippets and 147 negative controls re-checked by verify.sh. Official source: n/a (rulings and laws cited, read at the primary source only where graded).
- **Repository:** https://github.com/marcodelpin/tollens – licence MIT (code) + CC BY 4.0 (texts, LICENSE-CONTENT); GitHub shows NOASSERTION, created 2026-12-09, last commit 2026-12-29, 117 commits, 1 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: yes (declared in lakefile; README says proofs use core only). Build: lake build; ./verify.sh re-checks every row and negative control. Status: CI 'Lean Action CI': success on recent runs. Verdict: 360 .lean files; CI green; README states no sorry and only the three standard axioms, written with AI help and not peer-reviewed.
- **Techniques:** open-texture (Interpretive readings are named premises in the theorems that need them); proved-vs-read (premises tagged by kind; machine checks versus faithfulness of reading stated)
- **Approach (C, L3 for argument form (validity, countermodels, inconsistency proofs); premise truth and faithfulness are explicitly not checked):** A reasoning-framework repo rather than a statute formalisation. Premises are explicit hypotheses tagged by kind (definition, fact, moral premise), verdict types are VALID, INVALID, INCONSISTENT, CONSISTENT and CONDITIONAL, and each has a negative control. Court rulings are formalised as arguments from law to holding, so a reader can see which premise a conclusion depends on. Zenodo DOI is given.
- **To do:** Not statute-based, so it sits outside the strict ladder. Level-2 premise grading is partial per the README.
- Source: [Tollens, Zenodo record (repo homepage)](https://doi.org/10.5281/zenodo.25011865)
- Source: [tollens-debates: the topic files, split into their own repository on 23 Dec 2026 (63 arguments, with Italian Constitutional Court rulings on aid to suicide)](https://github.com/marcodelpin/tollens-debates)
- First seen 2026-12-09, last checked 2026-12-23.

<a id="poland-pllex"></a>
### pllex: Lean layer on Lexifina's Polish law corpus, Kodeks pracy pilot

- **Who:** ok-co (GitHub)
- **Jurisdiction / domain:** Poland – Labour law (Kodeks pracy) rules as obligations, prohibitions and definitions; reference graph over the Polish corpus
- **Corpus:** Imports Lexifina's poland-law article files into units, resolves references in Python, and has Claude formalise Kodeks pracy articles as Lean Rule values. Size: 4 .lean files (~280 KB, almost all one generated file of Kodeks pracy rules). Official source: indirect (Lexifina corpus checked against Sejm texts).
- **Repository:** https://github.com/ok-co/pllex – licence none (no LICENSE file), created 2026-12-08, last commit 2026-12-08, 1 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0 (per README; no lean-toolchain seen in inspection); Mathlib: no. Build: pip install -e .; python -m pllex import/refs/pilot; Lean project in lean/. Status: Repository returns HTTP 404 (observed 24 Dec 2026). Before that: no CI. Verdict: tiny Lean part (4 files); mostly Python pipeline.
- **Techniques:** deontic-types (Rule structure with deontic kind, actors, conditions, deadlines); conflicts (Lean predicate flags obligation and prohibition on same actor and condition); llm-extraction (LLM pilot fills rules for Kodeks pracy)
- **Approach (C, L1 (rules and citations as Lean data); no theorems about outcomes, only #guard checks on two sample rules):** A Rule structure with deontic kind, actors, conditions, exceptions, deadlines and citations, filled by an LLM pilot over Kodeks pracy, plus a simple conflict check (same actor and condition with an obligation and a prohibition). The reference graph itself is computed in Python, not in Lean. Sits on top of the existing Lexifina Polish corpus.
- **To do:** No licence file. Ignoring README steps that call for an API key; nothing run. Related to existing Lexifina Poland and poland-sobczak entries.
- First seen 2026-12-09, last checked 2026-12-24.

<a id="selden-precedent"></a>
### SeldenLean: Horty's precedential constraint in Lean 4, with an ECtHR Article 6 replay

- **Who:** vinicius-pi (GitHub)
- **Jurisdiction / domain:** General (case-law reasoning); empirical replay on ECtHR Article 6 – Precedent and case-based reasoning (factor-based model of precedential constraint)
- **Corpus:** Finite constructions; empirical replay of ECtHR Article 6 data from pinned upstream annotations. Size: 76 Lean files; 157 compared theorems. Official source: n/a (third-party annotations of ECtHR cases).
- **Repository:** https://github.com/vinicius-pi/SeldenLean – licence Apache-2.0, created 2026-12-09, last commit 2026-12-25, 35 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.35.0; Mathlib: no. Build: see README. Status: GitHub Actions on the default branch: SeldenLean proof and publication gates=success (2026-12-10), SeldenLean paranoid comparator qualification=success (2026-12-10). Verdict: CI green; library; axiom guarantee scoped to 157 compared theorems.
- **Techniques:** deontic-types (rulings, factors and sides typed per Horty model); defeasibility (precedential constraint between conflicting factor sets); open-texture (several readings of a precedent kept explicitly)
- **Approach (C, L3 (within the model)):** Formalises John Horty's factor-based model of precedent: rulings cite supporting factors, and theorems give exact bounds on how wide a ruling must be to stay consistent across several readings of the record. Includes a reproduction of an ECtHR Article 6 cutoff from existing annotations. Theory of precedent, not a corpus of law.
- Source: [PrecedentLean-Capstone: standalone restatement of six SeldenLean results (same author)](https://github.com/vinicius-pi/PrecedentLean-Capstone)
- First seen 2026-12-10, last checked 2026-12-12.

<a id="canon-law"></a>
### Code of Canon Law (1983) and Eastern Code (1990) in Lean 4 and Z3

- **Who:** bcmccarty (GitHub)
- **Jurisdiction / domain:** Catholic Church (canon law) – Codex Iuris Canonici 1983 and CCEO 1990, authentic interpretations 1984-2025, Rota jurisprudence
- **Corpus:** Full CIC and comparative CCEO; authentic interpretations; 36 published Rota, Signatura and penal cases as benchmark. Size: 3,298 canons; README: 2,240 theorems, 0 sorry. Official source: yes (promulgated texts; source of digital text not checked).
- **Repository:** https://github.com/bcmccarty/canon-law-lean – licence none stated (no LICENSE file), created 2026-12-10, last commit 2026-12-10, 15 commits, 1 stars
- **Replication:** Lean leanprover/lean4:v4.35.0; Mathlib: no. Build: see README. Status: GitHub Actions Lean 4 & Z3 workflow: latest run success, two earlier failures. Verdict: CI green on latest run; no licence, so read only.
- **Techniques:** ref-resolve (directed citation graph of 3,298 canons); deontic-types (dyadic deontic logic for contrary-to-duty); defeasibility (authentic interpretations encoded in defeasible logic); differential (36 published tribunal cases as benchmark)
- **Approach (C, L3):** Citation graph of all canons plus rule models in Lean, compiled to SMT-LIB for Z3 checks; dyadic deontic logic for contrary-to-duty cases; a 36/36 benchmark against published tribunal decisions and 30 drafted legislative proposals. Very broad scope for a one-day repo; claims taken from the README.
- Post: [@donaldmorganjr, 2026-12-21](https://x.com/donaldmorganjr/status/2135096820368032194) – Links the repo and compares it with Gratian's twelfth-century effort to reconcile contradictory canons; no new facts on the code.
- First seen 2026-12-10, last checked 2026-12-22.

<a id="lean-lex"></a>
### lean-lex: paraconsistent, bitemporal, defeasible legal DSL in Lean 4

- **Who:** santiberis (GitHub)
- **Jurisdiction / domain:** n/a (examples from Mexican tax, penal and constitutional law) – Legal reasoning: norm conflicts, time of validity, contrary-to-duty obligations
- **Corpus:** Hand-written examples: four Mexican case studies (SAT RMF 2026 rule vs. LISR and Constitution; SCJN ex tunc and ex nunc with a DOF cure; CPF Art. 289 gap; Federal Tax Code arts. 17-A, 21, 73, 81-82). Size: 66 theorems in 8 library modules; 10 .lean files. Official source: n/a.
- **Repository:** https://github.com/santiberis/lean-lex – licence MIT, created 2026-12-10, last commit 2026-12-18, 8 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build. Status: lean_action_ci.yml (leanprover/lean-action) on push and pull_request, added 18 Dec 2026; latest main run 18 Dec 2026 20:14 UTC success (judged by hand). Verdict: small framework, 7 commits; claims 66 theorems, no sorry, admit, axiom or native_decide, and an axioms audit script; not built here.
- **Techniques:** three-valued (Belnap-Dunn four-valued values keep norm conflicts isolated); conflicts (Lex superior, specialis and posterior resolve clashing norms); defeasibility (Defeasible rules and contrary-to-duty reparation chains); versions (Two clocks: promulgation time and legal-effect time)
- **Approach (C, L3):** Belnap-Dunn four-valued truth so that conflicting norms do not explode; two time axes (known-at vs valid-at) for ex tunc/ex nunc invalidity; reparation chains for contrary-to-duty obligations after Governatori; lex superior/specialis/posterior; non-vacuity witnesses; 13 invariants over arbitrary lists of norms and all chain states; a macro DSL. README states it does not claim full Mexican coverage or a solution to Chisholm's paradox. Compares itself with Catala and L4. Same author on this map: USMCA (lean-usmca); Latin America (5 countries); Mexico (RMF SAT).
- First seen 2026-12-10, last checked 2026-12-19.

<a id="russia-obligations"></a>
### Obligations law in Lean, following a Russian doctrinal textbook

- **Who:** Patsantre (GitHub)
- **Jurisdiction / domain:** Russian Federation – Law of obligations (doctrine): performance, assignment, set-off, penalties, guarantees, deposit
- **Corpus:** S. V. Sarbash, Elementary Dogmatics of Obligations (2016), with later Supreme Court Plenum clarifications noted. Size: 105 sections mapped to a Lean question each; 225 Lean files. Official source: no (textbook).
- **Repository:** https://github.com/Patsantre/obligations-lean – licence None, created 2026-12-10, last commit 2026-12-18, 22 commits, 3 stars
- **Replication:** Lean leanprover/lean4:v4.8.0; Mathlib: no. Build: lake build (regression examples included). Status: no CI runs on GitHub. Verdict: doctrine, not statute; old toolchain; no LICENSE file.
- **Techniques:** calc-properties (Regression examples for set-off, penalties, guarantees and deposit); procedure (Performance history decides whether a duty was outstanding)
- **Approach (C, L3):** Models individual obligations (debtor, creditor, content, performance history) and lets Lean decide whether an obligation was outstanding on a date; computes penalties and set-off; an audit file compares the book with Plenum clarifications. Formalises a scholar's reading rather than the Civil Code text.
- Post: [@tak_kak_tam, 2026-12-10](https://x.com/tak_kak_tam/status/2130967070699315397) – Author says he moved a Russian doctrinal book on the law of obligations into Lean.
- First seen 2026-12-10, last checked 2026-12-10.

<a id="ireland-kirwan"></a>
### Irish law in Lean: whole statute book parsed, six areas by hand, findings as reproducible theorems

- **Who:** Mark Kirwan (@Miopiodiolio)
- **Jurisdiction / domain:** Ireland – Acts of the Oireachtas; hand-written areas (e.g. child employment ages, limitation periods, road-traffic penalties, tenancy notices, tax residence); Constitution
- **Corpus:** 4,016 Acts parsed into 98,856 sections; 63 sections written in Lean so far. Size: 149 Lean files (1.0 MB). Official source: yes (Irish Statute Book).
- **Repository:** https://github.com/miopiodio/irish-law – licence Apache-2.0, created 2026-12-11, last commit 2026-12-11, 1 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: make finding ID=<id> reproduces each finding; lake build. Status: GitHub Actions: ci=success. Verdict: CI green.
- **Corpus and faults (as reported):** 98,856 sections parsed (63 in Lean); n/a references checked; n/a faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-11. The launch thread speaks of 124 bug reports; the README shortlist mixes new findings with problems already named by courts or the Government.
- **Techniques:** conflicts (contradictions and gaps between provisions stated as theorems); ref-resolve (script checks over every parsed Act); proved-vs-read (findings marked found by Lean, script, or known); llm-extraction (agent swarm drafts the formalisation)
- **Approach (C, L3 (small)):** Unlike the Lexifina copies, the hand-written part models what selected provisions do (ages, deadlines, penalties) and states gaps and contradictions as theorems; the corpus-wide part is script checks. Findings are tagged by source: found by Lean, by script, or already known from courts or the Government.
- Post: [@Miopiodiolio, 2026-12-11](https://x.com/Miopiodiolio/status/2131539228488012210) – Thread: agent swarm plus Lean; every Act parsed, 124 bug reports against Irish law, an attempt at a 'Gödel loophole' in the Constitution.
- Post: [@Miopiodiolio, 2026-12-12](https://x.com/Miopiodiolio/status/2131540871321456733) – Open-sources the repo with the Lean proofs and a long write-up on miopiodio.com.
- First seen 2026-12-12, last checked 2026-12-12.

<a id="pakistan-constitution-rafay"></a>
### The Constitution of Pakistan in Lean 4: checked quotations and graded findings

- **Who:** Rafay Mustafa (@Rafay_Mustafa1; GitHub rafaym1)
- **Jurisdiction / domain:** Pakistan – Constitution of Pakistan as amended through the 27th Amendment (Nov 2025): deadlines, gaps, misdirected references
- **Corpus:** Selected parts of the Constitution; quotations checked letter for letter against the official 14th edition PDF. Size: 18 Lean files (0.4 MB). Official source: yes (Ministry of Law and Justice).
- **Repository:** https://github.com/rafaym1/pakistan-constitution – licence Apache-2.0, created 2026-12-11, last commit 2026-12-11, 3 commits, 1 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: VERIFY.md explains how to re-check; lake build. Status: GitHub Actions: check=success, check=success, check=success. Verdict: CI green.
- **Corpus and faults (as reported):** n/a findings (523 theorems); n/a references checked; n/a faults proved in Lean; n/a confirmed genuine; 24 found by reading. Basis: README of 2026-12-12 (commit 9a4f639; repository commit 11 Dec 2026). 24 findings (drafting mistakes, gaps, easily missed powers), each labelled by how sure the authors are: 11 'in the text', 8 'follows from our model' (Lean proves it of the rules as written down), 5 'our interpretation'. Lean cannot check that the model reads the text correctly.
- **Techniques:** source-fidelity (168 quotations checked letter for letter against official PDF); conflicts (election deadlines that cannot both be met); ref-resolve (references left pointing at renumbered clauses)
- **Approach (C, L3 (small)):** Hand-modelled rules of selected constitutional provisions (election timing, assent to bills, references); findings graded as drafting mistakes, gaps or easily missed consequences; quotations verified against the official text. Not reviewed by a lawyer.
- Post: [@Rafay_Mustafa1, 2026-12-11](https://x.com/Rafay_Mustafa1/status/2131493104494789090) – 523 theorems and 168 quotations checked against the official text; 24 drafting mistakes, gaps and easily missed powers.
- First seen 2026-12-12, last checked 2026-12-12.

<a id="korea-lexkernel"></a>
### LexKernel: Korean statutes as one normative IR with Lean, TLA+ and back-translation

- **Who:** world-autoformalization-project (GitHub organisation)
- **Jurisdiction / domain:** Republic of Korea – Korean statutes in force: primary normative meaning
- **Corpus:** Selected Korean statutes encoded as a normative intermediate representation. Size: 12 Lean files (0.5 MB). Official source: not stated in the excerpt read.
- **Repository:** https://github.com/world-autoformalization-project/korean-law – licence none stated, created 2026-12-11, last commit 2026-12-28, 326 commits, 0 stars
- **Replication:** Lean not stated; Mathlib: no. Build: see README; CI runs the verification. Status: GitHub Actions on the default branch: LexKernel Formal Verification CI=success (2026-12-12). Verdict: CI green.
- **Techniques:** deontic-types (normative IR encodes primary norm meaning); procedure (TLA+ models of timing and concurrency); llm-extraction (AI agents designed and formalised the corpus)
- **Approach (C, L3 (small)):** AI-built: one normative IR projected into Lean proofs, TLA+ timing models, a cut-set analyser of dispositive issues and a deterministic Korean back-translation; README warns no legal expert was involved.
- **To do:** No LICENSE file; corpus size not stated in the README head.
- First seen 2026-12-12, last checked 2026-12-12.

<a id="taiwan-constitution-hsiao"></a>
### Constitution in force in Taiwan Province of China, in Lean 4, with a statute-wide reference check

- **Who:** Ian Hsiao (@ian_hsiao_tw; GitHub madeyexz)
- **Jurisdiction / domain:** Taiwan Province of China – ROC Constitution 1947, Temporary Provisions (5 versions), Additional Articles (7 versions), holdings of 813 Grand Justices interpretations; all laws and regulations in force; National Health Insurance rule books; separate Taiwan Tax Lab
- **Corpus:** Constitution and its amending instruments; all 813 interpretations of the Grand Justices (1949-2021); 8,239 laws and regulations in force; health insurance rule books; the separate Tax Lab scans 1,237 central instruments. Size: 32 .lean files; 297 kernel-checked statements. Official source: yes (Laws & Regulations Database).
- **Repository:** https://github.com/madeyexz/taiwan-law-lean – licence Unlicense (LICENSE file), created 2026-12-11, last commit 2026-12-23, 19 commits, 89 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build; website shows which articles apply on a date. Status: no CI runs. Verdict: not built; no CI.
- **Corpus and faults (as reported):** n/a laws and regulations (8,239); 254,000 references checked; 868 faults proved in Lean; 868 confirmed genuine; n/a found by reading. Basis: README of 2026-12-12 (commit d6cf2d9). README now says Lean proves each of the 868 faults confirmed by a second reading (by an AI model, not a lawyer) from the text: 600 structural, 244 mentions of repealed laws, 9 circular definitions, 15 missing words. 1,531 candidate theorems out of 1,546 candidates. References checked are given as about 254,000. No lawyer reviewed the results. Separate, not counted above: for the National Health Insurance rule books, 78 candidates, of which 40 structural ones were read again and 39 confirmed (37 other candidates not yet reviewed); the Tax Lab lists overlap and contain false positives.
- **Techniques:** versions (which instrument version is in force on a date); in-force (articles suspended or partly applied over time); ref-resolve (references across 8,239 laws and regulations); proved-vs-read (868 confirmed by second reading, each proved in Lean from the text; 600 of them structural); procedure (five procedures as rules: amendment, acting president, impeachment, recall, confirmation)
- **Approach (C, L2):** Models which constitutional articles apply, are modified or suspended on any date, including the 2000 interpretation voiding the 1999 amendment; five procedures as rules by version of the constitution; 297 statements, 265 of them proved by decide +kernel. Interpretations No. 1 to 813 are read for the articles they cite; five are modelled as rules, the rest are text and citations only. Statute-wide check and health insurance rule-book check reported separately; a separate Tax Lab models selected rules from 24 tax and customs acts. A separate Tax Lab in the same repository scans 1,237 central tax and customs instruments (41,385 articles; 6,247 direct references checked, 9,489 more tried through aliases) and models selected rules from 24 acts; the author reports 67 case studies backed by 134 Lean theorems, mostly cliffs where one more unit of income or one more error changes a deduction or a fine. The README says the scan lists overlap and contain false positives.
- **To do:** No LICENSE file.
- Source: [Taiwan Tax Lab (tax and customs scan, case studies)](https://taiwan-tax-law-lean.ian-xiao.workers.dev/)
- Post: [@ian_hsiao_tw, 2026-12-11](https://x.com/ian_hsiao_tw/status/2131437097026568376) – Constitution in Lean, then the same method on all 8,239 laws and regulations: 250,000 references checked, 868 errors confirmed by a second reading.
- Post: [@ian_hsiao_tw, 2026-12-13](https://x.com/ian_hsiao_tw/status/2132012154547229142) – Author: the same project applied to Taiwan's tax laws (1,237 instruments, 41,385 articles, 67 case studies with 134 Lean theorems), with examples of threshold cliffs and stale references.
- First seen 2026-12-12, last checked 2026-12-23.

<a id="lean-law-core"></a>
### lean-law-core: shared Lean definitions for formalising law

- **Who:** Carter Cole (@CarterCole)
- **Jurisdiction / domain:** General – Common core for law corpora: structure, reference certificates, rule kinds, amounts, dates, case law
- **Corpus:** Definitions merged from lean-us-law, lean-canadian-law and texas-law-lean, plus modules for three-valued verdicts, default rules, open readings, proved-versus-read findings, calculation properties and mirrors of other libraries' core types. Size: 18 modules (19 .lean files). Official source: n/a.
- **Repository:** https://github.com/CarterCole/lean-law-core – licence MIT, created 2026-12-11, last commit 2026-12-12, 4 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build (Lean 4.23 to 4.36, core only). Status: GitHub Actions on the default branch: lake build=success (2026-12-12). Verdict: CI green.
- **Techniques:** ref-resolve (Ref.ok_sound and absent certificates with soundness theorems); deontic-types (Force: must, must not, may, need not, and clashes); conflicts (Consistent, Contradiction and Gap definitions); defeasibility (Default: Catala's default calculus with provable Conflict certificates); three-valued (Verdict (yes, no, unknown) and Belnap (adds both)); open-texture (Reading: an open word as a parameter with named readings); proved-vs-read (Basis: findings say whether the kernel proved them or they rest on a reading, precedent or fact); calc-properties (Calc: Monotone, Cliff, NetMonotone, StepBounded for every input); differential (Calc: agreement with a published table of an official calculator's outputs)
- **Approach (C, L2):** First attempt to merge the independently built foundations of the Lexifina-style projects into one library: positional lookup, status, provision and reference types with soundness theorems, deontic force with clash rules, exact amounts, kernel-computable dates, consistency and gap definitions, and opaque case-law rulings. A second round adds techniques taken from the Lean Law Map: three-valued verdicts (with Belnap's 'both'), Catala-style default rules with provable conflicts, open words as parameters with named readings, findings tagged as proved or read, property and differential checks for calculations, negative controls, and proved maps (Iso, Embed, Classify) to the core types of other libraries.
- First seen 2026-12-12, last checked 2026-12-12.

<a id="paraguay-civil-code"></a>
### lean-py-law: Paraguayan Civil Code Book V (intestate succession) in Lean 4

- **Who:** Walter Benitez (GitHub walter-bd)
- **Jurisdiction / domain:** Paraguay – Intestate succession over separate property (Civil Code Law 1183/85 Book V, Law 204/93 and cohabitant Law 1/92)
- **Corpus:** All 372 articles of Civil Code Book V (arts. 2443–2815, verbatim Spanish with line/char offsets and hash), Law 204/93 amendments, and hand-written succession rules. Size: 372 articles verbatim; 9 Lean files (0.3 MB). Official source: yes (BACCN Congress Library, bacn.gov.py).
- **Repository:** https://github.com/walter-bd/lean-py-law – licence Apache-2.0, created 2026-12-09, last commit 2026-12-09, 2 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build (standard axioms only, 0 sorry). Status: no GitHub Actions workflow. Verdict: not built; no Lean CI.
- **Techniques:** calc-properties (distribution_complete proves shares sum to unity for all family scenarios); conflicts (book_v_and_ley1_conflict proves clash between Civil Code art. 2592 and Law 1/92 art. 93); open-texture (explicit Reading parameter selects statutory prevalence plus 7 legal-review questions); three-valued (returns unspecified where Law 1/92 art. 92 is silent on ascendants); source-fidelity (372 verbatim articles with offsets and hash checked by cited_articles_in_source)
- **Approach (C, L3):** Hand-written intestate succession model tied to 372 verbatim Civil Code articles (marked unreviewed by a lawyer, nothing tagged verified). Proves share conservation (distribution_complete), heir-order theorems, source-article presence, and a statutory conflict counterexample (book_v_and_ley1_conflict: sibling vs unregistered cohabitant under art. 2592 vs Law 1/92 art. 93), resolving it through an explicit Reading parameter and returning unspecified where Law 1/92 art. 92 is silent on ascendants. Credits lean-brazilian-civil-code.
- First seen 2026-12-12, last checked 2026-12-12.

<a id="china-local-reaganm99"></a>
### China-Local-Law-in-Lean: provincial local regulations of 31 regions, article by article (with Suzhou and Hong Kong SAR sister repos)

- **Who:** reaganm99 (GitHub)
- **Jurisdiction / domain:** China (31 provincial-level regions; Suzhou city; Hong Kong) – Local regulations (provinces, municipalities, autonomous regions, cities and prefectures); selected articles as typed rules with conditions, exceptions and numeric limits
- **Corpus:** Snapshots of the original text of all 13,796 catalogued local regulations, taken from a third-party mirror of the national legal database; rule models in Lean beside the text, generated automatically and not yet reviewed one by one. Size: 13,796 regulations stored (13,180 with a countable 554,936 articles); 13,176 (95.51%) have at least one rule verified in Lean, even if only a commencement date, one fine band or one time limit; 304,522 articles with rule models; 12,445 .lean files. Official source: yes (national database, per README; validity marked as to be verified).
- **Repository:** https://github.com/reaganm99/China-Local-Law-in-Lean – licence MIT, created 2026-12-12, last commit 2026-12-17, 98 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.24.0; Mathlib: no. Build: python3 scripts/refresh.py --check --verify (Lean 4.24.0). Status: one workflow (import of first edition) succeeded; not clearly a Lean build; not built. Verdict: breadth at scale: 95.51% of regulations have at least one Lean-verified rule, but this does not mean a whole regulation is done; models generated from the text and not checked one by one; not built here; sister repos have no CI.
- **Techniques:** deontic-types (rule records typed as duty, prohibition, permission, right, definition); source-fidelity (source text snapshot kept with checksum table beside code); open-texture (empty actor and unresolved terms left for context in rule records); three-valued (missing records keep the outcome 'cannot yet judge')
- **Approach (C, L2):** Sister repos represent articles as typed rule records (mode, actor, conditions, exceptions, limits) beside the source text, with shared models for similar clauses (duties, prohibitions, fine bands, time limits, voting thresholds). The China repo now covers almost every regulation in its catalogue with at least one modelled rule; the README says the models are generated from the text and not yet reviewed one by one, and that applicability and facts must be checked separately. The Suzhou repo records a version-check log.
- **To do:** Repos created on 2026-12-12; Suzhou and Hong Kong repos lack licences. Counts of formalised articles are the author's own progress figures.
- Source: [reaganm99/Suzhou-Law-in-Lean](https://github.com/reaganm99/Suzhou-Law-in-Lean)
- Source: [reaganm99/Hong-Kong-Law-in-Lean](https://github.com/reaganm99/Hong-Kong-Law-in-Lean)
- Source: [reaganm99/China-Local-Rules-in-Lean](https://github.com/reaganm99/China-Local-Rules-in-Lean)
- First seen 2026-12-12, last checked 2026-12-18.

<a id="us-parole-independence-darshan"></a>
### When is a parole decisionmaker independent? A Lean 4 study of procedural independence and evidence integrity

- **Who:** Travis Darshan (GitHub tdarshan0917-hub)
- **Jurisdiction / domain:** United States (federal due process; New York parole law) – Preliminary parole-revocation hearing: decisionmaker independence under Morrissey v. Brewer and N.Y. Executive Law section 259-i(3); evidence integrity and correction
- **Corpus:** Two selected rules kept as separate predicates; role events and evidence modelled as supplied premises. Size: 7 Lean files; 51 inventoried theorems. Official source: n/a (no statute text in Lean).
- **Repository:** https://github.com/tdarshan0917-hub/ConstitutionalParoleFormalization-Public – licence MIT, created 2026-11-25, last commit 2026-11-25, 2 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.35.0; Mathlib: no. Build: lake build ConstitutionalParole, then node audit scripts. Status: GitHub Actions 'Verify formalization' succeeded; not built here. Verdict: CI green, small.
- **Techniques:** three-valued (evidence is verified, missing or contradictory; identity stays indeterminate); open-texture (validated status is an external premise); conflicts (federal and New York conflicts derived separately)
- **Approach (C, L3):** Bounded model with explicit missing and contradictory evidence, source-specific conflict predicates and negative controls. Theorems say what follows from stated premises; they do not authenticate records or establish a violation.
- **To do:** Small hypothetical model, not a corpus; relevant as a due-process example.
- Source: [Technical research paper (preprint)](https://github.com/tdarshan0917-hub/ConstitutionalParoleFormalization-Public/blob/main/publications/markdown/TECHNICAL_RESEARCH_PAPER.md)
- First seen 2026-12-12, last checked 2026-12-12.

<a id="japan-intensional-law"></a>
### Intensional.Law: concepts, dated readings and court opinions as typed objects, with Japanese Civil Code Art. 4 and one Supreme Court case

- **Who:** anosatsuk124 (GitHub)
- **Jurisdiction / domain:** Japan – Civil Code Art. 4 (adulthood, old and new editions); one Supreme Court case on attribution right and disclosure of sender information, with majority, supplementary and dissenting opinions and one scholarly view
- **Corpus:** e-Gov law API responses stored as hashed JSON snapshots, turned into Lean source metadata; the court decision and opinions entered by hand. Size: 188 Lean files (0.4 MB). Official source: yes for statute (e-Gov); court PDF stored; no full corpus.
- **Repository:** https://github.com/anosatsuk124/intensional-law – licence Apache-2.0, created 2026-12-09, last commit 2026-12-09, 26 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.33.1; Mathlib: no. Build: mise run check (pinned Lean, Lake, Python; two Codeberg Lean dependencies); README names Linux x64 as the verified platform. Status: one GitHub Actions workflow, last run failed at the check step; not built here. Verdict: not built; CI failing.
- **Techniques:** source-fidelity (e-Gov responses stored byte for byte with snapshot ids; names quote source); versions (old and new Art. 4 readings tied to dated source editions); three-valued (verdicts include unknown, refuted and not applicable); open-texture (assumptions and 'unmodelled' reasons stated per reading); deontic-types (norms carry modality, trigger, action and proof-carrying conditions)
- **Approach (C, L2):** A framework that keeps the identity of legal concepts, readings, sources and judgements. Two draft readings of the adult age (20 before, 18 after the 2022 reform) are proved nested, with a witness at age 18; age is an input, not computed.
- **To do:** Review status of the formalisations is still draft. The last commit is dated before the repository was created on GitHub (history imported). Lean build and CI failing at the check step.
- First seen 2026-12-12, last checked 2026-12-12.

<a id="denmark-sbf-grundloven"></a>
### Danmarks Riges Grundlov in Lean 4: all 89 sections of the 1953 Constitution and the Act of Succession as rules that judge case facts

- **Who:** sbf-developer (GitHub)
- **Jurisdiction / domain:** Denmark – Constitutional Act of 1953 (89 sections) and Act of Succession (7 sections); quorum, majority and referendum arithmetic for sections 42, 50 and 88; section 73 expropriation example
- **Corpus:** Each rule cites enactment, section and subsection; descriptions are paraphrases in Danish and English, not verbatim text. Size: 12 Lean files (0.2 MB). Official source: cited (retsinformation.dk, Folketing); text not hash-pinned.
- **Repository:** https://github.com/sbf-developer/Danish-Constitution-Grundloven-LEAN – licence none stated, created 2026-12-10, last commit 2026-12-10, 3 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.19.0; Mathlib: no. Build: lake build; command-line runner checks case-fact files. Status: no CI runs; not built. Verdict: not built; no CI.
- **Techniques:** three-valued (undetermined verdict when facts do not settle a rule); deontic-types (rule kinds: duty, restriction, power, right, effect); procedure (quorum, majority fractions and amendment referendum modelled); multilingual (Danish and English labels resolve to the same fact ids); differential (2009 referendum threshold result reproduced from official count)
- **Approach (C, L3):** Rules with applicability and assertion conditions evaluate supplied facts to supported, contradicted, inapplicable or undetermined. Procedure functions prove quorum and referendum thresholds, with a test reproducing the 2009 section 88 result.
- **To do:** No licence file, no CI. Two other Denmark entries (UALNT, joangorting) are separate repositories.
- First seen 2026-12-12, last checked 2026-12-12.

<a id="usa-constitution-godeloop"></a>
### The U.S. Constitution as queryable Lean 4 rules (Preamble, seven Articles, 27 Amendments)

- **Who:** Godeloop (GitHub)
- **Jurisdiction / domain:** United States (federal constitution) – Constitution of the United States: structure, powers, rights, procedures, amendments
- **Corpus:** National Archives transcription, 139 text units with identifiers, each paired with typed rules. Size: 41 Lean files (0.2 MB); 139 text units. Official source: yes (National Archives transcription).
- **Repository:** https://github.com/Godeloop/us-constitution-lean – licence None, created 2026-12-10, last commit 2026-12-10, 1 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build runs the coverage checks and theorems. Status: no CI runs; not built here. Verdict: not built; no CI.
- **Techniques:** deontic-types (rules yield duty, ban, power, right, reserved power); open-texture (caller supplies determinations such as whether a search was unreasonable); versions (Seventeenth Amendment supersedes; Eighteenth applies 1920 to 1933); procedure (Senate conviction threshold; 21-day clock in 25th Amendment); source-fidelity (build checks identifiers, ordering and units against the transcription)
- **Approach (C, L3):** Each provision yields duties, prohibitions, powers and rights from case facts; Boolean facts are supplied, not decided; dates cover supersession and repeal; theorems cover vote thresholds, repeal of Prohibition and the Article V reading.
- **To do:** No LICENSE file; legal review of the model-to-text correspondence is stated as outstanding.
- First seen 2026-12-12, last checked 2026-12-12.

<a id="russia-election-law-ovodilen"></a>
### RF Election Law Lean: federal and Tver election and referendum law, with provisional article-by-article models

- **Who:** ovodilen (GitHub)
- **Jurisdiction / domain:** Russian Federation (federal law; Tver Region) – Election and referendum law: Federal Law No. 67-FZ on basic guarantees of electoral rights (Articles 11 to 85 in provisional models), Federal Law No. 20-FZ on State Duma elections (all 104 numbered articles, structural models), registry of election laws, Tver electoral code
- **Corpus:** Registry of in-force election laws from official portals; for 67-FZ a user-supplied HTTP export (hash recorded, bytes not archived); per-article rule records with verbatim quotes. Size: 196 .lean files; 751 commits; README lists 8 confirmed locators, 2 pending. Official source: partly (official portal named; the analysed 67-FZ text is a user-supplied export not yet archived).
- **Repository:** https://github.com/ovodilen/RF-Election-Law-Lean – licence MIT, created 2026-12-10, last commit 2026-12-28, 1877 commits, 1 stars
- **Replication:** Lean leanprover/lean4:v4.19.0; Mathlib: no. Build: lake build; Python validators for inventory and coverage. Status: Workflow 'CI' (ci.yml, job Lean build), push/PR, run 2026-12-12: success (CI judge, 12 Dec 2026). Verdict: CI green on main (latest 30 runs).
- **Techniques:** deontic-types (article 12 as typed constraints and delegations); open-texture (competence, ambiguity and conflict are input facts); procedure (article 11.1 day-count rules for election deadlines); source-fidelity (SHA-256 of source, verbatim quote per rule record)
- **Approach (C, L2):** Articles become typed constraints, delegations and day-count rules, with legal facts passed in as inputs, not derived. Each rule record carries a quote, source hash and Lean declaration; models are labelled provisional and coverage stages kept apart. Now covers 67-FZ Articles 11 to 85 and all 104 articles of 20-FZ (State Duma elections) as structural, provisional models.
- **To do:** README states the 67-FZ coverage stage is only locator_recorded: the official text is not archived and models are provisional. The 20-FZ text comes from a pinned upstream copy (edition of 2 May 2026), act-level stage text_archived, raw official response not archived. README text is in Russian.
- First seen 2026-12-12, last checked 2026-12-29.

<a id="china-prclaw-ke"></a>
### PRCLaw: PRC Legislation Law hierarchy and Civil Code movable-security priority rules, with proved conflicts

- **Who:** Chenhao Ke (GitHub vespertinewater), Sun Yat-sen University Shenzhen
- **Jurisdiction / domain:** People's Republic of China (with comparative recording regimes) – Legislation Law (2023) Arts. 98-106 and 119 on conflicts between norms; Civil Code Arts. 395-456 on security priority; SPC security interpretation
- **Corpus:** Hand-modelled provisions and canonical claim scenarios; no corpus import. Size: 7 Lean files (0.1 MB); README says 2,591 LOC, 91 theorems. Official source: not stated (articles cited by number).
- **Repository:** https://github.com/vespertinewater/PRCLaw – licence MIT, created 2026-12-10, last commit 2026-12-11, 3 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build; lake exe prclaw_demo. Status: Repository returns HTTP 404 (observed 24 Dec 2026). Before that: CI green (Lean Action, 2 runs). Verdict: CI build passes.
- **Techniques:** conflicts (clash between Arts. 403 and 414; priority cycles proved); defeasibility (new-general versus old-special rule conflicts modelled); calc-properties (integer liquidation waterfall proved sound); procedure (registration, delivery and 10-day grace priority timing)
- **Approach (C, L3):** Norm hierarchy as a strict partial order; priority rules between secured claims; theorems showing clashes, cycles and gaps in literal readings of the Civil Code; a repair algorithm with an integer waterfall proved sound.
- **To do:** README states papers prepared for ICAIL 2027 and two journals; not checked beyond README.
- Source: [PRCLaw paper (English edition)](https://github.com/vespertinewater/PRCLaw/blob/main/papers/english_paper.pdf)
- First seen 2026-12-12, last checked 2026-12-24.

<a id="russia-constitution-festy23"></a>
### Constitution of the Russian Federation in Lean 4, with explicit readings and collision checks

- **Who:** festy23 (GitHub)
- **Jurisdiction / domain:** Russian Federation – Constitution of the Russian Federation as published 6 October 2022: preamble, chapters 1-9, transition provisions; collision cases such as Article 76 parts 5-6
- **Corpus:** Constitutional text extracted from a reference PDF copy, with the official publication cited; 612-row coverage register. Size: 101 Lean files (0.3 MB); 612 register positions. Official source: partly (text extracted from a non-official PDF copy; official publication of 6 Oct 2022 cited).
- **Repository:** https://github.com/festy23/lean-russian-laws – licence None, created 2026-12-10, last commit 2026-12-11, 2 commits, 2 stars
- **Replication:** Lean leanprover/lean4:v4.19.0; Mathlib: no. Build: lake build; Python checks and mutation suites. Status: no CI runs; README cites a clean-build log; not built here. Verdict: not built; no CI.
- **Corpus and faults (as reported):** 612 register positions linking text and code; n/a references checked; n/a faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-12. README reports 307 named theorems, 33 regression checks and 119 of 119 injected faults detected; it states no internal contradiction was established in the cases examined. These are tests of the model, not faults in the law.
- **Techniques:** open-texture (separate readings with explicit added premises); conflicts (Article 76 readings proved incompatible under one premise); defeasibility (joint reading with exception for parts 5 and 6); source-fidelity (register links 612 positions to text and code)
- **Approach (C, L3):** Norms as propositions over case premises, with separate literal and contextual readings; Lean shows which extra premise makes two readings incompatible; text-to-code coverage register; 119 of 119 injected substitutions caught by tests.
- **To do:** No licence; no CI; reviews partly by AI agents per README; directory name constituion-rf is spelled so in the repo.
- First seen 2026-12-12, last checked 2026-12-12.

<a id="echr-mfurkanakinci"></a>
### lean-echr: the European Convention on Human Rights and Rules of Court with defeasible multi-reading reasoning in Lean

- **Who:** mfurkanakinci (GitHub; LICENSE names Muhammed Furkan Akinci)
- **Jurisdiction / domain:** Council of Europe (European Convention on Human Rights) – Convention, Protocols Nos. 1, 4, 6, 7, 12, 13 and 16, and the Rules of Court (edition in force 15 Sept 2025); reasoning modules on jurisdiction, admissibility, derogation and abuse, remedies, Arts. 2-4, 5, 6-7, 8-11 and 12-14
- **Corpus:** Council of Europe texts: authentic English Convention, official Turkish translation and Rules of Court in English, with SHA-256 provenance. Empirical HUDOC datasets are kept apart from the proofs. Size: 57 catalogued Convention and Protocol articles; 13 modules; 725 public theorems; 24 HUDOC-verified scenarios and a 30-case independent pilot; empirical map of 23,562 judgments 1960-2021 (README). Official source: yes (Council of Europe texts, per README).
- **Repository:** https://github.com/mfurkanakinci/lean-echr – licence Apache-2.0, created 2026-12-12, last commit 2026-12-24, 44 commits, 2 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no (README: zero Mathlib). Build: cd lean && lake build && lake exe echr; Python and Node check scripts with --check. Status: Workflow 'Lean 4 ECHR CI' (ci.yml), push to main and pull_request, run 12 Dec 2026 13:42 UTC: success; it runs lake build, the axiom audit and negative controls (CI judge, 12 Dec 2026). Verdict: README: 725 public theorems with standard axioms only; no sorry, admit, native_decide, custom axiom or unsafe, checked in CI; 25 of 25 negative controls rejected by the kernel; 40 .lean files in the tree.
- **Techniques:** defeasibility (Dung grounded-extension engine with proved fixpoint theorem); open-texture (16 interpretive readings; openTexture kept apart from missingFact); three-valued (four-valued verdict: sat, viol, undet, conf); deontic-types (Hohfeldian positions in Echr.Core.Defeasible); differential (Lean golden vectors compared with a TypeScript port, 85 assertions)
- **Approach (C, L3 (executable defeasible rules, deadline arithmetic); interpretive divergence kept as explicit readings, not judged):** A Lean library for the Convention, its Protocols and the Rules of Court. A four-valued verdict (compliant, violation, undetermined, unresolved collision) keeps missing facts apart from evaluative open texture and carries a reason trace. A defeasible engine (grounded extension of an argument graph, with a proved fixpoint theorem) runs nine reasoning modules, each under 16 interpretive readings that encode documented Strasbourg doctrinal axes. Core invariants, for example the non-derogable rights of Art. 15 para. 2, are proved across all 16 readings, and real divergence is shown. Lean outputs are compared with a TypeScript port and with HUDOC-verified cases; case frequency is not treated as validity. Same author on this map: lean-turkish-law.
- Source: [lean-echr: interactive explorer (Turkish and English)](https://echr.mfurkan.dev/)
- Source: [lean-turkish-law: companion Turkish legislation formalisation (same author)](https://github.com/mfurkanakinci/lean-turkish-law)
- Post: [@mfurkan_akinci, 2026-12-12](https://x.com/mfurkan_akinci/status/2131717691664937065) – Announces the ECHR, 7 Protocols and Rules of Court in Lean 4: no Mathlib, 723 theorems, 24 false claims the kernel rejects, a 20×16 Strasbourg reading atlas.
- First seen 2026-12-12, last checked 2026-12-16.

<a id="china-laupinco-legal-math"></a>
### LEGAL·MATH / JurisLean: Chinese-law deontic, evidence and argumentation models in Lean 4 with axiom audits

- **Who:** Laupinco (GitHub laubeing-droid)
- **Jurisdiction / domain:** China (with Hong Kong SAR of China and United States federal alignment) – Chinese statutory law modelled mathematically: four deontic modalities, evidence admission, argumentation semantics (Dung frameworks), period computation, probability calibration, party behaviour and games; Civil Code Art. 585 penalty reduction as an anchor example
- **Corpus:** Lean models of Chinese law tied to statutory provisions, plus 'practice error maps' for three jurisdictions; not a verbatim statute corpus. Size: 663 Lean source files, 7,300+ theorem declarations, 476 axiom-audit theorems (README); error-map entries: China 649, United States 940, Hong Kong 208 (README). Official source: no (models and maps; the README says legal authority, source completeness and real-case conclusions lie outside the formal certificate).
- **Repository:** https://github.com/laubeing-droid/legal-math-modeling – licence CC-BY-4.0 (LICENSE file; GitHub detection says NOASSERTION), created 2026-06-15, last commit 2026-12-28, 1656 commits, 9 stars
- **Replication:** Lean leanprover/lean4:v4.30.0; Mathlib: yes (README: Lean 4 + Mathlib; pipeline uses the Mathlib cache). Build: lake build in proofs/lean/juris_lean; formal release pipeline with axiom audits and a signed certificate. Status: Workflow 'Lean Authority + Formal Release Pipeline' (lean-build.yml), push + pull_request; latest run on main 2026-12-09 failure (job lean-full-clean-build succeeded; python-gates, seven-axis-acceptance and final-gate failed); runs of 2026-11-05 to 2026-11-09 succeeded (read 12 Dec 2026). Verdict: README: at snapshot run 34669383636 the recorded theorems report only propext, Classical.choice and Quot.sound, with no sorryAx or native_decide; the README says Lean proves only the propositions written down, not the legal system; 678 .lean files in the tree.
- **Techniques:** deontic-types (four modalities: obligation, prohibition, permission, constitutive); defeasibility (Dung attack-defeat argumentation semantics and priority contracts); calc-properties (period computation and probability calibration theorems); proved-vs-read (evidence layers kept apart; axiom audit disclosed separately)
- **Approach (C, L3 for bounded models (breach, admission, priority, periods); L4 explicitly outside the certificate):** A large theory-and-proof repository: sixteen papers (ULM01-16) and the JurisLean library model Chinese law with four deontic modalities (obligation, prohibition, permission, constitutive), fact and evidence admission, Dung-style attack-defeat argumentation, period computation, probability calibration and game models, with an axiom-audit layer and a release certificate. The README keeps evidence in layers (Lean source, axiom audit, Python tests, certificate) and states that unknown, skipped or stale evidence fails closed. Alignment with Hong Kong and US federal law is stated as structural, with semantic alignment still in progress.
- **To do:** Latest CI run on main failed on 2026-12-09 (gate jobs, not the Lean build job); recheck. Sibling repos by the same author (juris-calculus, legal-math-theory-foundations) are not triaged. Check whether any statute text is actually encoded.
- First seen 2026-12-12, last checked 2026-12-12.

<a id="japan-constitution-loophole-itaru"></a>
### jp-constitution-loophole-lean: legal paths to dictatorship under the Constitution of Japan, as a Lean 4 state machine

- **Who:** GitHub Itaru372
- **Jurisdiction / domain:** Japan – Constitution of Japan (Arts. 43, 47, 56, 79, 81, 96), Court Act, referendum law and related statutes; amendment procedure, court packing, delegation; a TV drama scenario
- **Corpus:** Selected articles of the Constitution and related statutes as in force on 10 December 2026, read via the e-Gov law API v2. Size: 3 .lean files. Official source: yes (e-Gov), selected provisions only.
- **Repository:** https://github.com/Itaru372/jp-constitution-loophole-lean – licence MIT, created 2026-12-12, last commit 2026-12-12, 2 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build. Status: no CI runs; README says no sorry and no axioms. Verdict: not built; small, self-contained.
- **Techniques:** procedure (amendment, court packing and delegation as legal steps); calc-properties (reachability and unreachability proved over all step sequences)
- **Approach (C, L2):** Constitutional state (seat shares, court composition, amendment rule, eternity clause) and an inductive relation of legal steps; reachability is proved for a four-step path from a simple majority to an unconstrained amendment rule (court packing, election law, self-amendment of Art. 96), and proved impossible once an eternity clause like Art. 79(3) of the German Basic Law is added. Numeric side conditions use decide. The model fixes one literal reading of the text; the README discusses the doctrinal debate on limits to amendment but the proofs take the unlimited reading.
- First seen 2026-12-12, last checked 2026-12-12.

<a id="korea-lean-law-yeonwoo"></a>
### lean-law: neuro-symbolic legal reasoning framework with a Lean 4 kernel and LLM agents

- **Who:** GitHub YeonwooSung
- **Jurisdiction / domain:** Republic of Korea (examples); described as jurisdiction-agnostic – Deontic modalities, Hohfeld relations, defeasibility, evidence and interpretation types; norm conflict, dead-rule and gap audit; Korean civil breach and labour standards examples; contract case simulation
- **Corpus:** Golden examples in the repo; ingestion from the lbox_open Hugging Face dataset and the Korean MOLEG API. Size: 13 .lean files. Official source: partly (MOLEG API for statutes).
- **Repository:** https://github.com/YeonwooSung/lean-law – licence none (no LICENSE file), created 2026-12-12, last commit 2026-12-12, 20 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: cd lean-kernel && lake build; Python engine with uv. Status: no CI runs. Verdict: not built.
- **Techniques:** deontic-types (obligatory, permitted, prohibited, exempt with a conflict relation); defeasibility (defeasible rule module in the core library); conflicts (static audit for norm conflicts, dead rules and gaps); llm-extraction (LLM back-ends write the intermediate representation and Lean)
- **Approach (C, L2):** A Lean core library of types: four deontic modalities with a conflict relation (symmetry and irreflexivity proved by case analysis), Hohfeld positions, defeasible rules, evidence and provenance. A static audit checks a legal intermediate representation for conflicts, dead rules and gaps; a Python engine with several LLM back-ends turns contracts or statutes into that representation and Lean, and runs adversarial case simulations. Examples cover a generic contract, a norm conflict and two Korean domains.
- **To do:** No LICENSE; check whether the Korean domain files grow beyond examples.
- First seen 2026-12-12, last checked 2026-12-12.

<a id="korea-impeachment-miyosep"></a>
### korean-law-lean: Constitutional Court impeachment standards applied to the motion against the Chief Justice

- **Who:** miyosep (GitHub)
- **Jurisdiction / domain:** Republic of Korea – Impeachment adjudication: how the Constitutional Court weighs the gravity of a violation, applied to the National Assembly's impeachment motion against Chief Justice Jo Hee-de
- **Corpus:** Seven Constitutional Court impeachment decisions (2004–2024), the 268-page impeachment motion and the Chief Justice's public rebuttal. Size: 7 decisions; 6 grounds split into 25 arguments; 53 fact or evaluation items graded by evidence; 137 Lean theorems (README, 13 Dec 2026). Official source: partly (motion PDF in the repository; decisions linked on the Court's website).
- **Repository:** https://github.com/miyosep/korean-law-lean – licence MIT, created 2026-12-13, last commit 2026-12-14, 6 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.8.0; Mathlib: no. Build: python verify.py with Lean 4.8.0 (README). Status: no CI runs on GitHub. Verdict: small and self-contained (11 .lean files); the rule file and the earlier decisions are hashed before the case is applied, which the README says is not a blind test.
- **Techniques:** open-texture (evaluative factors kept as explicit yes/no inputs; unsettled facts left open); three-valued (outcomes reject, remove, undecided or conflict over all fitting rules); differential (leave-one-out against the seven actual decisions: 6 match); proved-vs-read (evidence table grades each fact item by source strength)
- **Approach (C, L3):** Case-based reasoning in plain Lean: each of 7 earlier impeachment decisions becomes five yes/no aggravating factors (violation, direct harm, conscious persistence, real damage, concrete danger) and the outcome. Lean proves facts about every decision function that fits the 7 cases, has no removal without a violation and is monotone in the factors, so the result for a new case is reject, remove, undecided or conflict. Applied to the motion against the Chief Justice, the confirmed factors give reject and the unsettled facts leave it undecided; leave-one-out reproduces 6 of 7 decisions and leaves the Park Geun-hye case undecided. The README says the factors were extracted with the outcomes known, so this is not a measure of prediction.
- First seen 2026-12-13, last checked 2026-12-13.

<a id="hanbali-formal-kernel-larsbx"></a>
### hanbali-formal-kernel: source-aware finite scaffolding for Hanbali legal reasoning, on top of an Islamic deontic algebra in Lean 4

- **Who:** GitHub larsbx
- **Jurisdiction / domain:** Hanbali school of Islamic law (not tied to a state) – Source-bound evidence review before a default ruling: guard states, certified coverage, domain classification (worship vs customary acts), editorial status of readings; sibling repos for usul al-fiqh, legal maxims with exceptions, and commercial exchange (riba, gharar, jahala, coercion screen)
- **Corpus:** No texts yet: synthetic fixtures only. Classical works (Ibn Qudama, Ibn Rajab, Ibn Taymiyya) are named as intake targets in the sibling repos, using IDs of the upstream corpus registry. Size: 16 example fixtures and 14 theorems (VERIFICATION.md); 2 .lean files. Official source: no.
- **Repository:** https://github.com/larsbx/hanbali-formal-kernel – licence none (no LICENSE file), created 2026-12-13, last commit 2026-12-15, 11 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.34.1; Mathlib: no. Build: lake build (imports the upstream algebra, pinned at commit 6df5be0, package formal/lean). Status: Workflow 'Lean checks' (lean.yml) on push and pull_request runs lake build and lake env lean -DwarningAsError=true; latest completed run on main 15 Dec 2026 00:16 UTC succeeded (run 49427493521). Verdict: CI green.
- **Techniques:** three-valued (guard states unknown, blocked, satisfied; unknown is not a verified negative); deontic-types (imports upstream five-valued ruling type and typed judgment records); conflicts (disagreeing attested readings reported as conflict, not resolved by vote)
- **Approach (C, L3):** A small Lean layer that imports, rather than copies, the upstream Islamic Deontic Algebra (a five-valued ruling type, typed judgment records, derivation and admission checks). On top it adds a three-state guard (unknown, blocked, satisfied) with proved commutativity and associativity, a default-permission function that returns only a candidate and only with certified coverage and a classified domain, and a selector over editorial evidence in which malformed, disputed or unreviewed items are never chosen, disagreeing attested values are reported as conflicts and an empty field is unresolved. The README stresses that this is not a fatwa engine, that attested and certified are input labels, and that a digest shape does not authenticate source bytes. Sibling repositories apply the kernel to exception inventories for legal maxims and to a four-category screen for commercial contracts.
- **To do:** No LICENSE in any of the five repos; CI failing here and in three siblings; no historical text attestations yet. Re-check whether the upstream umbrella build error (FactorCount) is fixed.
- Source: [Sibling repository of the same author (islamic-deontic-algebra)](https://github.com/larsbx/islamic-deontic-algebra)
- Source: [Sibling repository of the same author (hanbali-usul-al-fiqh-research)](https://github.com/larsbx/hanbali-usul-al-fiqh-research)
- Source: [Sibling repository of the same author (hanbali-qawaid-research)](https://github.com/larsbx/hanbali-qawaid-research)
- Source: [Sibling repository of the same author (hanbali-muamalat-research)](https://github.com/larsbx/hanbali-muamalat-research)
- Source: [Upstream repository of the same author (usul-al-fiqh-deontic-circuits)](https://github.com/larsbx/usul-al-fiqh-deontic-circuits)
- Source: [hanbali-legal-inference: staged, profile-relative inference and finite scoped precedence over the shared kernel. Six-stage inference contract (witness binding, facts, coverage, conflicting narrations, reviewed precedence policy, outcome of unresolved, selected or conflict). Native Lean model of finite precedence proves structural maximality, enumeration invariance, rank-certified existence and withheld outcomes for incomplete scope. Not a fatwa engine.](https://github.com/larsbx/hanbali-legal-inference)
- First seen 2026-12-13, last checked 2026-12-16.

<a id="usa-immigration-niw-tingrubato"></a>
### lean-us-immigration: EB-2 national interest waivers in Lean 4, with policy-change monitoring and AAO decision comparison

- **Who:** TingRubato (GitHub)
- **Jurisdiction / domain:** United States – Employment-based second-preference immigration: general and physician national interest waivers (Dhanasar framework), statute, 8 CFR Part 204, USCIS policy
- **Corpus:** Twelve archived official documents (USCIS chapters and alerts, two U.S. Code sections, CFR reference, three precedents); eCFR section history; pilot of 100 public AAO decisions. Size: 6 Lean files (20 KB); 53 authored theorems across 97 declarations (STATUS.md). Official source: yes (USCIS, DOJ, US Code, eCFR, with timestamps and hashes).
- **Repository:** https://github.com/TingRubato/lean-us-immigration – licence MIT, created 2026-12-13, last commit 2026-12-29, 38 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: python3.12 scripts/verify_all.py (installs Lean via elan; lake build, then Audit.lean). Status: Workflow 'Verify' (scripts/verify_all.py runs lake build and Audit.lean), push, pull_request and manual; success on main, run of 2026-12-14. Verdict: CI green; not built here.
- **Techniques:** open-texture (merits and importance left to reviewers; no hidden score); three-valued (undetermined importance blocks the framework; withheld, not false); source-fidelity (official snapshots hashed; HTML conversion checked against incoming bytes); versions (eCFR section history and dated snapshots monitored for changes); proved-vs-read (all 100 AAO annotations marked pending review; Lean claims separate)
- **Approach (C, L2):** Waiver framework as typed findings (satisfied, not satisfied, undetermined) with theorems that unresolved inputs block a result and that proxies such as citations or a doctorate never decide it. A monitor archives official sources and AAO decisions are compared with Lean prongs.
- **To do:** Legal mappings pending independent review; no formal release. USCIS collection depends on a maintainer's scheduled NixOS collector.
- First seen 2026-12-14, last checked 2026-12-14.

<a id="lawn-leonagel"></a>
### lawn: machine-checked legal arguments in Lean (ASPIC+ with grounded semantics)

- **Who:** leonagel (GitHub)
- **Jurisdiction / domain:** none (framework; examples from US law) – Legal argumentation: defeasible rules, exceptions, authorities, burdens of proof; examples on the Statute of Frauds, agency and California security deposits
- **Corpus:** No corpus; a small library of worked examples (UCC 2-201, Restatement of Agency, California security deposit statute). Size: 3 example libraries. Official source: n/a.
- **Repository:** https://github.com/leonagel/lawn – licence none, created 2026-12-14, last commit 2026-12-14, 12 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no (core only). Build: lake build. Status: no CI runs (inspect_repo, 14 Dec 2026). Verdict: small (23 .lean files), new; framework plus examples.
- **Techniques:** defeasibility (ASPIC+ arguments with exceptions, rebuttals and priorities); three-valued (Grounded labels: accepted, rejected or undecided); open-texture (Interpretations of open terms enter as explicit premises)
- **Approach (C, L3):** A framework where a theory lists premises (stipulated, found or alleged facts with burden and standard of proof, interpretations, assumptions) and defeasible rules each tied to an authority with citation, level and date. The engine builds all arguments, computes defeat and evaluates them under Dung's grounded semantics (accepted, rejected, undecided), and a ledger command shows every premise a conclusion rests on. Rules are schemas with variables bound Datalog-style over ground facts, so evaluation is finite and decidable. The README says it checks that a conclusion follows from stated premises, not that it is legally true.
- First seen 2026-12-14, last checked 2026-12-14.

<a id="bosnia-bih-law-lean-herdic"></a>
### Bosnia and Herzegovina: automated contradiction search across state, entity, Brčko and cantonal law, each conflict proved in Lean (Herdić)

- **Who:** Mirza Herdić
- **Jurisdiction / domain:** Bosnia and Herzegovina – Administrative procedure and other legislation of the state, the Federation, Republika Srpska, Brčko District and cantons
- **Corpus:** Legislation of all BiH levels, cited article by article with quotations and links to the official sources (e.g. parlament.ba). Size: 1,765 certified findings, 1,058 candidates, 875 rejected (FINDINGS.md, 29 Dec 2026). Official source: yes (links to parliament and official gazette sources per finding).
- **Repository:** https://github.com/mirzaherdic/bih-law-lean – licence MIT, created 2026-12-13, last commit 2026-12-29, 2569 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.15.0; Mathlib: no (core only). Build: lake build; scripts/check_findings.py checks findings.json against the Lean sources. Status: Workflow 'CI' (ci.yml) on push and pull_request runs lake build; latest run on main 14 Dec 2026 19:39 UTC succeeded (run 49375153933). Verdict: 63 .lean files; each certified finding has a theorem and an independent second formalisation.
- **Corpus and faults (as reported):** n/a units; n/a references checked; 1,765 faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: FINDINGS.md of 2026-12-29 (commit dd9d0f5); README states no counts. 1,765 findings certified in Lean (1,405 two days earlier), each cross-checked by an independent second formalisation; 1,058 candidates and 875 rejected. Findings include gaps, dead rules, impossible duties, definition defects and inverted rules as well as conflicts, and the header gives no separate count of conflicts. The project says certified does not mean reviewed, and several findings rest on hand-made consolidations.
- **Techniques:** conflicts (Each certified finding is a Lean theorem proving the conflict); source-fidelity (Findings quote the original article; script checks findings against Lean); llm-extraction (Agent runner writes formalisations issue by issue); differential (Second formalisation written blind must prove the same conflict)
- **Approach (C, L3):** An agent runner works through issues one at a time, reads BiH legislation, writes formal versions of the cited articles and proves that they conflict. A finding is 'certified' only when a second formalisation, written in a separate session without seeing the first, proves the conflict too; all 10 certified findings are cross-checked. Each finding quotes the original text so a lawyer can check the formal reading, and candidates and rejected findings are listed. The first findings concern time limits for enforceability in the state Law on Administrative Procedure. The README says it is not legal advice.
- Source: [FINDINGS.md: certified, candidate and rejected conflicts](https://github.com/mirzaherdic/bih-law-lean/blob/main/FINDINGS.md)
- Source: [docs/method.md: method and independent cross-check](https://github.com/mirzaherdic/bih-law-lean/blob/main/docs/method.md)
- First seen 2026-12-14, last checked 2026-12-29.

<a id="lawbook-elazarg"></a>
### Law: an experimental controlled language for legal rules in Lean 4 (elazarg)

- **Who:** elazarg (GitHub)
- **Jurisdiction / domain:** none (examples from Israel and England and Wales, plus fictional rules) – Rule language: duties, powers, exceptions and priorities; examples on Israel's Gift Law §5 (in controlled Hebrew) and costs in England and Wales
- **Corpus:** Hand-written rule books and numbered trials, some on real provisions (Israel Gift Law §5, a held-out costs rule from England and Wales), others fictional. Size: 143 Lean files; about 22 trials. Official source: partly (excerpts of real provisions).
- **Repository:** https://github.com/formal-law/hereby – licence none (no LICENSE file), created 2026-12-15, last commit 2026-12-24, 366 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: ./lawbook run <file>.book; check.sh (README). Status: no GitHub Actions workflow. Verdict: small, no licence file yet.
- **Techniques:** deontic-types (Clauses state must, may and powers with named holders); defeasibility (Exceptions and priorities; 'unless' clauses in the Gift Law example); conflicts (Finite checker finds minimal sets of rules no plan satisfies)
- **Approach (C, L3):** A readable rule language (English and Hebrew clauses) checked in Lean: a rule runs on findings, several accounts of disputed evidence can be run side by side, and a decision can depend on what holds in some, all or most accounts. A finite checker returns a compliant plan or a minimal set of rules that cannot all be followed, and outputs name the clauses behind each result.
- **To do:** The repository was renamed: elazarg/law, elazarg/hereby and formal-law/hereby are one repository. This entry describes its state on 15 Dec 2026; see hereby-elazarg for the current one.
- First seen 2026-12-15, last checked 2026-12-24.

<a id="us-fda-gmp-provengmp"></a>
### ProvenGMP: FDA good manufacturing practice requirements as must / must-not pairs in Lean

- **Who:** ProvenGMP Association
- **Jurisdiction / domain:** United States (federal regulations) – 21 CFR Parts 210, 211, 111, 117, 11, 700, 701, 740 and the cosmetics provisions of 21 U.S.C. (MoCRA)
- **Corpus:** 275 sections, 1,318 requirements, each with a permanent ID, version, content hash, plain-English statement and the regulation text it was written from. Size: 98 Lean files (1.3 MB). Official source: yes (CFR and U.S. Code text, dated).
- **Repository:** https://github.com/provengmp/rules – licence Apache-2.0, created 2026-12-16, last commit 2026-12-16, 1 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build. Status: no CI. Verdict: public draft v0.1.0, one commit.
- **Techniques:** deontic-types (requirements typed as must-not invariants paired with must obligations); source-fidelity (content hash and dated regulation text per requirement); llm-extraction (per-requirement status: drafted with AI help or person-reviewed)
- **Approach (C, L3):** Each requirement is a pair over a state machine: a 'must not' (an outcome never happens without its condition) and a 'must' (when the condition holds the action can happen), with a general proof that a do-nothing system meets every 'must not' and fails the 'must'. Rules are propositions, not strings. Each requirement carries a status: drafted with AI help, checked by software, or reviewed by a person against the text.
- Source: [ProvenGMP: how the checking works](https://provengmp.org/how-it-works)
- First seen 2026-12-16, last checked 2026-12-16.

<a id="eu-ai-act-platform-apolmig"></a>
### AI Act Art. 5 against the Platform Work Directive: emotion recognition of riders, in Lean

- **Who:** Miguel Guerrero (@apolmig)
- **Jurisdiction / domain:** European Union – AI Act (Regulation (EU) 2024/1689) Art. 5 and Art. 31(5); Platform Work Directive (EU) 2024/2831
- **Corpus:** 1,911 EU texts scanned for candidate contradictions (method not published); two rules modelled. Size: not published. Official source: not stated.
- **Repository:** none found
- **Replication:** Lean not published; Mathlib: unknown. Build: no code published. Status: no repository. Verdict: claims only; a video explainer, no code.
- **Approach (C, L3 (claimed, two rules)):** Shows that a keyword search for contradictions mostly finds a drafting pattern (a negated list read without its 'Neither'), and models one real interaction: the safety exception lifts the AI Act prohibition but not the Platform Work Directive's ban on processing emotional data. No code is public.
- **To do:** Look for the Lean code behind the thread.
- Post: [@apolmig, 2026-12-15](https://x.com/apolmig/status/2132832288048050412) – Thread with video: 1,911 EU texts searched for contradictions in AI law; 33 matches involve the AI Act, 30 of them explained by the word 'Neither' in a negated list (Art. 31(5)). Inspired by Lexifina; a GPT model helped write the proofs.
- Post: [@apolmig, 2026-12-15](https://x.com/apolmig/status/2132834424207393155) – Both rules written in Lean: with a genuine safety purpose the AI Act ban on emotion recognition falls away, the platform-work ban stays.
- First seen 2026-12-16, last checked 2026-12-16.

<a id="australia-conflicts-matteomekhail"></a>
### australia-lean (Mekhail): conditional conflicts between duties in Australian legislation, checked in Lean

- **Who:** Matteo Mekhail (GitHub matteomekhail, X @aritmiabattito)
- **Jurisdiction / domain:** Australia – Federal, state and territory legislation searched for opposing duties; worked cases include the Cheques Act 1986 s 89 and the Military Rehabilitation and Compensation Act 2004
- **Corpus:** Open Australian Legal Corpus (Isaacus, v7.1.0) for the national baseline; Victoria and ten territories from separate source files; reuses Lean sources of chaitanyarahalkar/australia-lean and tables of l0cka/lean-aus-law. Size: README: 40,755 legislative documents (baseline); 2,914 source files and 290,786 classified fragments (territories); 14,582 .lean files incl. imported upstream. Official source: partly (third-party corpus of official texts).
- **Repository:** https://github.com/matteomekhail/australia-lean – licence MIT (upstream parts CC0 1.0 and MIT, see NOTICE), created 2026-12-21, last commit 2026-12-22, 72 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.35.0 (per study); Mathlib: no. Build: sh baseline/verify.sh and sh territories/verify.sh (Python, Lean, gzip). Status: no GitHub Actions runs. Verdict: new, described by the author as experimental; not built here.
- **Techniques:** conflicts (proves when two duties leave no compliant response); open-texture (literal and priority readings modelled side by side); proved-vs-read (Python candidates for review kept apart from Lean-checked scenarios)
- **Approach (C, L3 (conditional, under stated readings)):** Python flags passages with opposing duties for review; Lean models each candidate under explicit readings and proves when no compliant response exists, plus alternative readings that avoid the conflict. The README reports 2 federal and 16 state or territory conditional conflicts and says the proofs do not show that a court would find a contradiction. Builds on the two earlier Australian Lean repositories.
- **To do:** Check for CI; see whether the 74 follow-up theorems hold up as the repository settles.
- Source: [Repository](https://github.com/matteomekhail/australia-lean)
- Post: [@aritmiabattito, 2026-12-21](https://x.com/aritmiabattito/status/2134904818691166646) – Announcement: using an AI model to check Australian legislation in Lean; open to contributors.
- First seen 2026-12-21, last checked 2026-12-21.

<a id="hereby-elazarg"></a>
### Hereby: a finite relational language and evaluator for legal rules, written in Lean 4

- **Who:** Elazar Gershuni (elazarg, GitHub)
- **Jurisdiction / domain:** none (framework); examples include a shared Hebrew-named definition of duty performance – General: notices, contracts, votes, losses and payout caps, statutes referring to other law
- **Corpus:** Small example books (.law files) and a legal standard library; no national corpus. Size: 399 .lean files (2.5 MB) for the language, evaluator and examples. Official source: n/a.
- **Repository:** https://github.com/formal-law/hereby – licence none stated (no LICENSE file), created 2026-12-15, last commit 2026-12-24, 366 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.37.1; Mathlib: no. Build: lake build law. Status: Judged by hand: stability.yml runs lake build law on push and pull_request; latest completed main run 22 Dec 2026 success. Verdict: CI green; no licence, so read only.
- **Techniques:** three-valued (missing entries declared false, open or error per declaration); open-texture (findings as parameters; reports which facts the answer turns on)
- **Approach (C, L3):** Rules are written as clauses over a finite set of people and objects; the evaluator returns, for a question, the condition under which it holds and which findings or provisions the answer turns on. A missing fact can be declared false, open or an error, and queries can ask what would change if a provision were repealed or a fact supplied. An optional experiment borrows the Game Description Language to compare what participants learn in two procedures.
- First seen 2026-12-22, last checked 2026-12-24.

<a id="israel-lawbook-hereby"></a>
### lawbook-israel: Israeli statutes as rule files in Hereby, a rule language evaluated in Lean 4

- **Who:** formal-law (GitHub organisation; Elazar Gershuni)
- **Jurisdiction / domain:** Israel – Statutes, Mandate-era orders and Ottoman laws still on the books, among them anti-discrimination, adoption, money laundering, clean air and defamation
- **Corpus:** One folder per law with the Hebrew text and a rules.law file in controlled Hebrew; the Git history follows the publications of the official gazette, one published change per commit. Size: 1,088 rule files (45.6 MB with no .lean files of its own); 787 commits. Official source: partly (Hebrew text kept beside each rule file; the source is not stated in this repository).
- **Repository:** https://github.com/formal-law/lawbook-israel – licence none stated (no LICENSE file), created 2026-12-19, last commit 2026-12-27, 787 commits, 0 stars
- **Replication:** Lean through formal-law/hereby (leanprover/lean4:v4.37.1); Mathlib: no. Build: none in this repository; the files are read by the law command of Hereby. Status: no GitHub Actions workflow; the tests and review notes are kept in a repository that is still private (24 Dec 2026). Verdict: rule files are public, their checks are not; no licence and no README, so read only.
- **Techniques:** three-valued (facts declared open, so missing facts leave the answer undecided); versions (one gazette publication per commit; past states readable from history); source-fidelity (Hebrew text kept beside each rule file, definitions cite sections)
- **Approach (C, L3):** Facts are declared as open, so a missing fact leaves a question undecided instead of counting as false; definitions cite the section they come from and combine into conditions under which a charge, duty or exemption holds. Because each commit is one gazette publication, the rules of a past date can be read from the history. The rule files are data for the Hereby evaluator, which is written in Lean; no theorem about Israeli law is published here.
- **To do:** No README or licence; check whether the companion repository with tests and review notes becomes public.
- Source: [How the language, the reader and the lawbooks fit together](https://github.com/formal-law/hereby/blob/main/docs/repositories.md)
- First seen 2026-12-24, last checked 2026-12-24.

<a id="usa-constitution-danome"></a>
### us-constitution-lean: hierarchy of norms, competing interpretations and Article V as a state change

- **Who:** danome (GitHub)
- **Jurisdiction / domain:** United States – US Constitution: supremacy, First Amendment scrutiny, presidential eligibility, Article V
- **Corpus:** Small hand-written definitions of selected clauses; the text of the Constitution is not included.. Size: 8 .lean files, about 6 modules. Official source: no text included.
- **Repository:** https://github.com/danome/us-constitution-lean – licence MIT, created 2026-12-27, last commit 2026-12-27, 1 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.37.1; Mathlib: no. Build: lake build. Status: Workflow 'Lean 4 CI' (lean_ci.yml) on push to main and pull_request scans for axiom and sorry, then runs lake build; run on main 27 Dec 2026 succeeded (run 52167053765). Verdict: CI green; one commit.
- **Techniques:** open-texture (Interpretation records hold rival readings of doctrinal terms); three-valued (verdicts permitted, prohibited or contested, with the open question recorded); procedure (Article V majorities by exact integer comparison); conflicts (lower-ranked law loses; equal rank is contested)
- **Approach (C, L3):** Contested doctrines are values and not axioms: an Interpretation record holds what counts as restricting speech, a compelling interest or narrow tailoring, so rival readings can stand side by side without contradiction. Verdicts are permitted, prohibited or contested. Amendments change the state only through the Article V majorities, and equal suffrage in the Senate is proved to survive. Burden and benefit are numbers chosen by the user, which says little about how courts weigh them.
- **To do:** Check whether real cases or the text of the Constitution are added.
- First seen 2026-12-29, last checked 2026-12-29.

## D. Logic metatheory (deontic logic)

<a id="deontic-kjos-hanssen"></a>
### Deontic logic: classification for contrary-to-duty obligations (Lean + Mathlib)

- **Who:** Bjørn Kjos-Hanssen (@kjoshanssen)
- **Jurisdiction / domain:** n/a (logic) – Deontic logic metatheory (Carmo–Jones 1997 conditions, explosion for contrary-to-duty obligations)
- **Corpus:** Mathematical results, with a blueprint. Size: 13 .lean files. Official source: n/a.
- **Repository:** https://github.com/bjoernkjoshanssen/deontic – licence none (no LICENSE file), created 2025-02-14, last commit 2026-06-07, 52 commits, 2 stars
- **Replication:** Lean leanprover/lean4:v4.27.0-rc1; Mathlib: yes (master at the pinned manifest). Build: lake build; blueprint. Status: CI 'Compile blueprint': success. Verdict: reproducible.
- **Techniques:** deontic-types (proves properties of a deontic logic embedded in Lean)
- **Approach (D, n/a (logic, not law)):** Proves properties of a deontic logic itself, not of any statute.
- Post: [@kjoshanssen, 2026-12-06](https://x.com/kjoshanssen/status/2129637242125894056) – Google DeepMind also formalised his classification result for deontic logic, which he had formalised in Lean himself.
- First seen 2026-12-09, last checked 2026-12-13.

<a id="hkm3-hohfeld"></a>
### H-KM3 Calculus: Hohfeldian legal relations as a type system

- **Who:** titusng0110 (GitHub)
- **Jurisdiction / domain:** General – Hohfeldian jural relations (rights, duties, powers, immunities) with a four-valued status (TDNU)
- **Corpus:** No legal corpus; a reasoning frontend and a standalone Lean model. Size: 13 Lean files. Official source: n/a.
- **Repository:** https://github.com/titusng0110/Hohfeld-McCarthy-Calculus – licence MIT, created 2026-11-28, last commit 2026-12-26, 24 commits, 0 stars
- **Replication:** Lean not stated; Mathlib: no. Build: see README. Status: GitHub Actions Lean Action CI: failure (last three runs). Verdict: CI failing; small.
- **Techniques:** deontic-types (Hohfeldian relations as constructive types); three-valued (four statuses: active, defeated, dormant, undefined)
- **Approach (D, n/a (logic)):** Evaluates one legal snapshot: rules establish Hohfeldian relations, and each relation query returns one of four statuses (active, defeated, dormant, undefined). Haskell frontend with a Lean 4 translation and proofs of the evaluator. A companion repo (law-from-game-theory) gives a representation theorem.
- Source: [law-from-game-theory: Lean 4 + Mathlib mechanisation of the H-KM3-flat representation theorem (same author, MIT, no CI)](https://github.com/titusng0110/law-from-game-theory)
- First seen 2026-12-10, last checked 2026-12-12.

<a id="normative-metatheory-elazarg"></a>
### Normative metatheory (elazarg): preference, permission and power in law, morality and conventions, with Lean proofs

- **Who:** elazarg (GitHub)
- **Jurisdiction / domain:** none (theory; worked examples are fictional club rules and court rulings) – Legal and moral theory: deriving permissions from standards, institutional power, rulings, evidence and the identity of claims
- **Corpus:** Results drawn from the deontic-logic literature (van Benthem, Grossi and Liu; Hansson; Jones and Sergot) and four chapters of theory with worked examples. Size: 45 Lean files (Mathlib). Official source: n/a.
- **Repository:** https://github.com/formal-law/normative-metatheory – licence none (no LICENSE file), created 2026-12-17, last commit 2026-12-23, 34 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.37.1; Mathlib: yes. Build: lake build (lean-action with Mathlib cache). Status: 'Check the proofs' (check.yml) on push to main and pull_request, leanprover/lean-action build; main run of 17 Dec success (judged by hand). Verdict: theory library, CI green, no licence file yet.
- **Techniques:** deontic-types (Preference, permission and power kept as distinct judgments)
- **Approach (D, n/a (theory of normative systems, not a statute)):** Proves representation results for normative systems: when rankings and permissions can be generated from a set of binding standards (positivity plus menu independence), and how power differs from permission, e.g. a forbidden ruling that still settles a case and creates a duty. Same author as the Law rule language (lawbook-elazarg).
- **To do:** No LICENSE file; re-check.
- First seen 2026-12-17, last checked 2026-12-24.

<a id="deontic-deodeflog-emberian"></a>
### deodeflog: defeasible deontic logic (Governatori et al.) in Lean 4 with a verified evaluator

- **Who:** emberian (GitHub)
- **Jurisdiction / domain:** none (logic) – Defeasible deontic logic: obligations, permissions, reparation chains, superiority between rules; example rulebook on tax withholding at settlement
- **Corpus:** No legal corpus; proof conditions transcribed from two papers, plus small example rulebooks (withholding tax on a cross-border payment, pragmatic oddity). Size: 18 Lean files (about 140 KB). Official source: n/a.
- **Repository:** https://github.com/emberian/deodeflog – licence AGPL-3.0, created 2026-12-20, last commit 2026-12-20, 1 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.37.0-rc2; Mathlib: no. Build: lake build (README: about half a minute, no dependencies). Status: no CI; repository archived. Verdict: self-contained; archived two-day experiment; not built here.
- **Techniques:** deontic-types (obligation, permission and institutional conclusions as separate tagged modes); defeasibility (rules defeated by stronger opposing rules via a superiority relation); conflicts (proves no theory makes something obligatory and forbidden); calc-properties (evaluator proved equal to the logic's provability for every theory)
- **Approach (D, L4 (metatheory of the logic) with L3 examples):** States the papers' proof conditions once as a table of which rules support, attack and answer, proves they unfold to the printed conditions, and shows provability equals membership in the least model of a Horn program; a bitmask evaluator decides concrete rulebooks by decide. Proves coherence and that nothing is both obligatory and forbidden, and gives a four-rule counterexample to one proposition of the 2013 paper as printed, which holds under a stricter variant.
- Source: [Governatori, Olivieri, Rotolo, Scannapieco, Computing Strong and Weak Permissions in Defeasible Logic (source of the proof conditions)](https://arxiv.org/abs/1212.0079)
- Source: [Governatori, Colombo Tosatto, Rotolo, Avoiding Pragmatic Oddity (second source)](https://arxiv.org/abs/2209.04553)
- First seen 2026-12-20, last checked 2026-12-20.

## E. Reference points (not Lean)

<a id="catala"></a>
### Catala: a programming language for law, with formal semantics

- **Who:** Inria / Denis Merigoux and team
- **Jurisdiction / domain:** France (tax code, used in production), others – Tax and benefit rules (literate programming next to statute text)
- **Corpus:** French tax code and others. Size: n/a. Official source: yes.
- **Repository:** https://github.com/CatalaLang/catala – licence Apache-2.0, created 2020-04-17, last commit 2026-12-23, 5950 commits, 2520 stars
- **Replication:** Lean n/a (OCaml); Mathlib: n/a. Build: opam/OCaml. Status: active; one DEB packaging job failed. Verdict: mature.
- **Approach (E, L3):** Default logic built into the language (exceptions override general rules), code interleaved with the statute text; the established 'rules as code' route that the Lean wave mostly ignores. lean-qc-law mixes in .catala_en files.
- Source: [Catala website](https://catala-lang.org)
- Post: [@ant_poels, 2026-12-09](https://x.com/ant_poels/status/2130706846503842073) – Reply to Maaz: the French tried another approach 6 years ago with Catala; FAQ mentions LLMs.
- Post: [@ejgallego, 2026-11-16](https://x.com/ejgallego/status/2122111958237262328) – Points to Catala's work on the French tax code.
- Post: [@guillaumeclaret, 2026-12-16](https://x.com/guillaumeclaret/status/2133020058746306714) – Reply: Catala has formalised French tax law for years, is built to sit next to the statute text and is used by law makers, unlike general languages such as Lean.
- First seen 2026-12-09, last checked 2026-12-16.

<a id="axeyum-bommarito"></a>
### Axeyum: an SMT solver stack for compiled statutes

- **Who:** Michael Bommarito (@mjbommar)
- **Jurisdiction / domain:** United States (CFAA 18 U.S.C. § 1030; Titles 1–5 pilot) – Executable statutory rules checked by SAT/SMT (QF_BV)
- **Corpus:** CFAA hand-coded; LLM-assisted pilot over US Code Titles 1–5 (~3% of the Code). Size: Title 3 benchmark: 319 cases over 58 sections. Official source: yes.
- **Repository:** https://github.com/mjbommar/axeyum – licence Apache-2.0, created 2026-06-10, last commit 2026-12-28, 15582 commits, 3 stars
- **Replication:** Lean n/a (Rust; includes a small Lean-core kernel); Mathlib: n/a. Build: browser WASM demos on axeyum.com. Status: Rust repository (not a Lean build); GitHub Actions CI/docs observed via API, 10 Dec 2026. Verdict: demos public; code status not checked.
- **Approach (E, L3):** Rules as solver constraints: sat/unsat/unknown, with replay of models. Reports negative results honestly: a $3,000 vs $300,000 unit bug that passed LLM review and formal checks; compiled rules matched the answer key less often (68.3%) than a direct LLM reading (93.1%) on the Title 3 pilot.
- **To do:** Repo found via the Legalese list: Rust stack with 185 Lean files (toolchain 4.34.0-rc1); see what the Lean part certifies.
- Source: [what it would mean to compile the law (7 Dec 2026)](https://michaelbommarito.com/blog/compiling-the-law/)
- Source: [Axeyum rules-as-code page](https://axeyum.com/rules-as-code)
- First seen 2026-12-09, last checked 2026-12-10.

<a id="vlrs-checkablelaw"></a>
### VLRS: Verified Legal Reference Standard (Checkable Law)

- **Who:** Steddle, Amsterdam (Checkable Law); core and Dutch annex drafted by Mischa Sigtermans (@mischamartijn)
- **Jurisdiction / domain:** Netherlands (Annex NL); trial runs for Canada, the EU, Italy, Wales and Switzerland – Citation of law to the publisher's bytes and dated resolution of cross-references (provenance and the reference graph)
- **Corpus:** Dutch Basiswettenbestand (BWB, KOOP), every version since 2002; trial runs on the reference-fault lists of five Lean projects. Size: NL run: 1,079 references; 32 publisher documents and 16 manifests cached (64 MB). Trial runs: 281 references (Canada), 879 (EU), 682 (Italy), 11 (Wales), 304 (Switzerland). Official source: yes (BWB repository, CC0 1.0).
- **Repository:** https://github.com/checkablelaw/vlrs – licence CC BY 4.0 (standard; Checkable CLI and vcrs-php under Apache-2.0), created 2026-12-11, last commit 2026-12-28, 70 commits, 2 stars
- **Replication:** Lean n/a (Python checker; Rust CLI); Mathlib: n/a. Build: checker/run (Python 3 + jsonschema) or check law (Checkable CLI, one binary). Status: no CI runs on GitHub; the README says the two independently written checkers print the same lines on the vectors and on the Dutch run. Verdict: draft for consultation (0.1.0-beta.1), published 11 Dec 2026; frozen test vectors from the Dutch register with the publisher's files.
- **Approach (E, L1):** Not Lean: a draft standard for stating a reference fault so that anyone can check it. Every answer names two dates (the day whose text is asked for and the day whose view of the register counts), cites the text by the SHA-256 of the publisher's document and a byte span, and resolves a reference as resolved, undetermined, dangling or resolved at another date (five cases, e.g. ended after or before the source took its text). It extends Lexifina's shared standards draft 0.1 (formalisation.json, fault rows), covers Bommarito's L0–L1 and never calls a result proved; word checks are done by AI models and named as reading. The NL run re-dates the 1,079 dangling references of lean-dutch-law (merged into that repository on 12 Dec 2026); trial runs under no annex, not reviewed, recheck the reference faults of lean-canadian-law, eu-law-lean (Strach), dvns-law, welsh-law-lean and lean-ch-law.
- Source: [VLRS website](https://checkablelaw.org)
- Source: [VLRS run NL: the 1,079 rechecked](https://checkablelaw.org/runs/nl)
- Source: [Lexifina, shared standards for formal-law projects, draft 0.1 (9 Dec 2026), which VLRS extends](https://github.com/lexifina/awesome-formal-law/blob/main/STANDARDS.md)
- Source: [Checkable CLI, a second checker in Rust (Apache-2.0)](https://github.com/checkablelaw/checkable-cli)
- Source: [VLRS runs: the NL run and the trial runs on five Lean projects](https://checkablelaw.org/runs)
- Source: [Proposed for the map by a person connected to VLRS (issue #9)](https://github.com/lszoszk/lean-law-map/issues/9)
- First seen 2026-12-12, last checked 2026-12-13.

<a id="stone-lang-remorses"></a>
### Stone: a language for laws and contracts checked with Z3 (not Lean)

- **Who:** Tommy D. Rossi (@__morse, GitHub remorses)
- **Jurisdiction / domain:** Several (examples) – Statutes and contracts as executable rules; conflict, gap and cycle checks
- **Corpus:** Example laws and contracts with an error list (docs/errors.md). Size: Rust code base. Official source: examples checked against original texts.
- **Repository:** https://github.com/remorses/stone-lang – licence MIT, created 2026-12-13, last commit 2026-12-19, 194 commits, 14 stars
- **Replication:** Lean none (Rust, Z3); Mathlib: no. Build: cargo. Status: not Lean. Verdict: non-Lean comparator.
- **Approach (E, L3):** A purpose-built rule language that runs laws like a judge and asks Z3 for conflicts, gaps and cycles. Logged because its author cross-checked its error list against lean-us-law's findings; the author earlier argued that plain code would do the job of Lean here.
- Post: [@__morse, 2026-12-15](https://x.com/__morse/status/2132971432598511865) – Checked the example errors against the original texts: 18 dropped, 57 kept, 9 of them US references already reported by lean-us-law.
- First seen 2026-12-16, last checked 2026-12-16.

## V. Vision and critique

<a id="commentary-bommarito-levels"></a>
### Bommarito: five levels of 'compiling the law' (L0–L4)

- **Who:** Michael Bommarito
- **Jurisdiction / domain:** n/a – Method
- **Replication:** Lean None; Mathlib: None. Build: None. Status: None. Verdict: None.
- **Approach (V, n/a):** L0 official text and provenance; L1 outline and cross-reference graph (Lexifina's proved core); L2 typed quantities, dates, definitions; L3 executable rules and solver checks (Catala, French tax compiler); L4 facts, judgment and legal weight (no compiler). Four targets to align on: official versioned sources; open lawyer-reviewed rule libraries with boundary tests; honest 'unknown'; rules for contestability and the weight of machine output. Drafts with Riehl, Katz, Hartung: 'Formalizing Law', 'Is Law a Verifiable Domain for AI?', 'Verifiable Law'.
- Source: [what it would mean to compile the law](https://michaelbommarito.com/blog/compiling-the-law/)
- Post: [@mjbommar, 2026-12-08](https://x.com/mjbommar/status/2130314561999749456) – Blog link.
- Post: [@mjbommar, 2026-12-10](https://x.com/mjbommar/status/2131008761196085612) – Ten-minute narrated intro video (part 1 of 3) on how a computer can check a legal rule.
- First seen 2026-12-09, last checked 2026-12-10.

<a id="commentary-maaz"></a>
### Maaz: the Lean law 'formalizations' are slop and hype

- **Who:** @mmaaz_98
- **Jurisdiction / domain:** n/a – Critique
- **Replication:** Lean None; Mathlib: None. Build: None. Status: None. Verdict: None.
- **Approach (V, n/a):** Mainstream technical critique of route A; consistent with what the code shows (CaLaw/Basic.lean, Lexifina's Norm strings).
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
- Source: [A Lean for Law (9 Dec 2026)](https://rahulmatthan.com/ex-machina/2026/506.-a-lean-for-law/)
- Post: [@matthan, 2026-12-09](https://x.com/matthan/status/2130620033667895336) – 'We can build this out in the open, like Mathlib did for maths.'
- First seen 2026-12-09, last checked 2026-12-09.

<a id="commentary-other"></a>
### Other signals: deontic logics, institutional grammar, Lean meetups, clinical guidelines

- **Who:** various
- **Jurisdiction / domain:** n/a – Method and context
- **Replication:** Lean None; Mathlib: None. Build: None. Status: None. Verdict: None.
- **Approach (V, n/a):** Pointers to alternatives the Lean wave mostly ignores: deontic/paraconsistent logics, institutional grammar, L4, Catala.
- Post: [@CityBureaucrat, 2026-12-04](https://x.com/CityBureaucrat/status/2128640389104156804) – Lean has no built-in conditional deontic or paraconsistent logic, which a statute corpus would need.
- Post: [@Vicnent, 2026-12-09](https://x.com/Vicnent/status/2130678059942531123) – Points to Catala/Inria and Institutional Grammar (Crawford & Ostrom; IG 2.0).
- Post: [@dcbuilder, 2026-12-08](https://x.com/dcbuilder/status/2130198936090779747) – An SF Lean 4 meetup had legal codes as one of the main talks.
- Post: [@chrischarts8, 2026-12-09](https://x.com/chrischarts8/status/2130730295674724642) – Formalised thousands of clinical practice guidelines; Lean is only a narrow part of the solution.
- Post: [@BenSovocool, 2026-12-08](https://x.com/BenSovocool/status/2130340608560746990) – Did similar work; 'formalizing' is marginal as a term, but useful to find errors from interacting provisions.
- Post: [@mengwong, 2026-12-09](https://x.com/mengwong/status/2130574189178568770) – Meng Weng Wong (L4 legal DSL) parodies the wave: Canadian law translated into Shakespeare and 'verified in Lean'.
- Post: [@MarkusBaue15570, 2026-12-10](https://x.com/MarkusBaue15570/status/2130932517691949191) – Critique: the same word (Bund) means different things in different articles of the Basic Law, so Lean can prove legal nonsense.
- Post: [@steidacz, 2026-12-09](https://x.com/steidacz/status/2130766771460431918) – Czech-language critique: the US project formalised structure from XML, not meaning.
- Post: [@27upon2, 2026-12-09](https://x.com/27upon2/status/2130757085491273789) – "Formalized a country's law in Lean" day; suspects most of it is slop.
- Post: [@gabimoncha, 2026-12-10](https://x.com/gabimoncha/status/2131072252032467001) – 'The formalization of European law cannot be stopped': list of nine European efforts (EU, Netherlands, Austria, Poland, Romania, Hungary, Germany, Italy, Belgium) with their authors.
- Post: [@tudorandre1, 2026-12-10](https://x.com/tudorandre1/status/2131028174439956982) – Says he is formalising Romanian law in Lean and looks for sponsorship (money, tokens or compute); no code yet. Lexifina's lean-romania-law exists separately.
- Post: [@DominikTornow, 2026-12-10](https://x.com/DominikTornow/status/2131116743825256466) – Argues law is formalised only with a Lean function from encoded legal facts to encoded legal consequences.
- Post: [@rubinovitz, 2026-12-10](https://x.com/rubinovitz/status/2131128646316535943) – Says he formalised US civil rights law in Lean; every part that resisted relies on judge or jury input; no repo linked.
- Post: [@hillelogram, 2026-12-10](https://x.com/hillelogram/status/2131044921360482333) – Formal-methods critique: Lean-law projects show no grasp of what formalisation means or what they achieved.
- Post: [@mihaimaruseac, 2026-12-10](https://x.com/mihaimaruseac/status/2131014859487588611) – "Stringly typed": law as strings in Lean is not strong typing.
- Post: [@vg_head, 2026-12-10](https://x.com/vg_head/status/2131081066798604430) – Asks builders to compare what Lean adds over Akoma Ntoso structuring and Catala.
- Post: [@kucchi09, 2026-12-10](https://x.com/kucchi09/status/2130987866985730470) – Lean can prove anything; the question is whether the intended thing was proved.
- Post: [@pranesh, 2026-12-10](https://x.com/pranesh/status/2131140422340850007) – Offers to study Lean, Catala, LegalRuleML, legal DSLs, Akoma Ntoso and the limits of formalising law if funded.
- Post: [@manueldcapel, 2026-12-10](https://x.com/manueldcapel/status/2130983377087984086) – Ran the DVNS method over all Swiss law, federal and 26 cantons (846,244 articles); repo not found.
- Post: [@TeterPhiel177, 2026-12-10](https://x.com/TeterPhiel177/status/2130968543386538363) – Formalised city ordinances in a day and plans LawLib, a Lean library for law; no repo linked.
- Post: [@freilegal, 2026-12-10](https://x.com/freilegal/status/2130960135829049413) – Working on German law in Lean with several models; GitHub to follow.
- Post: [@ClintEhrlich, 2026-12-11](https://x.com/ClintEhrlich/status/2131207029532639680) – Argues legal ambiguity supports formalisation (counterexample, refine, repeat), citing California insurer bad-faith law.
- Post: [@BenSovocool, 2026-12-10](https://x.com/BenSovocool/status/2131128854786007441) – Critique: law cannot be fully formalised, law-as-code has repeatedly failed, but Lean is useful for finding errors from interacting rules.
- Post: [@shaurizard, 2026-12-10](https://x.com/shaurizard/status/2130992714216882301) – Many 'I formalized X in Lean' posts are really the model's work; formalisation works more easily for civil than common law.
- Post: [@latakian_, 2026-12-11](https://x.com/latakian_/status/2131182456044744779) – Says legal indeterminacy is a feature, and engineers' craving for generality misleads them.
- Post: [@Tsubaki_Yutaka, 2026-12-11](https://x.com/Tsubaki_Yutaka/status/2131222485714784527) – Japanese patent attorney's blog: of the 60,000 US faults, Lean proved about 26,000 structural ones; tests it on patent law arts. 30, 49, 123.
- Post: [@ertwro, 2026-12-11](https://x.com/ertwro/status/2131395305887191063) – Critique: copies show little grasp of what Lean is for or how law works; asks why nobody compares Catala or a SAT solver.
- Post: [@Kwine100, 2026-12-11](https://x.com/Kwine100/status/2131493297306939544) – Critique: judges disagree on what a statute means; formalising does not settle it and applying it is harder.
- Post: [@Alainch123, 2026-12-11](https://x.com/Alainch123/status/2131460254831661479) – Critique of the Mexican project: mostly definitions over Nat and arithmetic theorems; who checks semantic fidelity of autoformalised statements?
- Post: [@Tsubaki_Yutaka, 2026-12-11](https://x.com/Tsubaki_Yutaka/status/2131298004753957160) – Japanese patent attorney writes infringement and enforceability requirements as logic and checks them in Lean (blog post on tsubakipat.jp).
- Post: [@mengwong, 2026-12-12](https://x.com/mengwong/status/2131558846930018352) – Announces a third-party test: re-encoding the allegedly substantive findings in L4 and running its bug-hunting tools, to separate method from Lean plus LLMs; report promised.
- Post: [@ekwilibrator, 2026-12-12](https://x.com/ekwilibrator/status/2131859212007612607) – Sceptical question: consistency checks are easy once rules are mathematical statements, but the difficulty of law is the nuanced, ambiguous translation from natural language.
- Post: [@mengwong, 2026-12-12](https://x.com/mengwong/status/2131822354464637401) – On the week's many non-monotonic tax functions found in Lean: cliffs are an expected, routine part of tax law, so those findings are not news; others are.
- Post: [@StevenObiajulu, 2026-12-13](https://x.com/StevenObiajulu/status/2131938450404426054) – Statutes are orderly and so attract engineers, but most US law is judge-made common law, and statutes are interpreted case by case; Lean does not help there.
- Post: [@Tsubaki_Yutaka, 2026-12-15](https://x.com/Tsubaki_Yutaka/status/2132672034404725209) – Japanese patent attorney: when a design change avoids infringement, written as logic and checked in Lean (blog post).
- Post: [@pranesh, 2026-12-16](https://x.com/pranesh/status/2133156394866212869) – Critique: the wave of projects shows hype; few asked whether representing laws in Lean with coding agents makes sense.
- Post: [@mengwong, 2026-12-17](https://x.com/mengwong/status/2133367143723065354) – L4 author proposes embedding L4 in Lean as an upgrade path for law-in-Lean projects, keeping Lean as the brand while adding formal semantics.
- Post: [@mengwong, 2026-12-17](https://x.com/mengwong/status/2133371743385583974) – Notes that the Canadian project, criticised for lacking formal semantics, is now working on semantics; shares a history of legal formalisation.
- Post: [@nikogrupen, 2026-12-14](https://x.com/nikogrupen/status/2132318090809709028) – Short video post: a legal agent benchmark said to be compiled in Lean, shown as a visualisation; no code or method linked. Replies are mostly mocking.
- Post: [@hackerdocc, 2026-12-10](https://x.com/hackerdocc/status/2131062845450404081) – Lean used as a marketing word for magically correct; most law projects are string reference trackers doable in Python.
- Post: [@tlehman, 2026-12-10](https://x.com/tlehman/status/2131077509613777254) – Lean proofs are only as good as their semantics; legal semantics are checked by judges, not machines.
- Post: [@digitaldutta, 2026-12-10](https://x.com/digitaldutta/status/2130910046158778557) – Replacing law with code makes law too rigid; dangerous to suggest formal implementation in Lean.
- Post: [@provisionalidea, 2026-12-09](https://x.com/provisionalidea/status/2130775402486628512) – The wave reinvents the 1980s push to formalise law in logic engines.
- Post: [@lex_node, 2026-12-12](https://x.com/lex_node/status/2131543308061004136) – Recommends Diver's Digisprudence as a counterpoint while disagreeing with its anti-computational stance.
- Post: [@lablegal101, 2026-12-14](https://x.com/lablegal101/status/2132539157515780591) – Lean adds nothing beyond spotting antinomies; lists what would add value (sources, conflict rules, competence).
- Post: [@ashwinraghav, 2026-12-11](https://x.com/ashwinraghav/status/2131348343242760602) – "Proven in Lean" only says the checker passed, not that the code matches what the claim means.
- Post: [@xamgore, 2026-12-08](https://x.com/xamgore/status/2130134658142851573) – Tried one paragraph of the Russian tax code in Catala, then considered Lean; explains why neither fits literally.
- Post: [@GigaGivans, 2026-12-17](https://x.com/GigaGivans/status/2133613887862022344) – Jamaica: digitised the statute book up to 2019 as verifiable text but dropped the Lean step, doubting what it adds.
- Post: [@K_Ichida, 2026-12-17](https://x.com/K_Ichida/status/2133532673905991851) – Essay with experiments on 78 newspaper editorials: AI teams agreed on the conclusion in 73 cases but on unstated premises in 41%; 60 formulas for five editorials all passed Lean with different premises.
- Post: [@mengwong, 2026-12-17](https://x.com/mengwong/status/2133711118162100579) – Satirical thread: methods of the law-in-Lean movement later reused to find tax loopholes.
- Post: [@JonMelke, 2026-12-18](https://x.com/JonMelke/status/2133920518159925743) – Reports experiments with Lean in legal drafting: sceptical about formalising all law, sees value in flagging inconsistencies (e.g. circular definitions) while drafting; no repo.
- Post: [@mengwong, 2026-12-18](https://x.com/mengwong/status/2134071345730539746) – Thread (L4 author): a legal DSL makes sense but Lean is too heavy; argues for a controlled natural language with formal semantics that lawyers can read.
- Post: [@mengwong, 2026-12-18](https://x.com/mengwong/status/2134078155296276831) – Plans to make L4 embeddable in Lean as an upgrade path; says law needs a shared library as Mathlib is for mathematics.
- Post: [@geeknik, 2026-12-19](https://x.com/geeknik/status/2134088855414358289) – Critique: formalising tax law in Lean misses that law is discretionary power, not buggy software; links a Schneier post on AI and legal loopholes.
- Post: [@0xrsydn, 2026-12-19](https://x.com/0xrsydn/status/2134226343546225122) – Critique: points to Catala as the existing language for law and argues that context-dependent law can be proved only for a few rules; replies add prior-art XML standards (Akoma Ntoso, LegalDocML).
- Post: [@Fricoben, 2026-12-19](https://x.com/Fricoben/status/2134303550792491089) – Commentary: calls the "prenup in Lean" trend mostly hype, doubts Lean is needed for deterministic checks of law and tax, and reports that a tax experiment worked better than law.
- Post: [@postriemann, 2026-12-19](https://x.com/postriemann/status/2134242741714637279) – In the JonMelke drafting thread: argues a reusable Lean back end could be cheaper and faster than an LLM, with the LLM only turning contracts into theorems.
- Post: [@mengwong, 2026-12-19](https://x.com/mengwong/status/2134305165108969651) – In the same thread: suggests TLA+ as an alternative to Lean for contracts and offers a parallel encoding.
- Post: [@JonMelke, 2026-12-19](https://x.com/JonMelke/status/2134423897898394030) – Reply: open standards such as due care will not be formalised, but deadlines, amounts, cross-references and definitions in contracts can be checked.
- Post: [@JonMelke, 2026-12-19](https://x.com/JonMelke/status/2134421777048576251) – Reply: does not expect Lean to become large in law; sees value as a tool for drafting internally coherent agreements.
- Post: [@serrynaimo, 2026-12-21](https://x.com/serrynaimo/status/2134803754486743517) – Legalese (Singapore) shares its rules-as-code Commons in L4 (not Lean); in the launch thread the author says L4 can, like Lean, prove an assertion for every input, and adds that each encoding is one interpretation of the text.
- Post: [@ukituki, 2026-12-21](https://x.com/ukituki/status/2134824379645063398) – Reply in the Legalese Commons thread pointing to a directory of 46 public Lean 4 legal formalisations (constitutions, statutes, citations).
- Post: [@ashwinraghav, 2026-12-21](https://x.com/ashwinraghav/status/2135074508457587148) – Video interview with a formal-verification researcher on what formalised tax rules allow (checking a return, looking for a better one); follows an earlier video on what 'proven in Lean' means.
- Post: [@serrynaimo, 2026-12-22](https://x.com/serrynaimo/status/2135266370636112036) – Legalese suggests L4 instead of Lean to the Ontario RTA author, arguing L4 keeps natural-language parts Lean cannot express.
- Post: [@hedeedit, 2026-12-21](https://x.com/hedeedit/status/2135031594130051461) – Short critique: people formalising laws in Lean miss the ambiguous nature of law.
- Post: [@mengwong, 2026-12-29](https://x.com/mengwong/status/2137786742489100757) – L4 author reports that many of the claimed errors did not survive the first phase of re-encoding in L4; those that did are being sent to the authorities privately. No figures or list given.
- First seen 2026-12-09, last checked 2026-12-22.

<a id="china-criminal-formalization"></a>
### china-criminal-law-formalization: archive of a PRC Criminal Law modelling project

- **Who:** liyiliuxingyu (GitHub)
- **Jurisdiction / domain:** China (PRC) – Criminal Law of the PRC: article-by-article models in Markdown, coverage table of 505 article nodes; selected links to criminal procedure and judicial interpretations
- **Corpus:** Recoverable chapter files, drafts and data; original source archives not available. Size: 1 .lean file (uncompiled); 25 Markdown files. Official source: unknown.
- **Repository:** https://github.com/liyiliuxingyu/china-criminal-law-formalization – licence None, created 2026-11-24, last commit 2026-11-25, 1 commits, 0 stars
- **Replication:** Lean n/a; Mathlib: no. Build: none documented; README says the Lean prototype has not been compiled. Status: no CI. Verdict: tiny Lean content (1 file); single commit.
- **Approach (V, none proved (Lean file is a candidate and not compiled)):** Mostly a document archive and coverage data. The single Lean file defines effect windows and assessment states with a few decide-based checks, and is marked as uncompiled and needing legal review. Closest label is a plan or vision rather than a working formalisation.
- **To do:** README and files in Chinese; no licence stated; nothing compiled.
- First seen 2026-12-09, last checked 2026-12-09.

<a id="commentary-slean-parody"></a>
### sLean Law: a parody of the wave ("the law of 194 jurisdictions in one weekend")

- **Who:** Sriraam (@27upon2); repository 13point5
- **Jurisdiction / domain:** n/a – Critique of method: what string-matching certificates prove
- **Corpus:** none (parody). Size: one Lean file. Official source: n/a.
- **Repository:** https://github.com/13point5/slean-law – licence None, created 2026-12-10, last commit 2026-12-10, 2 commits, 20 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lean SLeanLaw.lean (per README). Status: no CI. Verdict: a single Lean file; the README says it compiles with no sorry and no custom axioms, 'which tells you nothing about the law'.
- **Approach (V, n/a (parody)):** Labels itself a parody (sLean = slop + Lean). It turns the common claims of the wave into a results table: theorems that only say a citation exists, 'contradictions' between rules that one action satisfies at once, evidence checked only for being non-empty, string comparison that takes 46.8 s in Lean and under a millisecond in Python, and 2,722 of 2,854 'proved errors' being the authors' own. A compact list of what route A certificates do not show.
- **To do:** Same author's earlier post (9 Dec) is under commentary-other. Figures in the parody are invented, not an audit; do not count it in the Faults tab.
- Post: [@27upon2, 2026-12-10](https://x.com/27upon2/status/2131084359457472817) – Parody launch post: 194 countries, 35,812 theorems, 2,854 errors 'proved', 4.1M pages processed, 0 understood, 0 lawyers consulted; 'Dependent String Matching Theory'.
- First seen 2026-12-10, last checked 2026-12-10.

<a id="commentary-jessems-check-types"></a>
### What do "law in Lean" projects actually catch? A typology of 25 check types

- **Who:** jessems (@jessems)
- **Jurisdiction / domain:** n/a – Cross-project review of what the Lean checks prove
- **Corpus:** findings quoted from about 25 mapped repositories at pinned commits. Size: 25 findings. Official source: n/a.
- **Replication:** Lean n/a; Mathlib: n/a. Build: n/a. Status: n/a (commentary). Verdict: n/a.
- **Approach (V, n/a (commentary)):** Groups the checks into four families (references, numbering and text, rules, reasoning), shows one finding and its proving theorem per type, and stresses that Lean never checks the step from the official page to the generated data.
- Source: [Blog post, 13 Dec 2026](https://jessems.com/posts/2026-12-13-what-do-law-in-lean-projects-test/)
- Post: [@jessems, 2026-12-14](https://x.com/jessems/status/2132346359709565188) – Sorts the checks of mapped projects into 25 types with one Lean-proved finding each.
- First seen 2026-12-14, last checked 2026-12-14.

<a id="rules-about-rules-alkindus"></a>
### The Rules About Rules (Alkindus Labs): audit of the errors reported by three Lean law projects

- **Who:** Alkindus Labs (GitHub alkindus-labs)
- **Jurisdiction / domain:** United States, Canada, Italy (audited projects) – Interpretive rules of the law itself: deeming clauses, effective dates, notwithstanding clauses, specific over general
- **Corpus:** Faults reported by lexifina/lean-us-law, richardsondx/lean-canadian-law and dg996/dvns-law, re-read against the provisions that govern how other provisions are read. Size: README: all 24,471 citations Lexifina's kernel reported broken checked one by one; all 1,516 Lexifina logic faults read twice by two readers. Official source: n/a (audit dataset).
- **Repository:** https://github.com/alkindus-labs/rules-about-rules – licence MIT, created 2026-12-17, last commit 2026-12-21, 3 commits, 0 stars
- **Replication:** Lean n/a; Mathlib: no. Build: Python scripts recompute each headline number from the tables. Status: no Lean; Python dataset. Verdict: critique with open data.
- **Approach (V, n/a):** Asks whether a reported fault survives once the law is read by its own rules about rules. Headlines as stated: at least 9,947 of the 24,471 Lexifina citations proved broken are not broken (still in force through redirect clauses, right when written, or misreported); 31 provisions redirect 2,991 of them. Of 1,516 logic faults both readers call 1,136 real and 133 not a problem, with 247 disputed. None of Lexifina's 1,143 logic-fault proofs uses its own types for limits, dates or precedence.
- Source: [Dataset with both audits' full output (Hugging Face)](https://huggingface.co/datasets/HacCH/rules-about-rules)
- First seen 2026-12-22, last checked 2026-12-22.

## A+B+C. Combined approaches

<a id="brazil-criminal"></a>
### Lean Brazilian Criminal Code (+ white-collar laws)

- **Who:** Renoir Vieira (@renoirvieira)
- **Jurisdiction / domain:** Brazil (federal) – Criminal Code (DL 2.848/1940) and white-collar, financial and money-laundering crime
- **Corpus:** Criminal Code and eleven other federal laws or excerpts, including procedural provisions. Size: 651 articles, 2,531 units and 416 penalties. Official source: Planalto.
- **Repository:** https://github.com/renoirvieir4/lean-brazilian-criminal-code – licence MIT, created 2026-12-09, last commit 2026-12-13, 4 commits, 17 stars
- **Replication:** Lean leanprover/lean4:v4.23.0; Mathlib: no. Build: lake build and lake test. Status: Workflow 'Lean CI' (lean.yml) runs on push and pull_request, lean-action lake build + lake test + lake env lean examples; latest run 2026-12-13 success. Verdict: Pinned Lean 4.23.0, build instructions in REPRODUCE.md.
- **Corpus and faults (as reported):** 651 articles; 296 references checked; 19 faults proved in Lean; n/a confirmed genuine; 59 found by reading. Basis: README and results/faults.csv. 96 faults in total (77 in the law, 19 compilation only); 18 more are mechanical, not Lean-proved. 296 citations inside corpus.
- **Techniques:** ref-resolve (every cross-reference resolved; kernel proves those pointing nowhere); in-force (citations of revoked or vetoed provisions proved); numbering (numbering checked in Lean; numbering faults listed); source-fidelity (page SHA-256 recorded; kernel proves rules quote words exactly); calc-properties (Substitution.credit_floor_iff and credit_monotone prove the floor and monotonicity for time served); procedure (Agreement.propose_iff characterises the art. 28-A proposal stage); deontic-types (Agreement.propose returns a permission only when the applicable checks pass); open-texture (The reader judges the necessity and sufficiency of an agreement); three-valued (Missing facts and reserved judgments have distinct outcomes in the agreement screen); defeasibility (Agreement.history_iff models the exception for insignificant prior offences); conflicts (duplicate procurement crimes with different penalties proved in Lean); proved-vs-read (REPORT.md separates Lean proofs, mechanical checks and readings); llm-extraction (Haiku and Opus encode rules; kernel checks quotes and units)
- **Approach (A+B+C, L3 (selected rules), L1–L2 (corpus)):** Reads penalties from the text and proves conditions for non-prosecution agreements, sentence substitution and limitation periods. The legality model handles prior law, retroactivity and decriminalisation. These models use the Brazilian Federal Constitution’s shared logic to check selected guarantees in arts. 5 and 228. The reader supplies evaluative facts such as whether a later provision favours the defendant. Same author on this map: Lean Brazilian Civil Code; Brazil Constitution.
- Source: [Executable examples and proof scope](https://github.com/renoirvieir4/lean-brazilian-criminal-code/blob/85b0afb6f126ca15de6232cb313bffa805129300/CASES.md)
- Source: [Proofs against the Federal Constitution](https://github.com/renoirvieir4/lean-brazilian-criminal-code/blob/85b0afb6f126ca15de6232cb313bffa805129300/BrPenal/Compatibility.lean)
- Source: [Pinned constitutional dependency](https://github.com/renoirvieir4/lean-brazilian-criminal-code/blob/85b0afb6f126ca15de6232cb313bffa805129300/lakefile.toml)
- Source: [Joint package lean-brazilian-law (13 Dec 2026): Constitution, Civil Code and criminal laws in one Lean build with joint checks and an agent skill; 163 instruments, 3,783 articles, 2,832 executable catalog entries (README)](https://github.com/renoirvieir4/lean-brazilian-law)
- Post: [@renoirvieira, 2026-12-09](https://x.com/renoirvieira/status/2130590776182686152) – Launch; repo link.
- First seen 2026-12-09, last checked 2026-12-13.

<a id="brazil-civil"></a>
### Lean Brazilian Civil Code

- **Who:** Renoir Vieira (@renoirvieira)
- **Jurisdiction / domain:** Brazil (federal) – Civil Code (Lei 10.406/2002)
- **Corpus:** Civil Code as compiled by the Presidency, with findings compared against enacted texts. Size: 2,092 articles and 3,866 units. Official source: Planalto.
- **Repository:** https://github.com/renoirvieir4/lean-brazilian-civil-code – licence MIT, created 2026-12-09, last commit 2026-12-13, 7 commits, 103 stars
- **Replication:** Lean leanprover/lean4:v4.23.0; Mathlib: no. Build: lake build and lake test. Status: Workflow 'Lean CI' (lean.yml) runs on push and pull_request, lean-action lake build + lake test + lake env lean examples; latest run 2026-12-13 success. Verdict: Pinned Lean 4.23.0, build instructions in REPRODUCE.md.
- **Corpus and faults (as reported):** 2,092 articles; 330 references checked; 9 faults proved in Lean; n/a confirmed genuine; 32 found by reading. Basis: README of 2026-12-13 (REPORT.md). 45 faults (44 the law's, 1 the compilation's only): 9 proved, 4 mechanical (program check, not read, not Lean-proved as faults), 32 by two-reader review; 330 citations read.
- **Techniques:** ref-resolve (Kernel proves which cross-references in articles point nowhere); in-force (Each article carries in-force, revoked or vetoed status); numbering (check_gaps and check_dups verify the numbering of the Code); source-fidelity (Possession.quotes verifies the cited words and their status against the pinned text); calc-properties (Penalty.ceiling_iff bounds contractual penalties for every principal and stipulated amount); procedure (Prescription.exhausted_iff relates elapsed years to the statutory limitation period); deontic-types (Rules typed as duties, prohibitions, permissions, definitions, invalidities); open-texture (The reader assesses manifest excess in the art. 413 reduction rule); three-valued (Notice.notice sends gaps and overlaps to review, as characterised by gap_iff and overlap_iff); defeasibility (Possession.public_bar blocks all four routes for public property); conflicts (Conflicting definitions and rules proved over a model); proved-vs-read (REPORT.md distinguishes proved findings from readings checked against the text); llm-extraction (Two readers extract rules; faults checked against enacted text)
- **Approach (A+B+C, L3 (selected rules), L1–L2 (corpus)):** Checks statutory references and computes limitation periods, contractual penalties, notice and acquisition by possession. The urban and rural possession tests are proved equivalent to the modelled conditions of constitutional arts. 183 and 191. It imports the Brazilian Federal Constitution’s logic and priority rules. Missing evidence, reserved judgments and defeated rules have separate outcomes. Same author on this map: Lean Brazilian Criminal Code; Brazil Constitution.
- **Copied by:** paraguay-civil-code
- Source: [Executable examples and proof scope](https://github.com/renoirvieir4/lean-brazilian-civil-code/blob/e6421e32e1db0cc4ecd44eb7c2e8c9341d66b617/CASES.md)
- Source: [Proofs against the Federal Constitution](https://github.com/renoirvieir4/lean-brazilian-civil-code/blob/e6421e32e1db0cc4ecd44eb7c2e8c9341d66b617/BrLaw/Compatibility.lean)
- Source: [Pinned constitutional dependency](https://github.com/renoirvieir4/lean-brazilian-civil-code/blob/e6421e32e1db0cc4ecd44eb7c2e8c9341d66b617/lakefile.toml)
- Source: [Joint package lean-brazilian-law (13 Dec 2026): Constitution, Civil Code and criminal laws in one Lean build with joint checks and an agent skill; 163 instruments, 3,783 articles, 2,832 executable catalog entries (README)](https://github.com/renoirvieir4/lean-brazilian-law)
- First seen 2026-12-09, last checked 2026-12-13.

<a id="switzerland-swiss-law-audit-mancap"></a>
### Swiss Law Audit: 572 reference, multilingual and date findings across Fedlex and 26 cantons, plus four L3 statutory engines and constitutional reasoning

- **Who:** mancap314 (GitHub)
- **Jurisdiction / domain:** Switzerland (federal law and all 26 cantons) – Cross-references to repealed or missing acts and articles, DE/FR/IT divergences, modal flips, orphaned ordinances, impossible dates; plus executable 2026 engines for Federal Direct Tax (DBG), Supplementary Benefits (ELG), Inheritance (ZGB), Criminal Sentencing (StGB), and constitutional/deontic reasoning (BV Art. 36 & 49, PublG Art. 14)
- **Corpus:** Fedlex SPARQL catalogue and Akoma Ntoso XML; cantonal portals; extraction in Python, findings re-stated in Lean. Size: 10 Lean files (0.15 MB); 846,244 articles; 17,342 federal acts catalogued. Official source: yes (Fedlex and cantonal portals).
- **Repository:** https://github.com/mancap314/swiss-law-audit – licence MIT, created 2026-12-10, last commit 2026-12-15, 48 commits, 14 stars
- **Replication:** Lean leanprover/lean4:stable (floating stable in root lean-toolchain; README cites Lean 4.36.0); Mathlib: no. Build: lake build across 7 default targets (SwissLawAudit, Proofs, DbgFormal, ElgFormal, ZgbInheritance, StgbSentencing, SwissLegalReasoning; ~22s in CI). Status: Workflow 'Verify Lean 4 Proofs' (lean-verify.yml), push to main and pull_request, runs leanprover/lean-action@v1 (lake build) plus zero-sorry/axiom and theorem-count parity checks; latest completed run on main 15 Dec 2026 00:43 UTC (run 49431698997, commit 9efa41f): success (checked 15 Dec 2026). Verdict: CI passes.
- **Corpus and faults (as reported):** 846,244 articles; n/a references checked; 572 faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-15 (commit 9efa41f). 572 verified findings (commit 9efa41f; README parenthetical splits still show 259 federal + 309 cantonal and 409 certain + 159 probable = 568), each with a decide theorem; the independent precision check confirms 172 of 188 (91.5%; README badge prints 91.7%). Separate 11-city municipal pilot. No total count of references is given.
- **Techniques:** ref-resolve (references to repealed or non-existent acts and articles across Fedlex and 26 cantons); in-force (target repeal dates compared with audit date); multilingual (DE/FR/IT reference, numeric and modal divergences); numbering (duplicate article numbering checked, zero found); proved-vs-read (stratified 188-item independent precision audit (172/188)); calc-properties (four executable 2026 engines: ZgbInheritance and StgbSentencing prove universal properties over all inputs; DbgFormal and ElgFormal prove threshold and cliff cases); differential (DbgFormal checked on 20 cases against the live ESTV 2026 tax calculator (20/20 exact matches)); deontic-types (typed Obligation, Permission and Prohibition modalities in SwissLegalReasoning.lean); defeasibility (cycle-free overrides hierarchy (Art. 49 BV federal supremacy, lex superior > lex specialis > lex posterior) proved asymmetric); three-valued (Resolution.unresolvable models Art. 14 PublG multilingual equal-authenticity undecidability (instantiated on SR 742.161 Art. 47))
- **Approach (A+B+C, L3 (four statutory engines + constitutional reasoning), L1–L2 (corpus)):** Corpus audit (Route A, L1–L2): Python extracts facts from Fedlex XML and 26 cantonal portals; 572 findings are proved by decide in Lean (188-item precision audit: 172/188 = 91.5%; separate 11-city municipal pilot). Route B (L3): four executable 2026 statutory engines — DBG federal direct tax (with 20/20 differential check against the live ESTV calculator), ELG supplementary benefits, ZGB post-2023 inheritance/forced heirship (universal family theorems), and StGB sentencing/limitations (universal monotonicity and cap theorems). Route C: compact constitutional and deontic reasoning module (Art. 36 & 49 BV, Art. 14 PublG equal-authenticity undecidability). All 7 Lean libraries build in CI with zero sorry or axiom.
- **To do:** Inspired by the Italian DVNS project (italy-dvns); Lean checks stated facts, not the extraction.
- Post: [@manueldcapel, 2026-12-14](https://x.com/manueldcapel/status/2132582856203567511) – Author post: 846,244 Swiss articles checked; examples of language-version and repealed-law faults still in force; four executable models with CI.
- Post: [@manueldcapel, 2026-12-14](https://x.com/manueldcapel/status/2132584448956735668) – Follow-up: dashboard and MIT repository linked; invites pull requests for more Swiss cities.
- First seen 2026-12-12, last checked 2026-12-15.

## A+B+C+D. Combined approaches

<a id="brazil-constitution"></a>
### Brazilian Federal Constitution of 1988, ADCT and all amendments in Lean 4

- **Who:** Renoir Vieira (@renoirvieira)
- **Jurisdiction / domain:** Brazil – Constitution of 1988, transitional provisions (ADCT) and amendments
- **Corpus:** Federal Constitution, ADCT and the separate provisions of 148 amendments. Size: 1,040 articles, including amendment clauses, and 4,705 units. Official source: Planalto.
- **Repository:** https://github.com/renoirvieir4/lean-brazilian-federal-constitution – licence MIT, created 2026-12-09, last commit 2026-12-13, 9 commits, 5 stars
- **Replication:** Lean leanprover/lean4:v4.23.0; Mathlib: no. Build: lake build and lake test, plus lake -d audit build BrCross. Status: Workflow 'Lean CI' (lean.yml) runs on push and pull_request, lean-action lake build + lake test + audit build; latest run 2026-12-13 success (earlier same-day run failed, then fixed). Verdict: Pinned Lean 4.23.0, build instructions in REPRODUCE.md.
- **Corpus and faults (as reported):** n/a units; n/a references checked; 97 faults proved in Lean; n/a confirmed genuine; 53 found by reading. Basis: README of 2026-12-12 (commit d4d2abe; REPORT.md). 177 faults: 122 in the Constitution itself (45 citations that lead nowhere, 64 wording slips, 7 logical faults, 6 outdated provisions) and 55 in the official compilation only. By evidence over all 177: 97 proved, 27 mechanical, 53 by reading. Cross-check of the Civil Code and criminal laws against the Constitution: 24 faults, including 10 conflicting rules and 8 provisions held unconstitutional or not received.
- **Techniques:** ref-resolve (references in Constitution and amendments checked); in-force (Ref.ok checks the status of each citation target); numbering (Checks.lean proves the article sequences for the Constitution, ADCT and amendments); source-fidelity (Guarantees.quotes checks words and legal status against the hash-pinned corpus); versions (The consolidated text retains amendment notes and provisions of 148 amendments); calc-properties (Municipality.within_limit_iff proves the spending threshold for all revenue bases and amounts); procedure (Legislation.passes_iff and screen_iff cover quorums and the two rounds in each house); deontic-types (Deontic.Holds interprets duty, permission and prohibition on serial frames); open-texture (The amendment screen takes the assessment of protected matters as an explicit judgment); three-valued (Reasoning.Result separates missing facts from pending judgments and blocked rules); defeasibility (Reasoning.exceptWhen handles exceptions and Compatibility.priority limits when a code rule can control); conflicts (Compatibility.conflict proves that a direct clash leaves the constitutional rules in control); proved-vs-read (REPORT.md separates proofs, mechanical checks and readings); llm-extraction (Lean checks the locations and quotations of the rules extracted by two readers)
- **Approach (A+B+C+D, L3 (selected rules), L1–L2 (corpus)):** Checks references and quantities and proves outcomes for amendment votes, candidacy and municipal limits. The independent constitutional library defines defeasible rules and proves priority over conflicting code rules on the same issue. Its statute-independent logic characterises seriality by axiom D and proves the finite consistency test sound and complete. The Civil Code and Criminal Code projects import this library. A separate audit checks both codes against the Constitution. Same author on this map: Lean Brazilian Criminal Code; Lean Brazilian Civil Code.
- Source: [Executable examples and proof scope](https://github.com/renoirvieir4/lean-brazilian-federal-constitution/blob/d4d2abea7153ea15ce5eb27e16b20f50167cf454/CASES.md)
- Source: [Modal semantics and metatheory](https://github.com/renoirvieir4/lean-brazilian-federal-constitution/blob/d4d2abea7153ea15ce5eb27e16b20f50167cf454/BrConst/Deontic.lean)
- Source: [Defeasible rules and missing evidence](https://github.com/renoirvieir4/lean-brazilian-federal-constitution/blob/d4d2abea7153ea15ce5eb27e16b20f50167cf454/BrConst/Reasoning.lean)
- Source: [Constitutional priority](https://github.com/renoirvieir4/lean-brazilian-federal-constitution/blob/d4d2abea7153ea15ce5eb27e16b20f50167cf454/BrConst/Compatibility.lean)
- Source: [Combined audit of both codes](https://github.com/renoirvieir4/lean-brazilian-federal-constitution/blob/d4d2abea7153ea15ce5eb27e16b20f50167cf454/CROSSCHECK.md)
- Source: [Joint package lean-brazilian-law (13 Dec 2026): Constitution, Civil Code and criminal laws in one Lean build with joint checks and an agent skill; 163 instruments, 3,783 articles, 2,832 executable catalog entries (README)](https://github.com/renoirvieir4/lean-brazilian-law)
- Post: [@renoirvieira, 2026-12-13](https://x.com/renoirvieira/status/2132172416638193916) – Author notes that the map now lists his three Brazilian projects by route (reference, executable, reasoning, logic).
- Post: [@renoirvieira, 2026-12-12](https://x.com/renoirvieira/status/2131863968096600215) – Author adds the Constitution repository as the base against which the other Brazilian codes are tested.
- First seen 2026-12-10, last checked 2026-12-17.

## A+C. Combined approaches

<a id="korea-constitution"></a>
### korea-constitution-lean: Constitution of the Republic of Korea in Lean 4

- **Who:** kuil09 (GitHub)
- **Jurisdiction / domain:** Republic of Korea – Constitution (preamble, 130 articles, 6 addenda); classification into provable, structural and open-predicate articles
- **Corpus:** Text from the National Law Information Center (law.go.kr), 1988 version. Size: 35 .lean files (~595 KB); 11 chapter units; articles classed A proof / B structure / C predicate. Official source: yes (law.go.kr).
- **Repository:** https://github.com/kuil09/korea-constitution-lean – licence None, created 2026-12-08, last commit 2026-12-14, 36 commits, 2 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build; scripts/check.sh (forbidden tokens, axiom audit). Status: CI 'CI': latest runs success. Verdict: reproducible; no sorry or native_decide by script; no licence file.
- **Corpus and faults (as reported):** 130 articles (plus 6 supplementary); n/a references checked; n/a faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README. Theorem counts are on the stats page, not in README; no fault count.
- **Techniques:** source-fidelity (Generated text layer checked against official source text); procedure (Typed quorums, dates, appointment and delegation structures); open-texture (Proportionality and dignity as opaque predicates with hypotheses); conflicts (Consistency theorems across articles, incompatible outcomes); proved-vs-read (Open-text articles classed apart from provable ones)
- **Approach (A+C, L2):** Whole constitutional text as data, with typed quorums, dates, appointment and delegation structures and consistency theorems across articles. Open phrases (proportionality, dignity) are opaque predicates with discussion-based hypotheses. Open-text articles are explicitly kept apart from provable ones.
- **To do:** No licence stated.
- First seen 2026-12-09, last checked 2026-12-15.

<a id="india-lean-indian-law"></a>
### lean-indian-law: Indian Constitution, Acts and a theory of constitutional amendment

- **Who:** saientropy (GitHub)
- **Jurisdiction / domain:** India (Union, 36 states and UTs, regulators, tribunals) – Constitution, Central and State Acts, regulators' instruments, Basic Structure doctrine, Parliamentary bill linting
- **Corpus:** Vaquill Open India Law corpus and India Code (per README). Size: 323,672 sections, 321,847 references, 21,766 faults (per README); 2,145 .lean files, 184 MB. Official source: yes (India Code and regulators), via an open corpus.
- **Repository:** https://github.com/saientropy/lean-indian-law – licence Apache-2.0 (code); data CC BY 4.0 per README, created 2026-12-08, last commit 2026-12-11, 10 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.35.0; Mathlib: no. Build: lake build; REPRODUCE.md; tools/export_results.py regenerates tables. Status: no Lean CI (only GitHub Pages deployment, success). Verdict: very large (about 184 MB of Lean); README states 0 sorry, 0 native_decide, 0 custom axioms.
- **Corpus and faults (as reported):** 323,672 sections; 321,847 references checked; 19,951 faults proved in Lean; n/a confirmed genuine; 643 found by reading. Basis: README results table. Total 21,766 faults; 1,172 mechanical, neither proved nor read.
- **Techniques:** ref-resolve (151,779 live cross-references proved via kernel); in-force (Outdated faults: repealed, omitted or struck-down provisions cited); procedure (Art. 368 coalition conditions and anti-defection, Kesavananda contrast); deontic-types (Hohfeldian rules for Central Acts); proved-vs-read (Each fault labelled proved, mechanical or reading); llm-extraction (Extracted norms quote-verified against official text)
- **Approach (A+C, L1 (L3 for the amendment-route model)):** Lexifina-style structure and reference layer at national scale; logic faults are tagged as readings, not proofs. A separate module proves exact conditions for a coalition to control the Art. 368 amendment route over time, including anti-defection rules, and contrasts pre- and post-Kesavananda law. Quote-verified Hohfeldian norms are extracted for Central Acts.
- **To do:** Different from india-pramaana. The 84 Basic Structure theorems and the Hohfeldian extraction were not inspected beyond the Theory.lean header. README also advertises a local AI feature; not looked at.
- First seen 2026-12-09, last checked 2026-12-12.

<a id="poland-konstytucja"></a>
### lean-pl-konstytucja: the Polish Constitution of 1997 in Lean 4

- **Who:** tajo48 (GitHub)
- **Jurisdiction / domain:** Poland – Constitution of the Republic of Poland (1997, as amended 2006 and 2009)
- **Corpus:** Consolidated text from eli.gov.pl (via a public text copy), checked against a second independent source. Size: 243 articles, 523 paragraphs and points; 122 references; 28 Lean files. Official source: yes (ELI consolidated text, Chancellery of the Sejm).
- **Repository:** https://github.com/tajo48/lean-pl-konstytucja – licence CC0-1.0, created 2026-12-10, last commit 2026-12-16, 2 commits, 2 stars
- **Replication:** Lean leanprover/lean4:v4.35.0; Mathlib: no. Build: lake build. Status: Workflow 'CI' (ci.yml) on push and pull_request runs leanprover/lean-action and tools/audyt.sh; latest completed run on main 16 Dec 2026 14:10 UTC succeeded (run 49816264810). Verdict: single commit; modelled on lexifina/lean-us-law, including a Gödel-style module on constitutional amendment.
- **Corpus and faults (as reported):** 243 articles; 122 references checked; 8 faults proved in Lean; n/a confirmed genuine; 6 found by reading. Basis: README (commit 8025f5e, 10 Dec 2026; checked 2026-12-12). No reference or numbering faults: all 122 references resolve and numbering has no gaps or repeats. Eight transitional deadlines that have long expired are proved (Lean checks the quoted words and that the period has passed); the README notes that such provisions are normal drafting practice and counts them following lean-us-law. Six further faults (two institutions that no longer exist, four gaps) are read, not proved.
- **Techniques:** ref-resolve (Theorem proves all 122 constitutional references resolve); numbering (Articles 1–243 proved without gaps or repeats); source-fidelity (Each article compared with an independent second text: 243 of 243); proved-vs-read (Read faults never marked proved; only their quotes checked); deontic-types (Norms typed as duty, prohibition, permission, competence, right)
- **Approach (A+C, L1):** Lexifina layers for one constitution: structure, references (all 122 resolve, proved), faults in five families and a norms layer typing each rule (duty, prohibition, permission, competence, right, delegation). Faults found by reading are never marked proved; Lean only checks that their quotes appear verbatim.
- First seen 2026-12-10, last checked 2026-12-16.

<a id="korea-lawlean-kwon"></a>
### Lawlean: Korean statutes as a reference graph, rule-based analyses, LLM intermediate representations and Lean 4 code

- **Who:** Minjae Isaac Kwon (GitHub Isaac-Kwon)
- **Jurisdiction / domain:** Republic of Korea – Korean statutes, administrative rules, local ordinances, precedents and the amendment history (legalize-kr corpus); reference and defined-term graph, 33 defect classes, conflict resolution between norms; Lean examples include the Personal Information Protection Act Art. 15
- **Corpus:** The legalize-kr repository (statutes, administrative rules, local ordinances, precedents, full amendment history), cloned by the pipeline. Size: 5,786 statute files as of 2026-12-09 (INSTRUCTIONS.md); about 30 GB of disk for a full run (README). Official source: no (a third-party repository of Korean legal texts; the README does not call it authentic).
- **Repository:** https://github.com/Isaac-Kwon/lawlean – licence Apache-2.0, created 2026-12-09, last commit 2026-12-28, 1672 commits, 16 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no (lakefile lists no dependencies). Build: cd lean && lake build; Python pipeline stages 01–07 and 17, local LLM server (Ollama or vLLM) for the LLM stages, days to weeks per full run. Status: Workflow 'build' (build.yml) on push to main and pull_request installs elan and runs scripts/dev/check.sh (lake build and Lean validation); latest completed runs on main 14–15 Dec 2026 failed (run 49491722742). Verdict: README states the build result of 2026-12-09; 20 .lean files in the tree; no statement on sorry or axioms.
- **Techniques:** ref-resolve (reference graph and broken_refs analysis; unit-level cycle detection); in-force (temporal drift script; Lean validity periods and in-force-at-date); defeasibility (Lean type for provisos and provisos to provisos); conflicts (superior, explicit, special and later-law resolution of norm conflicts); llm-extraction (LLM writes IR and Lean drafts from rule-built input packets)
- **Approach (A+C, L1 for the reference and defined-term graph (Python); Lean layer at L2 for typed dates, periods and norm vocabulary, with worked examples; L3 not shown):** A pipeline in stages: rule-based enumeration, reference and defined-term graph and consistency analyses (broken references, delegation gaps, unsanctioned duties, open-textured phrases), then an LLM that classifies articles and writes an intermediate representation and Lean drafts, then Lean compilation and conflict checks, then human review. The Lean library has core types and a layer for law-specific problems: validity in time, conflict resolution (superior, special, later law), mutatis mutandis, deeming versus presumption, defeasible exceptions, delegation limits, deadline computation and Constitutional Court decisions. A defect checker covers 33 classes in Python and, for some, Lean, and the two results are compared. Method notes are in INSTRUCTIONS.md; prompts are in Korean.
- **To do:** No X post found yet. No LICENSE file and no Lean CI. The README has no result counts and the Lean layer is mostly vocabulary and examples so far; check how many statutes get a compiled encoding. The Zenodo dataset DOI is commented out until published. GitHub lists the account 'claude' with most commits. Other Korean entries on the map: korea-krlaw, korea-lexkernel, korea-klaw.
- Source: [Lawlean – project site (English and Korean)](https://isaack.dev/lawlean/)
- Source: [Lean output of the same project (lawlean-lean): 3,470 .lean files for 1,735 laws, generated from language-model answers and not compiled by the export, per its README; CC BY-NC-SA 4.0; no Lean CI (13 Dec 2026)](https://github.com/Isaac-Kwon/lawlean-lean)
- First seen 2026-12-12, last checked 2026-12-16.

<a id="poland-mati0x-pl-law-verify"></a>
### pl-law-verify: Polish acts in force as Lean 4 modules, with references and typed civil-law norms checked

- **Who:** Mati0x (GitHub Mati46p)
- **Jurisdiction / domain:** Poland – Acts of the Dziennik Ustaw and Monitor Polski; typed norms for the Civil Code (KC) and contracts, with further norm modules for other codes (KK, KPA, KPC, PIT, CIT and others); court-decision index from SAOS and two Hugging Face datasets
- **Corpus:** Act texts and metadata from the Sejm ELI API (Dziennik Ustaw, Monitor Polski); acts available only as PDF are rebuilt from Hugging Face structure trees (CC0); a second parser uses MikolajKondej/polish-law. Size: 3,677 act modules in PlLaw/Acts (file count in the tree); the README states no totals for acts or faults yet. Official source: no (ELI API texts; the README warns that consolidated text can lag behind amendments).
- **Repository:** https://github.com/Mati46p/pl-law-verify – licence MIT (code); CC BY 4.0 (data, LICENSE-DATA), created 2026-12-09, last commit 2026-12-29, 438 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no (lake manifest lists no Mathlib). Build: run.sh: Python generates Lean from act text, then lake build; modes --samples, --offline, --fresh (REPRODUCE.md). Status: Workflow 'CI' (ci.yml) on push and pull_request failed on 16 Dec 2026 19:25 UTC (run 49884222778); nightly 'Lean nocny' (schedule) passed at 13:00 UTC (checked 16 Dec 2026). Verdict: README: the kernel checks that internal references hit existing, non-repealed units, that unit ids are unique and that the reference graph has no cycles; CI runs tools/audit_lean.py for sorry, admit and axioms; 3,725 .lean files in the tree.
- **Techniques:** ref-resolve (kernel proves internal references point to existing units); in-force (references must not hit repealed units; dead ones listed as faults); numbering (unit ids proved unique); conflicts (konfliktPelny and pozorny theorems for typed Civil Code norms); proved-vs-read (findings labelled dowod_lean, mechaniczne or odczyt)
- **Approach (A+C, L1 (structure and references); typed Civil Code norms checked for conflicts):** Lexifina-style structure and reference layer for Polish acts: a parser turns the act text into Lean values and the kernel proves that each internal reference points to an existing, non-repealed unit. For norms of the Civil Code and contracts typed in data/norms, Lean states full conflicts and apparent conflicts (exception or lex specialis), with Z3 proposing candidates outside the trusted base. Each finding is labelled dowod_lean, mechaniczne or odczyt. The README says Lean does not prove parser correctness or OCR, nor the typing of norms, and that only the original text of acts is covered, without amendments or case law.
- **To do:** Latest CI run on main fails at the Python tests step (not at lake build); recheck. README is a plan with no result counts yet; read results/ (faults.json, graph.json, werdykty) once the author publishes figures. Other Polish entries on the map are by different authors.
- First seen 2026-12-12, last checked 2026-12-16.

<a id="jewish-law-shulchan-aruch-matanpaul"></a>
### Shulchan Aruch Lab: the Shulchan Aruch in Lean 4 with competing commentator readings

- **Who:** Matan-Paul Shetrit (matanpaul, GitHub)
- **Jurisdiction / domain:** Jewish law (religious legal code, not a state) – Shulchan Aruch, all four volumes with glosses; interpretations of commentators on selected passages
- **Corpus:** Lemberg editions of the four volumes, from Sefaria (Hebrew), with an English interface. Size: 4 volumes; 130 .lean files (12 MB). Official source: n/a (classical text from Sefaria).
- **Repository:** https://github.com/matanpaul/lean-shulchan-aruch – licence MIT, created 2026-12-15, last commit 2026-12-22, 57 commits, 3 stars
- **Replication:** Lean leanprover/lean4:v4.23.0; Mathlib: no. Build: lake build; lake env lean --run Read.lean <volume> <siman> <seif>. Status: only a Pages workflow; no Lean CI; not built. Verdict: text layer and separate research layer; study tool, explicitly not a ruling.
- **Techniques:** source-fidelity (full Lemberg text imported from Sefaria as Lean data); open-texture (competing commentator readings encoded as explicit assumptions); three-valued (cases where readings leave the question open are reported as such)
- **Approach (A+C, L3):** The full text is a Lean import; a separate research layer encodes the assumptions behind each reading of a passage, so Lean shows where readings agree, disagree or leave a case open (e.g. how a majority rule extends to other divisions of ten people). Includes an attribution audit of who said what. Companion of the same author's Israeli legislation project.
- Source: [Interactive lab (Hebrew and English)](https://matanpaul.github.io/lean-shulchan-aruch/)
- Post: [@MatanPaul, 2026-12-16](https://x.com/MatanPaul/status/2133170275407794319) – Launch in English: an interactive lab to change the facts, compare interpretations and see what stays unresolved; open source, Hebrew and English.
- Post: [@MatanPaul, 2026-12-16](https://x.com/MatanPaul/status/2133097644725797087) – Launch in Hebrew with the two-courtyards minyan example.
- Post: [@MatanPaul, 2026-12-16](https://x.com/MatanPaul/status/2133104842298052717) – Launch post: all four parts of the Shulchan Aruch in Lean 4 with an interactive lab to compare commentators.
- Post: [@MatanPaul, 2026-12-18](https://x.com/MatanPaul/status/2133802255468188025) – Extended to all four parts (7,216 to 10,515 interactive paragraphs), 70 new experiments; 213 questions checked against Arukh HaShulchan.
- Post: [@MatanPaul, 2026-12-18](https://x.com/MatanPaul/status/2134076252411810201) – Interactive 'Beyond the Example' section now has 213 questions that vary the facts of a Shulchan Aruch example.
- Post: [@MatanPaul, 2026-12-21](https://x.com/MatanPaul/status/2135061297054282168) – New 'Discoveries' section: 10 questions traced from the Gemara to later authorities, 54 citations, 48 scenarios, 29 Lean theorems; one result shows that no single numeric threshold fits both the minyan and zimmun passages once a later case is added.
- Post: [@MatanPaul, 2026-12-22](https://x.com/MatanPaul/status/2135273381599879266) – Hebrew thread item: of 16 possible cases on retracting consent after judgment, Lean shows exactly two are needed to separate three models, differing only on whether the judge is fit.
- First seen 2026-12-16, last checked 2026-12-22.

<a id="jewish-law-talmud-aceituno"></a>
### Formalizing the Babylonian Talmud: two-layer Lean check of the whole corpus (Aceituno, arXiv 2612.35870)

- **Who:** Bernardo Aceituno
- **Jurisdiction / domain:** Jewish law (Babylonian Talmud) – All 37 tractates: page structure and cross-references; doctrines with competing rabbinic opinions as parameters
- **Corpus:** Sefaria's open edition of the Talmud and its citation link graph, with the Mishnah and Tanakh as targets. Size: 5,349 pages (amudim), 81,793 segments. Official source: n/a (classical text from Sefaria).
- **Repository:** none found
- **Replication:** Lean Lean 4.36.0 (per the paper); Mathlib: not stated. Build: no code link found in the paper. Status: no public repository found (23 Dec 2026). Verdict: paper only; the reported counts cannot be checked.
- **Corpus and faults (as reported):** 5,349 pages (amudim); n/a references checked; 52 faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: arXiv 2612.35870v1. 52 dangling citations proved in Sefaria's link graph, against 55,548 valid ones; these are faults of the digital edition's links, not of the Talmud. 3,184 statements passed the three-reading filter.
- **Techniques:** ref-resolve (valid and dangling links in the Sefaria graph proved by the kernel); open-texture (rabbinic opinions kept as explicit parameters); llm-extraction (three model readings, verbatim quote gate, agreement of two required)
- **Approach (A+C, L3):** One layer proves page order and whether cross-references land. The other has a language model read each page three times; a statement is kept when at least two readings agree, the quotation is verbatim and it compiles inside one of 14 small finite models. Competing authorities are parameters, so Lean can prove that opinions differ or agree. A query tool tries both a claim and its negation. The paper says compiling and matching quotations does not show faithfulness to the medieval commentaries.
- **To do:** Still no public repository named in the launch thread of 24 Dec 2026; the live checker is public. Watch for the code.
- Source: [Paper (arXiv, December 2026)](https://arxiv.org/abs/2612.35870)
- Source: [Live checker for claims about Jewish law](https://lean-talmud.pplx.app)
- Post: [@gastronomy, 2026-12-23](https://x.com/gastronomy/status/2135621111672947041) – Shares the arXiv abstract; no comment of their own.
- Post: [@Cromogen, 2026-12-23](https://x.com/Cromogen/status/2135861523771769270) – Shares the paper: disputes are kept as parameters and each side is proved consistent; asks whether law is the readings or the ruling.
- Post: [@BernAceituno, 2026-12-24](https://x.com/BernAceituno/status/2136224626409972117) – The author presents the project: page and reference structure of the whole Talmud in one layer, 14 rulebooks with disputed opinions kept apart in the other, and a site that translates a claim into Lean and tests it.
- Post: [@AI_Locus, 2026-12-24](https://x.com/AI_Locus/status/2136009147028291819) – Shares the paper and asks whether disagreement should be represented rather than removed.
- First seen 2026-12-23, last checked 2026-12-26.

## B+C. Combined approaches

<a id="law-dsl-delaware"></a>
### law-dsl: executable drafting language, Delaware AI Companies bill

- **Who:** Coeternal-LLC (GitHub)
- **Jurisdiction / domain:** Delaware (US state), draft bill – Proposed Chapters 80 and 81 (AI companies: members, duties, capitalisation, sunset) in a typed drafting DSL
- **Corpus:** June 2, 2026 House Bill draft, included in the repo with its line numbers. Size: 124 .lean files; 21 commits; provisions in all 70 numbered sections of the proposed Chapters 80 and 81 (coverage varies by subsection). Official source: yes (the draft bill; not enacted law).
- **Repository:** https://github.com/Coeternal-LLC/law-dsl – licence None, created 2026-12-08, last commit 2026-12-16, 22 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build; lake exe legis demo. Status: no CI. Verdict: reproducible by the stated command; core Lean only; no licence file.
- **Techniques:** source-fidelity (Bill text kept verbatim with definitions sharing a single body); deontic-types (Norms typed as must, may, power with evidence conditions); open-texture (Open questions kept as branches; reading choices flagged); llm-extraction (Legal-English parser reads operative sentences into typed readings); three-valued (Conflicting or missing receipts leave a question unresolved, distinguished from false)
- **Approach (B+C, L3):** A typed DSL where definitions have one body that the interpreter, a reader and citing provisions share; norms (must, may, power) with evidence conditions, open questions kept as branches, a legal-English parser and SMT export. Facts enter as dated receipts scoped to an observer; two conflicting receipts at the same record time leave the question unresolved. Two theorems cover membership over arbitrary books within the model. Reading choices are flagged as drafting decisions; the bill's literal prospective eligibility test meets an undefined expression in § 8005(b)(2) and stays unresolved. A coverage guide separates executable rules, evidentiary assumptions and unfinished branches.
- **To do:** No licence stated.
- First seen 2026-12-09, last checked 2026-12-12.

<a id="chile"></a>
### ley-chilena-lean: Chilean legislation, deadline calculators and bill linter

- **Who:** elcomparemaquito (GitHub)
- **Jurisdiction / domain:** Chile – Constitution, 14 codes, cited laws; defeasible rules, statutory deadlines with holiday calendar, bill linter, MCP server, web calculators (README in Spanish)
- **Corpus:** BCN / Ley Chile XML; 313 key articles sealed by SHA-256 against the source; sharded manifest of 22,811 norms. Size: 153 .lean files (~4.6 MB); README claims 151 modules, 0 sorry, 0 axiom. Official source: yes (BCN XML).
- **Repository:** https://github.com/elcomparemaquito/chilean-law-in-lean – licence MIT, created 2026-12-09, last commit 2026-12-12, 20 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.14.0; Mathlib: no. Build: lake build; lake build leychilena; sharded variant via lakefile.sharded.toml. Status: Lean CI: success; docs/web release and nightly BCN sync workflows: failure. Verdict: medium; older Lean toolchain; README figures not rebuilt.
- **Corpus and faults (as reported):** 22,811 norms; n/a references checked; n/a faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-12 (commit 7021cc8). 22,811 = norms in structural-level manifest; only 313 critical articles sealed for deep modelling. No fault counts.
- **Techniques:** source-fidelity (313 articles SHA-256 sealed against official BCN XML); differential (1,000 vectors compared Lean against Catala/JS engine); procedure (deadline counting decision procedures); defeasibility (general rule, exceptions and consequence as defeasible rule type)
- **Approach (B+C, L3 (selected articles)):** Hand-written rule structures per article with explicit general rule, exceptions and a consequence (a defeasible-rule type), plus small decision procedures such as age categories and deadline counting. Outputs separate internal justification, interpretive choice and critical questions. Large benchmark percentages in the README are self-reported.
- **To do:** README claims (100 percent blind benchmark, 1,000/1,000 differential vectors) not independently checked; failing workflows should be re-checked. Second repository chilean-law-in-lean (same LeyChilena namespace, 168 .lean files, Lean CI success, compares Lean with Catala in docs/evaluacion-catala.md) seen 12 Dec 2026; check whether it replaces ley-chilena-lean.
- Source: [chilean-law-in-lean – second repository by the same author (Lean, Catala and a browser workshop on severance pay and deadlines; Lean CI green on 12 Dec 2026)](https://github.com/elcomparemaquito/chilean-law-in-lean)
- First seen 2026-12-09, last checked 2026-12-13.

<a id="spain-constitution"></a>
### lean-ley-espanola: the Spanish Constitution as executable rules

- **Who:** PabloPC05 (GitHub)
- **Jurisdiction / domain:** Spain – Constitution (all titles), organic laws that develop it (LOTC, LOREG, LOPJ, parliamentary rules)
- **Corpus:** BOE texts via legalize-es, pinned to a commit with fingerprints. Size: Constitution: 425 cited paragraphs (389 formalised, 36 marked not formalised), 1,026 theorems; income tax law 35/2006: 641 paragraphs (290 formalised, 351 not), 1,456 theorems; further tax and finance block; 272 modules in all. Official source: yes (BOE via legalize-es).
- **Repository:** https://github.com/PabloPC05/lean-ley-espanola – licence Apache-2.0, created 2026-12-08, last commit 2026-12-10, 191 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no. Build: lake build; scripts/comprobar.sh (rejects sorry, axiom and native_decide, checks coverage and source fingerprints). Status: CI: success. Verdict: reproducible; 191 commits; no Mathlib; 2 orphan modules outside lake build (README).
- **Corpus and faults (as reported):** 425 cited paragraphs (apartados); 389 formalised; 3,437 references checked; 8 faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-12 (commit 0098f40). 3,437 internal references checked across 18 norms; 8 drafting errors certified by theorem; 7 gaps and 8 frictions in the Constitution notes are interpretive, not faults.
- **Techniques:** ref-resolve (Eight internal-reference errors certified by theorems); procedure (Votes, organs, procedures and succession as decidable rules); open-texture (26 interpretive criteria parametrise where text is silent)
- **Approach (B+C, L3):** Each rule is a decidable definition with theorems and cases; votes, organs, procedures and succession are modelled, with real examples from parliamentary records. 26 interpretive criteria are parametrised where the text is silent, with 425 interpretation notes, gaps and frictions listed in an audit file. Eight drafting errors in internal references are certified with theorems. The repository now also covers the income tax law and a wider tax and finance block (272 modules in all).
- **To do:** The README cites a contrast with an external AI tool for legal checks; read revision/ before relying on the interpretation notes.
- First seen 2026-12-09, last checked 2026-12-12.

<a id="nigeria-s134"></a>
### Section 134 of Nigeria's Constitution: the presidential win rule under its contested readings

- **Who:** Ridwan Oluwabusayo Sharomi
- **Jurisdiction / domain:** Nigeria – Constitutional and election law: the first-ballot spread requirement and the choice of the second candidate for a presidential run-off
- **Corpus:** 1999 Constitution ss 134, 299 and 320; State results for 2003, 2015, 2019 and 2023 (37 units each); 1979 State shares; NigeriaLII summary of Awolowo v Shagari (1979); Atiku v INEC and Obi v INEC (2023). Size: 5 elections on State returns (1979, 2003, 2015, 2019, 2023); 21 quotations checked against hashed sources. Official source: partly (consolidated Constitution; INEC's own sheet only for the 2015 State rows; INEC national totals for 2015, 2019 and 2023; other State rows from secondary tables, reconciled).
- **Repository:** https://github.com/ridwan-sharomi/lean-nigeria-s134 – licence CC0-1.0, created 2026-12-13, last commit 2026-12-13, 8 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.36.0; Mathlib: no (core only). Build: lake build; tools/check_totals.py and tools/check_quotes.py. Status: Workflow 'build' (build.yml) on push and pull_request: regenerates the case files and diffs them, reconciles totals with INEC, runs lake build, and checks that the explorer matches Lean; latest run on main 13 Dec 2026 succeeded (run 49089713930) (CI judge, 13 Dec 2026). Verdict: small and self-contained (16 .lean files, core Lean only); answer-key theorem per election, so a wrong figure or rule breaks the build.
- **Techniques:** open-texture (Rule.lean: TwoThirds, FCTRule and Majority as parameters); calc-properties (Theorems.lean: at_most_one, gain_keeps_winner, void_never_helps, scaled_eq_wholeUnits); procedure (Rule.lean: secondCandidate for s.134(3)(b)); differential (CI checks that the Python explorer agrees with the Lean verdicts); source-fidelity (tools/check_quotes.py against SHA-256 pinned sources; INEC totals reconciled in CI)
- **Approach (B+C, L3):** Models s.134(2)(b) and (3)(b) of the 1999 Constitution with the contested words as parameters: three ways of counting two-thirds of 19 or 37 units (round up, the 1979 12⅔ method, the petitioner's scaling), the FCT as one of the States or a separate hurdle, and three meanings of 'a majority of votes' for the run-off. Who is deemed elected, under each reading, in 1979, 2003, 2015, 2019 and 2023 is a kernel theorem; general theorems over any return show that at most one candidate is elected, that gaining votes never loses the office, that voiding a State never helps, and that the petitioner's 1979 method equals rounding up. Under the FCT reading rejected in 2023 nobody would have been elected, and the run-off opponent would depend on the meaning of 'majority' (Labour Party under 'more than half', PDP under both other readings). The README gives the author's own reading and its limits, and says the code and first draft were written with Claude under the author's direction.
- Source: [Entry proposed in issue #12 of this map (13 Dec 2026)](https://github.com/lszoszk/lean-law-map/issues/12)
- Source: [docs/REVIEW.md: the project read against the 1979 judgment](https://github.com/ridwan-sharomi/lean-nigeria-s134/blob/main/docs/REVIEW.md)
- Source: [docs/DECISIONS.md: modelling choices and their alternatives](https://github.com/ridwan-sharomi/lean-nigeria-s134/blob/main/docs/DECISIONS.md)
- First seen 2026-12-13, last checked 2026-12-13.

<a id="colorado-law-atlas-sandsowkd"></a>
### Colorado Law Atlas: state, municipal and association rules compared in Lean (sandsowkd)

- **Who:** sandsowkd (GitHub)
- **Jurisdiction / domain:** Colorado, USA – State versus local law conflicts: housing and accessory units, HOAs and collections, occupancy, sentencing caps, school attendance, statutory day counting
- **Corpus:** Colorado Revised Statutes and regulations (CCR), municipal codes, association and district documents, court holdings; typed transcriptions in ColoradoLaw/Published. Size: 81 comparisons in the conflict register; 39 HOA protection checks over 422 fact assignments. Official source: partly (official publishers linked; full archive not in the public checkpoint).
- **Repository:** https://github.com/sandsowkd/lean-colorado-laws – licence none, created 2026-12-14, last commit 2026-12-29, 9 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.19.0; Mathlib: no (core only). Build: lake build; lake env lean formal/Audit.lean; Python scripts compare Lean exports with independent Python. Status: no CI runs (inspect_repo, 14 Dec 2026). Verdict: public checkpoint builds the proofs; corpus reconciliation needs the full archive, which is not in the repo.
- **Techniques:** deontic-types (Model.lean: requirements, prohibitions, protected permissions, exceptions); conflicts (Overlap.lean and Fragments.lean: exact criteria for joint applicability and conflict); differential (periods and references tables checked against independent Python); procedure (Periods.lean: C.R.S. 2-4-108 day counting rules); open-texture (Three definitions left unresolved without evidence of application)
- **Approach (B+C, L3):** Models requirements, prohibitions, protected permissions and exceptions as typed rules and proves general criteria for when two scoped rules apply jointly and can directly conflict (Overlap.lean, Fragments.lean), and that a direct conflict persists under consistent extensions of the facts. Specific state-local comparisons (occupancy, sentencing caps, accessory units, HOA collections) take court readings as inputs. Executable rules cover statutory day counting and HOA checks, with Lean results compared against Python. An audit file walks the kernel dependencies of every theorem and fails on axioms beyond the standard three. The README states plainly what a passing check does not establish.
- Source: [CONFLICTS.md: register of 81 comparisons with readings and sources](https://github.com/sandsowkd/lean-colorado-laws/blob/main/CONFLICTS.md)
- First seen 2026-12-14, last checked 2026-12-14.

<a id="ihl-rome-statute-orfali"></a>
### lean-ihl: customary humanitarian law mapped to the war crimes of the Rome Statute, with the gaps derived in Lean

- **Who:** Kalo Orfali
- **Jurisdiction / domain:** International (humanitarian law, International Criminal Court) – International humanitarian law: 161 customary rules of the ICRC study, war crimes in Art. 8(2) of the Rome Statute, conflict classification, status of detained persons, treaty commitments of States
- **Corpus:** Tables of rule numbers, own topic labels and scope for the customary rules; the war crimes with later amendments marked; a coverage reading for each prohibition and type of conflict; IHL treaties and States' commitments. The texts themselves are not reproduced. Size: 161 customary rules, 60 war crimes, 40 treaties and instruments, 196 States; 12 Lean files. Official source: partly (ICRC study, Rome Statute, Elements of Crimes, UN Treaty Collection; several participation lists come from Wikipedia).
- **Repository:** https://github.com/kaloorfali/lean-ihl – licence MIT, created 2026-12-26, last commit 2026-12-26, 4 commits, 0 stars
- **Replication:** Lean leanprover/lean4:v4.23.0; Mathlib: no. Build: lake build. Status: Workflow 'CI' (ci.yml) on push to main and pull_request uses leanprover/lean-action, then checks for sorry and added axioms; latest run on main 26 Dec 2026 succeeded (run 51921996251). Verdict: CI green; small, core Lean only, no sorry or native_decide by the README's account.
- **Corpus and faults (as reported):** 161 customary rules; n/a references checked; n/a faults proved in Lean; n/a confirmed genuine; n/a found by reading. Basis: README of 2026-12-26 (commit 23ca615). 74 rules are worded at least partly as prohibitions; 16 of them have no matching war crime in non-international conflict and 10 in international conflict. These are gaps between two bodies of law under the project's own readings, not faults in either text, so no fault count is given.
- **Techniques:** open-texture (proportionality left as a proposition; two control tests as alternative readings); proved-vs-read (README separates derived lists from the legal readings they rest on)
- **Approach (B+C, L3):** Whether a crime covers a rule fully, partly or not at all is entered by hand as data. Lean then derives the lists of prohibitions without a matching war crime (10 in international conflict, 16 in non-international conflict) and the build stops if a changed reading changes a list. Two small models add conflict classification, where the Tadic and Nicaragua control tests can give different answers on the same facts, and the protection of detained persons; proportionality and precautions stay as propositions that a lawyer supplies. The readings were prepared and checked a second time with AI and have not been reviewed rule by rule by a lawyer.
- **To do:** Check whether a lawyer reviews the coverage readings and whether the participation data move to depositary sources.
- Source: [Gaps.lean: the lists of prohibitions without a matching crime](https://github.com/kaloorfali/lean-ihl/blob/main/LeanIHL/Gaps.lean)
- Source: [coverage.json: the legal readings behind the lists](https://github.com/kaloorfali/lean-ihl/blob/main/data/coverage.json)
- First seen 2026-12-26, last checked 2026-12-27.

## B+V. Combined approaches

<a id="croatia-bylaws"></a>
### Croatian bylaws checked against their laws, the Constitution and EU law

- **Who:** DorianSternVukotic (GitHub)
- **Jurisdiction / domain:** Croatia – Secondary legislation (pravilnici, uredbe, odluke) vs. authorising laws, the Ustav and EU law; personal taxation model
- **Corpus:** Narodne novine official texts and machine-built consolidations (marked unverified); EUR-Lex for EU questions. Size: 0.75 GB download (6.4 GB unpacked); 30 Lean files. Official source: yes (Narodne novine).
- **Repository:** https://github.com/DorianSternVukotic/hr-tax-formal – licence MIT, created 2026-12-10, last commit 2026-12-23, 1843 commits, 1 stars
- **Replication:** Lean not pinned at the root (Lean model in lean/); Mathlib: no. Build: Python tools; data from a release. Status: no CI runs on GitHub. Verdict: mostly a model-based review; Lean covers only a tax and contributions model.
- **Techniques:** llm-extraction (Reviewer and adjudicator models read bylaws against laws); source-fidelity (Every quote checked by script against the published act); calc-properties (Lean model of personal taxation and contributions)
- **Approach (B+V, L3):** Hierarchy-of-norms review: one model reads bylaws against their law and reports conflicts with quotes; a stronger model tries to refute each finding from the official texts; quotes checked by script. Separately, a Lean model of personal taxation and contributions. EU-law findings marked unsure where EU texts were not checked.
- **To do:** Open lean/ to see what the tax model proves; read REPORT.md for counts.
- First seen 2026-12-10, last checked 2026-12-10.
