# Statistical Analysis of ATP Tennis Data

MAT317: Introduction to Statistical Learning · Franklin & Marshall College

An exploratory analysis of 2024 ATP match results in R. The report uses summary tables and visualizations to examine two research questions and outlines statistical learning methods for each.

## Research questions

| Question | Predictors | Methods discussed |
|---|---|---|
| Can match duration be estimated from match characteristics? | Aces served by the match winner and court surface | Multiple linear regression and k-nearest neighbors regression |
| Can the match winner's dominant hand be classified? | Winner's height and court surface | Logistic regression and linear discriminant analysis |

The exploratory analysis examines match duration by surface and its relationship with the winner's ace count. It also compares the distribution of winners' dominant hands across surfaces and explores height differences by handedness.

## Project files

- [PDF report](M317_Project_Actual.pdf)
- [R Markdown source](M317_Project_Actual.Rmd)

The R Markdown source uses `tidyverse`, `knitr`, and `kableExtra`. It reads the CSV directly from its source, so rendering requires internet access and a LaTeX installation.

## Data source

[Jeff Sackmann's 2024 ATP match results](https://github.com/JeffSackmann/tennis_atp/blob/master/atp_matches_2024.csv)
