# Lab 10 - Agentic AI with CrewAI

**Course:** Introduction to Artificial Intelligence (AI-101L)
**Status:** Completed and executed locally (Python 3.11, CrewAI 1.15.48)

## Environment and keys

| Item | Result |
|---|---|
| LLM | Groq `openai/gpt-oss-120b` via LiteLLM (Llama-3.3 is retired on Groq in 2026) |
| Web search | Serper API - key valid, `n_results=5` |
| Gemini | Key present but the project returns **403 "free tier is not available"**, so the notebook automatically falls back to Groq |
| Runtime | Local Windows CPU, `.venv`, no Colab |

Keys are read from the environment / `.env` at runtime and are never printed or hard-coded.

## Assignments

### 1. Agent vs a single LLM call

A single LLM call maps one prompt to one answer. An agent wraps the LLM with a **role, a goal,
tool access and an iteration loop**: it chooses when to call a tool, reads the result, and can
re-plan. CrewAI adds a **task graph** on top, so the output of one agent becomes the input of the
next instead of being discarded.

### 2. Crew diagram

```
Topic
  |
  v
[Senior Researcher] --Serper search--> research report
  |
  v
[Senior Writer] --no tools--> 4-paragraph markdown article
  |
  v
[Fact-Check Editor] --compares article vs report--> flagged claims + corrected article
```

The Researcher owns evidence gathering; the Writer owns prose; the Editor owns verification.

### 3. Keys stored safely

Keys live in `.env` / environment variables (`GROQ_API_KEY`, `SERPER_API_KEY`). The notebook loads
them at runtime and prints only `OK / MISSING`, never the value.

### 4. Exercise 1 - verbose trace and search count

The executed run made **2 searches**:

1. `latest gold price trends 2024 news`
2. `gold price 2024 trends Fed monetary policy impact`

The second query overlaps the first (same 2024 gold-price trend question) and returns largely the
same World Gold Council / Business Times / J.P. Morgan pages. It adds a monetary-policy angle but
**no new primary source**, so it is partially redundant. A better second query would target a
different sub-topic (mining supply, ETF flows).

### 5. Exercise 2 - temperature 0.0 vs 1.0

Same crew, model, topic (`manus ai vs v0.app`) and search results.

| Metric | T = 0.0 | T = 1.0 |
|---|---|---|
| Word count | 464 | 579 |
| Structure | 4 compact sections | 4 longer sections, punchier headline |
| Vocabulary overlap | 0.16 Jaccard (largely different texts) | 0.16 Jaccard |
| Behaviour | stays close to the research brief, safe but flat | more original framing, more unsupported claims |

Low temperature is the right choice for factual tech writing; high temperature is only useful for
opinion/brainstorm drafts.

### 6. Exercise 3 - no search tool (hallucination test)

With `with_tools=False` the Researcher still produced a confident two-page report. Invented or
unsupported claims included:

- Manus_AI described as an "AI-first **content creation suite** with a visual authoring canvas"
  (it is a general autonomous agent).
- "Manus Labs backed by **Sequoia Capital**", "v0.ai seed-funded by **Y Combinator**" - stated as
  fact, never researched.
- Both platforms "leverage GPT-4-Turbo and Claude-3" - invented technical detail.
- Citations to "Gartner 2024" and the "Stack Overflow Developer Survey 2024" with no link.

Removing the tool does not make the model say "I don't know"; it makes the output sound **more**
confident.

### 7. Extra - Editor agent (fact-checker)

The Editor compared the Writer's article against the research report and flagged **8 unsupported
claims**, including:

- "38% YoY growth in active agents since the July 2026 v1.6 release"
- "Tiered pricing (Free, Pro, Enterprise) plus a 15% revenue share"
- "v0.app saw a 52% YoY increase in team seats"
- "Both platforms face regulatory scrutiny around data residency / sandbox security"

It then produced a corrected article containing only report-supported claims. This shows why a
separate verification step is valuable: fluent prose hides unsupported facts.

## Files

| File | Contents |
|---|---|
| `Lab10_completed.ipynb` | Fully executed notebook (all cells ran, zero errors) |
| `output/gold_price_main.md` | Main crew article (Listing 10.8) |
| `output/manus_ai_vs_v0_app_temp0.md` | Temperature 0.0 article |
| `output/manus_ai_vs_v0_app_temp1.md` | Temperature 1.0 article |
| `output/manus_ai_vs_v0_app_no_tool.md` | No-tool hallucination test |
| `output/manus_ai_vs_v0_app_edited.md` | Editor flags + corrected article |
| `report.md` | This report |

## Reproduce

```bash
cd Lab_10
python -m venv .venv
.venv\Scripts\python -m pip install crewai crewai_tools litellm requests python-dotenv nbformat nbclient ipykernel
# add GROQ_API_KEY and SERPER_API_KEY to .env
.venv\Scripts\python -m jupyter nbconvert --to notebook --execute --inplace Lab10_completed.ipynb
```

## Live demo (permanent)

Frontend deployed on Vercel: **https://lab10-topic-research.vercel.app**

The page calls Serper for search and two Groq models (GPT-OSS-120B and GPT-OSS-20B) in sequence.
API keys are stored as Vercel environment variables, never in the repository.
