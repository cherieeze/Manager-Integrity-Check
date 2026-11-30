# manager integrity check

**does an active fund manager do what it says it does?**

a pension plan that hires external managers has to keep checking that each one is still running the strategy it was hired for. this project builds a small version of that check from public data. it measures what ten active US equity funds actually did, reads what their prospectuses say they do with two LLMs under explicit controls, and flags where the two disagree.

**status:** part 1 is complete and reconciled against published returns. parts 2 and 3 have run; human verification of every extracted value is under way, and the results, the style map and a short investment committee memo will follow.

![rolling factor loadings for each fund](outputs/rolling_loadings.png)

## findings so far

ten active US equity mutual funds, monthly data from february 2014 to september 2026 (152 months).

- **no manager shows skill that can be told apart from noise.** six of the ten beat their benchmark ETF on raw return, but none has a statistically significant six-factor alpha: the largest t-statistic in absolute value is 1.41, and it belongs to a negative alpha. the return differences are explained by style exposures, which is exactly why style monitoring matters.
- **the benchmark changes the verdict.** fidelity contrafund trailed the russell 1000 growth ETF by 0.5 percentage points a year, but beat the S&P 500, the index its own prospectus names, by 1.7 points a year.
- **vanguard primecap has drifted towards value.** its value loading rose from −0.09 in its first 36-month window (2014 to 2017) to +0.41 in its latest (2023 to 2026), while its size loading fell from −0.06 to −0.35.
- **fidelity low-priced stock behaves like a mid-cap value fund.** its size loading is 0.25, against 0.84 for the small-cap value ETF; its beta to that ETF is 0.66 and its tracking error 9.2%, the highest in the sample. against a small-cap value benchmark, its 59% downside capture flatters it.
- **sequoia is the outlier.** it trailed the S&P 500 by 5.5 points a year, captured 108% of the index's losses in down months but only 85% of its gains in up months, and has the lowest R² in the sample (0.74), the mark of a concentrated portfolio.
- **the value managers do what they say.** dodge & cox stock and oakmark load more heavily on value than the russell 1000 value ETF itself (0.37 against 0.29), with t-statistics of 7.5 and 6.7.

## how it works

### part 1: measured behaviour

- **data.** monthly total returns from yahoo finance, adjusted for dividends and capital-gain distributions and saved in `data/` so the results can be reproduced exactly, plus the fama-french five factors and momentum from ken french's data library. calendar-year returns for dodge & cox stock (2023) and fidelity contrafund (2023 to 2025) match the figures published in their prospectuses to within 0.1 percentage points, so the adjusted prices handle distributions correctly.
- **scorecard.** annualised return, excess return, tracking error, information ratio, up and down capture, maximum drawdown, and a six-factor regression with newey-west standard errors. the regression is written out in numpy and checked against `statsmodels`.
- **style.** the same regression run on nine index ETFs (large, mid and small; growth, blend and value) rebuilds the style box from returns alone. each fund takes the box of the ETF it sits closest to, and a label is marked borderline when the second-closest box is almost as near.
- **drift.** factor loadings re-estimated over rolling 36-month windows.

### part 2: stated mandate, extracted with controls

two LLMs (gemini models on the free tier) read each fund's prospectus and fill a fixed schema: objective, size and style focus, geographic scope, foreign limit, benchmark indexes, expense ratio and turnover. the controls:

1. fixed fields with allowed values.
2. a word-for-word quote for every value, checked against the document.
3. "not stated" preferred over guessing; no inferring style from a fund's name.
4. two models, with disagreements reviewed first.
5. required fields: "not stated" on the objective, expenses, turnover or benchmark counts as a failure.
6. human verification of every value in an excel workbook, with each model's accuracy measured against it.
7. an audit trail: every raw response saved with the model, a document hash and a timestamp.

### part 3: stated vs measured

