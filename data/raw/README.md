# A Confound-Annotated Multi-Institution Curriculum Dataset with Parsed Prerequisite Logic

A machine-readable curriculum corpus assembled from the published catalogs of
thirteen universities, centered on the Arabian Gulf and extended by a regional
and an international comparator. It comprises **32 catalog editions, 51,858
course records, and 39,709 prerequisite relations**, of which 24,911 courses
carry a prerequisite expression parsed into conjunctive-normal form and 47,659
carry a description.

The corpus is distinguished by three properties: prerequisites are preserved in
**conjunctive-normal form** (the alternatives a catalog states with the word
*or* are kept as boolean structure rather than flattened into a list); one
institution is covered by an **eleven-edition decade panel** (2015-2016 to
2025-2026); and every record is annotated with the **measurement confounds**
(notation drift, selective disclosure, subject-code renumbering, and
prerequisite-operator ambiguity) that make document-derived curriculum data
misleading if they are ignored.

This dataset accompanies the Data in Brief data article of the same title. If
you use these data, please cite both the article and this dataset (see
**How to cite** below).

---

## Files

| File | Rows | Description |
|---|---:|---|
| `courses.csv` | 51,858 | One row per course per edition (31 fields). |
| `prereq_edges.csv` | 39,709 | One row per prerequisite relation (edge form of the CNF). |
| `datasets.json` | 32 | One object per edition: capability flags and summary counts. |
| `supplementary/undergraduate_programs_2025_2026.txt` | -- | Degree-program layer for the panel institution (learning outcomes, degree requirements, model study plans). |
| `data_dictionary.csv` | -- | Machine-readable field dictionary for the two CSV files. |
| `examples/load_and_summarize.py` | -- | Standalone script that reproduces the per-institution summary from the released files (Python 3, standard library only). |
| `code/complexity_analysis.py` | -- | Reference implementation of the disjunctive-aware complexity measures. |
| `code/score_audit.py` | -- | Scorer for the pre-registered correctness audit. |

Encoding is UTF-8. CSV files are comma-separated with a header row and standard
double-quote quoting.

---

## `courses.csv` fields

| Field | Type | Meaning |
|---|---|---|
| `institution` | string | Full institution name. |
| `dataset` | string | Dataset identifier, of the form `slug@edition`. |
| `edition` | string | Catalog edition (academic year). |
| `unit` | string | College or department to which the course belongs. |
| `code` | string | Course code as printed in this edition. |
| `canonical_code` | string | Stable within-institution identity used to follow a course across editions. Use this, never `code`, for anything longitudinal. |
| `subject` | string | Subject prefix of the course. |
| `disclosure_cohort` | string | Selective-disclosure annotation (see vocabularies). Empty for the ordinary case. |
| `title` | string | Course title. |
| `title_ar` | string | Course title in Arabic, where published. |
| `credits` | number | Credit value. |
| `lecture_hours`, `tutorial_hours`, `lab_hours` | number | Contact-hour components, where the source labelled them. |
| `contact_raw` | string | Raw contact-hour string exactly as printed (sources disagree on what the triple means; see note below). |
| `description` | string | Course description. |
| `description_ar` | string | Arabic description, where published. |
| `prerequisites_raw` | string | Prerequisite text exactly as printed. |
| `corequisites_raw` | string | Corequisite text exactly as printed. |
| `n_prereq_groups` | integer | Number of conjunctive groups in the parsed expression. |
| `n_prereq_edges` | integer | Number of prerequisite relations emitted for this course. |
| `n_alt_groups` | integer | Number of groups that contain an alternative. |
| `n_concurrent` | integer | Number of concurrent (corequisite-timed) relations. |
| `conditions` | string | Non-course conditions attached to the requirement, where present. |
| `prereq_source` | string | How the prerequisite expression was obtained (see vocabularies). |
| `notation_quality` | string | Notation-quality annotation of the source edition (see vocabularies). |
| `prereq_comparable` | boolean | Whether the prerequisite notation is comparable across editions. |
| `prereq_operator_stated` | boolean | Whether the printed text states its boolean operator (AND/OR). |
| `source` | string | Retrieval method for the record (see vocabularies). |
| `source_url` | string | Source location. |
| `parse_warnings` | string | Repairs and warnings raised while parsing the record. |

## `prereq_edges.csv` fields

| Field | Type | Meaning |
|---|---|---|
| `institution`, `dataset`, `edition` | string | Identify the edition the relation belongs to. |
| `source_prereq` | string | The prerequisite course code. |
| `target_course` | string | The course that carries the requirement. |
| `group_index` | integer | Index of the conjunctive group. Relations sharing a `group_index` within a target are **alternatives** of one another; different indices are conjoined. |
| `is_alternative` | 0/1 | 1 if the relation is one of several alternatives in its group; 0 if it is a sole obligation. |
| `timing` | string | `before`, `concurrent`, or `before_or_concurrent`. |
| `min_grade` | string | Minimum grade attached to the relation, where stated (e.g., `D`, `C`, `C+`); empty otherwise. |

Together, `group_index` and `is_alternative` recover the conjunctive-normal
form: a course's requirement is the conjunction over groups of the disjunction
within each group.

---

## Value vocabularies

**`disclosure_cohort`** (empty = ordinary). Flags a subject that entered the
panel for reasons of catalog production rather than curriculum change:
- `disclosure_onset@<edition>` -- the subject was always listed but published no prerequisites until that edition.
- `program_entry@<edition>` -- the subject was barely present and then appeared at scale in that edition.

