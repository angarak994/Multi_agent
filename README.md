# 🔬 Signature Daily — AI Research Agent

> **Four specialized AI agents collaborate in sequence to search the web, scrape sources, write a structured report, and critique it — all from a single research topic.**

---

## Overview

**Signature Daily** is a multi-agent AI research pipeline built on LangChain and powered by **Llama 3.3 70B via Groq**. Given any research topic, it autonomously deploys four agents in sequence: one to search the web, one to scrape the most relevant source for deeper content, one to synthesize a professional report, and one to evaluate that report with a structured critique and score.

The system ships with two interfaces: a sleek, dark-themed **Streamlit web UI** (`app.py`) and a terminal-based pipeline runner (`piplline.py`) — making it usable for both demos and developer workflows.

---

## ✨ Key Features

- **4-Stage Agentic Pipeline** — Search → Read → Write → Critique, each stage handled by a dedicated agent or LangChain chain
- **Real-Time Web Intelligence** — Powered by [Tavily Search API](https://tavily.com/) for reliable, up-to-date results across up to 5 sources
- **Deep Content Extraction** — Reader agent autonomously selects the most relevant URL from search results and scrapes clean body text using BeautifulSoup
- **Structured Research Reports** — Writer chain produces reports with Introduction, Key Findings (minimum 3 points), Conclusion, and cited Sources
- **Honest AI Criticism** — Critic chain scores reports out of 10, highlights strengths, flags weaknesses, and delivers a one-line verdict
- **Fast Inference via Groq** — Uses the `llama-3.3-70b-versatile` model at temperature 0 for consistent, factual output
- **Beautiful Web UI** — Custom-styled Streamlit app with live pipeline status indicators, collapsible raw outputs, and a one-click `.md` report download
- **CLI Mode** — Run the entire pipeline directly from the terminal with `piplline.py`

---

## 🏗️ Architecture

```
User Input (Research Topic)
         │
         ▼
┌─────────────────────────┐
│   01 · Search Agent      │  ← LangChain ReAct agent + Tavily web_search tool
│   Finds top 5 web results│    Returns: titles, URLs, snippets
└────────────┬────────────┘
             │ search_results (str)
             ▼
┌─────────────────────────┐
│   02 · Reader Agent      │  ← LangChain ReAct agent + BeautifulSoup scrape_url tool
│   Scrapes best URL       │    Returns: clean body text (up to 3,000 chars)
└────────────┬────────────┘
             │ scraped_content (str)
             ▼
┌─────────────────────────┐
│   03 · Writer Chain      │  ← ChatPromptTemplate | LLM | StrOutputParser
│   Drafts research report │    Returns: full Markdown report
└────────────┬────────────┘
             │ report (str)
             ▼
┌─────────────────────────┐
│   04 · Critic Chain      │  ← ChatPromptTemplate | LLM | StrOutputParser
│   Reviews & scores report│    Returns: Score/10, Strengths, Areas to Improve, Verdict
└─────────────────────────┘
             │
             ▼
      Final State Dict
  { search, reader, writer, critic }
```

The pipeline maintains a **shared state dictionary** that carries outputs between stages — a lightweight alternative to a full graph framework, making the control flow easy to read and extend.

---

## 🤖 The Agents — Explained

### 01 · Search Agent
Built with `create_agent(model, tools=[web_search])`. The `web_search` tool calls the Tavily API with `max_results=5`, returning titles, URLs, and 300-character content snippets. The agent reasons over results and returns a consolidated summary string.

### 02 · Reader Agent
Built with `create_agent(model, tools=[scrape_url])`. It receives the search results, selects the most relevant URL, and calls the `scrape_url` tool — which strips `<script>`, `<style>`, `<nav>`, and `<footer>` tags via BeautifulSoup and returns up to 3,000 characters of clean body text.

### 03 · Writer Chain
A prompt chain (not a tool-using agent) that receives the combined search + scraped research and instructs the LLM to produce a structured report: **Introduction → Key Findings (≥3) → Conclusion → Sources**.

### 04 · Critic Chain
A second prompt chain that receives the finished report and evaluates it strictly, outputting a `Score: X/10`, bullet-pointed Strengths and Areas to Improve, and a one-line verdict.

---

## 🛠️ Tech Stack

| Layer | Technology |
|---|---|
| LLM | Llama 3.3 70B Versatile via Groq API |
| Agent Framework | LangChain (`langchain`, `langchain-core`, `langchain-openai`) |
| Web Search | Tavily Python SDK |
| Web Scraping | `requests` + `BeautifulSoup4` |
| UI | Streamlit (custom dark theme, Google Fonts) |
| Environment Config | `python-dotenv` |
| Output Formatting | `rich` (terminal), native Streamlit Markdown (UI) |
| Data Validation | `pydantic` v2 |
| Language | Python 3.10+ |

---

## 🚀 Setup & Installation

### Prerequisites

- Python 3.10 or higher
- A [Groq API key](https://console.groq.com/) (free tier available)
- A [Tavily API key](https://app.tavily.com/) (free tier available)

### 1. Clone the repository

```bash
git clone https://github.com/angarak994/Multi_agent.git
cd Multi_agent
```

### 2. Create and activate a virtual environment

```bash
python -m venv venv

# macOS / Linux
source venv/bin/activate

# Windows
venv\Scripts\activate
```

### 3. Install dependencies

```bash
pip install -r requirements.txt
```

### 4. Configure environment variables

Create a `.env` file in the project root (see the [Environment Variables](#-environment-variables) section below):

```bash
cp .env.example .env   # if provided, otherwise create manually
```

### 5. Run the application

**Streamlit Web UI (recommended):**
```bash
streamlit run app.py
```
Open your browser at `http://localhost:8501`.

**Terminal / CLI mode:**
```bash
python piplline.py
```
You will be prompted to enter a research topic interactively.

---

## 🔑 Environment Variables

Create a `.env` file in the project root with the following keys:

```env
# Required — Groq API key for LLM inference (Llama 3.3 70B)
# Get yours at: https://console.groq.com/
GROQ_API_KEY=your_groq_api_key_here

# Required — Tavily API key for web search
# Get yours at: https://app.tavily.com/
TAVILY_API_KEY=your_tavily_api_key_here
```

> ⚠️ Never commit your `.env` file. It is already listed in `.gitignore`.

---

## 📁 Folder Structure

```
Multi_agent/
├── app.py              # Streamlit web UI — full dark-themed interface with live pipeline
├── agents.py           # Agent & chain definitions (Search, Reader, Writer, Critic)
├── piplline.py         # Terminal pipeline runner — runs all 4 stages with console output
├── tools.py            # LangChain tools: web_search (Tavily) and scrape_url (BS4)
├── requirements.txt    # All Python dependencies
├── .gitignore          # Standard Python gitignore (includes .env)
└── .env                # ← Create this yourself (not committed)
```

---

## ⚙️ How It Works

1. **User submits a topic** via the Streamlit UI or terminal prompt.
2. **Search Agent** fires a Tavily query, retrieves 5 web results, and returns a structured string of titles, URLs, and snippets.
3. **Reader Agent** receives the search output, picks the most information-dense URL, and scrapes it for up to 3,000 characters of clean prose.
4. **Writer Chain** combines the search summary and scraped content into a single research context, then prompts the LLM to produce a complete, structured report in Markdown.
5. **Critic Chain** evaluates the report independently — scoring it, calling out strengths, identifying gaps, and delivering a verdict.
6. The **final state** (all four outputs) is returned to the UI, where the report renders as native Markdown and can be downloaded as a `.md` file.

---

## 🖥️ UI Usage

The Streamlit interface (`app.py`) provides:

- **Research Topic Input** — A text field with example topics (LLM agents 2025, CRISPR gene editing, Fusion energy progress)
- **⚡ Run Research Pipeline button** — Triggers the full 4-stage pipeline
- **Live Pipeline Status Panel** — Real-time `WAITING / ● RUNNING / ✓ DONE` indicators for each of the four steps
- **Collapsible Raw Outputs** — Expandable sections for Search Results and Scraped Content
- **Final Research Report** — Renders the writer output as formatted Markdown
- **Critic Feedback** — Displayed in a separate panel with score, strengths, and areas to improve
- **⬇ Download Report (.md)** — One-click download of the generated report as a timestamped Markdown file

---

## 🔮 Future Improvements

- **LangGraph integration** — Replace the linear state dict with a proper LangGraph `StateGraph` for conditional branching, retries, and parallel execution
- **Multi-source scraping** — Have the Reader agent scrape 2–3 URLs instead of one and merge content before passing to the Writer
- **Memory / conversation history** — Allow follow-up questions on a generated report within the same session
- **Report export formats** — Add PDF and DOCX export options in addition to Markdown
- **Agent observability** — Integrate LangSmith tracing for full step-level visibility into token usage and latency
- **Configurable LLM backend** — Add a settings panel to switch between Groq, OpenAI, Anthropic, and local Ollama models
- **Topic suggestions** — Use an LLM to auto-suggest related research angles based on initial search results
- **Deployable Docker image** — Containerize the app for one-command cloud deployment

---

## 👤 Author

**Angarak** — [@angarak994](https://github.com/angarak994)

Built with LangChain, Groq, Tavily, and Streamlit.

---

> *Signature Daily · Powered by a LangChain multi-agent pipeline*
