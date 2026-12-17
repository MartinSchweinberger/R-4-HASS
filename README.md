# Quantitative and Reproducible Research with R in the Humanities

**Blockseminar at Ludwig-Maximilians-Universität München**
Course number 14186 · Winter semester 2026/27
Instructor: Martin Schweinberger (University of Queensland)

Dates: **18–19 December 2026** and **8–9 January 2027**
Room: **Geschwister-Scholl-Platz 1 (C) / C 022** (Hauptgebäude der LMU) — same room all four days
Time: **10:00–16:00** daily (as listed in LSF)

Published book: <https://martinschweinberger.github.io/R-4-HASS/>

---

## About this course

An intensive, hands-on introduction to R for linguists and humanities
researchers. By the end of the four days you will have:

- A working R / RStudio setup, a public GitHub repository, and the skills
  to maintain both
- Confidence importing, cleaning, and visualising linguistic data
- Working knowledge of core text analytics methods — concordancing,
  frequency, collocation, part-of-speech tagging, and network graphs
- An introduction to the main statistical models used in modern corpus
  linguistics (mixed-effects models and conditional inference trees)
- A reproducible Quarto document, hosted as a public website on GitHub
  Pages, that you can use as the template for your Prüfungsleistung

The course is **practice-oriented**. Short conceptual intros followed by
you working on your own machine, then I demonstrate, then you apply what
you've seen. Expect to spend most of each day with your hands on the
keyboard.

---

## Four-day timeline

| Day   | Date         | Focus                                 | Topics covered                                                                                      |
|-------|--------------|---------------------------------------|-----------------------------------------------------------------------------------------------------|
| Day 1 | Fri 18 Dec   | Foundations                           | RStudio, projects, packages · Git & GitHub · data types & import · `dplyr` · first `ggplot2`         |
| Day 2 | Sat 19 Dec   | Text analytics                        | String processing · regular expressions · quanteda workflow · concordancing · frequency · collocation & network graphs · part-of-speech tagging |
| Day 3 | Fri 8 Jan    | Statistics and modelling              | Descriptive statistics · regression concepts · mixed-effects models · conditional inference trees   |
| Day 4 | Sat 9 Jan    | Reproducible publishing               | Quarto documents · rendering · GitHub Pages · publishing your own research website                  |

### Daily structure

Each day runs **10:00–16:00** (eight academic hours of 45 minutes,
six clock hours), with two short breaks and a lunch break. These are
the official times as listed in LSF.

Total contact time across the four days: 32 academic hours.

---

## Before Day 1 — what you need to do

### 1. Install the software (all free and open source)

Install, in this order:

1. **R** (latest version) — <https://cran.r-project.org/>
2. **RStudio Desktop** — <https://posit.co/download/rstudio-desktop/>
3. **Quarto** — <https://quarto.org/docs/get-started/>
4. **Git** — <https://git-scm.com/downloads> (make sure to tick "add to PATH" during installation on Windows)
5. **A free GitHub account** — <https://github.com/>

### 2. Install the R packages

Open RStudio and run this once in the Console:

```r
install.packages(c(
  # Core tidyverse and workflow
  "tidyverse", "here", "readxl", "writexl",
  "flextable", "knitr", "rmarkdown", "checkdown",

  # Visualisation
  "scales", "RColorBrewer", "viridis",

  # Statistics
  "e1071", "car", "effectsize", "broom", "report", "performance",

  # Mixed-effects models
  "lme4", "lmerTest", "MuMIn", "sjPlot",

  # Tree-based models
  "partykit", "ggparty", "party", "Hmisc",

  # Text analytics
  "quanteda", "quanteda.textstats", "quanteda.textplots",
  "tidytext", "tokenizers", "gutenbergr", "tm", "udpipe",

  # Data formats
  "jsonlite", "xml2"
))
```

This takes 15–30 minutes depending on your connection. Run it the day
before, not on the morning of Day 1.

### 3. Create your course project

In RStudio: **File → New Project → New Directory**, name it `R-4-HASS`,
save it somewhere you'll find again.

### 4. Have your laptop charged and ready

You will spend four full days on your own laptop. Bring a charger. If
your laptop is on an institutional lockdown (university-managed,
corporate security), check in advance that you have administrator
rights to install software.

