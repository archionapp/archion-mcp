# Archion MCP Server

Connect AI agents like **Claude Desktop**, **Cursor**, **Windsurf**, and **VS Code Copilot** to [Archion](https://archionapp.com) — the AI-powered goal breakdown and task tracking app.

Use MCP (Model Context Protocol) to let your AI assistant read your goals, check pending tasks, mark tasks as done, report blockers, and more — all from your editor or chat.

## Prerequisites

- An [Archion](https://archionapp.com) account with a **Pro** or **Team** plan
- An API key (generate one in **Dashboard → Settings → API Keys**)

## Setup

### Claude Desktop

Add to `~/.claude/claude_desktop_config.json`:

```json
{
  "mcpServers": {
    "archion": {
      "url": "https://archionapp.com/api/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_API_KEY"
      }
    }
  }
}
```

### Cursor

1. Open **Settings → MCP Servers**
2. Click **Add Server**
3. Set:
   - **Name**: `archion`
   - **Type**: `HTTP`
   - **URL**: `https://archionapp.com/api/mcp`
   - **Headers**: `Authorization: Bearer YOUR_API_KEY`

### VS Code (GitHub Copilot)

Add to `.vscode/mcp.json` in your project:

```json
{
  "servers": {
    "archion": {
      "type": "http",
      "url": "https://archionapp.com/api/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_API_KEY"
      }
    }
  }
}
```

### Windsurf

Add to `~/.windsurf/mcp_config.json`:

```json
{
  "mcpServers": {
    "archion": {
      "serverUrl": "https://archionapp.com/api/mcp",
      "headers": {
        "Authorization": "Bearer YOUR_API_KEY"
      }
    }
  }
}
```

## Available Tools

| Tool | Description |
|------|-------------|
| `list_goals` | List all goals with progress summary |
| `get_goal_detail` | Get a goal with all phases and tasks |
| `get_pending_tasks` | Get incomplete tasks, optionally filtered by goal |
| `complete_task` | Mark a task as done |
| `uncomplete_task` | Mark a task as not done |
| `report_blocker` | Report a blocker on a task |
| `clear_blocker` | Clear a blocker from a task |
| `export_goal_markdown` | Export a goal as markdown |
| `add_task` | Add a new task to a phase |

## Example Prompts

Once connected, try these in your AI assistant:

- *"What are my current goals?"*
- *"Show me my pending tasks"*
- *"Mark task X as done"*
- *"What tasks have blockers?"*
- *"Export my goal as markdown"*
- *"Add a task 'Write unit tests' to the Development phase"*

## REST API

Archion also offers a REST API for custom integrations.

### Endpoints

```
GET  /api/v1/goals              # List all goals with progress
GET  /api/v1/goals/:id          # Get goal detail
GET  /api/v1/goals/:id/export   # Export goal as markdown
GET  /api/v1/tasks              # List tasks (filters: ?done=false&blocked=true&goal_id=)
GET  /api/v1/tasks/:id          # Get task detail
PATCH /api/v1/tasks/:id         # Update task (done, title, blocker_note)
```

### Authentication

All requests require an API key:

```bash
curl -H "Authorization: Bearer YOUR_API_KEY" \
  https://archionapp.com/api/v1/goals
```

Or use the `x-api-key` header:

```bash
curl -H "x-api-key: YOUR_API_KEY" \
  https://archionapp.com/api/v1/goals
```

### Examples

```bash
# List pending tasks
curl -H "Authorization: Bearer YOUR_API_KEY" \
  "https://archionapp.com/api/v1/tasks?done=false"

# Complete a task
curl -X PATCH \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"done": true}' \
  https://archionapp.com/api/v1/tasks/TASK_ID

# Report a blocker
curl -X PATCH \
  -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Content-Type: application/json" \
  -d '{"blocker_note": "Waiting for design review"}' \
  https://archionapp.com/api/v1/tasks/TASK_ID

# Export goal as markdown file
curl -H "Authorization: Bearer YOUR_API_KEY" \
  -H "Accept: text/markdown" \
  https://archionapp.com/api/v1/goals/GOAL_ID/export -o goal.md
```

## API Key Limits

| Plan | API Keys |
|------|----------|
| Free | — |
| Pro | 2 |
| Team | 10 |

## Links

- [Archion App](https://archionapp.com)
- [Get Started](https://archionapp.com/signup)

## License

MIT
