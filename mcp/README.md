# MCP Configuration Templates

Pre-built MCP configuration files for connecting PaperScope to your AI tools.

## Setup

1. Get your API key at [www.paperscope.ai](https://www.paperscope.ai)
2. Copy the relevant config file
3. Replace `YOUR_API_KEY` with your actual key

## Claude Desktop

Copy `claude-desktop.json` content into:
- **macOS**: `~/Library/Application Support/Claude/claude_desktop_config.json`
- **Windows**: `%APPDATA%\Claude\claude_desktop_config.json`

## Claude Code

Copy `claude-code.json` content into your project's `.claude/settings.json`.

## Cursor

Copy `cursor.json` content into your Cursor MCP settings.

## Available MCP Tools

Once configured, your AI tool can use these tools:

| Tool | Description | Example Prompt |
|------|-------------|----------------|
| `search_papers` | Search papers by keyword/tag | "Search for papers about multi-agent systems" |
| `get_paper` | Get paper details | "Get details of paper 2501.12948" |
| `get_paper_blog` | Get AI blog analysis | "Show me the blog post for paper 2501.12948" |
| `get_paper_summary` | Get paper summary | "Summarize paper 2501.12948" |
| `get_paper_tags` | Get paper tags | "What tags does paper 2501.12948 have?" |
| `get_trending_papers` | Get trending papers | "What are the hottest papers this week?" |
| `get_conference_papers` | Get conference papers | "Show me CVPR 2025 papers" |
| `submit_paper` | Submit for AI analysis | "Analyze paper 2501.12948 with PaperScope" |