### 5. Troubleshooting

If any installation fails: email me (see **Contact** below) with the
specific error message. Don't arrive on Day 1 with it still broken —
Day 1 is tight and I can't individually debug setup issues for everyone
during class.

---

## The course book

The course has a dedicated online book covering every topic in detail:

**<https://martinschweinberger.github.io/R-4-HASS/>**

| Chapter | Topic                                               | Primary day   |
|---------|-----------------------------------------------------|---------------|
| 1       | Introduction to R and RStudio                       | Day 1         |
| 2       | Working with Data in R                              | Day 1         |
| 3       | String Processing                                   | Day 2         |
| 4       | Regular Expressions                                 | Day 2         |
| 5       | Data Cleaning and Tables                            | Day 1         |
| 6       | Data Visualisation with `ggplot2`                   | Day 1         |
| 7       | Statistics: Inferential Tests and Regression        | Day 3         |
| 8       | Mixed-Effects Models (incl. Conditional Inference Trees) | Day 3    |
| 9       | Text Analysis (Corpus Methods)                      | Day 2         |
| 10      | Reproducible Research and Publishing                | Day 4         |

### How to use the book

- **During the course:** the book is your reference. We won't read it
  cover-to-cover in class; instead, each session covers key points and
  you follow up in the book for depth.
- **Before each day:** skim the relevant chapters. Full reading is not
  required — a 15-minute browse of the headings and intro of each
  chapter is enough.
- **Between the two blocks** (19 Dec → 8 Jan): if you want extra prep,
  Chapter 7 (statistics) before Day 3 pays off.
- **After the course:** the book is your reference for your
  Prüfungsleistung.

---

## Data for the course

Corpus and example data will be distributed on **USB stick** on Day 1
(copyright restrictions mean they cannot be shared online). You will
copy the files into the `data/` folder of your `R-4-HASS` project.

Public datasets referenced in the book (e.g. Alice in Wonderland via
`gutenbergr`) can be downloaded directly from R without a USB.

---

## Assessment (Prüfungsleistung)

Your Prüfungsleistung is determined by the **module code** under which
you registered this seminar in LSF — not by personal preference. Use
the summary table below to find which format applies to you, then read
the matching task description in **[`TASK_DESCRIPTIONS.md`](TASK_DESCRIPTIONS.md)**
for the full specification, recommended structure, and marking sheet.

Verify the format for your module independently with your own
Prüfungsamt. The specifications reflect the current PStOs as
confirmed by the LMU Studierendensekretariat (Philipp Handl, November
2026), but Prüfungsordnungen vary and you remain responsible for
checking your own registration.

### Summary table — module to format

| Module                         | Format         | Length (pure text, without spaces) |
|--------------------------------|----------------|-----------------------------------|
| **P 12.2** (Lehramt Gymnasium) | Hausarbeit     | 34,000–51,000                     |
| **WP 2.1** (MA English Studies) | Essay         | 9,000–12,000                      |
| **WP 7.1** (MA English Studies) | Dokumentation | 22,500–30,000                     |
| **WP 18.1** (MA English Studies) | Dokumentation | 22,500–30,000                   |
| **WP 24.1** (MA English Studies) | Dokumentation | 5,000–7,500                     |
| **WP 25.1** (MA English Studies) | Dokumentation | 9,000–12,000                    |
| **WP 27.1** (MA English Studies) | Dokumentation | 5,000–7,500                     |
| **WP 32.1** (MA English Studies) | Dokumentation | 22,500–30,000                   |
| **WP 33.1** (MA English Studies) | Thesenpapier  | 3,000–6,000                      |
| **WP Ang 2.1** (GGSP)           | Essay          | 9,000–12,000                     |
| **WP Ang 3.1** (GGSP)           | Dokumentation  | 22,500–30,000                    |
| **WP Ang 5.1** (GGSP)           | Dokumentation  | 22,500–30,000                    |
| **WP Ang 6.1** (GGSP)           | Dokumentation  | 9,000–12,000                     |
| **WP Ang 7.1** (GGSP)           | Dokumentation  | 22,500–30,000                    |
| **WP Ang 8.1** (GGSP)           | Dokumentation  | 5,000–7,500                      |

### Formats in one sentence each

