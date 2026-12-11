# FairGame: Does the crowd sway the referee?

My part of **QST843 FairGame**, a team project measuring referee decisions in 14 top-flight European football leagues, 2012/13 to 2025/26 (63,382 league games).

Away teams get about 15% more cards than home teams in every league. I tested **why**: is it the crowd? And if so, does a bigger crowd make it worse?

**Tools:** PySpark on Google Cloud Dataproc, Cloud Storage, Spark SQL, pandas, statsmodels, matplotlib.

## My role

| Area | What I did |
|---|---|
| Data cleaning | Transfermarkt cleaning, including the attendance labels (crowd / likely empty / unknown) |
| Stage 1, Q3 | Crowd effect: the COVID empty-stadium natural experiment |
| Stage 2, ML-4 | Crowd size vs refereeing: fixed-effects regression on stadium fill rate |
| Shared | Chart check: every chart has a title, axis labels and a legend |

## Finding 1: without a crowd, the away team's extra cards disappear

COVID gave a natural experiment. For about 15 months, games were played in empty stadiums while everything else about playing at home stayed the same.

![Card gap by season and by league, crowd vs empty stadiums](images/fig01-crowd-effect-by-season.png)

- **League-matched comparison:** with crowds, away teams got **+0.30** more cards per match than home teams. In empty stadiums, **−0.02**. The difference is −0.31 cards (95% CI −0.38 to −0.25), so in effect **all** of the away side's extra cards vanish.
- **Every league:** the gap fell in all 13 leagues with enough empty games, from −0.52 in Belgium to −0.06 in Ukraine (which let some fans back in).
- **Draws only:** the drop holds (−0.43), so it isn't just home teams losing their edge in play.
- **Placebo test:** Russia kept fans in its stadiums during COVID, and its gap stayed (+0.36). Other pandemic changes, like five substitutions or congested fixtures, didn't remove the gap. The fans leaving did.

## Finding 2: crowd presence matters, not crowd size

Next question: is a sold-out stadium more biased than a half-empty one? I measured **fill rate** (attendance ÷ the club's highest attendance that season).

![Away minus home card gap by stadium fill rate](images/fig02-card-gap-by-fill-rate.png)

Empty stadiums sit at about 0. Any crowd brings the gap to about +0.35, and it stays **flat** from 10% to 90% full.

To test it properly, I fit a regression that compares each club **only with its own home games** (club fixed effects), with standard errors clustered by club:

| Model | Change in gap per +10% fill | 95% CI | p |
|---|---|---|---|
| Club fixed effects only | −0.063 | −0.074 to −0.053 | < 0.001 |
| + team strength, form, late season, league-season | −0.025 | −0.037 to −0.014 | < 0.001 |
| **+ opponent fixed effects** | **−0.009** | **−0.021 to +0.004** | **0.18** |

The raw link shrinks as controls are added and disappears once the opponent is accounted for. A club's fullest games come against particular opponents, so "fuller stadium" was really "different opponent". The confidence interval rules out any meaningful effect: half-full to sold out adds at most about 0.02 cards.

**Takeaway:** referee bias against away teams switches on when fans are present. Extra fans don't add to it.

## Data cleaning: missing is not the same as empty

Transfermarkt never records an attendance of 0. Empty-stadium games show up as **missing**, so filling missing values with 0 would be wrong, and so would treating every missing value as empty.

| Period | Games | Attendance missing |
|---|---|---|
| Before COVID | 31,456 | 2.1% |
| COVID window (14 Mar 2020 – 30 Jun 2021) | 4,762 | 85.9% |
| After COVID | 19,913 | 4.5% |

So each game gets one of three labels:

- `crowd`: attendance reported
- `likely_empty`: attendance missing **inside** the COVID window
- `unknown`: attendance missing **outside** it (a reporting gap, left out of the analysis)

Russia is the check: only 6.1% of its COVID-window games are missing attendance, matching the fact that it kept fans in.

For ML-4, capacity is estimated per club and season, games below 5% fill (294) are dropped as likely recording errors, and COVID-era games are kept out of the regression.

## Files

- `QST1-FairGame-Measuring-Referee-Decisions-in-Football.ipynb`: the full team notebook, with outputs saved. My sections are **4.3** (attendance), **Q3** and **ML-4**.
- `images/`: the two charts above, exported from the notebook.

## Re-running the notebook

1. Start a Dataproc cluster with PySpark and JupyterLab, in a project that can read the team's Cloud Storage bucket.
2. Open the notebook in JupyterLab.
3. Choose **Restart Kernel and Run All Cells**.

The run reads the team's bucket, so you need access to it.

## Limits

- "Empty" is inferred from missing attendance, so a few of these games may have had small crowds.
- All empty games fall in one 15-month window, so other shocks of that time are only partly controlled (by the league-matched window and the Russia placebo).
- Capacity is estimated, not official, so clubs that never sell out look fuller than they are.
- All results are associations, not proof of cause.

## Team

Devansh Vajpayee, Daksh, Khoi, Mahesh, Burak (QST843, Team 1). The full team submission, with the written report, is at [DevanshVajpayee/qst843-fairgame-submission](https://github.com/DevanshVajpayee/qst843-fairgame-submission).

## AI disclosure

AI assistance is disclosed in the notebook's final section.
