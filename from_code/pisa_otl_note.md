# Note: opportunity-to-learn (OTL) measures in PISA 2012 mathematics and PISA 2018 financial literacy

2026-12-10. Item wording was checked against the questionnaires the US used:
- PISA 2012 US student questionnaire, Forms A and C. Form B has no OTL items, so about two-thirds of students answered them; the student questionnaire was rotated.
- PISA 2018 US financial literacy questionnaire.

Sources are listed at the end.

## 1. The five OTL measures in PISA 2012 (mathematics)

| Measure | Item | How it was asked | How it was scored | Used in this study |
|---|---|---|---|---|
| **FAMCON** | ST62 | "Thinking about mathematical concepts: how familiar are you with the following terms?" 16 terms. 13 are real: exponential function, divisor, quadratic function, linear equation, vectors, complex number, rational number, radicals, polygon, congruent figure, cosine, arithmetic mean, probability. 3 are made up (foils): *proper number*, *subjunctive scaling*, *declarative fraction*. Five answers: never heard of it / heard of it once or twice / heard of it a few times / heard of it often / know it well, understand the concept. | PISA index from the 13 real terms | No (data audit only) |
| **FAMCONC** | ST62 | Same items | The same index, corrected for overclaiming using the 3 foils | **Yes: the confirmatory OTL measure** (`docs/spec.md`) |
| **EXPUREM** | ST61 | "How often have you encountered the following types of mathematics tasks during your time at school?" (frequently / sometimes / rarely / never). Pure tasks: solving equations like 6x² + 5 = 29, 2(x+3) = (x+3)(x−3) and 3x + 5 = 17. | PISA index: experience with pure mathematics tasks | Yes, exploratory |
| **EXAPPLM** | ST61 | Same question. Applied tasks: travel time from a train schedule; a computer's price after tax; square feet of tile for a floor; scientific tables in an article; real distance on a 1:10,000 map; an appliance's weekly power use. | PISA index: experience with applied mathematics tasks | Yes, exploratory |
| **Problem types** (our `OTL_PT`) | ST73–76 | Four problem types, each with two printed examples. Students are told not to solve them, and asked how often they met this type "in your mathematics lessons" (Q01) and "in the tests you have taken at school" (Q02); frequently / sometimes / rarely / never. See the four types below. | PISA built no index. We reversed the 8 items (4 = frequently) and averaged them, requiring at least 6 answered (`R/a2_01_prepare_pisa2012.R`). | Yes, exploratory |

The four problem types (ST73–76):
- **ST73, word problems:** practical situations with made-up numbers, e.g. an age puzzle (Ann, Betty and Sam), a discounted TV plus a bed and delivery.
- **ST74, formal procedures:** solve 2x + 3 = 7; the volume of a box with sides 3 m, 4 m and 5 m.
- **ST75, pure reasoning,** with "no practical application": a pyramid's height from geometry theorems; can (n+1)² be a prime number?
- **ST76, real-world applied problems:** whether a TV reporter's robbery graph supports the claim; at what age a revised heart-rate formula gives a higher value.

**In this study** (school-level weighted means; `results/a2/a2_01_pisa2012_school_data.md`; report §7):

| Measure | r with school mathematics | OTL → achievement (96 models) |
|---|---|---|
| FAMCONC | .68–.71 | .23–.42 |
| EXPUREM | .50–.53 | .19–.33 |
| EXAPPLM | .31 | .00–.11 |
| OTL_PT | .24 | .02–.13 |

Only ST74, the formal procedures, tracks mathematics among the problem types (r = .37 and .46). Cronbach's α of the 8 school means is .74.

**Caveat:** the pure/applied split of ST61 follows the item content. The equation items being EXPUREM is clear; the exact item lists were not re-checked against the PISA 2012 codebook.

## 2. PISA 2018 financial literacy: similar measures, not the same

The 2018 financial literacy questionnaire reuses the 2012 formats, adapted to money matters, and asks only about **school classes in the last 12 months**. The US took this option; NCES hosts the US version.

| PISA 2012 mathematics | PISA 2018 financial literacy | Main differences |
|---|---|---|
| ST62 term familiarity (FAMCON / FAMCONC) | **FL164**: "Thinking about school classes in the last 12 months, have you heard of, or learned about, the following terms?" 18 terms: interest payment, compound interest, exchange rate, depreciation, shares/stocks, return on investment, dividend, diversification, debit card, bank loan, pension plan, budget, wage, entrepreneur, central bank, income tax, credit default swap, call option. Answers: never heard of it / heard of it, but I don't recall the meaning / learned about it, and I know what it means. | School only and recent, versus cumulative familiarity; 3 answers, not 5. **No made-up terms**, so no FAMCONC-style overclaiming correction is possible. |
| ST61 task experience (EXPUREM / EXAPPLM) | **FL166**: "How often have you encountered the following types of tasks or activities in a school class in the last 12 months?" (never / sometimes / often). Six tasks: the purpose and uses of money; needs versus wants; ways of planning to pay an expense; consumer rights with financial institutions; how money invested in the stock market changes value; how advertisements encourage buying. | Applied only, like EXAPPLM; nothing like EXPUREM. 3 answers, not 4. |
| ST73–76 problem types (OTL_PT) | **FL165**: two example money word problems: currency exchange with a commission versus an ATM fee, and inflation and buying power. For each, whether students met it (yes / no / don't know / I don't have this class) in four settings: mathematics class; another class; a one-off lesson by an outside visitor; an extracurricular activity. | Yes/no by setting, not frequency; no "in tests". |
| (none) | **FL150**: "Have you ever learned how to manage your money in a class?" in a subject specifically about managing money, as part of another subject, or in an activity outside school (yes/no). **FL151**: used a textbook on money matters, or another subject's textbook that discusses them, in the last 12 months. | New: where and with what the content was taught. |

**Bottom line:**
- The 2018 financial literacy items are the same *kind* of OTL measure as 2012 mathematics, but not the same measures.
- FL164 is the counterpart of FAMCON. Without foils it cannot be corrected for overclaiming the way FAMCONC is.
- Because the 2018 items ask about school classes in the past year, they are closer to TIMSS's "covered this year" OTL than PISA 2012's cumulative familiarity is.

**Not confirmed:**
- OECD built indices from FL164 and FL166. In the 2022 report, the familiarity index counts the terms a student learned and still knows. The 2018 variable names and scaling were not confirmed; check the PISA 2018 codebook.

## Sources
- PISA 2012 US Student Questionnaire, Forms A, B and C (NCES):
  - https://nces.ed.gov/surveys/pisa/pdf/MS12_StQ_FormA_ENG_USA_final.pdf
  - https://nces.ed.gov/surveys/pisa/pdf/MS12_StQ_FormB_ENG_USA_final.pdf
  - https://nces.ed.gov/surveys/pisa/pdf/MS12_StQ_FormC_ENG_USA_final.pdf
- PISA 2018 Financial Literacy Questionnaire, US English (NCES): https://nces.ed.gov/surveys/pisa/pisa2018/questionnaires/Financial_Literacy_Q_English.html
- OECD (2020). *PISA 2018 results (Volume IV): Are students smart about money?* https://www.oecd.org/education/pisa-2018-results-volume-iv_48ebd1ba-en
- OECD (2024). *PISA 2022 results (Volume IV)*, chapter on students' exposure to financial matters: https://www.oecd.org/en/publications/pisa-2022-results-volume-iv_5a849c2a-en/full-report/component-12.html
