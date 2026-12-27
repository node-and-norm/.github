<h1><img src="https://raw.githubusercontent.com/node-and-norm/.github/main/assets/brand/current/banner.png" alt="Node &amp; Norm — Independent research on human control in AI" width="1000"></h1>

Node & Norm is Mark Julius Banasihan’s independent research program in AI governance and assurance. It studies [practical human control](https://nodeandnorm.org/research/#evidence). Who can still change an AI-assisted decision? How can a reviewer reconstruct it? What does the institution owe the person affected?

## Start here

[Research focus](#research-focus) · [Current study](#featured-study) · [Seven essays](#seven-essays) · [Repository directory](#repository-directory) · [Releases and citation](#releases-and-citation) · [Research practice](#research-practice)

## Research focus

**[Revocation in delegated AI systems](https://nodeandnorm.org/research/revocation/)**

An AI agent can agree to stop while another service still holds the original instruction. When can a person withdraw permission in time to change what that service does?

The first study, [Revocation in Delegated AI Workflows](https://github.com/node-and-norm/revocation-delegated-workflows), tested one handoff. A worker had one chance to save a summary. Each of six schedules ran once directly and once through LangGraph. All 12 runs used scripted software and a local database.

- **[Essay 03](https://nodeandnorm.org/research/revocation/essay/) opens with two stop requests.** A relay acknowledged both. Neither requester received confirmation during the test. The database blocked one save and allowed the other.
- **[The 34-second film](https://nodeandnorm.org/research/revocation/#study-film) follows a different pair.** Both requesters received confirmation that permission had ended. In one case, the database blocked the save. In the other, the worker had already saved the summary.

[Compare all six schedules](https://nodeandnorm.org/research/revocation/essay/#schedules) to see what the database adds to the message history. The completed experiment used no live AI agents. These fixed schedules cannot tell us how often a stop would work in practice.

**[Proposed next study](https://nodeandnorm.org/research/revocation/#next)** · Does the stop hold if the worker tries again? Would a record of every attempt help a reviewer decide in time? The [proposed 2027–2031 research direction](https://nodeandnorm.org/research/revocation/#agenda) extends those questions across services and organizations.

## Featured study

**[Human Control & Civilian Protection](https://nodeandnorm.org/research/human-control-civilian-protection/)**

After Stanford Medicine revised its vaccine list, did each resident left off the first list receive a timely offer? The public totals leave that question open. What would it take to follow a correction all the way to the person affected?

In [six separate simulations at a fictional clinic](https://nodeandnorm.org/research/human-control-civilian-protection/#evidence), a reviewer can trace changes to a water delivery schedule. The schedule alone cannot show that water reached the clinic.

## Seven essays

| Essay in [homepage](https://nodeandnorm.org/) order | What to look for |
| :--- | :--- |
| [01 · When an institution causes harm. What does it owe?](https://nodeandnorm.org/research/institutional-responsibility-repair/) | Michigan reimbursed a family $6,000. They still needed a co-signer to rent a home. What would count as repair? |
| [02 · When should a good answer fail?](https://nodeandnorm.org/cdfi-essay.html) | Two answers about the Eucharist scored 40 and 94. Which scoring rule capped the first answer, and was it justified? |
| [03 · You asked it to stop. Did it?](https://nodeandnorm.org/research/revocation/essay/) | Compare two cases where the worker saved the summary. Which record shows that someone tried to stop one of those saves? |
| [04 · A Human Was in the Loop. Could They Change the Decision?](https://nodeandnorm.org/essay.html) | In Tempe, an operator took steering control 0.02 seconds before impact. When could the operator first have intervened? |
| [05 · When two reviewers read the same decision.](https://nodeandnorm.org/hit-essay.html) | Two reviewers agreed on all seven judgments. How did they account for the patient’s successful appeal? |
| [06 · An institution acts. What can it explain?](https://nodeandnorm.org/gdi-essay.html) | Kenwood High School canceled an alert. Police still arrived. How far did the cancellation travel? |
| [07 · What does a conditional approval require?](https://nodeandnorm.org/rgds-essay.html) | Two illustrative records allow work to proceed. Which one requires a signature before filing? |

## Where the evidence stops

<picture>
  <source media="(max-width: 600px)" srcset="https://raw.githubusercontent.com/node-and-norm/.github/main/profile/assets/program-structure-mobile.svg">
  <img src="https://raw.githubusercontent.com/node-and-norm/.github/main/profile/assets/program-structure.svg" alt="The program includes the completed local Revocation study, documentary methods, decision records and domain research. Each project has its own evidence limits." width="1000">
</picture>

The [project comparison](https://nodeandnorm.org/research/#comparison) covers eight projects. Seven have companion essays. The Control Evidence Corpus has a separate [clinic study](https://nodeandnorm.org/research/human-control-civilian-protection/). A public case can illustrate a research question without showing that the institution used or validated the method.

| Evidence | Recorded | Open |
| :--- | :--- | :--- |
| Method or specification | 8 of 8 projects | 0 |
| Cases or records | 6 of 7 | 1 |
| Agreement or software checks | 4 of 7 | 3 |
| Independent replication | 0 of 7 | 7 |
| Effect in practice | 0 of 8 | 8 |

The [chapter on institutional responsibility](https://nodeandnorm.org/research/#poenitentia) makes a moral argument. It falls outside the three rows that count seven projects. No project has yet established better outcomes in a working institution. Further work on the [seven projects outside revocation](https://nodeandnorm.org/research/#open-questions) is paused.

## Repository directory

The [eight project records](https://nodeandnorm.org/research/#projects) include the published chapter *Poenitentia institutionum*. Its manuscript archive remains private. The public repositories below cover the other seven projects and three supporting resources.

| Project | Evidence in the repository | What remains open |
| :--- | :--- | :--- |
| [Revocation in Delegated AI Workflows](https://github.com/node-and-norm/revocation-delegated-workflows) | Across 12 scripted runs, the database blocked all six saves attempted after permission ended and allowed all six while it was active. | Independent replication, behavior with live agents and whether the stop holds on a retry |
| [Trust, Autonomy, and Evidence (TAE)](https://github.com/node-and-norm/trust-autonomy-evidence) | One researcher reassessed three historical cases. The reassessment left all three unresolved. | Agreement across reviewers and transfer to contemporary AI systems |
| [Human Influence Telemetry (HIT)](https://github.com/node-and-norm/human-influence-telemetry) | Two reviewers agreed on seven judgments in one case under earlier rules. | Reliability across cases. The current candidate protocol prohibits scoring. |
| [Governed Decision Intelligence (GDI)](https://github.com/node-and-norm/governed-decision-intelligence) | Decision record specification and software checks for structure, routing and receipt integrity | Factual accuracy and reviewer understanding. The [interoperability contribution](https://github.com/ScopeBlind/agent-governance-testvectors/pull/7) remains under review. |
| [Regulated Gate Decision Support (RGDS)](https://github.com/node-and-norm/rgds) | Conditional approval format, validation tools and six illustrative records | Regulatory acceptance and effects on actual work |
| [Catholic Doctrinal Fidelity Index (CDFI)](https://github.com/node-and-norm/cdfi-framework) | Provisional scoring rules, sources and a calculator for SAICRED | Reconciling the rules with the calculator and obtaining qualified theological review |
| [Control Evidence Corpus (CEC)](https://github.com/node-and-norm/control-evidence-corpus) | A record structure and three written demonstrations. The [six clinic runs](https://nodeandnorm.org/research/human-control-civilian-protection/#evidence) form a separate study. | Independent coding, reliability and empirical evaluation |

**Supporting resources**

- [Applied AI Research Translator](https://github.com/node-and-norm/applied-ai-research-translator) traces research claims into tasks and decisions. The examples leave institutional benefit untested.
- [RGDS Independent Study](https://github.com/node-and-norm/rgds-independent-study) explores decision records in drug development. Its quantitative claims still require supporting records and review.
- [AI Assistance Governance](https://github.com/node-and-norm/rgds-ai-governance) documents AI participation and the human basis for a decision. Field evaluation remains open.

## Selected publications

**Preprint**

Mark Julius Banasihan. [From Formal Authority to Practical Human Control: A traceable method for reconstructing human control in automated decisions](https://doi.org/10.5281/zenodo.24061609). Zenodo, November 8, 2026. The [software release](https://github.com/node-and-norm/trust-autonomy-evidence/releases/tag/v0.18.0) has its own citation. [Read Essay 04](https://nodeandnorm.org/essay.html).

**Book chapters**

Jane F. Adolphe and Łukasz Mirosław edited [*AI and the Catholic Perspective*](https://enroutebooksandmedia.com/books/aiandthecatholicperspective/), published by En Route Books and Media in 2026. The December 14 paperback carries ISBN 9798888707203.

- **Part IV.** Naveen Kumar Puppala, Mark Julius Banasihan, and Filip Ponulak, PhD. “Can You Trust AI with Your Faith? Introducing SAICRED: A Standard for Assessing AI for Catholic Reliability and Doctrinal Fidelity.” [Essay 02](https://nodeandnorm.org/cdfi-essay.html) · [CDFI scoring rules](https://github.com/node-and-norm/cdfi-framework)
- **Part VI.** Mark Julius Banasihan. “Poenitentia institutionum: Prudence, Responsibility, and Institutional Repentance in the Age of Artificial Intelligence.” [Essay 01](https://nodeandnorm.org/research/institutional-responsibility-repair/) · [Research overview](https://nodeandnorm.org/research/#poenitentia)

Cite the published volume for the chapters. Essays 01 and 02 are companion pieces.

## Review and reuse

Read the repository's limits, protocol status and source records before attempting a study. A public repository or research question is not permission to begin participant recruitment, scoring or a new experiment. Code checks, documentary review and independent empirical validation answer different questions.

For a reproducible software check, record the commit, environment, command and expected output specified by that repository. Preserve unexpected results and unresolved findings. Report issues in the relevant repository without uploading confidential records.

## Releases and citation

Cite the specific work and version you used. The November 18 Revocation archive preserves the software. The [November 24 review](https://nodeandnorm.org/research/#current-study) examined the saved records without adding runs.

| Work | Retained version | Citation record |
| --- | --- | --- |
| Revocation in Delegated AI Workflows | [Experimental software archive, November 18, 2026](https://github.com/node-and-norm/revocation-delegated-workflows/releases/tag/research-archive-2026-11-18) | [Software citation](https://github.com/node-and-norm/revocation-delegated-workflows/blob/main/CITATION.cff) · [Essay 03, November 24, 2026](https://nodeandnorm.org/research/revocation/essay/) |
| Trust, Autonomy, and Evidence | [Software v0.18.0](https://github.com/node-and-norm/trust-autonomy-evidence/releases/tag/v0.18.0) | [CITATION.cff](https://github.com/node-and-norm/trust-autonomy-evidence/blob/main/CITATION.cff) |
| Human Influence Telemetry | [Software v0.6.7](https://github.com/node-and-norm/human-influence-telemetry/releases/tag/v0.6.7) | [CITATION.cff](https://github.com/node-and-norm/human-influence-telemetry/blob/main/CITATION.cff) |
| Governed Decision Intelligence | [v3.0](https://github.com/node-and-norm/governed-decision-intelligence/releases/tag/v3.0) | [CITATION.cff](https://github.com/node-and-norm/governed-decision-intelligence/blob/main/CITATION.cff) |
| Control Evidence Corpus | [Development v0.3.0-dev](https://github.com/node-and-norm/control-evidence-corpus/releases/tag/v0.3.0-dev) | [CITATION.cff](https://github.com/node-and-norm/control-evidence-corpus/blob/main/CITATION.cff) |
| Regulated Gate Decision Support | [Implementation v2.0.1](https://github.com/node-and-norm/rgds/releases/tag/v2.0.1) | [CITATION.cff](https://github.com/node-and-norm/rgds/blob/main/CITATION.cff) |
| Catholic Doctrinal Fidelity Index | [Archived v1.5](https://github.com/node-and-norm/cdfi-framework/releases/tag/v1.5) | [CITATION.cff](https://github.com/node-and-norm/cdfi-framework/blob/main/CITATION.cff) |

CEC also retains a separate [Catholic-pilot v0.4.1-dev prerelease](https://github.com/node-and-norm/control-evidence-corpus/releases/tag/catholic-pilot-v0.4.1-dev). That disclosure/readability update does not replace the infrastructure version above or establish a new experiment.

## Research practice

[Mark Julius Banasihan](https://nodeandnorm.org/about) is responsible for the research judgments and published conclusions. [His authorship statement](https://nodeandnorm.org/about/research-integrity/#human-authorship) explains how he works with AI. Each essay links to its own disclosure below the byline. Consult the [AI-use statement](https://nodeandnorm.org/about/research-integrity/#ai-use) and the review records in each repository to distinguish AI-assisted checks from independent validation.

OpenAI’s Codex helped draft this profile update and check the essay links, study descriptions and evidence counts.

[About the program](https://nodeandnorm.org/about#mission) · [Research integrity](https://nodeandnorm.org/about/research-integrity/) · [ORCID](https://orcid.org/0009-0001-8121-2878) · [Google Scholar](https://scholar.google.com/citations?user=gpjuvs8AAAAJ) · [Shared visual identity](https://github.com/node-and-norm/.github/blob/main/assets/brand/README.md)
