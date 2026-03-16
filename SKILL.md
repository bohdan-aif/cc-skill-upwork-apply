---
name: upwork-apply
description: Scrape Upwork jobs and generate personalized proposals with cover letters. Use when the user asks to find Upwork jobs, apply to Upwork gigs, generate Upwork proposals, or scrape freelance opportunities.
argument-hint: [keywords] [limit] [days]
disable-model-invocation: true
---

# Upwork Job Scrape & Apply Pipeline

Scrape Upwork jobs matching AI/automation keywords, generate personalized cover letters and proposals, and output to a Google Sheet with one-click apply links.

## Inputs

| Input | Required | Default | Example |
|-------|----------|---------|---------|
| Keywords | No | automation, ai agent, n8n, gpt, workflow, api integration, scraping, ai consultant | "ai agent, n8n" |
| Limit | No | 50 | 100 |
| Days | No | 1 (last 24h) | 3 |
| --verified-payment | No | false | Include flag |
| --min-spent | No | 0 | 1000 |
| --experience | No | all | "intermediate,expert" |

If arguments provided: `$ARGUMENTS`

## Prerequisites

- `APIFY_API_TOKEN` — Upwork job scraping via Apify free tier
- `ANTHROPIC_API_KEY` — Proposal generation with Claude Opus
- Google OAuth credentials — Sheets + Docs + Drive output
- Token file: `config/token.json` with required scopes

## Process

### Step 1: Scrape Upwork Jobs via Apify

Run the scraper script from `~/Projects/agency/outreach/workflows/Executions/`:

```bash
python upwork_apify_scraper.py \
  --limit 50 \
  --days 1 \
  --verified-payment \
  -o .tmp/upwork_jobs_batch.json
```

Uses Apify actor `upwork-vibe~upwork-job-scraper` (PPE $0/event, free tier).

**Apify free tier filters** (only these work at scrape time):
- `limit` — max jobs to fetch
- `fromDate` — jobs posted after date
- `toDate` — jobs posted before date

**ALL other filters are post-scrape** including:
- Budget filters (min/max hourly, min/max fixed price)
- Experience level filtering
- Client verification status
- Client spend/hire history

### Step 2: Post-Scrape Filtering

After fetching from Apify, apply client-side filters:

```python
def filter_jobs(
    jobs: list[dict],
    keyword: str = None,
    min_hourly: float = None,
    max_hourly: float = None,
    min_fixed: float = None,
    max_fixed: float = None,
    experience_levels: list[str] = None,
    verified_payment: bool = False,
    min_client_spent: float = None,
    min_client_hires: int = None,
) -> list[dict]:
    filtered = []
    for job in jobs:
        # Keyword filter (title + description)
        if keyword:
            text = (job.get('title', '') + ' ' + job.get('description', '')).lower()
            if keyword.lower() not in text:
                continue

        # Budget filters
        budget = job.get('budget', {})
        hourly = budget.get('hourlyRate', {})
        fixed = budget.get('fixedBudget')

        # Apply hourly rate filter
        if min_hourly or max_hourly:
            hourly_max = hourly.get('max') or hourly.get('min', 0)
            if hourly_max == 0 and not fixed:
                continue
            if min_hourly and hourly_max < min_hourly:
                continue
            if max_hourly and hourly.get('min', 0) > max_hourly:
                continue

        # Apply fixed price filter
        if min_fixed or max_fixed:
            if not fixed:
                continue
            if min_fixed and fixed < min_fixed:
                continue
            if max_fixed and fixed > max_fixed:
                continue

        # Experience level filter
        if experience_levels:
            job_level = job.get('vendor', {}).get('experienceLevel', '').upper()
            level_match = any(
                lvl.upper() in job_level or job_level in lvl.upper()
                for lvl in experience_levels
            )
            if not level_match:
                continue

        # Client filters
        client = job.get('client', {})
        if verified_payment and not client.get('paymentMethodVerified'):
            continue
        if min_client_spent:
            spent = client.get('stats', {}).get('totalSpent', 0)
            if spent < min_client_spent:
                continue
        if min_client_hires:
            hires = client.get('stats', {}).get('totalHires', 0)
            if hires < min_client_hires:
                continue

        filtered.append(job)
    return filtered
```

### Step 3: Contact Name Discovery via Claude Opus

