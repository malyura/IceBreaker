# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

Ice Breaker is a Flask-based web application that generates personalized conversation starters by analyzing LinkedIn and Twitter profiles using LangChain and OpenAI.

## Development Setup

This project uses **Pipenv** for dependency management. Ensure you have Python 3.10+ and pipenv installed.

### Environment Configuration
Before running the application, set up your environment variables:
```bash
# Copy the example env file and add your API keys
cp .env.example .env
```

Required keys: `OPENAI_API_KEY`, `SCRAPIN_API_KEY`, `TAVILY_API_KEY`. Optional: Twitter API keys and LangSmith tracing.

## Development Commands

### Running the Application
```bash
# Install dependencies
pipenv install

# Run the Flask application (runs on localhost:5000)
pipenv run python app.py

# Or directly with pipenv shell
pipenv shell
python app.py
```

### Code Quality Tools
```bash
# Format code with Black
pipenv run black .

# Sort imports with isort
pipenv run isort .

# Lint code with pylint
pipenv run pylint [module_name]
```

### Testing
```bash
# Note: No test files currently exist, but the README mentions pytest
pipenv run pytest .
```

## Architecture & Key Components

### Core Pipeline Flow
1. **Web Interface** (`app.py`): Flask server handling UI and API endpoints
2. **Main Logic** (`ice_breaker.py`): Orchestrates the entire ice breaker generation pipeline
3. **Agent System**: Profile lookup agents for LinkedIn and Twitter discovery
4. **Data Extraction**: Third-party integrations for scraping social media data
5. **AI Processing**: LangChain chains for generating summaries, interests, and ice breakers
6. **Output Parsing**: Structured response formatting using Pydantic models

### Key Modules

- **agents/**: LangChain ReAct agents for profile discovery
  - `linkedin_lookup_agent.py`: Finds LinkedIn profile URLs (uses GPT-4o-mini)
  - `twitter_lookup_agent.py`: Finds Twitter/X usernames (uses GPT-4o-mini)
  - Uses Tavily for web search to find LinkedIn/Twitter profiles
  - Leverages LangChain hub prompts (hwchase17/react)

- **chains/**: Custom LangChain sequences for AI processing
  - `get_summary_chain()`: Generates profile summary and facts (temperature=0)
  - `get_interests_chain()`: Identifies 3 topics of interest (temperature=0)
  - `get_ice_breaker_chain()`: Creates 2 creative ice breakers (temperature=1)
  - All chains use GPT-3.5-turbo

- **third_parties/**: External API integrations
  - LinkedIn scraping via Scrapin.io API
  - Twitter data via Twitter API (with mock fallback for testing)

- **tools/**: Utility functions for web search using Tavily

- **output_parsers.py**: Pydantic models for structured outputs (Summary, TopicOfInterest, IceBreaker)

## API Dependencies

Required environment variables in `.env`:
- `OPENAI_API_KEY` - OpenAI API for LLM
- `SCRAPIN_API_KEY` - Scrapin.io for LinkedIn data
- `TAVILY_API_KEY` - Tavily for web search
- `TWITTER_API_KEY`, `TWITTER_API_SECRET`, `TWITTER_ACCESS_TOKEN`, `TWITTER_ACCESS_SECRET` - Optional Twitter API

Optional LangSmith tracing:
- `LANGCHAIN_TRACING_V2=true`
- `LANGCHAIN_API_KEY`
- `LANGCHAIN_PROJECT=ice_breaker`

## Development Notes

### Model Configuration
| Component | Model | Purpose |
|-----------|-------|---------|
| LinkedIn Agent | GPT-4o-mini | Profile URL lookup via web search |
| Twitter Agent | GPT-4o-mini | Twitter username extraction |
| Summary Chain | GPT-3.5-turbo | Profile analysis (temperature=0) |
| Interests Chain | GPT-3.5-turbo | Interest identification (temperature=0) |
| Ice Breaker Chain | GPT-3.5-turbo | Creative generation (temperature=1) |

### Key Implementation Details
- Twitter integration uses mock implementation (`scrape_user_tweets_mock`) for testing when actual Twitter API is unavailable
- Flask runs in debug mode by default on host `0.0.0.0` (accessible at `localhost:5000`)
- LangChain agents use verbose mode for debugging output
- No unit tests currently implemented despite pytest in Pipfile

### Debugging & Tracing
To enable detailed tracing of LangChain operations:
1. Set `LANGCHAIN_TRACING_V2=true` in `.env`
2. Provide a valid `LANGCHAIN_API_KEY` 
3. Optionally set `LANGCHAIN_PROJECT=ice_breaker`
4. Traces will appear in the LangSmith dashboard for inspection