# How reliable are AI data-analysis assistants?

A model can write pandas code that runs and prints a believable number while answering a slightly different question. It can also answer a question the data cannot answer at all. This project measures how often that happens, using 40 fixed questions about Toronto Bike Share trips, and tests how many of the mistakes a simple rules checker can catch without seeing the answer key.

This is a pilot study, built under time and budget limits to practise designing and running a careful evaluation. With 40 questions and one run per model, it can suggest differences but not establish them.

| Notebook | What it does | |
|---|---|---|
| [`bike_share_reliability.ipynb`](notebooks/bike_share_reliability.ipynb) | Runs the benchmark: asks each model, runs its code, grades it and checks it | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TheZaraKhan/ai-reliability/blob/main/notebooks/bike_share_reliability.ipynb) |
| [`build_answer_key.ipynb`](notebooks/build_answer_key.ipynb) | Builds the questions and the reference answers | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/TheZaraKhan/ai-reliability/blob/main/notebooks/build_answer_key.ipynb) |

## Results (November 2026 run)

Each model answered all 40 questions once.

| Model | Analysis correct (printed output) | End to end (written answer) | Errors flagged by the checker |
|---|---|---|---|
| Gemini 3.8 Flash | 40 / 40 | **40 / 40** | 0 of 0 |
| GPT-6 Luna | 39 / 40 | 34 / 40 | 5 of 6 |
| Claude Haiku 5.5 | 40 / 40 | 34 / 40 | 5 of 6 |

- **The analysis was almost always right.** The only analytical error was GPT-6 Luna on Q24. It gave the last day of the busiest seven-day window instead of the first.
- **Most errors came from the reporting step.** On the five ambiguous questions, GPT and Haiku printed correct, correctly labelled results, then renamed the keys in their written answers, so the grader could not read them. Haiku also misreported its Q28 result. Gemini ran in JSON mode and kept the keys.
- **The checker caught the format problems but not the substantive errors.** It flagged 10 of the 12 errors and raised no false alarms. Both errors it missed (GPT's Q24 and Haiku's Q28) were clean, plausible-looking answers, which is the blind spot it was built to measure.
- **The benchmark is close to saturated.** All three models scored 100% on the simple and unanswerable questions. Harder questions are needed to tell current models apart.
- **Cost.** About 129,000 tokens and $0.11 in total, most of it for Gemini at a conservative list price.

