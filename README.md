# Stock Agent

Lightweight stock research agent using local LLMs (Ollama / LM Studio), LangChain tools, Tavily (optional) and DuckDuckGo fallback. Provides tools for fetching prices, fundamentals, technical indicators, and web search (Tavily or free DuckDuckGo Instant Answer API). Includes a Gradio UI.

## Features
- Get current stock price and company info (yfinance)
- Retrieve financial statements and balance sheet items
- Calculate basic technical indicators (SMA, RSI)
- Search financial news and market trends via:
  - Tavily (API key, preferred for richer results)
  - DuckDuckGo Instant Answer API (free fallback, no key required)
- Gradio-based web UI for quick interaction

## Repo layout
- research-agents.py — main app + Gradio UI
- tools.py — LangChain tools (yfinance + search adapters)
- instructions.md — core prompt/instructions used by agents
- subagents.json — configuration for sub-agents
- requirements.txt — Python dependencies
- .env — local environment config (not committed with real secrets)

## Requirements
- Python 3.10+ recommended
- Conda or virtualenv for isolation
- Running local LLM service if using Ollama or LM Studio (optional)
- Internet access for yfinance and DuckDuckGo unless using fully local model + cached data

## Install
1. Create a virtual environment and activate it (example with conda):
   ```
   conda create -n stock-agent python=3.11 -y
   conda activate stock-agent
   ```
2. Install dependencies:
   ```
   pip install -r requirements.txt
   ```

## Environment (.env)
Copy `.env` and edit values. Example (do NOT commit real keys):
```
MODEL_PROVIDER="ollama"           # or "lm_studio"
OLLAMA_MODEL="gemma3:1b"
LM_STUDIO_BASE_URL="http://localhost:1234/v1"
LM_STUDIO_MODEL="local-model"
LM_STUDIO_API_KEY="your-lm-studio-key"
TAVILY_API_KEY=""                 # set to use Tavily; leave empty to use DuckDuckGo
GRADIO_SERVER_NAME="0.0.0.0"
GRADIO_SERVER_PORT="8001"
RECURSION_LIMIT="30"
```

- To use DuckDuckGo fallback: leave `TAVILY_API_KEY` empty.
- To use Tavily: add your Tavily API key to `TAVILY_API_KEY`.

## Run
Start the app (Gradio UI will launch on the host/port from `.env`):
```
python research-agents.py
```
Open http://localhost:8001 (or the port you configured).

## How search is selected
- If `TAVILY_API_KEY` is set, tools will use TavilyClient.
- If `TAVILY_API_KEY` is empty, the project uses DuckDuckGo Instant Answer API for basic free searches.

## Troubleshooting
- ImportError related to `deepagents` / `langchain` (example: `cannot import name 'ToolConfig'`):
  - This indicates a version mismatch between `deepagents` and `langchain`.
  - Check installed versions:
    ```
    pip show deepagents langchain
    ```
  - Try upgrading/downgrading `langchain` to match `deepagents` requirements, or reinstall `deepagents`:
    ```
    pip install --upgrade langchain deepagents
    ```
    or pin to a known compatible version per `deepagents` docs:
    ```
    pip install langchain==<required-version> deepagents==<required-version>
    ```
  - If problem persists, consult `deepagents` README or open an issue on the `deepagents` repo.

- yfinance returns empty data:
  - Check symbol correctness (e.g., "AAPL").
  - Ensure network access.

- Gradio port already in use:
  - Change `GRADIO_SERVER_PORT` in `.env` to an available port and restart.

## Development notes
- Tools are defined in `tools.py` with the `@tool` decorator from `langchain_core`.
- Search functions return raw JSON/text; the agent orchestrates tool calls.
- Keep secrets out of version control; use `.env` and a local secrets manager for production.

## Contributing
- Create issues for bugs or feature requests.
- For breaking dependency changes (LangChain / DeepAgents), prefer updating `requirements.txt` and documenting the expected versions.

## License
MIT (or specify your preferred license)
