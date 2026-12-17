# Prüfungsleistung — Task Descriptions

**Course:** Quantitative and Reproducible Research with R in the Humanities
**Blockseminar at Ludwig-Maximilians-Universität München · WiSe 2026/27**
**Instructor:** Martin Schweinberger (University of Queensland)
**Submission deadline for all tasks: 31 March 2027**

---

## How to use this document

This document contains four task descriptions, one per Prüfungsleistung
format used in this course. Your format is determined by the **module
code** under which you registered this seminar in LSF — not by personal
preference. The summary table in the course README maps modules to
formats. Find your module there, then read the corresponding task
description below.

- **Hausarbeit** — P 12.2 (Lehramt Gymnasium)
- **Dokumentation** — WP 7.1, WP 18.1, WP 24.1, WP 25.1, WP 27.1,
  WP 32.1, WP Ang 3.1, WP Ang 5.1, WP Ang 6.1, WP Ang 7.1, WP Ang 8.1
- **Thesenpapier** — WP 33.1
- **Essay** — WP 2.1, WP Ang 2.1

If you are unsure which module you registered under, check your LSF
*Belegungen* for WiSe 2026/27 before designing your submission. If LSF
does not show it, contact your Studienbüro / Prüfungsamt.

---

## Shared rules (apply to all four formats)

### Submission channel

By email **from your LMU campus address** (`@campus.lmu.de`) to
**m.schweinberger@uq.edu.au**.

Subject line format (exactly):

```
LMU final assessment FIRST NAME LAST NAME
```

LMU requires all exam-related correspondence to use your campus email.
Submissions from private addresses (Gmail, Yahoo, GMX, alumni
addresses) may not be accepted.

### How character counts work

All character counts in the task descriptions below are **pure prose
text, without spaces**, and exclude: table of contents, bibliography,
code chunks, output, figures, footnotes.

In Word: `Review → Word Count → Characters (no spaces)`.
For Quarto-rendered documents, paste the prose into a text editor and
count characters without spaces.

Mild tolerance (±5%) applies. Substantial under- or overshooting
affects the marking.

### Reproducibility

All analyses must be conducted in **R**. Submission must include either
your R code or a public GitHub repository containing it — the exact
form depends on the task. Code that does not run on a clean machine
will lose points under the reproducibility criterion.

### AI and machine translation

Generative AI (ChatGPT, Claude, Copilot, etc.) and machine translation
tools may be used to support your work — for example, to debug code,
suggest wording, or explain unfamiliar concepts. If you use these
tools, **reference each use clearly** in a short "Tools used" note at
the end of your submission. Undisclosed use may constitute academic
misconduct. The analysis, interpretation, and argument must be your
own: AI that generates your entire discussion or chooses your method
for you is beyond "support."

### Extensions

If you are unable to meet the 31 March 2027 deadline for a documented
reason (illness, family emergency), email me before the deadline with
a short justification. Routine requests ("I need more time") will not
be granted.

---

# Task 1: Hausarbeit

**Applies to:** P 12.2 (Lehramt Gymnasium)
**Length:** 34,000–51,000 characters (pure text, without spaces)
**Deliverable:** A single PDF, with R code appended OR linked as a
public GitHub repository
**Deadline:** 31 March 2027

### What this task is

The Hausarbeit is a traditional academic research paper demonstrating
that you can apply quantitative methods — specifically R-based
analysis — to a question in English linguistics or a related area. It
is the longest and most formal of the four Prüfungsleistungen in this
course and is modelled on the research-paper genre you will meet
throughout your Lehramt studies and in the published literature.

### What to do

1. **Pose a research question.** A clear, answerable, empirically
   grounded question in English linguistics, sociolinguistics,
   variationist linguistics, discourse analysis, corpus linguistics,
   or a related area. Avoid questions that cannot be addressed with
   the data available to you.
2. **Situate the question in the literature.** Engage with three to
   eight relevant academic sources and explain how your question
   connects to existing work. You are not writing a literature review
   as an end in itself — prior work is used to frame why your
   question matters and what the field already knows.