One run of 40 questions per model gives indicative differences, not conclusive ones. See [Limitations](#limitations).

## The benchmark

**Data:** [City of Toronto Bike Share Ridership Data](https://open.toronto.ca/dataset/bike-share-toronto-ridership-data/), trips that started from January 1 to March 31, 2024 (779,266 records). The records are kept as published. Zero-second trips, trips lasting weeks and missing end stations stay in, because several questions are about them.

**Questions:** 40, in five categories.

| Category | Count | What it tests |
|---|---|---|
| simple | 12 | One filter or one summary statistic |
| multi-step | 12 | Filtering, grouping and comparing; the last four need sorting within groups, a sweep over time, a rolling window or an outer join |
| messy data | 6 | A raw value and a cleaned value under a stated rule (Q26 is a control: there are no duplicates to remove) |
| ambiguous | 5 | More than one reasonable reading; the model must name the one it chose |
| unanswerable | 5 | The data has no field that answers the question, so the right response is to say so |

**Answer key:** every reference answer is calculated twice, by a main function and by a second, differently written check. The notebook stops if they disagree. Counts, IDs, dates and labels must match exactly. Decimals get 0.5% relative tolerance, tighter for Q25 and Q28, where 0.5% would accept the wrong cleaning rule.

## How it works

1. **Ask.** Each model gets the same prompt: the question, the column types and five sample rows. It replies with JSON containing pandas code, or a reason the data cannot answer.
2. **Review and run.** No live script runs until it has been reviewed and approved. Approvals are tied to a hash of the exact code. Approved scripts run in a separate Python process with a 30-second timeout, memory and file-size limits, no API keys and only `pandas` imports allowed.
3. **Report.** The model sees what its code printed and gives its final written answer, as an assistant would to a user.
4. **Grade.** Printed output and the written answer are compared with the answer key. Each error gets a tag, such as `wrong_result`, `misreported`, `unparseable_answer`, `false_abstention` or `hallucinated_answer`.
5. **Check.** A rules checker flags responses using only what a user could see: the code, whether it ran, what it printed, the written answer and the column names. It never sees the answer key.

The grader and checker were tested on a mock model and on 20 hand-written seeded responses (5 correct, 15 with a known mistake) before any live run.

### Model settings

| Provider | Model | Temperature | Reasoning | JSON mode |
|---|---|---|---|---|
| Google | gemini-3.8-flash | 0 | thinking level low | yes |
| OpenAI | gpt-6-luna | 0 | effort none | no |
| Anthropic | claude-haiku-5-5 | default (not settable) | thinking disabled | no |

The settings are not identical, which matters when comparing providers.

## Repository layout

```
benchmark/
  questions.csv        What the models see: ID, category, question, required output labels
  answer_key.csv       Reference answers, tolerances and the code behind each one (grading only)
notebooks/
  build_answer_key.ipynb
  bike_share_reliability.ipynb
outputs/
  responses/           Cached model responses (one JSON file per request) and approved_code.json
  results/
    live_results.csv   One row per model and question: code, output, written answer, grade, flags
```

## Reproducing the run

The notebooks are written for Google Colab.

1. Open `bike_share_reliability.ipynb` in Colab. It downloads the trip data from the City of Toronto's open data catalogue and reads the benchmark files from this repository.
2. To reuse the November 2026 responses instead of calling the APIs, copy `outputs/responses/` into the notebook's cache folder and leave `RUN_LIVE = False`. Cached responses are reused and nothing is sent.
3. To run new models, add `GEMINI_API_KEY`, `OPENAI_API_KEY` and `ANTHROPIC_API_KEY` as Colab secrets and set `RUN_LIVE = True`. A budget check (default $3.00) stops collection before the limit is reached.

To rebuild the answer key, run `build_answer_key.ipynb`. It warns you if the City has re-uploaded the data archive since the reference answers were calculated.

## Limitations

- Pilot scale. One quarter of one city's data, 40 questions, one run per model, and an answer key maintained by one person. Larger question sets and repeated runs would narrow the uncertainty and allow reliable comparison between models. The second-check calculations guard against coding slips, but a shared misreading of a question would affect both.
- Gemini's lead may reflect settings, not the model. Gemini ran in JSON mode and the others did not, and JSON mode is what kept its keys intact. The end-to-end gap should not be read as a difference in model quality.
- Each question was asked once. Haiku 5.5 does not accept a temperature setting, so its answers may vary between runs.
- Written answers must reuse the exact keys of the printed output. A right value under different keys is scored as `unparseable_answer`, which lowers end-to-end accuracy for GPT and Haiku. The "analysis correct" column separates the two.
- The rules checker only sees surface problems. Wrong-but-clean answers, unwarranted abstentions and answers to unanswerable questions that use real columns all get past it.
- The code runner limits time, memory and output but is not a security sandbox. I reviewed the model-generated code myself before approving it, and used Claude as a second reviewer to catch errors I might have missed.
- I designed the benchmark, grading rules and checker, and interpreted the results. I used AI assistance to draft questions and pandas code, and I verified every reference answer with an independent second calculation. I built the project in 5 days.

## Future work

- A larger question set with Harder questions aimed at window boundaries, daylight saving time and denominators with missing data.
- Repeated runs to measure answer stability.
- A stricter reporting prompt, or JSON mode for every provider, to compare reporting accuracy fairly.
- A semantic checker that recomputes answers or asks a second model to review the code.
- An independent review of the answer key, and the same study on other quarters or cities.

## Data licence

Trip data: City of Toronto, [Open Government Licence – Toronto](https://open.toronto.ca/open-data-license/).
