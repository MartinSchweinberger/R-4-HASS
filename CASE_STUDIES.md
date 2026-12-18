# Case studies for your Prüfungsleistung

**Nine worked examples of the kind of project you can do for your
Prüfungsleistung.** Each shows a research question, the data you'd
use, the methods from the course that apply, a suggested structure,
and which Prüfungsleistung format it fits best. They are **examples**,
not templates — adapt freely.

---

## How to use this document

1. **Find a case study that interests you.** It does not need to match
   your exact topic — most of the ideas here generalise.
2. **Check it fits your format.** Each case study is tagged with the
   formats it works for (Hausarbeit, Dokumentation, Essay,
   Thesenpapier).
3. **Scale to your character budget.** A 6,000-character Dokumentation
   and a 51,000-character Hausarbeit do very different amounts of
   analysis. Scope accordingly.
4. **Check feasibility.** Can you access the data? Can you run the
   method on your laptop in a reasonable time? If no, pick another.
5. **Talk to me by email** (`m.schweinberger@uq.edu.au`, subject
   starting with `LMU`) before starting if you are unsure whether a
   topic will work.

---

## Case Study 1 — Diachronic change in preposition use in English

**Research question:** Does the relative frequency of prepositions in
English texts change systematically between 1500 and 1913, and does
the trend differ by genre?

**Data:** `pvd.rda` from the course (Penn Parsed Corpora of Historical
English preposition data; already in your `data/` folder). Variables:
`Date`, `Genre`, `GenreRedux`, `Prepositions`, `Region`.

**Methods (from Days 1, 3):**

- Descriptive: mean preposition frequency by century and genre
  (Day 1 § 4)
- Visualisation: scatter plot with smoother, boxplot by genre (Day 1 § 5)
- Modelling: mixed-effects regression with `Date` as a numeric
  predictor and `GenreRedux` as a random intercept (Day 3)

**Suggested structure:**

1. Introduction (why preposition frequency matters stylistically /
   historically; cite one or two references)
2. Data (describe pvd, what each column means, how it was compiled)
3. Method (why mixed-effects regression here)
4. Results (model table + visualisation of predicted values)
5. Discussion (what the pattern suggests; limitations)
6. References

**Fits:** Dokumentation (any length), Essay, Hausarbeit.

**Difficulty:** Beginner-friendly. All data provided; methods covered
directly in the course.

---

## Case Study 2 — Comparing lexical richness across literary authors

**Research question:** Do Lewis Carroll, Charles Darwin, Herman
Melville, and George Orwell differ in lexical richness
(type-token-ratio, vocabulary density, adjective-noun ratio) in a
systematic way?

**Data:** `alice.rda`, `darwin.rda`, `melville.rda`, `orwell.rda`
(already in your `data/` folder; all Project Gutenberg, public domain).

**Methods (from Day 2):**

- Tokenisation and DFM for each author (§3)
- Frequency analysis (§5) to compute type-token ratio per author
- POS tagging with `udpipe` (§7) to count adjective and noun tokens

**Suggested structure:**

1. Introduction (what lexical richness measures capture;
   authorship studies motivation)
