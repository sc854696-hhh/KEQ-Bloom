# Dataset for Bloom's Taxonomy Classification of Kazakh-Language Examination Questions

Dataset documentation · Version 1.0

## 1. Dataset name

**KEQ-Bloom** — Kazakh Examination Questions annotated for Bloom's Taxonomy and Question Quality.

## 2. Description

The dataset contains 1,486 university examination questions in Kazakh, collected from the item
banks of a Kazakhstani higher-education institution across 15 undergraduate computer-science
disciplines. Each question is labelled with one of the three lower cognitive levels of Bloom's
taxonomy: Knowledge, Understanding, or Application. A subset of 500 questions additionally
carries expert ratings on five question-quality criteria.

The dataset is intended for two tasks:

- **Single-label text classification** — predicting the Bloom's taxonomy level of an
  examination question from its text (the task reported in the associated paper).
- **Question-quality analysis** — modelling expert judgements of question quality from
  question text.

Kazakh is under-represented in educational NLP, so the dataset is also usable as a benchmark
for Kazakh short-text classification and for evaluating cross-lingual transfer of multilingual
sentence encoders.

## 3. Associated publication

> *Automatic Bloom's Taxonomy Classification and Quality Assessment of Kazakh-Language
> Examination Questions: A Validated Classification Core.*
> Submitted to *TechTrends* (Springer); currently under double-anonymous peer review.

If you use this dataset, please cite this publication. Full bibliographic details and the DOI
will be added upon acceptance.

## 4. File structure

All CSV files are UTF-8 encoded with a byte-order mark (BOM) and comma-separated, with one
header row.

| File | Contents |
|---|---|
| `bloom_dataset_full.csv` | The complete labelled corpus, 1,486 rows. |
| `expert_annotation_500.csv` | 500-question subset with expert quality ratings. |
| `unified_train_ids.csv` | 1,188 question `id`s forming the training partition used in the paper. |
| `unified_test_ids.csv` | 298 question `id`s forming the held-out test partition used in the paper. |
| `LICENSE` | Full text of the CC BY 4.0 license. |

### Columns of `bloom_dataset_full.csv`

| Column | Type | Description |
|---|---|---|
| `id` | integer | Unique question identifier, 1–1486. Join key for all other files. |
| `discipline` | string | Course the question was drawn from; 15 distinct values. Course names are recorded in Kazakh or Russian and do not indicate the language of the question. |
| `bloom_level` | string | Bloom's taxonomy label: `Knowledge`, `Understanding`, or `Application`. Target variable. |
| `question` | string | Full text of the examination question. |

### Columns of `expert_annotation_500.csv`

The first four columns are identical in meaning to those above; every `id` in this file is
present in `bloom_dataset_full.csv`.

| Column | Type | Description |
|---|---|---|
| `id` | integer | Question identifier; foreign key to `bloom_dataset_full.csv`. |
| `discipline` | string | As above. |
| `bloom_level` | string | As above. |
| `question` | string | As above. |
| `alignment` | integer, 1–5 | Correspondence between the question's category, type and wording. |
| `clarity` | integer, 1–5 | Linguistic quality and absence of ambiguity. |
| `complexity` | integer, 1–5 | Correspondence to the expected difficulty level. |
| `relevance` | integer, 1–5 | Correspondence to the discipline. |
| `overall_quality` | integer, 1–5 | The experts' summary judgement. |

### Columns of `unified_train_ids.csv` and `unified_test_ids.csv`

| Column | Type | Description |
|---|---|---|
| `id` | integer | Question identifier belonging to that partition. |

## 5. Dataset size

| Property | Value |
|---|---|
| Questions in the corpus | 1,486 |
| Questions with expert quality ratings | 500 |
| Bloom's taxonomy classes | 3 |
| Quality criteria | 5 |
| Disciplines | 15 |
| Training / test partition | 1,188 / 298 |
| Missing values | none |
| Question length | mean 81 characters (median 69), mean 9 tokens |

**Language:** 1,484 of 1,486 questions (99.9 %) contain characters specific to the Kazakh
Cyrillic alphabet; the remaining two are short items that this detection method does not
resolve. No question is written in English. The corpus is monolingual Kazakh for practical
purposes.

## 6. Class labels

```
Knowledge, Understanding, Application
```

Labels are strings, capitalised exactly as shown, with no missing or additional values. The
three upper levels of Bloom's revised taxonomy (Analysis, Evaluation, Creation) are not
represented in this release.

