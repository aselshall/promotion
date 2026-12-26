# Data files

All files are in the [`data`](https://github.com/aselshall/promotion/tree/main/data) folder of the repository, in CSV format.

| File | One row is | Used in |
|---|---|---|
| [`spoi_benchmark_counts.csv`](https://github.com/aselshall/promotion/blob/main/data/spoi_benchmark_counts.csv) | one question, department, and semester on the public SPoI dashboard | Figure 9, Table 5 |
| [`spoi_my_counts_by_question.csv`](https://github.com/aselshall/promotion/blob/main/data/spoi_my_counts_by_question.csv) | one question and semester, all my courses together | Figures 6 and 9, Table 5 |
| [`spoi_my_counts_by_offering.csv`](https://github.com/aselshall/promotion/blob/main/data/spoi_my_counts_by_offering.csv) | one course offering, all 12 questions together | Figures 1, 5, 6, 7, and 8, Table A9 |
| [`spoi_questions.csv`](https://github.com/aselshall/promotion/blob/main/data/spoi_questions.csv) | one of the 12 common SPoI questions | Figure 6 |
| [`spoi_comment_codes.csv`](https://github.com/aselshall/promotion/blob/main/data/spoi_comment_codes.csv) | one written comment, with its theme codes and without its text | Figure 8 |
| [`spoi_comment_codebook.csv`](https://github.com/aselshall/promotion/blob/main/data/spoi_comment_codebook.csv) | one theme and what it includes | Figure 8 |
| [`learning_outcomes.csv`](https://github.com/aselshall/promotion/blob/main/data/learning_outcomes.csv) | one learning outcome and course offering (10 or more students) | Figure 10 |
| [`scholar_citations.csv`](https://github.com/aselshall/promotion/blob/main/data/scholar_citations.csv) | one year | Figure 13 |
| [`service_activities.csv`](https://github.com/aselshall/promotion/blob/main/data/service_activities.csv) | one service activity in one semester | Figures 1 and 18, Tables 12 and A18 |
| [`awards_as_pi.csv`](https://github.com/aselshall/promotion/blob/main/data/awards_as_pi.csv) | one external award that I lead | Figure 1 |
| [`annual_ratings.csv`](https://github.com/aselshall/promotion/blob/main/data/annual_ratings.csv) | one academic year | Figure 1 |
| [`timeline.csv`](https://github.com/aselshall/promotion/blob/main/data/timeline.csv) | one course, project, or service role | Figure 20 |

## SPoI counts

In the SPoI files, the columns `strongly_agree`, `agree`, `neutral`, `disagree`, `strongly_disagree`, and `not_applicable` give the number of answers. In the calculations, "strongly agree" is 1 and "strongly disagree" is 5. "Not applicable" is excluded.

## The 12 common SPoI questions

FGCU changed some SPoI questions between 2022 and 2026. These 12 questions are in every report and on the dashboard.

| Question | Text |
|---|---|
| Q9 | The instructor seems concerned with whether I learned the course content. |
| Q10 | The instruction helped me understand the course content. |
| Q11 | The instruction generated interest in the course. |
| Q12 | The learning environment was positive and engaging. |
| Q13 | Course activities and assignments facilitated my ability to analyze, solve problems, and/or think critically. |
| Q14a | How the course was organized |
| Q14b | How the course content was delivered |
| Q14c | Interactions between the instructor and the students |
| Q14d | The availability of the instructor out-of-class |
| Q14e | Required materials (e.g., books, publications) |
| Q15 | Overall, this course was effective in improving my knowledge of course content. |
| Q16 | Overall, this course was a valuable educational experience. |

Q14a to Q14e answer the statement "The following helped with my learning in the course".

## Check of the dashboard data

The dashboard can be filtered by course and instructor. For Computational Tools, Advanced Engineering Analysis, and Project, I compared the dashboard counts of my sections with my official reports. The counts are the same for all 12 questions. The dashboard also includes very small classes, so the SPoI files here include them too.

## Service record

| Column | Meaning |
|---|---|
| `activity_id` | the same number for all rows of one activity in one academic year |
| `task_id` | the same number for all rows of one task with the same date |
| `activity_type`, `category` | what kind of activity it was |
| `level` | department, college, university, academic community, or local community |
| `wce_criterion` | the WCE service criterion that the activity supports |
| `hours` | my estimate of the time spent |
| `counted` | `False` for memberships and recognitions, which are not counted as activities |
| `university_committee`, `thesis_committee`, `external_task` | how the activity is counted in Table 12 |
