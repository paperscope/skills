# PaperScope Skills

> AI-powered academic paper analysis skills for Claude Code, MCP clients, and any LLM.

**PaperScope** indexes **27,000+ AI/ML papers** from HuggingFace Daily Papers, arXiv, and 8 top conferences (CVPR, ACL, NeurIPS, ICCV, EMNLP, ICML, ICLR, AAAI). Each paper comes with AI-generated blog posts, summaries, tags, quizzes, and translations.

This repository provides ready-to-use **Skills**, **Prompts**, and **MCP configurations** so you can interact with PaperScope from your favorite AI coding tool.

## Quick Start

### 1. Claude Code (Recommended)

Copy a skill folder into your project:

```bash
# Clone this repo
git clone https://github.com/paperscope/skills.git

# Copy a skill to your project
cp -r skills/claude-code/paper-deep-dive /your-project/.claude/skills/
```

Then in Claude Code, use the skill:

```
/paper-deep-dive 2501.12948
```

### 2. MCP Configuration

Add PaperScope as an MCP server in your AI tool:

**Claude Desktop** (`~/Library/Application Support/Claude/claude_desktop_config.json`):
```json
{
  "mcpServers": {
    "paperscope": {
      "url": "https://mcp.paperscope.ai/sse",
      "headers": {
        "Authorization": "Bearer YOUR_API_KEY"
      }
    }
  }
}
```

**Claude Code** (`.claude/settings.json`):
```json
{
  "mcpServers": {
    "paperscope": {
      "url": "https://mcp.paperscope.ai/sse",
      "headers": {
        "Authorization": "Bearer YOUR_API_KEY"
      }
    }
  }
}
```

Get your API key at [www.paperscope.ai](https://www.paperscope.ai).

### 3. Direct API

```bash
# Search papers
curl "https://www.paperscope.ai/v1/papers/search?query=reasoning&limit=5" \
  -H "Authorization: Bearer YOUR_API_KEY"

# Get paper details
curl "https://www.paperscope.ai/v1/papers/2501.12948" \
  -H "Authorization: Bearer YOUR_API_KEY"
```

## Skills

| Skill | Description | Use Case |
|-------|-------------|----------|
| [paper-deep-dive](claude-code/paper-deep-dive/) | Deep analysis of a single paper (~10K words) | Understanding a specific paper in depth |
| [literature-review](claude-code/literature-review/) | Survey top papers in a research area | Getting up to speed on a new field |
| [paper-comparison](claude-code/paper-comparison/) | Side-by-side comparison of 2-5 papers | Evaluating competing approaches |
| [trend-analysis](claude-code/trend-analysis/) | Analyze research trends by tag/time | Identifying hot research directions |
| [paper-to-blog](claude-code/paper-to-blog/) | Convert paper to readable blog post | Content creation for WeChat/blogs |

## Prompt Templates

Model-specific prompts optimized for each provider's strengths:

| Model | Best For | Folder |
|-------|----------|--------|
| Intern-S1 | Chinese academic writing, detailed analysis | [prompts/intern-s1/](prompts/intern-s1/) |
| MiniMax M2.5 | Long-context synthesis, literature reviews | [prompts/minimax/](prompts/minimax/) |
| GLM-4.5 | Batch tagging, lightweight summaries | [prompts/glm/](prompts/glm/) |
| Kimi K2 | Paper discovery, trend analysis | [prompts/kimi/](prompts/kimi/) |
| Qwen3 | Technical comparison, methodology analysis | [prompts/qwen/](prompts/qwen/) |
| Gemini | Multimodal papers with figures/tables | [prompts/gemini/](prompts/gemini/) |

## MCP Tools

PaperScope exposes 8 MCP tools:

| Tool | Description |
|------|-------------|
| `search_papers` | Search 27K+ papers by keyword, tags, source, date |
| `get_paper` | Get full paper details + available AI content |
| `get_paper_blog` | Get AI-generated blog post (~10K words, Markdown) |
| `get_paper_summary` | Get 300-500 word summary |
| `get_paper_tags` | Get paper classification tags (20 categories) |
| `get_trending_papers` | Get papers ranked by upvotes |
| `get_conference_papers` | Get papers from top conferences |
| `submit_paper` | Submit an arXiv paper for AI analysis |

## Workflows

Pre-built multi-step workflows combining multiple skills:

- [weekly-paper-digest](workflows/weekly-paper-digest/) — Weekly top papers digest
- [conference-tracker](workflows/conference-tracker/) — Track papers from top AI conferences
- [research-assistant](workflows/research-assistant/) — Full research assistant pipeline

## Paper Tags (20 Categories)

PaperScope classifies papers into 20 research directions:

`LLM` `Reasoning` `Agent` `Multimodal` `RAG` `Image-Generation` `Video-Generation` `3D-Generation` `Audio-Speech` `Robot` `Autonomous-Driving` `Reinforcement-Learning` `AI-Infrastructure` `Data-Centric` `Coding` `Medical-Bio` `AI-For-Science` `AI-Safety` `World-Model` `Benchmark`

## API Reference

| Method | Endpoint | Description |
|--------|----------|-------------|
| GET | `/v1/papers/search` | Search papers |
| GET | `/v1/papers/{id}` | Paper details |
| GET | `/v1/papers/{id}/blog` | Blog post |
| GET | `/v1/papers/{id}/summary` | Summary |
| GET | `/v1/papers/{id}/tags` | Tags |
| GET | `/v1/papers/{id}/quiz` | Quiz questions |
| GET | `/v1/papers/trending` | Trending papers |
| GET | `/v1/papers/conference/{name}` | Conference papers |
| POST | `/v1/papers/submit` | Submit paper |
| GET | `/v1/papers/{id}/status` | Processing status |

Base URL: `https://www.paperscope.ai/v1`

Full API docs: [www.paperscope.ai/doc](https://www.paperscope.ai/doc)

## License

MIT

## Links

- Website: [www.paperscope.ai](https://www.paperscope.ai)
- API Docs: [www.paperscope.ai/doc](https://www.paperscope.ai/doc)
- MCP Server: `mcp.paperscope.ai`
