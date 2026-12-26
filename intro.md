# Data and code for my promotion portfolio

**Ahmed S. Elshall, Ph.D.**\
Department of Bioengineering, Civil Engineering, and Environmental Engineering, U.A. Whitaker College of Engineering, and The Water School, Florida Gulf Coast University (FGCU)\
[aelshall@fgcu.edu](mailto:aelshall@fgcu.edu) | [aselshall.github.io](https://aselshall.github.io)

These notebooks contain the data and the code behind the figures in my portfolio for promotion to Associate Professor (2026–2027). Anyone can use them to check how a number was calculated or to run the calculation again.

The comparison of my student ratings with the department, college, and university averages has not been published before. It uses the [public SPoI dashboard](https://www.fgcu.edu/about/officeoftheprovost/spoi) of FGCU, so every average can be checked at its source.

## Notebooks

| Portfolio | Notebook | Data source |
|---|---|---|
| Figure 1 | [Performance indicators by academic year](performance-indicators.ipynb) | SPoI reports, award amounts, service record, annual evaluations |
| Figure 3 | [Sentiment of student comments about AI](ai-comments.md) | Published paper |
| Figure 5 | [SPoI ratings by semester](spoi-by-semester.ipynb) | Official SPoI reports |
| Figure 6 | [SPoI ratings by question](spoi-by-question.ipynb) | Official SPoI reports |
| Figure 7, Table A9 | [SPoI ratings by course](spoi-by-course.ipynb) | Official SPoI reports |
| Figure 8 | [Themes in written SPoI comments](spoi-comment-themes.ipynb) | Official SPoI reports |
| Figure 9, Table 5 | [SPoI ratings compared with department, college, Water School, and university](spoi-benchmark.ipynb) | Public SPoI dashboard and official SPoI reports |
| Figure 10 | [Student achievement of course learning outcomes](learning-outcomes.ipynb) | Course gradebooks (class percentages only) |
| Figure 13 | [Annual citations](citations.ipynb) | Google Scholar |
| Figure 18, Tables 12 and A18 | [Service activities and estimated hours](service-record.ipynb) | Annual reports, CV, emails, and certificates |
| Figure 20 | [Timeline of teaching, research, and service](program-timeline.ipynb) | CV and award documents |

The other figures in the portfolio are diagrams, maps, and photographs. They have no data to check. The figures on this website are drawn again from the data, so their layout can differ slightly from the portfolio.

## How to check a result

1. **Read it here.** Each page shows the data, the steps, the code, and the figure.
2. **Run it.** Click the rocket icon at the top of a notebook to open it in Google Colab, and then select *Run all*. Nothing needs to be installed.
3. **Download it.** All notebooks and CSV files are in the [GitHub repository](https://github.com/aselshall/promotion).

This website is built automatically: GitHub runs every notebook from the CSV files each time the repository changes. Most notebooks end with a cell that compares the results with the numbers printed in the portfolio and stops with an error if they differ.

## What is not published

Some of the original data are private. The public files leave out:

- the text of student comments,
- gradebooks, and learning outcome results of classes with fewer than 10 students,
- names of students and colleagues in the service record, and titles of manuscripts that I reviewed in confidence,
- pending proposals.

The [data page](data.md) describes each file.
