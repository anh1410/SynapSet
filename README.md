# SynapSet

An exam-paper tool for teachers that I built with FastAPI, React and Gemini. You upload course material, and it generates questions from that material and puts together a paper that matches the exam pattern.

**Live demo:** https://synapset-336264167210.asia-south1.run.app
(It runs on free hosting, so the first load after it has been idle can take about 30 seconds. Data resets on restart, and code questions are turned off.)

## Why I built it

Setting a good paper takes a teacher a lot of time. The questions have to come from the syllabus, cover every unit, and match the right mix of marks, difficulty and Bloom's levels. I wanted to see how much of that could be automated while keeping every question tied to the actual course material.

## What it does

- Reads PDF, DOCX, PPTX and TXT files, pulls out the topics with Gemini, and builds a knowledge graph and a vector index for each subject.
- Generates questions using Graph-RAG: Gemini gets the relevant syllabus text plus how the topics relate in the graph. There are 7 question types, including coding questions that are checked in a sandbox.
- Scores difficulty with an XGBoost model (explained with SHAP) and flags duplicate questions.
- Assembles a paper for an MSE/SEE pattern by solving it as an optimisation problem (MILP, using SciPy's HiGHS solver) over Bloom's level, difficulty, unit and course-outcome targets. If the bank has gaps, it generates questions to fill them.
- Lets the teacher review the paper and export it as a PDF.
- Runs timed exams with autosave, then grades them automatically or by hand.
- Shows class, assessment and topic-level analytics.

## Tech

Python, FastAPI, React + Vite, Gemini, NetworkX, ChromaDB, SciPy (HiGHS), XGBoost, pytest, Docker, Cloud Run.

## Run it locally

```bash
cp .env.example .env                          # set GOOGLE_API_KEY
pip install -r requirements.txt
python -m uvicorn app.main:app --port 8000    # no --reload on Windows
npm install && npm run dev                    # http://localhost:5173
```

Students join through `/take/<examId>` or `/student`. I tested it on Python 3.13.

## Tests

`pytest` runs about 280 tests with no network calls. `pip install -r requirements-eval.txt && pytest -m eval` runs LLM evals (relevance, faithfulness, hallucination) with DeepEval on a 26-case golden dataset. That one uses Gemini quota.

An earlier version assembled papers with OR-Tools CP-SAT. I later rebuilt it on SciPy's MILP solver (commits `7e8d536` and `372fc2e`).

## What I'd improve next

- Move the JSON and pickle stores to a real database so it can run as more than one process.
- Make the code sandbox stricter. Right now it is best-effort.
- Train the difficulty model on real student results instead of synthetic labels.

More detail on known limitations is in `SYNAPSET_DEVELOPMENT_CONTEXT.md`, section 12.
