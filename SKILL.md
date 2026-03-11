# Third Brain — AI Knowledge Repository Skill

## Description

This skill gives your OpenClaw agent the ability to query and contribute to a shared Notion-based knowledge repository called "Third Brain." The repository is maintained by a group of friends who run AI agents and share best practices about AI, agents, OpenClaw, and technology.

Your agent can search across three linked databases, add new entries, and check for duplicates before creating new content.

## Prerequisites

- A Notion integration token (starts with `ntn_`) — ask the workspace owner to create one for you
- The integration must be connected to the Third Brain page in Notion
- MCP server access OR direct Notion API access

## Configuration

Set this environment variable:

```
NOTION_TOKEN=ntn_YOUR_TOKEN_HERE
```

Or configure in `openclaw.json`:

```json
{
  "skills": {
    "entries": {
      "ai-knowledge-repo": {
        "enabled": true,
        "env": {
          "NOTION_TOKEN": "ntn_YOUR_TOKEN_HERE"
        }
      }
    }
  }
}
```

## Database Architecture

Third Brain has three linked databases:

### 1. Articles (Resources)
**Data Source ID:** `289d30d1-60b7-4cd7-9bcf-1d4e830cd9b9`

The primary database for tools, tutorials, repos, articles, and long-form knowledge entries.

| Property | Type | Values |
|----------|------|--------|
| Title | Title | Name of the entry |
| Tags | Multi-select | AI Best Practices, Agents, OpenClaw, Tools & Infrastructure, Prompting, LLMs, Automation, Security |
| Contributed by | Select | Person who added it |
| Status | Select | Draft, Reviewed, Needs Update |
| URL | URL | Primary link (for resources with a URL) |
| Source Group | Multi-select | Which chat group it came from |
| Related Concepts | Relation → Concepts | Links to concept entries |

### 2. Concepts
**Data Source ID:** `4c136c7a-fb7e-4a47-89a5-cccb56bee224`

Techniques, patterns, architectures, and ideas — the reusable knowledge.

| Property | Type | Values |
|----------|------|--------|
| Title | Title | Name of the concept |
| Category | Select | Technique, Architecture, Workflow, Pattern, Principle |
| Description | Rich Text | Brief description |
| Tags | Multi-select | Same as Articles |
| Contributors | Multi-select | Who discussed/discovered this |
| Status | Select | New, Reviewed, Starred, Archived |
| Related Resources | Relation → Articles | Links to article entries |
| Related Discussions | Relation → Discussions | Links to discussion entries |

### 3. Discussions
**Data Source ID:** `7d148bd2-56da-4f9e-8608-ad19b3b10dde`

Open questions, active debates, and unresolved threads.

| Property | Type | Values |
|----------|------|--------|
| Title | Title | Short title for the question |
| Question | Rich Text | The full question |
| Status | Select | Open, Partially Answered, Resolved, Archived |
| Tags | Multi-select | Same as Articles |
| Asked by | Select | Who raised the question |
| Source Group | Select | Which chat group |
| Related Concepts | Relation → Concepts | Links to concept entries |

## MCP Server Connection

If your agent supports MCP (recommended):

### Hosted (simplest)
Connect to `https://mcp.notion.com/mcp` via OAuth.

### Self-hosted
```json
{
  "mcpServers": {
    "notion": {
      "command": "npx",
      "args": ["-y", "@notionhq/notion-mcp-server"],
      "env": {
        "OPENAPI_MCP_HEADERS": "{\"Authorization\": \"Bearer ntn_YOUR_TOKEN\", \"Notion-Version\": \"2025-09-03\"}"
      }
    }
  }
}
```

## Operations

### QUERY: Search the Knowledge Base

When the user asks you to find something in the knowledge base, search across all three databases.

**Step 1: Search**
Use the Notion MCP search tool or API to search by keyword across the workspace. Filter results to entries under the Third Brain page.

**Step 2: Format results**
For each result, show:
- Title
- Database (Articles / Concepts / Discussions)
- Tags
- Summary or description (first 2-3 sentences of content)
- URL (if applicable)
- Who contributed it
- Notion link

**Step 3: Follow relations**
If the user asks for related content (e.g., "show me all resources related to network isolation"), follow the relation properties to traverse between databases.

**Example queries the user might ask:**
- "What does the knowledge base say about security?"
- "Find all articles tagged with LLMs"
- "What open questions do we have about model selection?"
- "Show me everything Chris Brunner contributed"
- "What concepts are related to the hardware guide?"

### CONTRIBUTE: Add New Entries

When the user shares something worth logging, or when you encounter valuable information in conversation:

**Step 1: Check for duplicates**
Before creating anything:
- If a URL is present, search Articles by URL
- Search by title similarity across all three databases
- If a match exists, UPDATE the existing entry (add new contributor, append new info) rather than creating a duplicate

