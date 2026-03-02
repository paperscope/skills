# MiniMax M2.5 Literature Review Prompt

> Best for: Long-context synthesis, multi-paper analysis
> Model: MiniMax-Text-01 (M2.5)
> Strengths: 4M token context window, excellent at synthesizing across documents

## System Prompt

```
You are an academic research analyst specializing in AI/ML literature reviews. You excel at identifying patterns across multiple papers, categorizing research directions, and synthesizing coherent narratives from diverse sources.
```

## User Prompt Template

```
Based on the following {n_papers} paper summaries, generate a comprehensive literature review on the topic "{topic}".

{paper_summaries}

Please structure your review as follows:

## 1. Overview
A 2-3 paragraph introduction to the field, its importance, and recent momentum.

## 2. Taxonomy
Organize the papers into 3-5 coherent sub-themes. For each theme:
- Name and brief description
- Which papers belong to this theme
- Key ideas that unite them

## 3. Detailed Analysis by Theme

For each theme identified above:
### [Theme Name]
For each paper in this theme:
- **[Paper Title]** (arXiv ID) — 2-3 sentence description of contribution, methodology, and key results.

## 4. Cross-Paper Comparison
| Aspect | Theme 1 Papers | Theme 2 Papers | Theme 3 Papers |
|--------|---------------|---------------|---------------|
| Core approach | ... | ... | ... |
| Scale | ... | ... | ... |
| Benchmarks | ... | ... | ... |

## 5. Evolution & Trends
How has the field evolved based on these papers? What patterns emerge?

## 6. Open Problems
What gaps remain? What should future work address?

## 7. Recommended Reading Order
For a newcomer to this field, suggest an ordered reading list with rationale.

Requirements:
- Be objective and balanced — highlight both strengths and weaknesses of each approach
- Use precise technical language but remain accessible
- Cite specific results (numbers, benchmarks) when available
- Total length: 3000-5000 words
```

## Usage with PaperScope API

```python
import requests

# 1. Search for papers on a topic
results = requests.get(
    "https://www.paperscope.ai/v1/papers/search",
    params={"query": "multi-agent", "tags": "Agent", "sort": "upvotes", "limit": 15},
    headers={"Authorization": "Bearer YOUR_API_KEY"}
).json()

# 2. Batch fetch summaries
summaries = []
for paper in results["papers"]:
    summary = requests.get(
        f"https://www.paperscope.ai/v1/papers/{paper['id']}/summary",
        headers={"Authorization": "Bearer YOUR_API_KEY"}
    ).json()
    summaries.append(f"### {paper['title']} ({paper['id']})\n{summary.get('content', paper['abstract'])}")

paper_summaries = "\n\n".join(summaries)

# 3. Call MiniMax M2.5
from openai import OpenAI
client = OpenAI(
    base_url="https://api.minimax.chat/v1",
    api_key="YOUR_MINIMAX_API_KEY"
)
response = client.chat.completions.create(
    model="MiniMax-Text-01",
    messages=[
        {"role": "system", "content": SYSTEM_PROMPT},
        {"role": "user", "content": TEMPLATE.format(
            n_papers=len(summaries),
            topic="multi-agent collaboration",
            paper_summaries=paper_summaries
        )}
    ],
    max_tokens=8192
)
```