3. **Describe your data.** State exactly what dataset(s) you used,
   where they came from, how they were collected, and what their
   limitations are. If you use the course corpora, say which ones. If
   you use your own or publicly available data, give enough
   provenance that someone else could locate the same data.
4. **Analyse the data in R.** Apply at least one quantitative method
   from the seminar — descriptive statistics, visualisation, a
   mixed-effects model, a conditional inference tree, a text-analytic
   method, or a combination. The analysis must be conducted entirely
   in R.
5. **Present results.** Combine prose, tables, and figures. Every
   figure carries a caption and is referenced in the text. Every
   table is legible without recourse to the prose.
6. **Discuss.** Interpret what your results mean for your research
   question. Be explicit about uncertainty, limitations, and what
   your analysis does *not* show.
7. **Submit the code.** Your full R analysis code is submitted either
   as an appendix in the PDF or as a linked public GitHub repository.
   The code must run on someone else's machine.

### Recommended structure

1. Introduction and research question
2. Theoretical background and literature review
3. Data and methods
4. Results (with visualisations and tables)
5. Discussion
6. Conclusion
7. References
8. Appendix: R code (if not linked to GitHub)

### Marking sheet

| Criterion                                      | Weight | Mark (1.0–5.0) |
|------------------------------------------------|--------|----------------|
| Research question and theoretical framing      | 20%    |                |
| Data, method, and R analysis                   | 35%    |                |
| Results and interpretation                     | 25%    |                |
| Academic writing and citations                 | 10%    |                |
| Code reproducibility                           | 10%    |                |
| **Final grade (weighted mean)**                | 100%   |                |

### Notes

- Use a consistent citation style (APA7, Unified style sheet for
  linguistics, or similar). Pick one and stay with it.
- Figures should be publication-quality: informative titles, labelled
  axes, legible fonts, appropriate colour.
- If your laptop cannot handle a large analysis, work with a subset
  of the data and justify the choice in the Data section.
- The Hausarbeit has the largest word budget of the four formats.
  Plan for roughly 40% of your character count to be Data + Analysis
  + Results, with the remaining 60% spread across Introduction,
  Literature, Discussion, and Conclusion.

---

# Task 2: Dokumentation (reproducible Quarto document)

**Applies to:** WP 7.1, WP 18.1, WP 24.1, WP 25.1, WP 27.1, WP 32.1,
WP Ang 3.1, WP Ang 5.1, WP Ang 6.1, WP Ang 7.1, WP Ang 8.1
**Length:** 5,000–7,500 characters, 9,000–12,000 characters, or
22,500–30,000 characters depending on your module (see README)
**Deliverable:** A public GitHub repository with Quarto source and
rendered HTML
**Deadline:** 31 March 2027

### What this task is

The Dokumentation is a **reproducible Quarto document** that walks a
reader through one method from the seminar applied to a worked
example. The emphasis is on the *workflow*: an outside reader should
be able to clone your repository, open the `.qmd`, render it, and
reproduce every number and figure in the document. This is the format
closest to how modern quantitative research is actually shared in
digital humanities and computational linguistics.

### What to do

1. **Pick a method from the seminar.** For example: regular expression
   extraction, concordancing with `quanteda`, a frequency analysis, a
   mixed-effects model, a conditional inference tree, part-of-speech
   tagging with `udpipe`, a Zipfian analysis. One method, done well,
   beats three methods applied superficially.
2. **Choose a dataset** that lets you demonstrate the method on a
   genuine question. Course corpora, your own data, or publicly
   available data (Project Gutenberg, government open data, etc.) are
   all fine. State the data source and provenance clearly.
3. **Write in Quarto.** A single `.qmd` file containing narrative
   prose, R code chunks, and the output of those chunks. The rendered
   HTML is what the reader sees.
4. **Explain your method.** Why this method for this question? What
   assumptions does it make? What are its limitations?
5. **Run the analysis in R.** All computation lives in code chunks in
   the `.qmd`. No separate scripts, no hand-computed numbers.
6. **Interpret the output.** Tables and figures should be discussed in
   prose. A reader should know, after reading your document, what
   your analysis shows and what it does not.
7. **Make it reproducible.** Someone with R, RStudio, and your
   repository should be able to render your document from scratch.
   Test this by cloning your own repository to a fresh folder and
   rendering from zero.