| Bloom level | Count | Share |
|---|---|---|
| `Application` | 526 | 35.4 % |
| `Knowledge` | 480 | 32.3 % |
| `Understanding` | 480 | 32.3 % |

A majority-class baseline achieves 35.6 % accuracy on the test partition.

## 7. Class definitions

**`Knowledge`** — the question is answered by retrieving previously learned material
essentially as presented: a definition, term, formula, classification, or step of a procedure.
Typical Kazakh formulations: *анықтама беріңіз* (give a definition), *атаңыз* (name),
*тізімдеңіз* (list).

**`Understanding`** — the question requires comprehension rather than recall: explaining a
concept in one's own words, comparing two concepts, interpreting a result, or justifying why
something behaves as it does. Typical formulations: *түсіндіріңіз* (explain),
*сипаттаңыз* (describe), *салыстырыңыз* (compare).

**`Application`** — the question requires applying a rule, algorithm, formula or procedure to
a specific input to produce a result. Such items usually contain concrete data (a list of
numbers, a code fragment, a scenario). Typical formulations: *есептеңіз* (compute),
*шешіңіз* (solve), *нәтижесін жазыңыз* (write the result).

The Knowledge / Understanding boundary is the hardest in the corpus and the dominant source of
error for every model evaluated in the associated paper, because the distinction often depends
on pedagogical context rather than on surface wording.

## 8. Annotation

**Bloom-level labels.** Assigned during corpus construction for all 1,486 questions, following
the class definitions in Section 7. Inter-annotator agreement for these labels is not
quantified in this release.

**Quality ratings.** The 500-question subset was rated independently by three domain experts on
a five-point Likert scale across the five criteria in Section 4. The experts were faculty
members at a Kazakhstani higher-education institution, all holding doctoral degrees, each with
more than ten years of experience in university teaching, curriculum development and
examination design, in fields corresponding to the disciplines in the corpus. They were
selected by purposive sampling and rated without access to one another's scores. Inter-rater
reliability:

| Criterion | Fleiss' κ | ICC |
|---|---|---|
| Alignment | 0.84 | 0.95 |
| Clarity | 0.87 | 0.96 |
| Complexity | 0.81 | 0.94 |
| Relevance | 0.83 | 0.95 |
| Overall quality | 0.86 | 0.96 |

The released file contains the consolidated rating per criterion, not the three individual
expert scores.

## 9. How to use

Load the corpus and reproduce the partition used in the paper:

```python
import pandas as pd

df    = pd.read_csv("bloom_dataset_full.csv", encoding="utf-8-sig")
tr_id = pd.read_csv("unified_train_ids.csv").id
te_id = pd.read_csv("unified_test_ids.csv").id

train = df[df.id.isin(tr_id)]   # 1188 rows
test  = df[df.id.isin(te_id)]   #  298 rows
```

Attach the quality ratings:

```python
ann = pd.read_csv("expert_annotation_500.csv", encoding="utf-8-sig")
merged = df.merge(ann.drop(columns=["discipline", "bloom_level", "question"]),
                  on="id", how="left")
```

Train a baseline classifier:

```python
from sklearn.feature_extraction.text import TfidfVectorizer
from sklearn.ensemble import RandomForestClassifier

vec  = TfidfVectorizer(ngram_range=(1, 2))
Xtr  = vec.fit_transform(train.question)
Xte  = vec.transform(test.question)
clf  = RandomForestClassifier(n_estimators=300, random_state=42).fit(Xtr, train.bloom_level)
print((clf.predict(Xte) == test.bloom_level.values).mean())
```

**Notes for users.** 205 distinct question texts occur more than once in the corpus (441 rows
in total), and 15 of these repeated texts carry different Bloom labels. Because the partition used
in the paper was drawn at the row level, 68 of the 298 test questions have an exact duplicate in
the training partition; accuracy on the remaining 230 questions is reported in the paper alongside
the full-test figures. Deduplicate on the exact text before splitting if you want a leakage-free
estimate. Kazakh is agglutinative, so consider morphological normalisation or character n-grams
before concluding that lexical features underperform. Always report the majority-class baseline
alongside any accuracy figure.

## 10. License

Released under the **Creative Commons Attribution 4.0 International License (CC BY 4.0)**:
<https://creativecommons.org/licenses/by/4.0/>

You may share and adapt the material for any purpose, including commercially, provided you
give appropriate credit, link to the license, and indicate whether changes were made. The
questions are published with the permission of the contributing institutions, and neither file
contains personally identifiable information about students, instructors or experts.
