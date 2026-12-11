# Bridging the Confidence Gap: Overconfidence in Household Financial Decisions

A team project for **BA780 Introduction to Data Analytics** at Boston University. Using the US Federal Reserve's 2022 Survey of Consumer Finances, we looked for households that **think they understand money well but are in poor financial health**, and asked what drives that gap.

**Tools:** Python, pandas, matplotlib, seaborn, Google Colab.

## Team

Angela Liou, Erin Zhai, Khoi Thai, Parthvi Joshi, Samuel Buelvas (Team 03).

## Finding 1: confidence and financial health are only loosely linked

We built a **Financial Health Index** from four dimensions (liquidity, debt management, asset building and risk profile) and compared it with households' self-rated financial knowledge (0–10).

![Financial health index by self-assessed literacy](images/fig01-literacy-vs-financial-health.png)

- The relationship is **positive but weak**: more confidence goes with only slightly better financial health.
- Scores of 0–2 form a **"knowledge trap"**: households rating themselves 2 do worse than those rating themselves 1, consistent with the Dunning-Kruger effect.
- About **9.1 million US households are overconfident** (high self-rated knowledge, low financial health), and another **27.3 million** are at risk of joining them.
- This group is mostly middle-aged (60.8% male), working, with moderate education and few or no children.

## Finding 2: a financial plan makes the difference

![Share of households with a financial plan, by literacy and financial health](images/fig02-financial-plan-by-literacy-and-health.png)

- Households with high literacy and high financial health are the most likely to have a plan (**59.8%**). Low literacy and low health households almost never do (**1.7%**).
- Overconfident households plan far less (**23.1%**): confidence without stability doesn't lead to planning.
- At every literacy level, households with a plan have better financial health.

**Where overconfident households struggle:**
- **Saving:** not saving is 20% more common than among other households.
- **Debt:** high debt is 42% more common, and they borrow less often from banks, which suggests costlier credit.
- **Investing:** they're less likely to own stocks, and owning stocks is linked to a much smaller income difference than for other groups.

**Takeaway:** financial education alone isn't enough. Programmes and products that help households build a plan, especially those who already feel confident, target the real gap.

## Data and cleaning

- **[Survey of Consumer Finances 2022](https://www.federalreserve.gov/econres/scfindex.htm)** (Federal Reserve): 4,595 families, stored as 22,975 records (five imputed copies per family).
- Filtered the 357 survey columns down to the ones needed.
- Recoded numeric survey codes into labelled categories using a codebook built from the SCF documentation.
- Updated deprecated codings (`RACE`, and `KNOWL` where −1 was merged with 0).
- Used the survey weights (`WGT`) for every average and chart, so results represent US households.

## Files

- `A03_Bridging_the_Confidence_Gap_Identifying_Overconfidence_in_Household_Financial_Decisions.ipynb`: the full notebook, with the data dictionary, cleaning, analysis, conclusions and references.
- `images/`: the two charts above, exported from the notebook.

## Limits

- Financial knowledge, risk attitude and other key variables are self-reported.
- The SCF is a single snapshot in time, so the findings are correlations, not causes.
- Traits like psychology or money habits learned growing up aren't in the data and may affect both confidence and behaviour.

## AI disclosure

Generative AI was used for proofreading, code review, and guidance on charting weighted data. All analysis decisions and conclusions are the team's own.
