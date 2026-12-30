# Basic Deep Agent

A simple research agent built with [Deep Agents](https://github.com/langchain-ai/deepagents), Google Gemini and Tavily web search.

## Features

- Searches the web for current information
- Plans and runs multi-step research
- Returns a short answer with source links

## Requirements

- Python 3.11 or newer
- A Gemini API key (Google AI Studio)
- A Tavily API key (app.tavily.com)

## Setup

```bash
python -m venv venv

# Windows (PowerShell)
venv\Scripts\Activate.ps1
# Mac / Linux
source venv/bin/activate

pip install deepagents langchain-google-genai tavily-python python-dotenv
```

Create a `.env` file in the project folder:

```
GOOGLE_API_KEY=your-gemini-key
TAVILY_API=your-tavily-key
```

Add `.env` and `venv/` to `.gitignore`.

## Code (`agent.py`)

```python
import os
from typing import Literal

from dotenv import load_dotenv
from deepagents import create_deep_agent
from tavily import TavilyClient

load_dotenv()
tavily_client = TavilyClient(api_key=os.getenv("TAVILY_API"))


def web_search(
    query: str,
    max_results: int = 5,
    topic: Literal["general", "news", "finance"] = "general",
    include_raw_content: bool = False,
):
    """Run a web search."""
    return tavily_client.search(
        query,
        max_results=max_results,
        topic=topic,
        include_raw_content=include_raw_content,
    )


agent = create_deep_agent(
    model="google_genai:gemini-3.5-flash-lite",
    tools=[web_search],
    system_prompt=(
        "You are a research assistant. Use web_search to find current "
        "information, then give a short answer with source links."
    ),
)

if __name__ == "__main__":
    question = input("Ask a question: ")
    result = agent.invoke({"messages": [{"role": "user", "content": question}]})
    print(result["messages"][-1].text)
```

## Run

```bash
python agent.py
```

## How it works

1. You ask a question.
2. The model decides whether it needs to search.
3. It calls `web_search` and reads the results.
4. It repeats if needed, then answers.

## Troubleshooting

| Problem | Fix |
|---|---|
| `ModuleNotFoundError` | Activate the virtual environment and reinstall the packages |
| API key error | Check the names in `.env` |
| Model not found | Check the model name in Google AI Studio |