8. **Publish the repository.** Push to GitHub, make it public,
   optionally deploy to GitHub Pages. The submission email includes
   the repository URL.

### Recommended structure

1. Short introduction (motivation, research question or methodological
   focus)
2. Data (description with provenance)
3. Method (explanation and justification)
4. Analysis (R code and output with narrative commentary)
5. Interpretation
6. References

### Repository contents

Your public GitHub repository must contain:

- `index.qmd` — the source Quarto document
- The rendered HTML output (committed to the repo, or deployed via
  GitHub Pages)
- The data file(s), OR clear instructions for how to obtain them if
  they cannot be redistributed (license-restricted, large)
- A `README.md` with your name, the course, and a one-sentence
  description of what the document does

### Marking sheet

| Criterion                                                                  | Weight | Mark (1.0–5.0) |
|----------------------------------------------------------------------------|--------|----------------|
| Method and analysis (appropriateness, correctness, R code quality)         | 40%    |                |
| Reproducibility (anyone can clone and render)                              | 20%    |                |
| Clarity of narrative explanation                                           | 20%    |                |
| Interpretation of results                                                  | 10%    |                |
| Academic form (structure, citations, visualisation quality)                | 10%    |                |
| **Final grade (weighted mean)**                                            | 100%   |                |

### Notes

- Scope the work to your character budget. A 5,000–7,500 character
  Dokumentation is roughly one short chapter; a 22,500–30,000
  character one is roughly a journal-paper equivalent. Choose a
  question and method that fits your budget.
- The code is marked on quality, not volume. Clean, commented, pipe-
  based R is worth more than a long, unstructured script.
- If your dataset is too large or sensitive to share publicly,
  include a representative subset or synthetic version so your
  document can still render.
- "Reproducibility" is checked by me actually cloning and rendering.
  If it does not render on first try, you lose points.

---

# Task 3: Thesenpapier

**Applies to:** WP 33.1 only
**Length:** 3,000–6,000 characters (pure text, without spaces;
excluding bibliography)
**Deliverable:** The rendered document (PDF, Word, or HTML) plus the
`.qmd` source file; by email attachment or linked public GitHub
repository
**Deadline:** 31 March 2027

### What this task is

The Thesenpapier is a short, argumentative discussion paper engaging
with a methodological or substantive issue from the seminar. In
contrast to the Dokumentation and Essay formats, the Thesenpapier is
**argumentative rather than analytical**: it defends a position
through a structured sequence of theses, each a clear claim with a
short justification.

The format is deliberately short. The value lies in sharpness of
argument, not volume.

### What to do

1. **Pick a question or claim** worth arguing about. A methodological
   debate, a theoretical issue, or a practical question arising from
   the seminar. Examples:
   - *Is stopword removal appropriate for sociolinguistic text
     analysis?*
   - *Mixed-effects models versus conditional inference trees in
     variationist corpus studies*
   - *The limits of reproducibility in text-analytics research*
   - *What does "corpus representativeness" mean in the age of web
     scraping?*
2. **Open with a short framing paragraph.** Set the scene: what is at
   stake, why does it matter.
3. **Formulate three to five theses.** Each thesis is a clear,
   defensible claim stated in one or two sentences, followed by a
   one-paragraph justification.
4. **Close with a short reflective paragraph** noting implications,
   open questions, or what further work would settle the issue.
5. **Write in Quarto.** The `.qmd` source file must be included so the
   rendering workflow can be verified. Rendered output can be PDF,
   Word, or HTML.
6. **(Optional)** Include one short R code chunk and one figure
   supporting one of your theses. This is encouraged but not
   required.

### Recommended structure

1. Framing paragraph (1 short paragraph)
2. Thesis 1 (claim + one-paragraph justification)
3. Thesis 2 (claim + one-paragraph justification)
4. Thesis 3 (claim + one-paragraph justification)
5. Optional: Theses 4 and 5
6. Closing paragraph
7. References

### Marking sheet

