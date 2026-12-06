# NYC school admissions data

School-level data on New York City admissions and exams, in CSV: specialized high school (SHSAT) offers by middle
school, Regents pass rates by high school, SAT averages by high school, and the admissions tests asked for by 59 NYC
private schools.

Maintained by Genius Prep, https://geniusprep.com/data

Each file is a byte-for-byte copy of the CSV served on geniusprep.com on 2026-12-06. Row counts below were counted on
these files on 2026-12-06 (header row excluded).

## Files

| File | Rows | Schools | Coverage | Page on geniusprep.com |
|---|---|---|---|---|
| `data/shsat-offers-by-middle-school.csv` | 3,381 | 735 middle schools (DBN) | 2022–2026 admissions | https://geniusprep.com/data/shsat-results-by-middle-school |
| `data/regents-pass-rates-by-high-school.csv` | 29,409 | 618 schools (DBN) | school years 2017-18, 2018-19, 2021-22 to 2024-25 | https://geniusprep.com/data/nyc-high-school-regents-pass-rates |
| `data/sat-scores-by-high-school.csv` | 3,766 | 549 schools (DBN) | 2017–2024 | https://geniusprep.com/data/nyc-high-school-sat-scores |
| `data/private-school-admissions-tests.csv` | 59 | 59 private schools | fall 2027 entry | https://geniusprep.com/data/nyc-private-school-admissions-tests |
| `data/private-school-isee-score-policies.csv` | 59 | 59 private schools | fall 2027 entry | https://geniusprep.com/data/nyc-private-school-isee-scores |

All files are UTF-8, comma-separated, with a header row. Shares are fractions between 0 and 1 (0.447 = 44.7%).

### `shsat-offers-by-middle-school.csv`

One row per middle school and admissions year. Copy of https://geniusprep.com/data/shsat-middle-schools/dataset.csv.

| Column | Meaning |
|---|---|
| `dbn` | NYC DOE school code (District-Borough-Number) |
| `school_name` | School name |
| `doe_name` | School name as written in the DOE source |
| `district` | Community school district |
| `borough` | Bronx, Brooklyn, Manhattan, Queens or Staten Island |
| `year` | Admissions year as labelled by the DOE (2026 = students who sat the SHSAT in the 2025-26 school year) |
| `eighth_graders_in_hs_admissions` | Eighth graders of the school in high school admissions |
| `shsat_testers` | Students who sat the SHSAT |
| `specialized_hs_offers` | Offers to one of the eight testing specialized high schools |
| `discovery_participants` | Students in the Discovery program |

Counts of 0 to 5 are masked by the DOE and appear as `0-5` (2,812 rows in `specialized_hs_offers`, 610 rows in
`shsat_testers`).

Sources:
- 2022–2025: *Specialized High Schools Admissions Tests Results*, New York City Department of Education, NYC Open
  Data, dataset `k8ah-28f4`, https://data.cityofnewyork.us/Education/Specialized-High-Schools-Admissions-Tests-Results/k8ah-28f4
  (last updated by the DOE on 2025-12-04).
- 2026: the DOE's *Fall 2026 SHSAT and Discovery Summary* on InfoHub,
  https://infohub.nyced.org/docs/default-source/default-document-library/ose/2026-shsat-discovery-overall-summary-website.xlsx
- Citywide totals cited on the page: *Specialized High Schools Admissions Overall Summary*, NYC Open Data, dataset
  `unse-x4pq`, https://data.cityofnewyork.us/Education/Specialized-High-Schools-Admissions-Overall-Summary/unse-x4pq
- Data rebuilt by Genius Prep on 2026-10-04.

### `regents-pass-rates-by-high-school.csv`

One row per school, school year and Regents exam. Copy of https://geniusprep.com/data/regents-by-school/dataset.csv.

| Column | Meaning |
|---|---|
| `dbn` | NYC DOE school code |
| `school_name` | School name |
| `borough` | Borough |
| `report_type` | School Quality Report type: `HS` (high school), `HST` (transfer high school), `YABC` (Young Adult Borough Center) |
| `school_year` | School year, e.g. `2024-25` |
| `exam` | Regents exam (11 exams: Algebra I, Algebra II, Chemistry, Earth Science, English (ELA), Geometry, Global History, Languages Other Than English, Living Environment / Biology, Physics, US History) |
| `metric` | Name of the source column in the DOE dataset |
| `test_takers` | Students who took the exam |
| `pct_scored_65_plus` | Share of test takers who scored 65 or more |

