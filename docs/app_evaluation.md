# App evaluation

<!--
Lab 5. Ask your app five questions and judge each answer like an editor would.
Use your findings (docs/findings.md) for the first three: you already know the right answer,
so you can tell whether the app got it right.
Open "How this answer was made" every time: read the SQL and the rows, not just the sentence.
-->

**App URL:** https://bolun-data-infra-project-lwkzqrrvxhjunipebaepmj.streamlit.app

**Tables the app uses:** `course.main.ems_nyc_sample`, `course.main.ems_borough_summary`, and `course.main.ems_borough_day`.(from project.toml)

## The five questions

| # | Kind | Question you asked | What the app said | SQL right? (yes / partly / no) | Verdict (good / weak / wrong) | Why |
|---|---|---|---|---|---|---|
| 1 | From finding 1 | What dates does this sample cover, how many incidents does it contain, and how many NYC boroughs are represented? | The sample covers October 1, 2023, from 00:00:17 to 00:58:46, with 200 incidents across all five boroughs. | Yes | Good | The returned row confirms both timestamps, 200 incidents, and five boroughs. The answer correctly describes the sample without implying it covers the whole day. |
| 2 | From finding 2 | How many sampled incidents had a valid response time, and what percentage of the sample was that? | 188 incidents had a valid response time, or 94% of the sample. | Yes | Good | The returned count matches my finding, and 188 divided by 200 is exactly 94%. |
| 3 | From finding 3 | Which boroughs had the highest and lowest median response times in the sample, and what was the gap in minutes? | Brooklyn had the highest median at 12.57 minutes; Staten Island had the lowest at 6.93 minutes. The gap was 5.64 minutes. | Yes | Good | The query ranked boroughs by median response time. The returned row confirms both boroughs and the difference: 12.57 − 6.93 = 5.64 minutes. |
| 4 | Harder: combined median across five boroughs | Across all five boroughs combined, what was the median total response time in minutes for incidents with valid response times? | The app said it could not answer because the borough summary contained only separate medians. | No — no query was shown | Wrong | The borough medians alone are insufficient, but the incident table contains the individual response times and validity flags needed to calculate the combined median. |
| 5 | Cannot be answered with these tables | Did lower-income neighborhoods have longer EMS response times in this sample? | The app said the EMS tables did not include neighborhood income, so it could not answer. | N/A — no SQL was needed | Good | The published tables include ZIP codes but no income measure. The app correctly declined to infer income from location. |

**Verdict guide**

- **Good:** right number, right table, the sentence matches the rows.
- **Weak:** roughly right, but it used the wrong table, missed a filter, or the sentence overstates what the rows show.
- **Wrong:** wrong number, an error, or it made up an answer to a question the data can't answer.

## One improvement, tested

Pick your weakest answer. Change ONE thing, push, wait for the app to update (about a minute), and ask the same question again.

**Question:** Across all five boroughs combined, what was the median total response time in minutes for incidents with valid response times?

**What was wrong:** The app treated a missing statistic in the borough summary as if the underlying data were also missing.

**What I changed** (tick one and describe it):

- [ ] the data dictionary (`docs/data_dictionary.md`): a clearer meaning, units or allowed values
- [x] `extra_instructions` in `app.toml`
- [ ] a new or changed table in `project.toml`

**Before:** The app said the combined median was unavailable and returned no number.

**After:** I asked the same question again. The query returned 10.1167 minutes, which the app correctly rounded to 10.12 minutes.

## What leaves your control
For this public FDNY sample, I consider it acceptable to send the table descriptions and aggregate results to Gemini, as long as users do not enter names, addresses, or medical details in their questions. Before using non-public data, I would limit the app to approved aggregate tables and send prompts and results only to a service authorized to process them.

Every question sends your question, your table descriptions and some result rows to Google's free Gemini tier. In 2–3 sentences: is that acceptable for your data? What would you change before using this app with non-public data?

