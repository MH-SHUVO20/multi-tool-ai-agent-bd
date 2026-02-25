# Multi-Tool AI Agent for Bangladesh

## Project Overview

This project builds a local multi-tool AI agent for Bangladesh-focused information retrieval.
It combines structured database querying with web search so users can ask one question interface for both data and general knowledge.

The system automatically decides whether a question should be answered from:

- Data/statistics questions -> SQLite database tools
- General knowledge/policy questions -> Web search tool

Main notebook: [notebooks/Multi_Tool_AI_Agent_Bangladesh.ipynb](notebooks/Multi_Tool_AI_Agent_Bangladesh.ipynb)

## Quick Start

1. Install dependencies

```bash
pip install -r requirements.txt
```

2. Create `.env` in project root

```env
TAVILY_API_KEY=your_tavily_api_key
```

3. Start Ollama

```bash
ollama pull mistral
ollama serve
```

4. Open and run [notebooks/Multi_Tool_AI_Agent_Bangladesh.ipynb](notebooks/Multi_Tool_AI_Agent_Bangladesh.ipynb) from top to bottom.

## Project Structure

```
README.md
requirements.txt
data/
  databases/
  raw/
    hospitals.csv
    institutions.csv
    restaurants.csv
notebooks/
  Multi_Tool_AI_Agent_Bangladesh.ipynb
```

## What It Does

1. Loads and cleans CSV data
2. Builds three SQLite databases:
   - `institutions.db` -> `institutions`
   - `hospitals.db` -> `hospitals`
   - `restaurants.db` -> `restaurants`
3. Exposes DB tools:
   - `InstitutionsDBTool`
   - `HospitalsDBTool`
   - `RestaurantsDBTool`
4. Adds `WebSearchTool` using Tavily
5. Runs a main agent executor for routing, SQL generation/validation, and natural-language answers

## System Flow

1. User asks a question
2. Router selects one tool (`InstitutionsDBTool`, `HospitalsDBTool`, `RestaurantsDBTool`, or `WebSearchTool`)
3. For DB tools, the agent generates and validates SQL against the expected table/schema
4. Tool executes query and returns structured result
5. Agent formats final response into readable text

## Main Components

- Data pipeline: CSV load, column normalization, SQLite export
- Tool layer: three DB tools plus one web search tool
- Routing layer: intent-based selection of DB vs web path
- SQL safety layer: `SELECT`-only validation and schema checks
- Response layer: concise, natural-language final answer

## Output Format

Each answer is displayed with:

- selected tool
- generated SQL (for DB queries)
- final answer text

This makes the execution trace easy to inspect and debug.

## Query Routing Examples

- How many hospitals are in Dhaka? -> `HospitalsDBTool`
- List top 10 hospitals in Dhaka with bed capacity. -> `HospitalsDBTool`
- Which universities in Bangladesh offer medical degrees? -> `InstitutionsDBTool`
- Find restaurants in Chattogram serving biryani. -> `RestaurantsDBTool`
- What is the healthcare policy of Bangladesh? -> `WebSearchTool`
- How many government institutions are in Rajshahi? -> `InstitutionsDBTool`

## Notes

- Hospitals data does not include a `bed_capacity` column.
- Restaurants data has no city column, so location filtering uses `address`.
- Government-institution count uses `management_type='GOVERNMENT'` plus district filtering.

## Troubleshooting

- If Ollama calls fail, check that `ollama serve` is running and model `mistral` is available.
- If web search fails, verify `TAVILY_API_KEY` in `.env`.
- If imports fail in notebook, reinstall dependencies with `pip install -r requirements.txt`.
- If DB results are empty, rerun all notebook cells from top to bottom to rebuild SQLite files.

## Why `temperature=0` in Ollama?

`temperature=0` is used for stable, repeatable outputs in routing and SQL generation.
It does **not** mean the model is broken or inactive.

- Lower temperature -> more deterministic, fewer random variations
- Higher temperature (for example `0.3` to `0.8`) -> more creative responses

## Tech Stack

- Python
- Pandas
- SQLite
- LangChain (`langchain`, `langchain-core`, `langchain-community`)
- LangChain Ollama (`langchain-ollama`)
- Tavily (`tavily-python`)