For each job, discover the contact name using Claude Opus 4.5:

```python
def discover_contact_name(job: dict, anthropic_client) -> dict:
    """
    Returns: {
        "name": str | None,
        "confidence": "high" | "medium" | "low" | None,
        "source": "description" | "company_research" | None,
        "hedge": bool
    }
    """
    response = anthropic_client.messages.create(
        model="claude-opus-4-5-20251101",
        max_tokens=300,
        messages=[{
            "role": "user",
            "content": f"""Analyze this Upwork job posting and find the name of the person who posted it.

TITLE: {job['title']}

DESCRIPTION:
{job['description'][:1500]}

Look for:
1. Signatures at the end (e.g., "Thanks, John" or "- Sarah")
2. Self-introductions (e.g., "My name is..." or "I'm Mike...")
3. Company/product names that you recognize - if so, who is the likely founder/CEO?
4. Any other clues about who posted this

Respond in this exact JSON format:
{{"name": "FirstName", "confidence": "high/medium/low", "source": "description/company_research", "hedge": true/false}}

Rules:
- "name": First name only, or null if not found
- "confidence": "high" if name is explicitly stated, "medium" if inferred from company, "low" if guessing
- "source": "description" if found in text, "company_research" if inferred from company name
- "hedge": true if confidence is medium or low (we should hedge in our greeting), false if high

If you cannot determine a name with reasonable confidence, return:
{{"name": null, "confidence": null, "source": null, "hedge": false}}

Return ONLY the JSON, no other text."""
        }]
    )
    result = json.loads(response.content[0].text.strip())
    return result
```

**Three tiers of contact discovery**:

1. **High confidence** — from description signatures:
   - "Thanks, John" → name: "John", confidence: "high", hedge: false
   - Greeting: "Hey John"

2. **Medium confidence** — from company research:
   - "We're building at TechCorp..." → name: "Mike" (if founder known), confidence: "medium", hedge: true
   - Greeting: "Hey Mike (if I have the right person)"

3. **Low confidence** — no identifiable name:
   - name: null
   - Greeting: "Hey"

### Step 4: Generate Cover Letters (35 words max)

Generate ultra-short cover letters that stay above the fold:

```python
def generate_cover_letter(job: dict, proposal_doc_url: str, client) -> str:
    """Generate cover letter using Opus 4.5 with extended thinking."""
    prompt = f"""Generate a short, personalized Upwork cover letter for this job.

JOB DETAILS:
Title: {job['title']}
Skills: {job['skills']}
Budget: {job['budget']}

COVER LETTER FORMAT (follow EXACTLY - must fit above the fold):
"Hi. I work with [2-4 word paraphrase] daily & just built a [2-5 word thing]. Free walkthrough: [LINK]"

EXAMPLES of good paraphrases:
- "n8n automations" not "n8n workflow automation pipelines"
- "AI agents" not "AI-powered autonomous agent systems"
- "Zapier workflows" not "Zapier integration and automation workflows"
- "CRM setups" not "customer relationship management system configurations"

RULES:
- Total must be under 35 words (critical - must stay above the fold)
- [2-4 word paraphrase] = very short description of their need
- [2-5 word thing] = specific relevant thing you built
- End with: Free walkthrough: [LINK]
- No "I'm excited", "I'd love to", or any filler

Return ONLY the cover letter text, nothing else. The [LINK] placeholder will be replaced."""

    response = client.messages.create(
        model="claude-opus-4-5-20251101",
        max_tokens=8000,
        thinking={
            "type": "enabled",
            "budget_tokens": 5000
        },
        messages=[{"role": "user", "content": prompt}]
    )

    # Extract text from response (skip thinking blocks)
    for block in response.content:
        if block.type == "text":
            text = block.text.strip()
            # Replace [LINK] placeholder with actual doc URL
            text = text.replace('[LINK]', proposal_doc_url)
            text = text.replace('[link]', proposal_doc_url)
            return text
    return ""
```

**Cover Letter Format** (exact template):
```
Hi. I work with [2-4 word paraphrase] daily & just built a [2-5 word thing]. Free walkthrough: [PROPOSAL_DOC_LINK]
```

Example:
```
Hi. I work with n8n automations daily & just built an AI lead scoring pipeline. Free walkthrough: https://docs.google.com/document/d/xyz
```

