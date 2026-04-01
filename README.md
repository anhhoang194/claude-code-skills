# Claude Code BA Skills

Shared [Claude Code](https://claude.ai/code) slash commands for Business Analyst workflows.

## Skills

| Command | Description |
|---------|-------------|
| `/user-story` | Write INVEST-compliant user stories with Gherkin acceptance criteria |
| `/break-tasks` | Break down a Jira ticket into actionable child tasks |
| `/test-cases` | Generate structured test cases with Excel export |

## Setup

1. Clone this repo:
   ```bash
   git clone https://github.com/<your-username>/claude-code-skills.git
   ```

2. Run Claude Code from inside the repo directory:
   ```bash
   cd claude-code-skills
   claude
   ```

3. The slash commands are now available. Try:
   ```
   /user-story Build a notification preferences page for tradies
   ```

## Prerequisites

These skills use MCP (Model Context Protocol) servers for full functionality:

- **Atlassian MCP server** - for Jira integration (searching tickets, creating issues, adding comments)
- **Figma MCP server** - for inspecting designs linked in tickets

Without these servers configured, the skills will still generate drafts but won't be able to read/write Jira or inspect Figma designs.

### Configuring MCP servers

Add the relevant servers to your Claude Code settings (`~/.claude/settings.json`). See the [Claude Code docs](https://docs.anthropic.com/en/docs/claude-code) for MCP server configuration.

## Customisation

Each skill is a standalone Markdown file in `.claude/commands/`. Fork the repo and edit them to fit your team's conventions:

- Change the user story format or fields
- Adjust smart defaults (priority mappings, platforms, etc.)
- Add your project-specific Jira workflow rules
- Modify test case templates or Excel formatting

## How it works

Claude Code automatically discovers `.claude/commands/*.md` files in your project directory and registers them as slash commands. The `$ARGUMENTS` placeholder in each file captures whatever text the user types after the command name.