| Criterion                                           | Weight | Mark (1.0–5.0) |
|-----------------------------------------------------|--------|----------------|
| Clarity and originality of theses                   | 30%    |                |
| Quality of argumentation                            | 30%    |                |
| Engagement with seminar content                     | 20%    |                |
| Quarto document production and rendering            | 10%    |                |
| Academic writing and citations                      | 10%    |                |
| **Final grade (weighted mean)**                     | 100%   |                |

### Notes

- A Thesenpapier is not a mini-essay with headings — the theses are
  the backbone of the argument. Make each thesis an actual claim,
  not a topic ("Stopword removal distorts sociolinguistic analysis
  of style" rather than "Stopwords in sociolinguistics").
- Three strong theses beat five weak ones.
- Engage with at least one seminar reading or method per thesis.
  Blanket claims that could have been made without attending the
  seminar lose points on the "engagement" criterion.
- The character budget is small by design. If you find yourself over
  6,000 characters, cut arguments rather than compress wording.

---

# Task 4: Essay

**Applies to:** WP 2.1, WP Ang 2.1
**Length:** 9,000–12,000 characters (pure text, without spaces;
excluding bibliography, code, output, and figures)
**Deliverable:** The rendered document (PDF, Word, or HTML) plus the
`.qmd` source file; by email attachment or linked public GitHub
repository
**Deadline:** 31 March 2027

### What this task is

The Essay is a focused academic essay on a methodological or
empirical question from the seminar, written in Quarto and supported
by at least one piece of R-based analysis. Unlike the Hausarbeit, it
does not require a full literature review or an elaborate theoretical
framing — the essay is tighter, focused on a single argument supported
by evidence.

### What to do

1. **Formulate a specific argumentative question or thesis.** Not "I
   will describe X" but "Does X behave differently in Y than in Z?"
   or "Method A is better than method B for question C."
2. **Open with the question** and state your thesis up front. Readers
   should know in the first paragraph what you are going to argue.
3. **Discuss the method or issue.** Draw on seminar content and
   relevant literature. This does not need to be exhaustive — aim
   for depth over breadth.
4. **Produce an R analysis that supports your argument.** One
   well-designed analysis is enough. It must be substantive (not a
   token plot) and must bear directly on your thesis.
5. **Interpret the analysis.** What does the result show, and how does
   it support (or complicate) your thesis?
6. **Conclude.** Restate the argument in light of what you found, and
   note any limitations or open questions.
7. **Write in Quarto.** The `.qmd` source file must be included.
   Rendered output can be PDF, Word, or HTML.

### Recommended structure

1. Introduction with thesis
2. Discussion of the method or issue (with references)
3. R analysis (code, output, visualisation)
4. Interpretation and discussion
5. Conclusion
6. References

### Marking sheet

| Criterion                                           | Weight | Mark (1.0–5.0) |
|-----------------------------------------------------|--------|----------------|
| Clarity of argument                                 | 25%    |                |
| Method and R analysis                               | 30%    |                |
| Engagement with seminar content                     | 15%    |                |
| Reproducibility of Quarto workflow                  | 15%    |                |
| Academic writing and citations                      | 15%    |                |
| **Final grade (weighted mean)**                     | 100%   |                |

### Notes

- Treat this as an argumentative essay, not a report. "I ran this
  analysis and here is what it showed" is not enough — the analysis
  must answer the question you set in the introduction.
- One carefully chosen analysis is worth more than three superficial
  ones.
- Reproducibility matters: the `.qmd` must render on my machine with
  the data you supplied or referenced.
- The character budget sits between the Thesenpapier (3k–6k) and the
  Dokumentation (22.5k–30k) — about the length of a long seminar
  paper. Use the room, but do not pad.

---

## Where to get help

- **The course book:** <https://martinschweinberger.github.io/R-4-HASS/>
- **Email:** `m.schweinberger@uq.edu.au` with `LMU` at the start of
  the subject line. I am based in Australia (UTC+10) outside the
  Blockseminar weekends — expect a timezone delay.
- **LADAL tutorials:** <https://ladal.edu.au/>
- **R help:** `?function_name` in the R console, Stack Overflow with
  the `[r]` tag.

Before emailing a question, check the book chapter and the course
README first. If your question is about which format applies to your
module, check LSF before writing.

---

**Good luck. Looking forward to reading your submissions.**
