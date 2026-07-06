---
name: firecrawl
description: Web scraping and crawling using Firecrawl API. Use when the user asks to scrape websites, extract content from web pages, convert web pages to markdown, crawl multiple pages, or use Firecrawl's API for web data extraction.
---

# Firecrawl Skill

This skill provides instructions for using Firecrawl (by Mendable) to scrape and crawl websites.

## Overview

Firecrawl is a powerful web scraping API that converts websites into clean markdown or structured data. It handles JavaScript rendering, anti-bot measures, and provides reliable extraction.

## Key Features

- **Scrape**: Extract content from a single URL and convert to markdown
- **Crawl**: Scrape multiple pages from a website starting from a seed URL
- **Extract**: Extract structured data from web pages using LLM-powered parsing

## Basic Usage

### 1. Scrape a Single Page

`ash
curl https://api.firecrawl.dev/v1/scrape \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer YOUR_API_KEY' \
  -d '{
    "url": "https://example.com",
    "formats": ["markdown"]
  }'
`

### 2. Crawl a Website

`ash
curl https://api.firecrawl.dev/v1/crawl \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer YOUR_API_KEY' \
  -d '{
    "url": "https://example.com",
    "limit": 100,
    "scrapeOptions": {
      "formats": ["markdown"]
    }
  }'
`

### 3. Extract Structured Data

`ash
curl https://api.firecrawl.dev/v1/extract \
  -H 'Content-Type: application/json' \
  -H 'Authorization: Bearer YOUR_API_KEY' \
  -d '{
    "urls": ["https://example.com/page1", "https://example.com/page2"],
    "prompt": "Extract product names and prices",
    "schema": {
      "type": "object",
      "properties": {
        "products": {
          "type": "array",
          "items": {
            "type": "object",
            "properties": {
              "name": {"type": "string"},
              "price": {"type": "number"}
            }
          }
        }
      }
    }
  }'
`

## Best Practices

- Always set appropriate rate limits when crawling
- Use excludePaths and includePaths to target specific sections
- Cache results to avoid re-scraping
- Handle pagination and dynamic content
- Monitor API usage and credits

## API Reference

- Base URL: https://api.firecrawl.dev
- Documentation: https://docs.firecrawl.dev
- Python SDK: https://github.com/mendableai/firecrawl
- Node.js SDK: https://www.npmjs.com/package/firecrawl

## Error Handling

Common errors:
- **401**: Invalid API key
- **429**: Rate limit exceeded, retry with exponential backoff
- **503**: Service temporarily unavailable

## Integration with Codex

When using this skill:
1. Ask the user for their Firecrawl API key (or use environment variable)
2. Determine the scraping/crawling goal
3. Construct appropriate API calls
4. Process and format the extracted data
5. Save results to appropriate locations
