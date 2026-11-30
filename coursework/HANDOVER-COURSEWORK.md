# HANDOVER: CS5801 Coursework (read fully before replying to Sara)

For the AI continuing this. Read `/HANDOVER.md` (repo root) first for who Sara is and how she likes to be taught. This file covers the coursework only.
Last updated: 9 Nov 2026.

## 1. The task
- **CS5801 Quantitative Data Analysis coursework**, Brunel, module leader Dr Isabel Sassoon. Individual. 100% of the assessment block.
- **Deadline: Mon 4 Jan 2027, 11:00 UK time, WiseFlow.** Brunel is closed 14 Dec to 1 Jan, so aim to finish before 14 Dec.
- **Student ID: 2605197.** Subset: `SIDoffset = (2605197 %% 50) + 1 = 48`, every 50th row of `health_club.Rda` gives **240 rows** in `mydf`.
- Submit **two .Rmd files only** (no zip, no PDF/HTML, no .Rda):
  - `2605197-submission-26-27.Rmd` (the only one marked)
  - `2605197-supporting-26-27.Rmd` (evidence, no word limit, must run end to end and back up every claim)
- Limits: 1600 words total (excluding code and references). Section limits: 1.2 = 150, 1.3 = 250, 1.4 = 200, 2 = 250, 3.1 = 250, 3.2 = 150, 4 = 350. Words beyond a section limit (with a 20% buffer) are ignored.
- Marks: presentation 10, programming 10, 1.1 = 5, 1.2 = 5, 1.3 = 9, 1.4 = 6, EDA 15, 3.1 = 10, 3.2 = 10, section 4 = 20.
- No `install.packages()` in either file. Both must run end to end. Remove italic guidance text. Disclose AI use (name the tool).
- Source documents (all in repo root): `CS5801 Assessment Brief 2026-27.docx`, `CS5801 Coursework Launch for Brightspace.pdf`, `proforma-*-v1.1.Rmd`, `health_club.Rda`.

## 2. Files in `coursework/`
| File | What |
|---|---|
| `2605197-submission-26-27.Rmd` | Full draft, all sections filled |
| `2605197-supporting-26-27.Rmd` | All code in run order |
| `health_club.Rda` | Copy of the data, so the Rmds run from this folder |
| `PLAN.md` | Original step plan |
| `INSTRUCTOR-QUESTIONS.md` | Script for Sara's meeting with her instructor |
| `HANDOVER-COURSEWORK.md` | This file |

## 3. Status
**Done (draft stage):** all 4 sections have code and draft text. Sara pasted back the outputs, so the numbers below are real R output, not Python.
**Not yet done / to verify:**
1. **Neither file has been knitted by Sara after my last rewrite.** Ask her to Knit both (arrow next to Knit, choose "Knit to HTML" if PDF/LaTeX fails) and paste any error.
2. **Text is my draft wording.** Sara has said she will rewrite it in her own words. Keep coaching, do not present AI text as final. WiseFlow cross-checks submissions.
3. Optional stronger checks not yet run (see section 7).
4. Final checklist (section 8).

## 4. Key findings (her actual data, 240 rows)
**Data quality (3 issues, 12 rows, 5%):**
| Issue | Rows (original row numbers) |
|---|---|
| `membership_type` misspelt | 6298 `Studnt`, 8398 `basic`, 8598 `Standrd`, 9248 `Premum` |
| `rating` outside 1 to 10 | 2598 (0), 3248 (15), 7348 (20), 11148 (11) |
| `join_date` after 2026-09-30 | 1998 (2031), 3048 (2038), 6998 (2045), 11298 (2062) |
No missing values, no duplicates. `distance`, `visits`, `sessions`, `age` are within range. One member (row 8548) has `monthly_spend` = £0 on `active_deal`; kept as a possible free deal.

**Cleaning decision:** invalid values set to `NA` in a copy `mydf_clean` (original `mydf` untouched). Spend evidence for not recoding: `Studnt` £81.06 (Student mean £28.12), `basic` £97.76 (Basic mean £34.82), `Premum` £27.52 (Premium mean £87.71); `Standrd` £62.93 is plausible for Standard (£50.42). Models then use 228 rows (240 minus 12).

**Leakage:** `membership_status` matches `cancelled` exactly (active 154 No, active_deal 36 No, suspended 50 Yes). Excluded from the `cancelled` model. Do not claim a real-world reason; the metadata does not give one.

**EDA (3 elements used):** spend by `membership_type` boxplot (medians about Student 28, Basic 36, Standard 50, Premium 88); spend vs `sessions` (r = 0.59, about £5 per session in the simple fit); cancellation rate by type (Basic 35%, Student 16%, Standard 14%, Premium 5%; overall 50 of 240 = 21%). `visits` and `sessions` correlate about 0.6. Cancellers have lower visits (median 2 vs 3) and rating (5 vs 6).

**Model 3 (`monthly_spend`, `lm`):**
- Derived `tenure_years` = (2026-09-30 minus `join_date`) / 365.25.
- Start: `membership_type + sessions`, adj R² 0.78, RSE £11.30 (236 rows).
- Full (9 candidates) adj R² 0.88. `step()` dropped `visits`, `distance`, `age`.
- Final: `membership_type + joined_via + sessions + rating + membership_status + tenure_years`, adj R² 0.8827, RSE £8.229, 228 rows.
- Coefficients: Premium +41.61, Standard +12.58, Student -8.11 (vs Basic); Online +8.97, Referral +9.71, Walk-in +10.08 (vs Corporate); sessions +2.57 per session; `active_deal` -14.40, `suspended` -4.98 (vs active); tenure +1.80 per year; rating -0.63 (p = 0.053, CI -1.26 to 0.01).
- Diagnostics looked fine (no pattern, Q-Q on the line, no high-leverage points). Row 8548 has the largest residual (about -22.7).