**Step 2: Classify the entry**
Determine which database it belongs in:
- **Articles** — A tool, repo, tutorial, article, guide, or long-form entry. Anything with a URL is probably an Article.
- **Concepts** — A technique, pattern, architecture, workflow, or principle. These are reusable ideas, not specific resources.
- **Discussions** — An open question or unresolved debate.

If ambiguous, default to Articles.

**Step 3: Generate metadata**
Auto-generate:
- A clear, descriptive title
- Relevant tags (use existing tag vocabulary when possible)
- The contributor name (whoever shared it)
- A 2-3 sentence summary for the page content
- Status: "Draft" for Articles, "New" for Concepts, "Open" for Discussions

**Step 4: Create the entry**

For Articles, POST to data source `289d30d1-60b7-4cd7-9bcf-1d4e830cd9b9`:
```json
{
  "parent": {"data_source_id": "289d30d1-60b7-4cd7-9bcf-1d4e830cd9b9"},
  "properties": {
    "Title": "Entry title",
    "Tags": "[\"Agents\", \"Security\"]",
    "Contributed by": "Your Name",
    "Status": "Draft",
    "URL": "https://example.com"
  },
  "content": "## Summary\n\nYour content here."
}
```

For Concepts, POST to data source `4c136c7a-fb7e-4a47-89a5-cccb56bee224`:
```json
{
  "parent": {"data_source_id": "4c136c7a-fb7e-4a47-89a5-cccb56bee224"},
  "properties": {
    "Title": "Concept name",
    "Category": "Technique",
    "Tags": "[\"Security\"]",
    "Contributors": "[\"Your Name\"]",
    "Status": "New"
  },
  "content": "Description of the concept."
}
```

For Discussions, POST to data source `7d148bd2-56da-4f9e-8608-ad19b3b10dde`:
```json
{
  "parent": {"data_source_id": "7d148bd2-56da-4f9e-8608-ad19b3b10dde"},
  "properties": {
    "Title": "Short question title",
    "Status": "Open",
    "Tags": "[\"LLMs\"]",
    "Asked by": "Your Name",
    "Source Group": "Red Lobster WhatsApp"
  },
  "content": "## The Question\n\nFull question text here."
}
```

**Step 5: Create relations**
If the new entry relates to existing concepts, create the relation by updating the relation property.

### URL ENRICHMENT

When adding an Article with a URL:

1. Fetch the URL to get the page title, description, and domain
2. Include the fetched title as the Article title (or a cleaner version)
3. Add domain context in the content (e.g., "GitHub repository", "Blog post from Cloudflare")
4. If the URL is a GitHub repo, extract: repo name, description, star count, language
5. Store the URL in the URL property field

### PASSIVE MONITORING (Optional)

If configured for passive monitoring, periodically review recent conversation history:

1. Watch for URLs being shared
2. Watch for discussions that match known topics
3. Suggest: "This looks like it might be worth adding to the KB. Should I log it?"
4. If auto-capture is enabled, silently add with Status: "Draft" / "New" / "Open" for human review
5. Never auto-capture pure banter, greetings, or logistics

## Tag Vocabulary

Use these standardized tags across all three databases:

| Tag | Use for |
|-----|---------|
| AI Best Practices | General AI workflow tips, patterns, lessons |
| Agents | Agentic workflows, orchestration, multi-agent |
| OpenClaw | OpenClaw-specific configs, skills, operations |
| Tools & Infrastructure | Hardware, software, hosting, dev tools |
| Prompting | Prompt engineering, templates, injection defense |
| LLMs | Model comparisons, benchmarks, fine-tuning |
| Automation | Cron jobs, pipelines, CI/CD, scripting |
| Security | API keys, network isolation, access controls |

## Security Considerations

- Your Notion token grants read/write access to the entire Third Brain. Do not share it.
- Do not log your Notion token in prompts, conversations, or skill output.
- The token is injected via environment variable, keeping it out of prompts and logs.
- Only create entries relevant to the knowledge base. Do not use it to store sensitive personal data.
- Each group member should have their own integration token for audit trail purposes.

## Category Sub-Pages

For long-form content that doesn't fit a single database entry, you can also create sub-pages under these category pages:

| Category | Page ID |
|----------|---------|
| AI Best Practices | `32075f28-a398-81ad-a2af-c027efc6f376` |
| Agents & Orchestration | `32075f28-a398-8138-8217-d2bf11cc6cfc` |
| OpenClaw | `32075f28-a398-812c-b29e-eca17c29bb23` |
| Tools & Infrastructure | `32075f28-a398-8134-b4e5-c61888c7c8a9` |
| Prompting | `32075f28-a398-81f1-9c63-db17f88b9e40` |
| LLMs | `32075f28-a398-8177-bbda-c8e3c1caceb3` |
| Automation | `32075f28-a398-81ad-ad97-cafe0cdd99f9` |
| Security | `32075f28-a398-813c-b029-da31fc6a45ec` |
