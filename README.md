# AI Research Agent

A simple AI-powered research assistant built with **LangChain**, **LangGraph**, and **Groq's LLaMA 3.3 70B** model. The agent can search the web, read content directly from URLs, and produce a structured research report on any given topic.

## Features

- 🔍 **Web Search** — Uses Tavily Search to find up-to-date information on any topic.
- 🌐 **URL Reading** — Custom tool to fetch and extract readable text content from any webpage.
- 🤖 **ReAct Agent** — Built using LangGraph's `create_react_agent` for reasoning + tool-use workflows.
- 📄 **Structured Output** — Automatically formats research into:
  - Summary
  - Key Developments
  - Impact on Industries
  - Sources

## Tech Stack

- [LangChain](https://www.langchain.com/)
- [LangGraph](https://langchain-ai.github.io/langgraph/)
- [Groq](https://groq.com/) (LLaMA 3.3 70B Versatile)
- [Tavily Search](https://tavily.com/)
- [BeautifulSoup4](https://www.crummy.com/software/BeautifulSoup/)
- [python-dotenv](https://pypi.org/project/python-dotenv/)

## Installation

1. Clone this repository:
   ```bash
   git clone https://github.com/MuhammadSaqib312/ai-research-agent.git
   cd ai-research-agent
   ```

2. Install the required dependencies:
   ```bash
   pip install langchain langchain-groq langchain-tavily langgraph beautifulsoup4 requests python-dotenv
   ```

3. Create a `.env` file in the root directory and add your API keys:
   ```env
   GROQ_API_KEY=your_groq_api_key_here
   TAVILY_API_KEY=your_tavily_api_key_here
   ```

## Usage

Run the script:
```bash
python Ai_research_agent.py
```

By default, the agent will research **"the latest developments in Artificial Intelligence in 2025"** and print a structured report to the console. You can modify the query inside the script to research any topic of your choice.

## How It Works

1. The agent is initialized with two tools:
   - `read_url` — fetches and cleans text content from a given webpage.
   - `travly` (Tavily Search) — performs live web searches.
2. A system prompt instructs the agent to act as a professional research assistant and structure its response into clear sections.
3. The agent reasons step-by-step (ReAct pattern), decides which tools to use, gathers information, and compiles a final report.

## Example Output Sections

```
## Summary
## Key Developments
## Impact on Industries
## Sources
```



