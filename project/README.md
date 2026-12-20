# Term Project: Research Paper

The project is an original research study in machine learning or deep learning, written up as a conference-style research paper. It must make an academic contribution: a new or substantially modified method, a new empirical finding, a new dataset or benchmark, or a carefully argued negative result. Applying a known model to a new dataset is not enough on its own. Work alone or in pairs; pairs are expected to deliver proportionally more.

## Components

| Component | Share of the course grade | Due | Deliverable |
|---|---|---|---|
| Paper proposal | 10% | 29 Oct (extended from Week 5) | 2-page proposal (PDF) |
| Progress report | 10% | Week 10 (3 Dec) | Draft paper with preliminary results + code repository |
| Presentation | 10% | Slides in the final package (6 Jan 2027); talks on **7 Jan 2027, 10:00–12:00**, online ([Google Meet](https://meet.google.com/nbh-erzf-rsd)) | 5 minutes in total (talk + questions) |
| Final paper & code | 50% | **6 Jan 2027 (Wednesday), 23:59** | 6–8 page paper (PDF) + reproducible code |

**Final package:** paper, code and slides are submitted together as **one .zip** (assignment **FINAL** on the [submission portal](https://yunus.hacettepe.edu.tr/~hakanemekci/submit/)) by **6 January 2027, 23:59**: `paper.pdf`, `code/` (with README and `uv.lock`), `slides.pdf`.

Deadlines are 23:59 Turkey time on the date shown. The proposal counts separately (10%); the remaining three components make up the 70% project grade, which is given as **one grade for the final package** (see the rules below).

### Final package rules

- **One .zip, one grade.** The final package receives a single project grade worth **70% of the course grade**, made up of: final paper & code **50%**, presentation **10%**, progress report **10%** (all percentages of the course grade) (the progress report submitted on 3 Dec is graded together with the package). A missing component scores 0 for its part.
- **One submission per pair** (or per student working alone). In a pair, one member uploads the zip on the portal; the first page of the paper lists both names and student numbers. Both members receive the pair's grade. If both upload, the latest upload from the pair is graded.
- **Latest upload counts.** You may re-upload until the deadline; only the newest file is graded.
- **Sharp deadline:** no late submissions for the final package. The portal closes at 23:59 on 6 January 2027, because the presentations are the next morning.
- **Size:** at most 100 MB per zip. Do not include datasets or model weights; give a link and the download/run instructions in the code README.
- **Presentation time:** 5 minutes in total, including questions. The talk is stopped at 5 minutes; material not presented is not graded. Presentation order is announced before 7 January.
- **Missing your slot:** a student or pair who does not present on 7 January without a documented excuse (Hacettepe regulations) receives 0 for the presentation part; the paper and code are still graded.

## 1. Paper Proposal (2 pages)

Two pages plus references in a conference template (NeurIPS, ICML, or IEEE), submitted as a PDF inside a .zip through the [submission portal](https://yunus.hacettepe.edu.tr/~hakanemekci/submit/).

- **Research question and contribution:** the question you are asking, why it matters, and a one-sentence contribution statement: what will be new compared with the closest prior work.
- **Related work:** at least 8 papers, at least 5 of them peer-reviewed. Name the 2–3 closest works and the gap your study fills.
- **Data:** source, size, license, and how you will access it.
- **Method:** strong baselines, the approach you will compare against them, and the ablations you plan.
- **Evaluation:** metrics, a leakage-free validation strategy, and how you will compare models statistically.
- **Timeline and risks:** milestones through the final submission, and what you will do if the main plan fails.
- **Target venue (recommended):** a conference or workshop where the work could be submitted.

**Scope:** the study must use the ML/DL methods of this course (e.g. regularized linear models, tree ensembles, neural networks, model evaluation and selection, interpretation, unsupervised learning, time series, the ML lifecycle).

### Proposal Rubric

| Criterion | Points | What we look for |
|---|---|---|
| Research question and originality | 25 | A clear, testable question and an explicit contribution beyond the closest prior work |
| Related work and positioning | 20 | At least 8 papers (5+ peer-reviewed); the closest works and the gap are named |
| Fit with the course | 10 | Uses the ML/DL methods of this course |
| Method and baselines | 15 | Strong baselines and planned ablations |
| Evaluation design | 15 | Appropriate metrics, leakage-free validation, statistical comparison |
| Data, feasibility and ethics | 5 | Data access and license, compute, ethical issues |
| Timeline and risks | 5 | Realistic milestones and a fallback plan |
| Writing | 5 | Clear, within 2 pages, conference template |

**Minimum bar:** a proposal without a contribution statement and the closest prior work is returned for revision and must be resubmitted within one week.

## 2. Progress Report

A draft of the paper with the introduction, related work, and method written, plus baseline results under a leakage-free validation setup. Include a link to the code repository.

The progress report is graded together with the final package at the end of term (10% of the course grade).

### Progress Report Rubric (10% of the course grade)

| Criterion | Share of the progress report grade |
|---|---|
| Draft sections written (introduction, related work, method) | 40% |
| Baseline results under a leakage-free validation setup | 40% |
| Code repository linked and runnable | 20% |

## 3. Presentation

Motivation, method, main results, and limitations. Each presentation is **5 minutes in total** (talk and questions together); keep to about 4 slides. Presentations are online on **Thursday 7 January 2027, 10:00–12:00** (Turkey time) on Google Meet: https://meet.google.com/nbh-erzf-rsd. Slides are part of the final package due 6 January, 23:59.

### Presentation Rubric (10% of the course grade)

| Criterion | Share of the presentation grade |
|---|---|
| Technical content (question, method, main result) | 40% |
| Clarity of communication and slides | 40% |
| Keeping to time and answering questions | 20% |

## 4. Final Paper

Use a conference template (NeurIPS, ICML, or IEEE), 6–8 pages excluding references.

Expected sections: Abstract · Introduction · Related Work · Method · Experimental Setup · Results · Discussion & Limitations · Conclusion · References · AI-use statement.

Code must reproduce the main results: fixed random seeds, a `README` with run instructions, and a lock file (`uv.lock`). All experiments are tracked in MLflow, and every number in the paper's result tables must trace back to a run ID.

## Final Paper Rubric (paper & code: 50% of the course grade)

| Criterion | Share of the paper & code grade |
|---|---|
| Problem formulation and motivation | 10% |
| Related work and positioning | 10% |
| Methodological soundness | 20% |
| Experimental rigor (baselines, leakage-free validation, statistical comparison) | 20% |
| Analysis and discussion of results and limitations | 15% |
| Writing quality and clarity | 5% |
| Reproducibility & experiment tracking | 10% |
| Venue readiness | 10% |

**Venue readiness:** name a target venue (conference, workshop, or journal) on the first page and follow its template and page limit. The contribution claimed in the abstract and introduction must be supported by your results, and the paper should be submittable after minor revisions. Submitting is encouraged but not required; whether you submit, and whether the paper is accepted, is not graded.