- **Hausarbeit** — traditional academic research paper (PDF, with R code as appendix or linked GitHub repository).
- **Dokumentation** — reproducible Quarto document delivered as a public GitHub repository with rendered HTML.
- **Thesenpapier** — short argumentative paper (three to five theses with justifications), written in Quarto and rendered.
- **Essay** — focused academic essay with embedded R analysis, written in Quarto and rendered.

**Full task descriptions, recommended structures, and marking sheets are in [`TASK_DESCRIPTIONS.md`](TASK_DESCRIPTIONS.md).**

### How character counts work

All character counts above are **pure prose text, without spaces**, and
exclude:

- Table of contents and bibliography
- Code chunks, output, and figures
- Footnotes

In Word: `Review → Word Count → Characters (no spaces)`.
For Quarto-rendered documents, the easiest check is to paste the prose
into a text editor and count characters without spaces.

Mild tolerance applies in either direction (roughly ±5%), but
substantial under- or overshooting will affect the marking.

### Submission — for all four formats

By email **from your LMU campus address** (`@campus.lmu.de`) to
**m.schweinberger@uq.edu.au**.

Subject line format (exactly):

```
LMU final assessment FIRST NAME LAST NAME
```

**Deadline: 31 March 2027.**

LMU requires all exam-related correspondence to use your campus email.
Submissions sent from private email addresses (Gmail, Yahoo, GMX,
university alumni addresses, etc.) may not be accepted. Use your
`@campus.lmu.de` address for the submission and for any related
follow-up.

---

## How this repository is organised

```
R-4-HASS/
├── chapters/              # The book chapters (one .qmd per chapter)
├── data/                  # Example data (populate from USB on Day 1)
├── docs/                  # Rendered book (what GitHub Pages serves)
├── workshop/              # Day-by-day student workbooks
├── _quarto.yml            # Book configuration
├── index.qmd              # Book landing page
├── references.bib         # Bibliography
├── TASK_DESCRIPTIONS.md   # Full Prüfungsleistung specifications
└── README.md              # This file
```

You don't need to clone this repository — the book is readable online.
If you want to clone it (to read offline, or to copy a code example):

```bash
git clone https://github.com/MartinSchweinberger/R-4-HASS.git
```

Your own project (which you create fresh on Day 1) will live in a
separate folder with the same name `R-4-HASS`, in your own GitHub
account.

---

## Getting help

### During the Blockseminar

Raise your hand. If you're stuck, chances are at least two other people
are stuck on the same thing.

### Between sessions and after the course

Email **m.schweinberger@uq.edu.au** with `LMU` at the start of the
subject line (e.g. `LMU — question about mixed-effects models`).

For exam-related correspondence use your LMU campus address
(`@campus.lmu.de`) — see the Assessment section above.

Note that I am based in Australia (UTC+10) outside the Blockseminar
weekends, so expect a timezone delay in replies.

### Where to search first

Before emailing:

1. The relevant book chapter
2. `?function_name` in R (built-in help)
3. The LADAL tutorial that chapter is based on: <https://ladal.edu.au/>
4. Stack Overflow with the `[r]` tag

---

## Common first-day problems

| Symptom                                          | Fix                                                                 |
|--------------------------------------------------|---------------------------------------------------------------------|
| `Error: could not find function "..."`           | Load the package: `library(pkg)`; install if missing                |
| `object '...' not found`                         | Run the code that creates it first                                  |
| `cannot open file '...'`                         | Check `getwd()`; use `here::here()`                                 |
| `git: command not found`                         | Reinstall Git with "add to PATH" option                             |
| No Git tab in RStudio                            | Tools → Project Options → Git/SVN, then restart RStudio             |
| Weird characters (Mßller instead of Müller)      | Encoding issue — specify UTF-8 at import time                       |

---

## Credits and licensing

The course material in this repository is adapted from tutorials
published by the **Language Technology and Data Analysis Laboratory
(LADAL)** at the University of Queensland: <https://ladal.edu.au/>

Original LADAL tutorials by Martin Schweinberger and collaborators;
adaptation for the LMU Blockseminar also by Martin Schweinberger. See
individual chapters for attribution notes.

Licence: CC BY-SA 4.0 for text content; MIT for code.

---

**See you in C 022.**