### Step 5: Generate Full Proposals as Google Docs

Generate conversational, first-person proposals:

```python
def generate_proposal(job: dict, client, contact_info: dict = None) -> str:
    """Generate project proposal using Opus 4.5 with extended thinking."""

    # Format greeting based on contact discovery
    if contact_info and contact_info.get("name"):
        name = contact_info["name"]
        if contact_info.get("hedge"):
            greeting = f"Hey {name} (if I have the right person)"
        else:
            greeting = f"Hey {name}"
    else:
        greeting = "Hey"

    prompt = f"""Write a personalized project proposal for this Upwork job. Write as Nick - first person, conversational, direct.

JOB DETAILS:
Title: {job['title']}
Description: {job.get('description', '')[:500]}
Skills Required: {job['skills']}
Budget: {job['budget']}

PROPOSAL FORMAT:

{greeting}.

I spent ~15 minutes putting this together for you. In short, it's how I would create your [2-4 word paraphrase of their system/need] end to end.

I've worked with $MM companies like Anthropic (yes—that Anthropic) and I have a lot of experience designing/building similar workflows.

Here's a step-by-step, along with my reasoning at every point:

My proposed approach

[Provide 4-6 detailed numbered steps. For each step:
- Start with what you'd do
- Explain WHY this approach (the reasoning)
- Mention specific tools/tech where relevant (n8n, Claude API, Zapier, Make, GPT, etc.)
- Keep it conversational, like you're explaining to a smart person]

What you'll get

[2-3 concrete deliverables, be specific]

Timeline

[Realistic estimate, conversational tone]

TONE RULES:
- First person ("I would...", "Here's how I'd...")
- Direct and confident, not salesy
- Like you're talking to a peer, not pitching
- Specific technical details, no fluff
- Use plain text with clear section headers (no markdown symbols like ** or #)
- Total ~300 words

Return ONLY the proposal text."""

    response = client.messages.create(
        model="claude-opus-4-5-20251101",
        max_tokens=10000,
        thinking={
            "type": "enabled",
            "budget_tokens": 8000
        },
        messages=[{"role": "user", "content": prompt}]
    )

    for block in response.content:
        if block.type == "text":
            return block.text.strip()
    return ""
```

**Proposal Format** (full template):
```
Hey [name if available].

I spent ~15 minutes putting this together for you. In short, it's how I would create your [paraphrased thing] system end to end.

I've worked with $MM companies like Anthropic (yes—that Anthropic) and I have a lot of experience designing/building similar workflows.

Here's a step-by-step, along with my reasoning at every point:

My proposed approach

1. [Step with reasoning]
2. [Step with reasoning]
3. [Step with reasoning]
4. [Step with reasoning]

What you'll get

- [Deliverable 1]
- [Deliverable 2]
- [Deliverable 3]

Timeline

[Realistic estimate, conversational tone]
```

Tone: Direct, confident, peer-to-peer. Not salesy or formal. Written as Nick in first person.

### Step 6: Create Google Docs with Retry Logic

Create Google Docs with exponential backoff retry (4x: 1.5s, 3s, 6s, 12s):

