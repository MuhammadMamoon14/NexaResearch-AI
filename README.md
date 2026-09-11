# 🔬 Multi-Agent Research System

An automated research pipeline powered by local LLMs (via [Ollama](https://ollama.com)), LangChain/LangGraph agents, and Tavily web search — with a Streamlit UI. Give it a topic, and it will search the web, scrape the most relevant source, write a structured report, and critique its own output.

## How it works

The pipeline runs four stages in sequence, passing state between each:

1. **Search Agent** — uses Tavily web search to find recent, relevant sources on the topic.
2. **Reader Agent** — picks the most relevant URL from the search results and scrapes it for deeper content.
3. **Writer Chain** — synthesizes the search results and scraped content into a structured report (Introduction, Key Findings, Conclusion, Sources).
4. **Critic Chain** — reviews the report and returns a score, strengths, areas to improve, and a verdict.

```
Topic → Search Agent → Reader Agent → Writer Chain → Critic Chain → Report + Feedback
```

## Tech stack

- [LangChain](https://www.langchain.com/) (`create_agent`) + [LangGraph](https://www.langchain.com/langgraph) for the agent loop
- [Ollama](https://ollama.com) running `llama3.2` locally as the LLM
- [Tavily](https://tavily.com/) for web search
- [BeautifulSoup](https://www.crummy.com/software/BeautifulSoup/) for scraping
- [Streamlit](https://streamlit.io/) for the UI

## Project structure

```
.
├── agents.py         # Agent + chain definitions (search agent, reader agent, writer chain, critic chain)
├── tools.py          # LangChain tools: web_search (Tavily), scrape_url (BeautifulSoup)
├── pipeline.py        # CLI entry point — runs the full pipeline end to end
├── app.py             # Streamlit UI for the same pipeline
├── requirements.txt
├── .env               # Your API keys (not committed — see below)
└── LICENSE
```

## Setup

### 1. Clone and create a virtual environment

```bash
git clone <your-repo-url>
cd "Multiple Agent Research System"
python -m venv myvenv
myvenv\Scripts\activate      # Windows
# source myvenv/bin/activate  # macOS/Linux
```

### 2. Install dependencies

```bash
pip install -r requirements.txt
```

### 3. Install and start Ollama

Download Ollama from [ollama.com/download](https://ollama.com/download), then pull the model used by this project:

```bash
ollama pull llama3.2
```

Ollama typically runs as a background service after install. If needed, start it manually:

```bash
ollama serve
```

### 4. Set up your API key

Create a `.env` file in the project root (this file is git-ignored — never commit it):

```
TAVILY_API_KEY=your_tavily_api_key_here
```

Get a free Tavily API key at [tavily.com](https://tavily.com/).

## Usage

**Streamlit UI:**

```bash
streamlit run app.py
```

**Command line:**

```bash
python pipeline.py
```

You'll be prompted for a research topic, and the pipeline will print progress through each of the four stages.

## Notes

- All inference runs locally through Ollama — no OpenAI/Anthropic API key needed for the LLM itself, only Tavily for search.
- Response quality depends on the local model (`llama3.2` by default) — swap the model name in `agents.py` to use a different Ollama model.

## License

This project is licensed under the MIT License — see [LICENSE](LICENSE) for details.
