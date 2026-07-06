# WANG-firecrawl-skill

Codex skill for web scraping using Firecrawl API.

## Features

- Scrape single web pages to markdown
- Crawl entire websites
- Extract structured data with LLM
- Handle JavaScript-rendered content
- Bypass anti-bot measures

## Installation

Install this skill into Codex using:

`ash
python "\..\skills\.system\skill-installer\scripts\install-skill-from-github.py" \\
  --repo zdw197231/WANG-firecrawl-skill \\
  --path .codex/skills/firecrawl
`

## Usage

This skill enables Codex to use the Firecrawl API for web scraping tasks. You'll need a Firecrawl API key from [firecrawl.dev](https://firecrawl.dev).

## API Documentation

- [Firecrawl Docs](https://docs.firecrawl.dev)
- [Python SDK](https://github.com/mendableai/firecrawl)