2. Data (brief description of each author's text; genre + period)
3. Method (how each measure is computed; equations)
4. Results (tables and a comparative bar chart)
5. Discussion (which author uses the richest vocabulary; what this
   may reflect about genre and period; limitations of
   type-token ratio)
6. References

**Fits:** Dokumentation (22.5k–30k; condense for the shorter versions),
Essay, Hausarbeit.

**Difficulty:** Beginner- to intermediate-friendly. The novelty is in
the comparison; the methods are course-standard.

---

## Case Study 3 — Collocation patterns around a chosen target word

**Research question:** What is the semantic neighbourhood of the word
*woman* (or *man*, *queen*, *rabbit* — pick your own) in a corpus of
your choice, and how does it change across time or genre?

**Data:** Any corpus of English with enough instances of your target
word. Course options: Alice, Darwin, Melville, Orwell. Alternatively,
pick a corpus of your own (news articles, a novel from Gutenberg,
transcripts).

**Methods (from Day 2):**

- Tokenisation and FCM construction (§6)
- Top collocates extraction
- Network plot of the semantic neighbourhood
- Optional: compare collocation patterns across two sub-corpora
  (e.g. early vs late Dickens; British vs American texts)

**Suggested structure:**

1. Introduction (why collocation matters; what it reveals about
   usage; your target word and why it is interesting)
2. Data (which corpora, why them)
3. Method (how collocation is measured; what the FCM represents)
4. Results (top collocates table + network plot)
5. Discussion (what the semantic neighbourhood suggests; limitations)
6. References

**Fits:** Dokumentation (any length), Essay, Thesenpapier (if
argued critically).

**Difficulty:** Beginner-friendly for one corpus; intermediate if
comparing across corpora.

---

## Case Study 4 — Nominal vs verbal register across text types

**Research question:** Does the ratio of nouns to verbs (NOUN:VERB)
distinguish academic prose from fiction in a corpus of English texts?

**Data:** Your own small corpus — for example, three academic abstracts
(from any open-access journal) plus three chapters of a novel.
Alternatively, use the course corpora (Darwin's *Origin* as academic,
Alice as fiction).

**Methods (from Day 2):**

- POS tagging with `udpipe` (§7)
- Count NOUN and VERB tokens per document
- Compute NOUN:VERB ratio per document
- Visualise with a bar chart or box plot comparing the two groups

**Suggested structure:**

1. Introduction (what nominal vs verbal style means; register theory
   in one paragraph)
2. Data (which texts, how selected)
3. Method (how NOUN:VERB is computed; why it is a stylistic
   signature)
4. Results (ratio table + comparative plot)
5. Discussion (does the result match theoretical predictions? what
   are the limitations of raw tag counts?)
6. References

**Fits:** Dokumentation (9k–22.5k), Essay, Hausarbeit.

**Difficulty:** Intermediate. You'll need to pick and preprocess your
own corpus.

---

## Case Study 5 — Diachronic change in a specific lexical item

**Research question:** How has the use of a chosen word or construction
(e.g. *very*, *really*, modal *shall*, future-marker *will*) changed
between the 16th and 19th centuries in English?

**Data:** `pvd.rda` provides a historical frame, or a corpus of your
own choosing from Gutenberg (categorise by period). For a more
constrained alternative, use the Darwin and Orwell texts — nearly
a century apart — as before/after snapshots.

**Methods (from Days 1, 2, 3):**

- String processing / regex to find target forms (Day 2 §1–2)
- Frequency per century, normalised per 1,000 tokens (Day 2 §5)
- Visualisation of dispersion (Day 2 §5)
- Optional: mixed-effects or CIT to model the change (Day 3)

**Suggested structure:**

1. Introduction (the word/construction and why its history matters)
2. Data (which corpus and why)
3. Method (how you find the form; normalisation)
4. Results (frequency plot over time + statistical model if used)
5. Discussion (what explains the change; limitations of the data)
6. References

**Fits:** Dokumentation (any length), Essay, Hausarbeit.

**Difficulty:** Intermediate. Regex for complex forms needs some care.

---

## Case Study 6 — Keyword analysis of a chosen corpus

**Research question:** What words characterise your target corpus
(e.g. a political speech, song lyrics of a decade, a set of tweets)
compared to a general reference corpus?

**Data:** Your own target corpus + a reference (course corpora can
serve as reference). Needs to be plain text.

**Methods (from Day 2):**

- Build DFMs for both target and reference
- `textstat_keyness()` from `quanteda.textstats` to extract keywords
- Visualise top keywords with `textplot_keyness()`
- Optional: POS-tag the keywords to see whether they cluster in
  particular categories

**Suggested structure:**

1. Introduction (what keyword analysis shows; your corpus of interest)
2. Data (target corpus + reference, with provenance)
3. Method (keyness measure used — log-likelihood or chi-squared)
4. Results (top keywords table + plot)
5. Discussion (what the keywords reveal about the target; limitations
   of reference corpus choice)
6. References

**Fits:** Dokumentation (any length), Essay, Hausarbeit.

**Difficulty:** Intermediate. The hard part is choosing an apt
reference corpus.

---

## Case Study 7 — Modelling variation with a conditional inference tree

**Research question:** Which linguistic and social factors best predict
the choice between two variants (e.g. *who* vs *whom*; contracted vs
full forms; `going to` vs `will`)?

**Data:** A dataset with one binary outcome variable and several
predictor variables (linguistic, social, contextual). The course CIT
exercise uses `citdata`; you can also build your own small dataset
from a corpus using regex and dplyr.

**Methods (from Day 3):**

- Convert predictors to factors (`dplyr::across(where(is.character),
  as.factor)`)
- Fit a conditional inference tree with `partykit::ctree`
- Plot the tree with `ggparty`
- Interpret the splits

**Suggested structure:**

1. Introduction (the variable and the sociolinguistic question)
2. Data (where the observations come from, what the variables mean)
3. Method (why CIT over regression here; how `ctree` works)
4. Results (tree plot + prose interpretation of splits)
5. Discussion (what the tree suggests; limitations)
6. References

**Fits:** Dokumentation (22.5k–30k), Essay, Hausarbeit.

**Difficulty:** Intermediate. Interpretation of trees requires some
care.

---

## Case Study 8 — Reproducibility audit of a published study

**Research question:** How reproducible is the analysis in a chosen
published linguistics paper?

**Data:** Any published linguistics paper that shares its data and
code (the *Journal of Open Humanities Data*, *Corpora*, or any journal
with an open-materials policy). Find one, read it, try to run the
code, note what works and what does not.

**Methods (from Day 4):**

- Clone the paper's repository or download its materials
- Attempt to render the analysis
- Document what was reproducible, what was not, and why
- Optional: produce a reproducible Quarto version yourself

**Suggested structure:**

1. Introduction (why reproducibility matters; what "reproducible"
   means)
2. The study (brief summary of the paper you chose)
3. Method (what you did to reproduce it, step by step)
4. Results (what reproduced, what did not; why)
5. Discussion (lessons for your own work; what would make this paper
   fully reproducible)
6. References

**Fits:** Dokumentation (any length), Essay, Thesenpapier,
Hausarbeit.

**Difficulty:** Variable. Depends on the paper you pick. Choose a
small, computational paper for an easier ride.

---

## Case Study 9 — Thesenpapier: argumentative discussion of a seminar issue

**For WP 33.1 students only** (though the pattern works for other
formats that want an argumentative angle).

**Example topic 1:** *Is stopword removal appropriate for
sociolinguistic text analysis?*

Three theses, each a clear claim with one-paragraph justification:
- Thesis 1: Stopwords carry sociolinguistic signal (register,
  formality, individual style); automatic removal discards it.
- Thesis 2: In content-focused research (topic modelling, keyword
  extraction), stopword removal is defensible and standard.
- Thesis 3: The field should adopt principled stopword lists specific
  to the research question, rather than a one-size-fits-all
  `stopwords("english")`.

**Example topic 2:** *Mixed-effects models or conditional inference
trees for variationist corpus studies?*

- Thesis 1: Mixed-effects models give interpretable coefficients and
  quantify uncertainty; CITs give interaction structure but hide
  magnitudes.
- Thesis 2: CITs handle non-linear interactions and factor-level
  collinearity better than most mixed-effects fits.
- Thesis 3: The two should be reported together, not as substitutes.

**Example topic 3:** *The limits of Quarto-based reproducibility.*

- Thesis 1: Quarto solves the "code + prose" problem; it does not
  solve the "data provenance" problem.
- Thesis 2: Reproducibility requires versioned data, not just
  versioned code — the course workflow is incomplete without it.
- Thesis 3: True reproducibility is a social practice, not a
  technical one; tooling supports but does not guarantee it.

**Structure:**

1. Framing paragraph (1 short paragraph)
2. Thesis 1 + justification
3. Thesis 2 + justification
4. Thesis 3 + justification
5. Closing paragraph (implications / open questions)
6. References (engage with at least one seminar reading or LADAL
   tutorial per thesis)

**Fits:** Thesenpapier (primary). The pattern can seed an Essay if
expanded.

**Difficulty:** Easy to start, hard to do well. The argument carries
all the weight.

---

## General guidance — picking a topic

1. **Start from a question you genuinely want answered.** Interest
   survives the research grind better than cleverness.
2. **Pick the smallest version that still interests you.** Scope
   creep is the single biggest cause of missed deadlines.
3. **One method, done carefully, beats three methods applied
   superficially.** The marking sheets reward depth, not breadth.
4. **Check the data is accessible before you commit.** If you need to
   negotiate access, do it in January, not March.
5. **Write as you go.** Draft the Data and Method sections once you
   have those decisions made — before all the analysis is done.
6. **Deadline: 31 March 2027.** Submit from your `@campus.lmu.de`
   address to `m.schweinberger@uq.edu.au` with subject
   `LMU final assessment FIRST NAME LAST NAME`.

For full task specifications and marking sheets, see
[`TASK_DESCRIPTIONS.md`](TASK_DESCRIPTIONS.md).

For technical references and function look-up, see
[`CHEATSHEET.md`](CHEATSHEET.md).