five checks per fund: size, style, how much of the fund US factors explain, the benchmark, and stability over time. a flag is a question to put to the manager, not a verdict. the benchmark check tests my choice of proxy rather than the manager, so it doesn't count towards a fund's overall flag.

## what i got wrong, and themn fixed

- **fragile style labels.** my first rule used round-number cut-offs, and four of the ten labels sat within 0.01 of one. i replaced it with the nearest-index rule above, calibrated on the nine ETFs.
- **a checker that blamed the wrong model.** the stronger model's quotes failed the evidence check far more often. every failure came from two vanguard prospectuses whose PDF text had no spaces between words: the smaller model copied the broken text, the stronger one quoted it correctly, and my word-based check couldn't match it. evidence is now matched on characters as well as words.
- **a silent failure.** one PDF had no readable text, so both models answered "not stated" for everything, which looked like agreement. required fields now catch this.
- **index names.** "standard & poor's 500" wasn't recognised as the S&P 500. each benchmark now has a list of the names it goes by.
- **a pinned end date isn't a fixed dataset.** sequoia fund converted into the sequoia ETF in october 2026, and yahoo finance then stopped returning SEQUX's full history, so a fresh download came back short and a later step failed. the notebook now runs from a saved snapshot of the returns and checks that every series covers every month before going on.
- **a one-month mirage.** sequoia's rolling loadings jump at the start of 2025, and i nearly reported it as a change of style. it's one month leaving the window: january 2022, the strongest value month in the sample, when sequoia fell 8.5% against the S&P 500's 5.3%. a concentrated fund's rolling loadings can swing on a single month, so a jump only counts as drift if it holds.

## limitations

- **survivorship bias.** every fund in the sample survived the whole period (sequoia's conversion into an ETF came after it ends); funds closed after poor results are invisible.
- **public returns, not holdings.** a pension plan sees holdings data from its managers; returns-based analysis detects a change in style later than holdings would.
- **proxies.** benchmark ETFs carry small fees and tracking differences, and US factors say nothing about a fund's foreign exposure.
- **labels are relative.** style labels depend on the reference ETFs, and a prospectus describes what a fund may do, which is broader than what it does.
- **model independence.** both models are from google, so their mistakes are more likely to coincide than with two providers; human verification covers that gap.
- **document editions.** two prospectuses are 2024 editions: growth fund of america (the current edition's PDF has no extractable text, so the november 2024 summary prospectus from SEC EDGAR is used) and dodge & cox stock (may 2024, as supplemented october 2024). for oakmark and dodge & cox, the cover and fund-summary pages are taken from the full prospectus, which covers every fund in the family (oakmark pages 1 and 4–11; dodge & cox pages 1 and 3–5); those pages are the text of the summary prospectus.

## run it

1. open `Manager_Integrity_Check.ipynb` in google colab.
2. add a gemini API key from google AI studio to colab secrets as `GEMINI_API_KEY`, with notebook access on. the free tier is enough.
3. run all. the returns load from `data/returns_monthly.csv`; when asked, upload each fund's summary prospectus, named by ticker (`DODGX.pdf` and so on).
4. download `outputs/verification_workbook.xlsx`, verify each value, save it as `verification_completed.xlsx` in `outputs/`, and run all again.

## repository

- `Manager_Integrity_Check.ipynb`: the full analysis, shown with its outputs.
- `data/returns_monthly.csv`: the saved monthly returns the analysis runs from (yahoo finance, downloaded november 2026).
- `outputs/scorecard.csv`: the full risk and performance scorecard.
- `outputs/benchmark_calibration.csv` and `outputs/measured_style.csv`: the style-box calibration and each fund's measured style.
- `outputs/data_quality.csv` and `outputs/calendar_year_returns.csv`: the data checks.
- `outputs/rolling_loadings.png`: style drift over time.
- coming with parts 2 and 3: the verification workbook, the saved model responses, the stated-vs-measured table, the style map and a two-page investment committee memo.

prospectuses are public and not included; each fund's summary prospectus is on its manager's website :)
