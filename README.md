<div align="center">

# 🗳️ Prompt Tuning Workbench

**A Streamlit app for iterating on, scoring and reviewing LLM prompts that extract regional references from parliamentary speeches.**

![Python](https://img.shields.io/badge/Python-3.11-3776AB?logo=python&logoColor=white)
![Streamlit](https://img.shields.io/badge/Streamlit-UI-FF4B4B?logo=streamlit&logoColor=white)
![OpenAI](https://img.shields.io/badge/OpenAI-API-412991?logo=openai&logoColor=white)
![Docker](https://img.shields.io/badge/Docker-ready-2496ED?logo=docker&logoColor=white)
![Dropbox](https://img.shields.io/badge/Dropbox-sync-0061FF?logo=dropbox&logoColor=white)
![pandas](https://img.shields.io/badge/pandas-data-150458?logo=pandas&logoColor=white)

</div>

---

## Overview

This is the prompt-tuning companion to the **regional-reference-extraction** production pipeline (multi-country parliamentary speech analysis, HSLU). The production repository runs the final prompts at scale; this repository is where those prompts are developed and validated.

The workbench lets you edit a country's prompt, test it against a hand-coded gold standard, review every disagreement, and save a version as official with a note on what changed. Each saved version is traceable to the exact score it achieved.

Reference categories (the same definitions for every country):

| Category | What it covers |
|---|---|
| **C_1** | Location references: a region, country, continent, landmark, national park, etc. |
| **C_2** | All other institutions: schools, committees, and anything that employs people long term. |
| **C_3** | Institutions run (even partially) by the government, political parties, and parliamentary procedural references (for example *Member for Ontario*). |

Countries supported: Australia, Canada, Switzerland, Spain, Mexico, Portugal, Turkey, United States (`aus`, `can`, `che`, `esp`, `mex`, `por`, `tur`, `usa`).

## Features

| Tab | What it does |
|---|---|
| ▶ **Run** | Edit the prompt in the browser. Run a **quick test** (1–10 speeches) or a **full sample test** (~180 speeches, 30–60+ min, runs in the background). Save the prompt as **official** with a required note. |
| 🔍 **Review** | Go through a finished run speech by speech: gold vs. predicted, side by side. Fix negligible wording differences or genuine gold-standard errors. The score is recomputed live, with no new API calls. |
| 📜 **History** | Changelog of every official prompt version (with your notes and best known score) plus every tested version. Load any version back into the editor. |

Also included:

- Speeches longer than a per-country word threshold are split into overlapping chunks (one API call per chunk).
- A prompt hash links each run to the exact prompt text that produced it.
- Results are backed up to Dropbox. If the sync fails, the work is still saved locally.
- Command-line scripts for the same steps (`src/test_prompt.py`, `src/re_score_from_gold.py`, `src/review_discrepancies.py`).

## Project structure

```
prompt-tuning-app/
├── ui/
│   ├── app.py                  Streamlit interface (Run / Review / History)
│   └── backend.py              all logic the UI uses; app.py holds none
├── src/
│   ├── test_prompt.py          run the LLM on the gold sample and score it
│   ├── review_discrepancies.py one-speech-at-a-time review (notebook or terminal)
│   ├── re_score_from_gold.py   re-score a run after gold edits
│   ├── analyze_run.py          summarize a finished run
│   ├── review.ipynb            notebook front end for the review helpers
│   ├── validation/
│   │   └── chunk_test.py       check how long speeches are chunked
│   └── common/                 config, API client, scoring, preprocessing, Dropbox
├── prompts/                    one prompt per country (aus, can, che, esp, mex, por, tur, usa)
├── Dockerfile
├── docker-compose.yml
├── requirements.txt
└── .env.example
```

## Getting started

### 1. Install

```bash
git clone https://github.com/mcharur1/prompt-tuning-app.git
cd prompt-tuning-app

python -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
```

### 2. Configure

Copy the example file and fill in your own values:

```bash
cp .env.example .env
```

| Variable | Purpose |
|---|---|
| `<COUNTRY>_API_KEY` | OpenAI key for the active country, e.g. `POR_API_KEY` for `por`. The name follows the country set in `src/common/config.py`. |
| `OPENAI_MODEL` | Model name used for extraction. |
| `DROPBOX_APP_KEY`, `DROPBOX_APP_SECRET`, `DROPBOX_REFRESH_TOKEN` | Dropbox access for the gold standard and backups. |
| `LOCAL_TEMP_FOLDER` | Local working folder (default `./temp_output`). |

`.env` is in `.gitignore`. Never commit real keys.

Set the active country in `src/common/config.py`:

```python
COUNTRY = "por"   # aus | can | che | esp | mex | por | tur | usa
```

### 3. Run

```bash
python -m streamlit run ui/app.py
```

The app opens at <http://localhost:8501>. If setup is incomplete (missing keys or files), the app lists what is missing.

**With Docker:**

```bash
docker compose up --build
```

Prompts, run results and `temp_output/` are mounted as volumes, so they survive `docker compose down`.

## Typical workflow

1. Set the country in `src/common/config.py` and start the app.
2. In **Run**, edit the prompt and try a **quick test** on a few speeches.
3. When it looks good, run the **full sample test** (~180 speeches).
4. In **Review**, go through the disagreements and correct wording differences or gold errors. The score updates live.
5. Back in **Run**, **save as official** with a note on what changed and why (for example: *"Excluded party names from C_1; 90.2% precision / 89.8% recall after review"*).
6. Use **History** to compare versions or revert to an earlier one.
7. Send the final prompt to the production repository.

## Notes

- **Scoring** compares predicted references to the gold standard per category (precision and recall). Confirming an item as a genuine error in Review does not change the score; only text edits do.
- **Gold data and speech corpora are not in this repository.** They are downloaded from Dropbox at run time, so the Dropbox credentials are required.
- **Run outputs** go to `temp_output/` and `src/validation/results/`, both ignored by git.

## Related

- **regional-reference-extraction**: the production pipeline that uses the final prompts (batch extraction, geocoding, constituency counts).

## Author

Margarita Charur, MSc Data Science, HSLU. Part of the multi-country parliamentary speech analysis project supervised by Prof. Oliver.