Source: *School Quality Reports*, New York City Department of Education, NYC Open Data, dataset `dnpx-dfnc`,
https://data.cityofnewyork.us/Education/School-Quality-Reports-Multi-Year-Metrics/dnpx-dfnc (data updated
2026-04-09). Definitions: the DOE educator guide to the School Quality Guide,
https://infohub.nyced.org/reports/students-and-schools/school-quality/school-quality-reports-and-resources/educator-guide-to-school-quality-guide

### `sat-scores-by-high-school.csv`

One row per school and year. Copy of https://geniusprep.com/data/scoreboard/dataset.csv.

| Column | Meaning |
|---|---|
| `dbn` | NYC DOE school code |
| `school_name` | School name |
| `borough` | Borough |
| `school_type` | School type in the DOE source |
| `school_year` | Year |
| `sat_math` | Average SAT Math score |
| `sat_reading_writing` | Average SAT Evidence-Based Reading and Writing score |
| `sat_total` | `sat_math` + `sat_reading_writing`, rounded |
| `students_counted` | Students counted in the averages |
| `pct_college_ready_math` | Share of students meeting the DOE college-readiness mark in math |
| `pct_college_ready_reading_writing` | Share of students meeting the DOE college-readiness mark in reading and writing |

These are averages of the students at a school who chose to sit the SAT, not of all students.

Source: *School Quality Reports, Multi-Year Metrics*, New York City Department of Education, NYC Open Data, dataset
`dnpx-dfnc`, https://data.cityofnewyork.us/Education/School-Quality-Reports-Multi-Year-Metrics/dnpx-dfnc (rebuilt by
Genius Prep on 2026-09-15).

### `private-school-admissions-tests.csv`

One row per school: which entrance test (ISEE, SSAT, either, none) the school asks for, by grade of entry, and its
application deadline for fall 2027 entry. Copy of https://geniusprep.com/data/nyc-private-school-admissions-tests/dataset.csv.

| Column | Meaning |
|---|---|
| `slug` | Identifier of the school on geniusprep.com |
| `name`, `borough`, `neighborhood`, `grades` | School name, borough, neighborhood, grades offered |
| `test_summary` | Test asked for, in words |
| `grade_5` … `grade_11` | Test asked for at entry into that grade: `isee`, `isee-or-ssat`, `isee-recommended`, `optional`, `none`, `unstated`; empty when the school has no entry at that grade |
| `application_deadline` | Application deadline (ISO date) when the school publishes one; 40 of the 59 schools do |
| `deadline_note` | Wording of the deadline when it needs one |
| `admissions_url` | School admissions page |
| `test_source` | Page the test requirement was read on |
| `test_quote` | Sentence quoted from that page |
| `checked` | Date the school page was read (54 rows on 2026-09-29, 1 on 2026-11-11, 4 marked `to be re-checked`) |

Sources: each school's own admissions page, given row by row in `admissions_url` and `test_source`.

### `private-school-isee-score-policies.csv`

One row per school: what the school publishes about the ISEE/SSAT scores it looks for. Copy of
https://geniusprep.com/data/nyc-private-school-isee-scores/dataset.csv.

| Column | Meaning |
|---|---|
| `slug`, `name`, `borough` | As above |
| `test_asked_for` | Test asked for, in words |
| `score_status` | What the school publishes: `Not published` (38), `Says how scores are read, no level` (10), `Does not require ISEE/SSAT scores` (5), `Not checked` (4), `Publishes a score level` (1), `States there is no minimum score` (1) |
| `quotes` | Sentences quoted from the school's pages |
| `quote_urls` | Pages the quotes come from, separated by ` \| ` |
| `our_note` | Note by Genius Prep |
| `pages_read` | Every school page read, separated by ` \| ` |
| `checked` | Date the pages were read (54 rows on 2026-11-11, 5 marked `not checked`) |
| `not_checked_reason` | Why a school was not checked |

Sources: each school's own pages, listed row by row in `quote_urls` and `pages_read`; ISEE score reports as described by
ERB, https://www.admission.org/assessments/isee/score-reports

## License

The files in this repository are released under the Creative Commons Attribution 4.0 International license
(CC BY 4.0), see `LICENSE`. Credit: "Genius Prep, https://geniusprep.com/data".

- NYC Open Data states: "Open Data belongs to all New Yorkers. There are no restrictions on the use of Open Data."
  (https://www.nyc.gov/opendata/get-started/FAQs, read 2026-12-06). The DOE figures are reproduced as published; this
  repository is not endorsed by the City of New York or the NYC Department of Education.
- Sentences quoted from school websites in `test_quote` and `quotes` remain the property of each school and are quoted
  with their source page.

## Updates

The CSVs follow the pages on https://geniusprep.com/data. This copy was taken on 2026-12-06.
