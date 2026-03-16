# Upwork Apply

> A Claude Code skill for scraping Upwork jobs and generating personalized proposals with cover letters

## What This Does

Scrapes Upwork jobs matching AI/automation keywords via Apify, applies post-scrape filters (budget, experience, client verification), discovers contact names using Claude, generates ultra-short 35-word cover letters and full proposals as formatted Google Docs, builds one-click apply links, and outputs everything to a Google Sheet. Supports parallel processing with configurable worker count.

## Installation

```bash
git clone https://github.com/{{your_name}}-aif/cc-skill-upwork-apply.git ~/.claude/skills/upwork-apply
```

Then invoke with `/upwork-apply` in Claude Code.

## Prerequisites

- Python 3
- `pip install anthropic google-api-python-client google-auth-oauthlib`
- Google OAuth credentials for Sheets + Docs + Drive output

## Required API Keys

| Variable | Purpose |
|----------|---------|
| `APIFY_API_TOKEN` | Upwork job scraping via Apify |
| `ANTHROPIC_API_KEY` | Proposal and cover letter generation with Claude |

## Usage Examples

```bash
# Default scrape: 50 jobs from last 24 hours
/upwork-apply

# Custom keywords with filters
/upwork-apply "ai agent, n8n" --limit 100 --days 3 --verified-payment

# Filtered by experience and client spend
/upwork-apply --experience "intermediate,expert" --min-spent 1000
```

## License

MIT