```python
import threading

# Semaphore to serialize Google Doc creation (prevents SSL/rate limit errors)
DOC_CREATION_LOCK = threading.Semaphore(1)

def retry_with_backoff(func, max_retries=5, base_delay=2.0):
    """Execute function with exponential backoff retry."""
    for attempt in range(max_retries):
        try:
            return func()
        except Exception as e:
            if attempt == max_retries - 1:
                raise
            delay = base_delay * (2 ** attempt)
            print(f"    Retry {attempt + 1}/{max_retries} after {delay}s: {str(e)[:40]}...")
            time.sleep(delay)
    return None

def create_formatted_google_doc(title: str, content: str, drive_service, docs_service) -> str:
    """Create a Google Doc with properly formatted proposal content."""

    # Create the document
    doc = docs_service.documents().create(body={
        'title': f"Proposal: {title[:50]}"
    }).execute()

    doc_id = doc.get('documentId')

    # Parse content and build formatting requests
    requests = []
    current_index = 1

    # Split into lines and process
    lines = content.split('\n')

    # Section headers to make bold
    headers = ['My proposed approach', 'What you\'ll get', 'Timeline',
               'Project Understanding', 'Proposed Approach', 'Deliverables']

    for line in lines:
        if not line.strip():
            requests.append({
                'insertText': {
                    'location': {'index': current_index},
                    'text': '\n'
                }
            })
            current_index += 1
            continue

        # Check if this is a header
        is_header = any(line.strip().startswith(h) or line.strip() == h for h in headers)

        # Check if this is a bullet point
        is_bullet = line.strip().startswith('- ') or line.strip().startswith('• ')

        if is_bullet:
            clean_line = line.strip()[2:].strip()
            text_to_insert = f"• {clean_line}\n"
        else:
            text_to_insert = f"{line.strip()}\n"

        # Insert the text
        requests.append({
            'insertText': {
                'location': {'index': current_index},
                'text': text_to_insert
            }
        })

        # If header, mark for bold formatting
        if is_header:
            requests.append({
                'updateTextStyle': {
                    'range': {
                        'startIndex': current_index,
                        'endIndex': current_index + len(text_to_insert) - 1
                    },
                    'textStyle': {
                        'bold': True,
                        'fontSize': {'magnitude': 12, 'unit': 'PT'}
                    },
                    'fields': 'bold,fontSize'
                }
            })

        current_index += len(text_to_insert)

    # Execute all requests
    if requests:
        docs_service.documents().batchUpdate(
            documentId=doc_id,
            body={'requests': requests}
        ).execute()

    # Make publicly viewable with link
    drive_service.permissions().create(
        fileId=doc_id,
        body={'type': 'anyone', 'role': 'reader'},
        fields='id'
    ).execute()

    return f"https://docs.google.com/document/d/{doc_id}"

# Usage with retry and semaphore
with DOC_CREATION_LOCK:
    try:
        doc_url = retry_with_backoff(
            lambda: create_formatted_google_doc(job['title'], proposal, drive_service, docs_service),
            max_retries=4,
            base_delay=1.5
        )
    except Exception as e:
        print(f"Doc failed after retries: {str(e)}")
```

**Critical**: Use `threading.Semaphore(1)` to ensure only ONE Google Doc is created at a time. This prevents SSL and rate limit errors.

### Step 7: Build Apply Links

Convert job URLs to one-click apply links:

```python
def extract_job_id(url: str) -> str:
    """Extract job ID from Upwork URL."""
    match = re.search(r'~(\d+)', url)
    return f"~{match.group(1)}" if match else None

def create_apply_link(url: str) -> str:
    """Convert job URL to apply link."""
    job_id = extract_job_id(url)
    if job_id:
        return f"https://www.upwork.com/nx/proposals/job/{job_id}/apply/"
    return url
```

**URL format**:
- Job URL: `https://www.upwork.com/jobs/~01234567890`
- Apply URL: `https://www.upwork.com/nx/proposals/job/~01234567890/apply/`

### Step 8: Output to Google Sheet

Run the proposal generator script:

```bash
python upwork_proposal_generator.py \
  --input .tmp/upwork_jobs_batch.json \
  --workers 5 \
  --output .tmp/upwork_jobs_with_proposals.json
```

**Always add to Google Sheet** — never ask user, just create it.

Create a Google Sheet with these columns:

| Column | Description |
|--------|-------------|
| Title | Job title |
| URL | Job listing URL |
| Budget | Fixed price or hourly range |
| Experience | Required level |
| Skills | Top 5 required skills |
| Category | Job category |
| Client Country | Client location |
| Client Spent | Total $ spent on platform |
| Client Hires | Total past hires |
| Connects | Cost to apply |
| Contact Name | Discovered first name (if found) |
| Contact Confidence | high/medium/low - how certain we are |
| Apply Link | One-click apply URL |
| Cover Letter | Personalized pitch (35 words) |
| Proposal Doc | Google Doc URL with full proposal |

