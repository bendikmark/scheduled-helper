# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Project Overview

This is a Python-based scheduled news search application that runs via GitHub Actions. It uses OpenAI's GPT-5-nano model with web search capabilities to find positive Norwegian news articles every 15 minutes.

## Architecture

- **Main script**: `news_search.py` - Contains the core functionality for searching news using OpenAI's responses API with web_search_preview tool
- **Dependencies**: Minimal Python setup with `openai>=1.3.0` and `requests>=2.31.0` 
- **Automation**: GitHub Actions workflow (`.github/workflows/hourly-news-search.yml`) handles scheduled execution every 15 minutes
- **Output**: JSON files with timestamps (`news_results_YYYYMMDD_HHMMSS.json` and `news_results_latest.json`)

## Key Components

### News Search Logic (`news_search.py`)
- Uses OpenAI responses API with `gpt-5-nano` model
- Implements retry logic with exponential backoff (3 attempts max)
- Configured for Trondheim, Norway location context
- Extracts and validates URLs from AI responses
- Handles errors gracefully with structured error output

### GitHub Actions Workflow
- Runs on schedule: `*/15 * * * *` (every 15 minutes)
- Manual trigger available with optional debug logging
- Python 3.12 with pip caching for performance
- Validates OPENAI_API_KEY secret before execution
- Uploads results as artifacts (30-day retention)
- Provides job summaries with JSON results

## Development Commands

**Install dependencies:**
```bash
pip install -r requirements.txt
```

**Run manually:**
```bash
export OPENAI_API_KEY="your-key-here"
python news_search.py
```

**Test workflow locally (requires act or similar):**
```bash
# Manual trigger simulation
gh workflow run "Hourly News Search" --ref main
```

## Configuration

- **Location**: Trondheim, Norway (hardcoded in script)
- **Search context**: Low (for efficiency)
- **Text verbosity**: Low  
- **Reasoning effort**: Minimal
- **API Key**: Set `OPENAI_API_KEY` as GitHub repository secret

## Output Format

Results are saved as JSON with structure:
- `timestamp`: ISO format timestamp
- `news_urls`: Array of found URLs (limited to 1)
- `model_used`: "gpt-5-nano"
- `url_count`: Number of URLs found
- `usage`: API usage statistics
- `status`: "success" or "error"