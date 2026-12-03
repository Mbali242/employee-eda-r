Employee HR Data: Statistical Exploratory Data Analysis in R
An end-to-end exploratory data analysis (EDA) pipeline in R that demonstrates descriptive statistics, correlation analysis, data visualisation and hypothesis testing on a synthetic HR dataset. The project shows how to test whether patterns that look meaningful in a chart are statistically real.
---
Author
Mbali Fezeka Dlamini
Final-year BSc Mathematical Statistics & Computer Science student, University of Johannesburg
LinkedIn | GitHub
---
Tools and Libraries
Tool	Purpose
R	Core programming language
ggplot2	Data visualisation
dplyr	Data manipulation and summarisation
tidyr	Data reshaping (wide to long format)
corrplot	Correlation matrix heatmap
scales	Number formatting (commas, currency)
---
Project Structure
```
employee-eda-r/
├── analysis.R      # Main R script: full EDA pipeline
├── README.md       # Project documentation
└── plots/          # Created when analysis.R is run (7 PNG charts)
    ├── 01_correlation_matrix.png
    ├── 02_salary_distribution.png
    ├── 03_salary_by_department.png
    ├── 04_salary_vs_experience.png
    ├── 05_performance_by_gender.png
    ├── 06_employee_count.png
    └── 07_satisfaction_vs_performance.png
```
---
Dataset
The dataset is synthetic. It is generated in R with `rnorm`, `runif` and `sample`, simulating an HR employee table with 8 variables and 200 records. All variables are generated independently of one another, so the data contains no real workforce patterns.
Variable	Type	Description	Range
`employee_id`	Integer	Unique employee identifier	1 to 200
`department`	Categorical	Business unit	Engineering, Marketing, Sales, HR, Finance
`age`	Numeric	Employee age	22 to 65
`salary`	Numeric	Annual salary (ZAR)	R30,000 to R120,000
`experience_yrs`	Numeric	Years of professional experience	1 to 20
`performance`	Numeric	Performance review score	40 to 100
`satisfaction`	Numeric	Job satisfaction rating	1 to 10
`gender`	Categorical	Employee gender	Male / Female
Values for age, salary and performance are clamped to the ranges above so the data stays realistic.
> **Reproducibility:** `set.seed(42)` gives identical data on every run. The results below were produced with R 4.3.3. R changed how `sample()` works in version 3.6.0, so older versions may generate slightly different data.
---
Analysis Overview
1. Descriptive Statistics
Mean, median, standard deviation, minimum and maximum for every numeric variable, calculated with `dplyr::across()` and reshaped with `tidyr` into a clean summary table.
2. Correlation Analysis
A Pearson correlation matrix across all numeric variables, shown as a colour-coded heatmap with `corrplot`.
3. Visualisations
The script produces the correlation heatmap plus six ggplot2 charts.
#	Chart	Type	Question
1	Correlation matrix	Heatmap	How are the numeric variables related?
2	Salary distribution	Histogram + density curve	How is salary spread across employees?
3	Salary by department	Boxplot + jitter	Do departments differ in pay?
4	Salary vs experience	Scatter + regression line (95% CI)	Does experience predict salary?
5	Performance by gender	Density plot	Do performance scores differ by gender?
6	Employee count	Horizontal bar chart	How is headcount distributed?
7	Satisfaction vs performance	Scatter + trend line	Do more satisfied employees perform better?
4. Hypothesis Testing
All tests use a 5% significance level.
Test	Variables	Null hypothesis
Welch two-sample t-test (R's default `t.test`)	Salary by gender	Mean salary is the same for men and women
Pearson correlation test	Experience and salary	There is no linear correlation
One-way ANOVA	Performance by department	Mean performance is the same in every department
---
Results
Hypothesis tests
Test	Result	p-value	Conclusion
Salary by gender	Male mean R59,845, female mean R60,536; t = -0.32, df = 196; 95% CI for the difference (male - female): -R4,969 to R3,588	0.75	No significant difference
Experience vs salary	r = -0.015 (95% CI -0.153 to 0.125)	0.84	No significant correlation
Performance across departments	F = 0.37	0.83	No significant difference
Descriptive findings
Salary is roughly normally distributed, with a mean of R60,184 and a standard deviation of R15,344.
Headcount by department: Engineering 49, Marketing 45, HR 40, Finance 39, Sales 27.
Median salary by department ranges from R57,648 (Finance) to R60,254 (HR). This gap of about R2,600 is small compared with the salary standard deviation of R15,344, and the tests give no evidence that departments differ.
Mean performance is 73.2 for women and 72.4 for men, a difference of under one point.
Satisfaction and performance are essentially uncorrelated (r = -0.057, p = 0.43).
---
How to Read These Results
Every variable was generated independently, so the true answer to each test is "no effect". The tests correctly did not reject the null hypothesis, which shows the testing code behaves as it should.
The main lesson is that differences visible in a chart are not evidence until they are tested. HR has the highest median salary and Finance the lowest, but the gap is within random variation.
Limitations
Synthetic data: the results say nothing about real workplaces, and should not be used to draw conclusions about pay or performance.
Multiple tests: running three tests at the 5% level gives roughly a 14% chance of at least one false positive when no effects exist.
Sample size: 200 records give limited power to detect small effects.
Linear methods only: the correlation test detects linear relationships and would miss other patterns.
Possible extensions
Apply the same pipeline to a real, anonymised HR dataset.
Add effect sizes and a power analysis.
Fit a multiple regression of salary on experience, department and gender.
Add post-hoc tests (such as Tukey's HSD) if an ANOVA is ever significant.
---
How to Run
Prerequisites: R 4.0 or later, and optionally RStudio.
```bash
# 1. Clone the repository
git clone https://github.com/Mbali242/employee-eda-r.git
cd employee-eda-r

# 2. Open analysis.R in RStudio and run it
#    Required packages install automatically if missing
```
All plots are saved to the `plots/` folder, which the script creates. To view them interactively in RStudio, use `print(p1)` through `print(p6)` after each `ggsave()` call.