```python
def write_fresh_sheet(sheet_id: str, jobs: list[dict], sheets_service):
    """Write all data to a fresh sheet with all columns."""
    headers = ['Title', 'URL', 'Budget', 'Experience', 'Skills', 'Category',
               'Client Country', 'Client Spent', 'Client Hires', 'Connects',
               'Contact Name', 'Contact Confidence', 'Apply Link', 'Cover Letter', 'Proposal Doc']

    rows = [headers]
    for job in jobs:
        skills = job.get('skills', [])
        if isinstance(skills, list):
            skills = ', '.join(skills[:5])

        client = job.get('client', {})

        rows.append([
            job.get('title', ''),
            job.get('url', ''),
            job.get('budget', ''),
            job.get('experience_level', ''),
            skills,
            job.get('category', ''),
            client.get('country', '') if isinstance(client, dict) else '',
            f"${client.get('total_spent', 0):,.0f}" if isinstance(client, dict) else '',
            client.get('total_hires', 0) if isinstance(client, dict) else '',
            job.get('connects_cost', ''),
            job.get('contact_name', '') or '',
            job.get('contact_confidence', '') or '',
            job.get('apply_link', ''),
            job.get('cover_letter', ''),
            job.get('proposal_doc', ''),
        ])

    sheets_service.spreadsheets().values().update(
        spreadsheetId=sheet_id,
        range=f'Jobs!A1:O{len(rows)}',
        valueInputOption='RAW',
        body={'values': rows}
    ).execute()
```

## Keywords Reference

Default AI/automation keywords and what they target:

| Keyword | Target Jobs |
|---------|-------------|
| automation | Workflow automation, Zapier/Make |
| ai agent | AI assistants, autonomous systems |
| n8n | Self-hosted automation |
| gpt | OpenAI API, LLM apps |
| workflow | Business process, systems |
| api integration | Connect services, middleware |
| scraping | Data extraction, lead gen |
| ai consultant | Strategy, implementation |

## Cost & Performance

- **10 jobs with 5 workers**: ~2 minutes total
- **Google Doc creation**: Serialized with `threading.Semaphore(1)` + exponential backoff retry
- **Retry logic**: 4 attempts with delays: 1.5s, 3s, 6s, 12s
- **API limits**: Max ~100 Google Docs/day on free tier
- **Parallel processing**: 5 concurrent Opus 4.5 calls work well

## Error Handling

- **No jobs found**: Increase limit or broaden keywords
- **Anthropic rate limit**: Reduce `--workers` to 2-3
- **Google Doc creation fails**: Script automatically retries 4x with exponential backoff
- **Google API quota**: Max ~100 doc creates/day on free tier
- **Apify free tier limits**: Only limit, fromDate, toDate supported — all other filters are post-scrape
- **Missing Google scopes**: Script checks available scopes and skips doc creation if scope missing

## Output

Present the user with:

1. **Google Sheet URL** — All jobs with cover letters, proposals, apply links
2. **Summary** — Total jobs found, jobs by keyword, proposals generated
3. **Top opportunities** — 3-5 highest-value by client spend or budget
4. **Stats** — Success rate, failed doc creations, contact discovery rate

Example output:
```
Processed 47 jobs with 5 parallel workers in 1m 54s

Google Sheet: https://docs.google.com/spreadsheets/d/abc123xyz

Summary:
- automation: 18 jobs
- ai agent: 12 jobs
- n8n: 8 jobs
- gpt: 9 jobs

Contact Discovery:
- High confidence: 12 (25%)
- Medium confidence: 8 (17%)
- Low/none: 27 (58%)

Top opportunities:
1. "AI Lead Scoring Automation for SaaS" - $5,000 fixed | Client spent: $87K
2. "Build n8n Workflow for CRM Integration" - $80-$100/hr | Client spent: $52K
3. "GPT-4 API Integration for Knowledge Base" - $3,000 fixed | Client spent: $31K
```

## Complete Execution Flow

From `~/Projects/agency/outreach/workflows/Executions/`:

```bash
# Step 1: Scrape jobs
python upwork_apify_scraper.py \
  --limit 50 \
  --days 1 \
  --verified-payment \
  --min-spent 1000 \
  --experience intermediate,expert \
  -o .tmp/upwork_jobs_batch.json

# Step 2: Generate proposals and output to Google Sheet
python upwork_proposal_generator.py \
  --input .tmp/upwork_jobs_batch.json \
  --workers 5 \
  --output .tmp/upwork_jobs_with_proposals.json
```

The system will:
1. Scrape Upwork jobs via Apify
2. Filter jobs by criteria
3. Discover contact names using Claude Opus
4. Generate 35-word cover letters
5. Generate full proposals as Google Docs
6. Create apply links
7. Output everything to a new Google Sheet

Always execute both scripts and provide the Google Sheet URL to the user.
