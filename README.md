<p align="center">
  <a href="https://lszoszk.github.io/lean-law-map/"><img src="og.png" alt="Lean Law Map: a world map of projects that formalise law in Lean 4" width="760"></a>
</p>

# Lean Law Map

[![Site](https://img.shields.io/badge/site-lszoszk.github.io%2Flean--law--map-274fc7)](https://lszoszk.github.io/lean-law-map/)
[![Data: CC BY 4.0](https://img.shields.io/badge/data-CC%20BY%204.0-lightgrey)](https://creativecommons.org/licenses/by/4.0/)
<!-- after the first Zenodo release: [![DOI](https://zenodo.org/badge/DOI/10.5281/zenodo.XXXXXXX.svg)](https://doi.org/10.5281/zenodo.XXXXXXX) -->

A map of who formalises law, legal rules or legal reasoning in [Lean 4](https://lean-lang.org): which jurisdiction and corpus, what code is published, whether it can be replicated, which approach it takes, and how much attention it gets on X and GitHub. A few established approaches outside Lean, such as [Catala](https://catala-lang.org), are kept as reference points; they are not a survey of that wider field.

**Browse it: <https://lszoszk.github.io/lean-law-map/>** (map, filters, search, one panel per project, and the synthesis).

**Last update: 15 December 2026 (afternoon).** 294 entries, 69 countries, 281 repositories, 197 X threads.

## Where to start

| File | What |
|---|---|
| [SYNTHESIS.md](SYNTHESIS.md) | The short answer: which routes exist, where projects converge and diverge, what is missing. Rewritten at each update. |
| [index.html](index.html) | The site itself, one self-contained page (no external UI libraries or fonts; uses cookie-free GoatCounter and opt-in Google Analytics), generated from `log.json` and `SYNTHESIS.md`. |
| [LOG.md](LOG.md) | One section per project, grouped by route. Generated from `log.json`. |
| [log.json](log.json) | The data: one entry per project, with the schema at the top. |
| `stats.json`, `spotted.json` | GitHub counters and CI status of each repository, and repositories found by search but not yet read. A separate job refreshes both every six hours. |
| [CITATION.cff](CITATION.cff) | Citation data (GitHub shows it under *Cite this repository*). |
| `repos/` | One JSON per inspected repository: licence, last commit, Lean toolchain, dependencies, file counts, CI results, and a short excerpt of the README. |

## Use the data

All entries are in `log.json` (one object per project, with the schema at the top of the file), so they can be read directly from GitHub, for instance in Python:

```python
import json, urllib.request

url = "https://raw.githubusercontent.com/lszoszk/lean-law-map/main/log.json"
log = json.load(urllib.request.urlopen(url))
green = [e["id"] for e in log["entries"] if e["replication"].get("ci") == "green"]
print(len(log["entries"]), "entries,", len(green), "with a green Lean build in CI")
```

or with `jq` (here the titles of all projects on route A):

```bash
jq -r '.entries[] | select(.approach.route == "A") | .title' log.json
```

## How to read an entry

<details>
<summary>Routes, levels, replication, scores, techniques and faults</summary>

- **Route** is the approach. A: a structural reference layer (sections and cross-references as Lean data, the kernel checks that references resolve). B: executable rule models with proofs about outcomes. C: legal-reasoning frameworks (deontic, defeasible, open texture). D: logic metatheory. E: reference points outside Lean, such as Catala (drawn as outlines on the map and not ranked by Attention). A non-Lean project is added only when a source in scope compares it directly with work in Lean. V: commentary, no code.
- **Level** is the highest rung actually proved in Lean on Bommarito's ladder: L0 source text, L1 outline and cross-references, L2 typed quantities, dates and definitions, L3 executable rules, L4 judgment and legal weight.
- **Replication** says what can be read without building: the pinned Lean toolchain, the use of Mathlib, the build instructions and what GitHub Actions reports. Nothing here was built locally. `replication.ci` is `green`, `failing`, `none` (repository without a Lean build in CI), `no_repo` or `na`.
- **Popularity**: each X thread carries replies, reposts, likes, bookmarks and views as shown on the thread's page; each repository carries stars, forks, watchers, open issues, commits and contributors. An entry's X figure on the map is the sum over the threads logged for it.
- **Scores** (0–100) size the circles by default. *Uptake* (GitHub) weighs forks and contributors twice, stars once and watchers half; *Buzz* (X) weighs reposts twice, bookmarks and likes once, replies and views half. Each counter is log-scaled against a cap, as in the [OpenSSF criticality score](https://github.com/ossf/criticality_score), so no single counter dominates. *Attention* = 65% Uptake + 35% Buzz: taking up code costs more than a click, and stars can be bought. The page footer gives the caps.
- **How fast it grew**: a cumulative line of projects by the date their repository was created (or their first post), from September 2026, with a hover for the projects added each day. It follows the filters, so it can show, for example, when one technique took off.
- **Techniques tab**: 16 techniques in four families (structure and references, executable rules, legal reasoning, trust and evidence), each with what it does and the projects that use it (280 tagged from their README and code; hover a project for the evidence). A technique filter sits on the main filter bar.
- **Quality bars** (since 12 December 2026): the map shows by default only *Checked* projects (an open licence and a verified Lean build: a build that passes in GitHub Actions or, for builds too large for CI, a documented full build of the current version). Nothing is removed: the Projects table keeps every entry and lists the rest in a waiting room, each with what it still needs. Other bars: *Everything*, *Open and active*, and the *Lean registry rule* of [Reservoir](https://reservoir.lean-lang.org/inclusion-criteria). Licences, stars and builds are re-read every six hours, so projects move up by themselves; a newly found CI run is checked against the CI rules before it counts.
- **Faults tab** (audits of 154 entries): corpus size, cross-references checked, faults the project says Lean proves, faults it confirmed as genuine, and faults found only by reading, copied from each project's README and not re-run. The rate per 1,000 references is given only for route A. It mostly reflects how each project parses and counts (Hungary's 326 and Ontario's 134 are largely extraction artefacts, by the projects' own account), not the quality of the law. Grouping by country shows the range of rates, never a total, because several projects cover the same law.
- **Licence** is read from the repository's LICENSE file.

</details>

## How the map is made

The scan runs twice a day (at 08:00 and 20:00 CET). An AI agent (Claude, by Anthropic) works under fixed instructions: it searches X and GitHub with the same queries at each run, reads each new repository (README, LICENSE, Lean toolchain and CI results) and drafts the entry, its audit figures and its technique tags, while the counters come from the GitHub API and from the public pages of the posts. Nothing is built locally, and the figures of each project are copied from its README. On 10 December 2026 a second, independent AI review re-read the 85 entries then on the map against their sources; each of its claims was checked at the source, and 22 entries were corrected (commit 452323e). One entry, `iccpr-lean`, is my own project; the map labels it as such and does not rank it.

## Sources and limits

The entries come from public X posts and public GitHub repositories, found by keyword and language search on both, and cross-checked against the [Legalese list of legal formalisations](https://github.com/legalese/legal-formalization-resources). The map is still a sample and not a census: most new projects appear on GitHub without any post. X content is stored as post URLs, authors, dates, counters and short notes in my own words. Country shapes on the map are from Natural Earth (public domain).

Missing projects, newer figures and corrections are welcome: open an [issue](https://github.com/lszoszk/lean-law-map/issues/new). The panel of each project on the site has a link that opens an issue already filled in for that entry.

## Credits

The categories of this map owe much to the work of others. The levels L0–L4 come from Michael Bommarito's essay [*What it would mean to compile the law*](https://michaelbommarito.com/blog/compiling-the-law/). The split of faults by type, the sample checks and the mark for a fault in which a real person or body stands follow Dylan Bourgeois's [*Checked, not compiled: putting French law through a proof assistant*](https://dtsbourg.me/en/articles/checked-not-compiled) (10 December 2026), which asks of every gap whether anyone can stand in it. Rahul Matthan's [*A Lean for Law*](https://rahulmatthan.com/ex-machina/2026/506.-a-lean-for-law/) is the main point of reference for the remarks on legal judgment (level L4), while the log-scaled counters behind the scores follow Rob Pike's OpenSSF [criticality score](https://github.com/ossf/criticality_score). Last but not least, route A, as well as the map itself, start from the design which Lexifina described in [*Logical errors in US law*](https://lexifina.com/blog/logical-errors-in-us-law).

## How to cite

The map changes twice a day, so please give the date of the version you used (the date of the last update is at the top of the site):

> Szoszkiewicz, Ł. (2026). *Lean Law Map: a world atlas of law in Lean 4* (updated 12 December 2026) [Data set]. https://lszoszk.github.io/lean-law-map/

```bibtex
@misc{szoszkiewicz2026leanlawmap,
  author       = {Szoszkiewicz, {\L}ukasz},
  title        = {Lean Law Map: a world atlas of law in {Lean} 4},
  year         = {2026},
  howpublished = {\url{https://lszoszk.github.io/lean-law-map/}},
  note         = {Data set, CC BY 4.0, updated 12 December 2026}
}
```

## Licence

The data and texts of this map (`log.json`, `LOG.md`, `SYNTHESIS.md`, `stats.json`, `spotted.json`, the inspection snapshots in `repos/` and the texts on the site) are licensed under [Creative Commons Attribution 4.0 International (CC BY 4.0)](https://creativecommons.org/licenses/by/4.0/). Please cite as given under *How to cite* above. The short README excerpts quoted in `repos/` remain under the licences of the projects they come from, and country shapes are from Natural Earth (public domain).
