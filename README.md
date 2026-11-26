# Agentic Systems

A collection of small, runnable examples of LLM agents and multi-agent workflows, written for developers learning agentic patterns. Each top-level folder is a standalone project; read them in the suggested order below.

## Prerequisites

- Python 3.11 (dev container image uses 3.11; some notebooks target Colab).
- Git.
- A virtual environment tool (`venv` or `conda`).
- For the two full-stack examples: Node.js and a package manager (npm/bun) for the frontend.
- API keys (see each folder's `.env.example`): `GEMINI_API_KEY`, `GROQ_API_KEY`, `TAVILY_API_KEY`, `TOGETHER_API_KEY`. Some examples also need a database (PostgreSQL/MySQL) you control.
- Playwright browsers for `AutoFill-AI` and `Browser-Automation-Agent`: run `playwright install` after installing requirements.

## Quick start

```bash
git clone https://github.com/10mudassir007/Agentic-Systems.git
cd Agentic-Systems
```

Pick a folder, then:

```bash
cd <folder>
python -m venv .venv
# Windows: .venv\Scripts\activate   |   macOS/Linux: source .venv/bin/activate
pip install -r requirements.txt   # if present; notebooks list their own pip installs
cp .env.example .env              # then fill in real values
```

For folders without a `requirements.txt` (notebooks, marimo apps), install the packages imported in the file. Run commands are listed per folder below.

## Examples

| Folder | What it teaches | Framework | Difficulty | Key concept |
| --- | --- | --- | --- | --- |
| AutoFill-AI | Form-filling agent that reads a web form, maps user bio data to fields, fills and submits, with human-in-the-loop questions | LangGraph + FastAPI + Playwright | Advanced | LangGraph state machine with interrupts, checkpointing, WebSocket status/video |
| Browser-Automation-Agent | Guides a user through a web page from a screenshot plus DOM | LangChain (ChatGroq vision) + Playwright | Beginner | Vision LLM over screenshot + extracted DOM |
| Email Response Agent | Categorizes an incoming email, researches, and drafts a reply | CrewAI + Groq + Streamlit | Intermediate | Sequential multi-agent crew with tools |
| LinkedIn-Post-Generator | Generates LinkedIn posts (update/meme/explainer) with a review/refine loop | LangGraph + Gemini + Tavily + Streamlit | Intermediate | Human-in-the-loop review with feedback |
| LLAMA-OCR | Extracts markdown content from an uploaded image | Together AI (Llama vision) + Streamlit | Beginner | Image-to-text via vision model |
| Newsletter-Generator | Researches a topic, writes, fact-checks, and formats a newsletter section | LangGraph + Gemini + Tavily (marimo) | Intermediate | Research-write-fact-check-format loop with revision cap |
| NL-TO-CHART | Converts a natural-language question into a SQL query and a chart | LangChain agent + sqlglot + FastAPI + TanStack Start | Advanced | NL-to-SQL with safety validation, chart rendering |
| Single Agents | Side-by-side notebooks for several agent frameworks | LangChain, CrewAI, Agno/Phidata, Pydantic AI, smolagents, OpenAI Agents SDK, LangGraph | Beginner | Framework comparison |
| Stock Investment Guider | Produces a stock screening/filtering/allocation plan from user interests | Agno + Groq + Tavily + FastAPI | Intermediate | Multi-agent pipeline with SSE streaming |
| supervisor-agent | Supervisor routes queries to research/math/writer sub-agents | LangChain create_agent (marimo) | Intermediate | Supervisor pattern |
| Travel-Planner | Plans flights, hotels, and attractions for a destination | LangChain ReAct + Groq + Tavily + Streamlit | Intermediate | Multi-agent travel planning |

## Suggested learning order

1. `Single Agents` - notebooks showing the same idea across frameworks; establishes vocabulary.
2. `LLAMA-OCR` or `Browser-Automation-Agent` - smallest standalone scripts.
3. `Email Response Agent` - first multi-agent (CrewAI) example.
4. `LinkedIn-Post-Generator` - LangGraph with a human review loop.
5. `Stock Investment Guider` or `Travel-Planner` - multi-agent pipelines with a UI.
6. `Newsletter-Generator` and `supervisor-agent` - revision loops and routing.
7. `AutoFill-AI` and `NL-TO-CHART` - full-stack, most complex; read last.

## Featured examples

### AutoFill-AI

A FastAPI service backed by a LangGraph graph that automates filling a web form: it reads the form, maps fields to stored bio data, fills them, and pauses to ask the user when a field cannot be filled confidently. Progress is streamed over WebSockets (status plus a CDP screencast). A React (TanStack Start) console lives under `website/agent-console`. Run the backend with `python main.py` after installing `requirements.txt` and setting `GEMINI_API_KEY`; the frontend is a separate npm/bun project. TODO: verify frontend build/run commands.

### NL-TO-CHART

A FastAPI backend connects to a user-supplied PostgreSQL/MySQL/SQLite database, introspects its schema, and uses a Gemini agent (with a Groq fallback) to turn a prompt into a SELECT query. Queries are parsed with sqlglot and rejected unless they are single SELECT statements; results are returned as chart config for a TanStack Start frontend. Run the backend with `uvicorn app.main:app --reload` from `NL-TO-CHART/backend` and the frontend from `NL-TO-CHART/frontend` (TODO: verify frontend run command). Requires `GEMINI_API_KEY` and `GROQ_API_KEY`; the DB is provided at runtime via the API.

### LinkedIn-Post-Generator

A Streamlit app that uses LangGraph to research (Tavily), generate a post in one of three styles, and interrupt for human review; feedback regenerates the post. Run with `streamlit run app.py` from the folder after setting `GEMINI_API_KEY` and `TAVILY_API_KEY`.

## Repo structure

```
Agentic-Systems/
  AutoFill-AI/            # LangGraph + FastAPI + Playwright form filler
  Browser-Automation-Agent/
  Email Response Agent/
  LinkedIn-Post-Generator/
  LLAMA-OCR/
  Newsletter-Generator/    # marimo app
  NL-TO-CHART/            # backend/ + frontend/
  Single Agents/          # notebooks
  Stock Investment Guider/
  supervisor-agent/       # marimo app
  Travel-Planner/
  .devcontainer/
  README.md
```

## Contributing

Contributions are welcome. Open an issue or pull request. Keep each example self-contained and include a `.env.example` for any new secrets.

## License

TODO: verify - no LICENSE file is present in the repository (the previous README stated MIT).

## Audit notes (committed secrets scan)

- No `.env` files are tracked by git; `.env` is gitignored.
- `AutoFill-AI/.env` and `NL-TO-CHART/backend/.env` exist locally with real keys but are not committed. Rotate these keys if they were ever shared.
- `Browser-Automation-Agent/main.py` contains hardcoded login credentials (`admin_imis@yopmail.com` / `Intra$12345`) and a target URL. These are committed in source and should be moved to environment variables.
- `Newsletter-Generator/newsletter.py` and `supervisor-agent/agent.py` hardcode a local path `F:\Files\Portfolio\.env` for `load_dotenv`; this only works on the original machine.

## Broken / unfinished / missing dependencies

- `Browser-Automation-Agent`: no `requirements.txt`; imports include `langchain_groq`, `playwright`, `cv2`, `numpy`. Needs a requirements file.
- `Email Response Agent`: no `requirements.txt`.
- `LLAMA-OCR`: no `requirements.txt`.
- `Stock Investment Guider`: `requirements.txt` omits `tavily` (used via `agno.tools.tavily`) and possibly `agno` extras; `utils.py` executes network calls at import time.
- `supervisor-agent`: `langgraph.json` references `./agent_core.py:agent`, but no `agent_core.py` exists; the app is a marimo notebook (`agent.py`). Broken LangGraph deployment config.
- `Travel-Planner`: reads secrets via `st.secrets` rather than `.env`, so it will not run outside Streamlit Cloud without changes.
- `AutoFill-AI/website/agent-console` and `NL-TO-CHART/frontend`: frontend build/run commands not verified (TODO).
- `Single Agents` notebooks target Google Colab (`google.colab.userdata`); running locally requires adapting secret access.

## Proposed rename list (for approval)

Folders with spaces or inconsistent casing, proposed to kebab-case (not applied, since renaming breaks links):

- `Email Response Agent` -> `email-response-agent`
- `Single Agents` -> `single-agents`
- `Stock Investment Guider` -> `stock-investment-guider`
- `LLAMA-OCR` -> `llama-ocr`
- `NL-TO-CHART` -> `nl-to-chart`
- `AutoFill-AI` -> `autofill-ai` (optional, already mostly kebab)
- `Browser-Automation-Agent` -> `browser-automation-agent` (already kebab)
- `LinkedIn-Post-Generator` -> `linkedin-post-generator` (optional)
- `Newsletter-Generator` -> `newsletter-generator` (optional)
- `Travel-Planner` -> `travel-planner` (optional)
- `supervisor-agent` -> `supervisor-agent` (already kebab)
