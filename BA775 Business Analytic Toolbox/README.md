# Beyond the Code: Who Developers Are and What Drives Them

A team project for **BA775 Business Analytics Toolbox** at Boston University. We used the 2023 Stack Overflow Developer Survey and McKinsey's State of AI 2023 report to answer one question for students entering the tech workforce: **which skills, tools and workplaces matter, and how is AI changing them?**

**Tools:** Google BigQuery (SQL), Google Colab, Tableau.

## Team

Abhi Jindal (PM), Daaksha Arun, Khoi Thai, Adam Schuler, Jesse Kinsmann.

## Finding 1: AI use is highest among new developers and small companies

![Tableau dashboard: AI adoption by country, popular AI tools, AI tool usage and workflow impact](images/fig01-ai-adoption-dashboard.png)

- **Experience:** 51% of developers with 0–2 years of experience use AI tools, falling to 28% for those with 20+ years.
- **Company size:** developers at small organisations (2–19 employees) use AI the most (about 47%). At companies with 10,000+ employees it's about 32%, likely because of stricter AI policies and slower rollout.
- **Individuals are ahead of companies:** 40.5% of developers are AI "power users", but only 15.7% of organisations use AI in three or more business functions. New graduates may bring stronger AI workflows than the companies hiring them.
- **By country:** the highest adoption rates are in emerging tech markets such as Tunisia (66%), Sri Lanka (63%) and Uruguay (61%).

Interactive version: [Tableau dashboard 1](https://public.tableau.com/app/profile/abhi.jindal6832/viz/Book3_17651468791060/Dashboard1?publish=yes)

## Finding 2: a stable core stack, with new languages on the rise

![Tableau dashboard: languages used vs wanted, salary and experience, education, remote work](images/fig02-skills-salary-dashboard.png)

- **Core stack:** JavaScript, HTML/CSS, Python and SQL are the top languages at every experience level. TypeScript rises with experience.
- **What developers want to learn:** Rust, Zig, F#, Julia and Elixir have far more developers wanting to use them than currently do (2–5× ratios). Established staples like JavaScript and PHP sit below 1.
- **Salary:** pay rises with experience and role. Students average about $91,000, and roles like Developer Advocate earn more than double.
- **Remote work:** small companies favour fully remote work, mid-sized companies are split about 50/50, and companies with 10,000+ employees are mostly hybrid.

Interactive version: [Tableau dashboard 2](https://public.tableau.com/app/profile/abhi.jindal6832/viz/Book3_17651468791060/Dashboard2?publish=yes)

## Data and cleaning

- **[Stack Overflow Developer Survey 2023](https://survey.stackoverflow.co/):** individual developers' skills, pay, roles and AI use.
- **[McKinsey, The State of AI in 2023](https://www.mckinsey.com/capabilities/quantumblack/our-insights/the-state-of-ai-in-2023-generative-ais-breakout-year):** organisation-level AI adoption. The report's charts were converted to a table with help from ChatGPT.

Cleaning was done in BigQuery SQL:

- Checked schema and missing values through `INFORMATION_SCHEMA.COLUMNS`.
- Dropped columns with more than 70% missing values (e.g. `Currency`, `SurveyEase`, `SurveyLength`).
- Trimmed text fields and split multiple-choice answers into arrays.
- Cast numeric fields (`YearsCode`, `YearsCodePro`, `CompTotal`) safely after handling nulls.
- Wrote clean tables (`survey_2023_clean`, `state_of_ai_2023_clean`) and checked row counts before and after.

## Files

- `A01-Beyond-the-Code-Who-Developers-Are-and-What-Drives-Them.ipynb`: the full notebook, with 12 SQL questions, interpretations, the data dictionary and the ERD.
- `images/`: the two Tableau dashboards.

## Limits

- Survey answers are self-reported, and salary is missing for about 35–45% of respondents even in large markets.
- Some countries have very few respondents, so their percentages are unstable.
- The McKinsey figures were extracted from report charts, not raw data.
- Results are associations, not proof of cause.

## AI disclosure

ChatGPT was used to help with problem-solving and to extract the McKinsey report data, as noted in the notebook.
