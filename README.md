# ai-knowledge-repo

OpenClaw skill for querying and contributing to the Third Brain shared Notion knowledge base.

## Setup

1. Get a Notion integration token from the workspace owner
2. Ensure the integration is connected to the Third Brain page
3. Add your token to `openclaw.json`:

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

4. Restart your OpenClaw session

## Install

```bash
cd ~/.openclaw/skills
git clone https://github.com/your-org/ai-knowledge-repo.git
```

## What It Does

- **Query**: Search across Articles, Concepts, and Discussions databases
- **Contribute**: Add new entries with automatic deduplication and classification
- **Enrich**: Fetch URL metadata when adding resource entries
- **Monitor** (optional): Watch conversations for knowledge worth capturing

## Databases

| Database | Data Source ID | Purpose |
|----------|---------------|---------|
| Articles | `289d30d1-60b7-4cd7-9bcf-1d4e830cd9b9` | Tools, repos, tutorials, guides |
| Concepts | `4c136c7a-fb7e-4a47-89a5-cccb56bee224` | Techniques, patterns, principles |
| Discussions | `7d148bd2-56da-4f9e-8608-ad19b3b10dde` | Open questions, debates |

## Security

- Each member uses their own Notion integration token
- Tokens are injected via environment variables (never in SKILL.md)
- Only grant the integration access to the Third Brain page, not the entire workspace
- Have at least one person review this SKILL.md before the group installs it