**`notation_quality`** (empty = ordinary):
- `expressive` -- the edition publishes explicit disjunctions.
- `degraded-flat-list` -- the edition publishes no disjunctions, so any AND/OR structure attributed to it is inferred rather than read.

**`prereq_source`** (empty = the course has no prerequisite):
- `grammar` -- parsed by the deterministic grammar.
- `claude` -- parsed with large-language-model assistance (cached and checked against a deterministic baseline).
- `unresolved` -- prerequisite text present but not confidently parsable.

**`prereq_comparable`**: `True` / `False`. `False` marks archival editions whose
prerequisite notation is not comparable with later editions (their course
inventory remains sound).

**`prereq_operator_stated`**: `True` / `False`. `False` marks relations whose
printed text names no boolean operator, so the grouping is inferred.

**`source`** (retrieval method): `markdown`, `kau-nextjs-payload`,
`kfupm-bulletin`, `uob-study-plan-pdf`, `html-webfetch`, `pdf-text`, `banner`,
`pdf-ocr`, `ku-department-pages`, `uob-vision-extract`, `ksu-cs-html`.

---

## Read this before comparing institutions or editions

Coverage is not uniform, and the differences are large enough to produce false
findings if ignored.

- **Longitudinal work must match on `canonical_code`, not `code`.** Catalogs
  renumber: Khalifa's ECCE prefix (68 courses in 2023-2024) became ELEN/CCEN/COSC
  with numbers preserved; AUS migrated CMP to COE and consolidated IDE and DES
  into ARC; UAEU moved PSY to PSYC. Matching on `code` reads each as a death and
  a birth in the same year.
- **Diachronic claims must filter on `disclosure_cohort`.** At UAEU, leaving it
  in makes mean edges per course rise 1.53 to 1.86 between 2023-2024 and
  2024-2025; filtering it out gives 1.54 to 1.58, which is flat.
- **Structural analyses should consult `prereq_operator_stated`** rather than
  assume a conjunctive default, which systematically over-constrains.
- **Text-based measures must exclude editions with no descriptions** (University
  of Bahrain publishes study plans without prose; California Institute of
  Technology is a course list only).
- **Prerequisite coverage varies from 36% to 96% of courses**; depth and
  centrality must be controlled for it.
- **Three datasets are partial** (two computing-college slices of King Saud
  University; the College of Engineering of Kuwait University). Their
  prerequisite graphs are truncated by construction; do not compare them naively
  against whole-institution graphs.
- **Panel depth**: only four institutions have more than one edition (UAEU 11,
  Khalifa 4, AUS 6 incl. archival, KSU 2). The rest are single snapshots.
- **Contact hours**: sources disagree on what the triple means
  (lecture-lab-credit at KFUPM and AUS, lecture-tutorial-lab at KSU,
  lecture-practical-credit at UoB). `contact_raw` preserves the printed string.

---

## Composition by institution

| Institution | Editions | Courses | With CNF | Edges | Descriptions |
|---|---:|---:|---:|---:|---:|
| United Arab Emirates University | 11 | 30,175 | 12,591 | 18,232 | 30,152 |
| American University of Sharjah | 6 | 4,465 | 2,266 | 4,922 | 4,423 |
| King Abdulaziz University | 1 | 3,236 | 1,761 | 2,264 | 2,619 |
| Khalifa University | 4 | 3,026 | 2,268 | 4,616 | 2,839 |
| King Fahd University of Petroleum and Minerals | 1 | 2,150 | 1,407 | 2,693 | 2,110 |
| University of Bahrain | 1 | 2,033 | 1,323 | 1,423 | 0 |
| American University of Beirut | 1 | 1,754 | 833 | 1,345 | 1,745 |
| Qatar University | 1 | 1,710 | 1,146 | 2,006 | 1,708 |
| California Institute of Technology | 1 | 1,246 | 0 | 0 | 0 |
| American University of Kuwait | 1 | 737 | 349 | 490 | 737 |
| Fahd bin Sultan University | 1 | 594 | 474 | 566 | 594 |
| Kuwait University (Engineering) | 1 | 567 | 374 | 819 | 567 |
| King Saud University (Computing) | 2 | 165 | 119 | 333 | 165 |

---

## How to cite

If you use these data, please cite the accompanying data article and this
dataset:

> Turaev, S., John, M., Aldabet, S., Awad, M., Zaki, N., & Shuaib, K. (2026).
> A confound-annotated multi-institution curriculum dataset with parsed
> prerequisite logic. *Data in Brief* (in press).

> [dataset] Turaev, S., John, M., Aldabet, S., Awad, M., Zaki, N., & Shuaib, K.
> (2026). A confound-annotated multi-institution curriculum dataset with parsed
> prerequisite logic. Mendeley Data, V1. https://doi.org/<DOI assigned on deposit>

## License

These data are released under the **Creative Commons Attribution 4.0
International (CC BY 4.0)** license. See `LICENSE.txt`.

## Provenance and notes

The corpus is derived from catalogs and program documents that the universities
publish openly. Course descriptions are reproduced as printed; reusers who
redistribute derivative works should confirm that their use of the descriptive
text is consistent with the source institutions' terms. The processing and
verification pipeline is summarized in `code/README.md`.