**Model 4 (`cancelled`, `glm` binomial, "No" baseline):**
- Start: `membership_type + visits`, AIC 213.88 on 236 rows (not comparable with the others).
- Full (9 candidates, no `membership_status`) AIC 201.08 on 228 rows. `step()` dropped `sessions` and `monthly_spend`, final AIC 197.83.
- Final: `age + membership_type + joined_via + distance + visits + rating + tenure_years`.
- Odds ratios: Premium 0.09 (0.01 to 0.37), Standard 0.30 (0.11 to 0.73), Student 0.58 (0.15 to 2.07, not clear), Online 4.73 (1.20 to 25.87), Walk-in 3.92 (0.96 to 21.49), Referral 1.65 (0.34 to 9.91), visits 0.75 (0.57 to 0.96), rating 0.74 (0.57 to 0.95), tenure 0.84 (0.70 to 0.99), age 1.03 (1.00 to 1.07), distance 1.05 (0.99 to 1.13).
- Confusion table at 0.5: 176 TN, 28 FN, 4 FP, 20 TP. Accuracy 196/228 = 86%, sensitivity 20/48 = 42%, specificity 176/180 = 98%.
- Weakness: only 50 events for about 11 parameters, so overfitting risk and wide intervals.
- Caution: `monthly_spend` is the last bill before leaving, so it may be affected by cancelling.

## 5. Sara's learning progress ("basic to advanced" walkthrough)
Sara does not know R. She asked to understand everything from basic to advanced, one level at a time: **explain first, then ask her questions, then give feedback.**
| Level | Topic | Status |
|---|---|---|
| 1 | Data, variable types, outcome vs predictor | Done. Mostly right. Corrected: a row is one member, a column is one fact; logistic regression outputs a probability, not 0/1 directly. |
| 2 | Data quality and cleaning | Done. Got `NA` line and delete-vs-`NA` trade-offs right. **Misunderstood leakage** (thought `membership_status` was a legit predictor). Explained with the exam-result-sheet analogy. |
| 3 | EDA: boxplot, correlation, collinearity | Explained. She understood median and box, and that associations are not conclusions. **Still unsure:** correlation vs boxplot (which for which variable types), and **collinearity** (`visits` vs `sessions`). A 3-question check was set and is **unanswered**. |
| 4 | Linear regression, reading every number in the `monthly_spend` model | Not started |
| 5 | Logistic regression, odds ratios, `step()`, weaknesses | Not started |
She said she "feels dumb" at one point and had never tried to understand graphs. Be encouraging, use her own numbers, use short analogies, and keep chat replies skimmable.

## 6. Her instructor meeting
She is meeting her instructor in the lab this week to ask about decisions and how to do better. See `INSTRUCTOR-QUESTIONS.md`. Note the launch slides say staff will not debug code, pre-mark, or answer "how can I get a better grade?". Frame questions as specific methodological choices.

## 7. Optional stronger checks (offered, not yet run)
1. `car::vif(model_final)` to put a number on `visits` vs `sessions` collinearity.
2. Interaction `membership_type * sessions` in the spend model, compared with `anova()`.
3. Refit the spend model without row 8548 and compare.
4. A smaller or BIC (`step(..., k = log(n))`) `cancelled` model, to address 50 events vs about 11 parameters.
5. Sensitivity, specificity, and AUC for the `cancelled` model.
6. Refit the spend model with typos recoded to check results do not depend on the cleaning choice.
Any check used in the submission must have its code in the supporting file.

## 8. Final checklist
- Knit both files without errors. Also run "Restart R and Run All Chunks".
- Replace draft wording with Sara's own words. Keep numbers and variable names correct.
- Word counts per section within limits (draft currently about 911 words total, well under).
- Delete guidance text, no `install.packages()`.
- AI disclosure line in References. It currently says an AI assistant (Kiro) was used and that she rewrote the text in her own words. That sentence is only true if she does it, and she should name the tool she actually used.
- Rename files exactly, YAML `author` is "2605197".
- Supporting file backs every claim in the submission.

## 9. Environment notes
- The sandbox had no R. `health_club.Rda` was read with Python: `pip install --target=/projects/sandbox/.pylibs pyreadr pandas pypdf python-docx`, then `PYTHONPATH=/projects/sandbox/.pylibs python3 ...`. Python numbers matched Sara's R output.
- The `.Rmd` files could not be knitted in the sandbox. Only Sara's RStudio (R 4.5.2, Windows, files in `C:/Users/saraq/Downloads/CS5801-additional-files-2026`) can test them.
- Her RStudio warns that Rtools is missing and tidyverse was built under R 4.5.3. Both are harmless.
- Commit to the branch `coursework-setup` and keep PR #2 (https://github.com/saramqureishi/QDA-notes/pull/2). Use `gh api` REST calls for PRs.

## 10. Ground rules for the AI
- Coach and explain. Do not present AI-written text as Sara's final work. Remind her that the brief requires her own words, AI disclosure, and that an oral exam is possible.
- Verify claims with her output before putting numbers in text.
- Do not claim something is tested if it was not run in R.
