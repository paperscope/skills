# Research Assistant Workflow

Full-cycle research assistant: from topic exploration to paper analysis.

## Workflow Stages

### Stage 1: Topic Exploration
"I'm interested in [topic]. What's out there?"

```
search_papers(query="<topic>", sort="upvotes", limit=20)
get_trending_papers(period="month", limit=10)
```

Output: curated list of relevant papers ranked by importance.

### Stage 2: Quick Survey
"Give me an overview of these papers."

```
get_paper_summary(paper_id) × 10-15
get_paper_tags(paper_id) × 10-15
```

Output: organized summary table with tags.

### Stage 3: Deep Dive
"I want to understand these 3 papers in detail."

```
get_paper_blog(paper_id) × 3
```

Output: deep analysis of selected papers.

### Stage 4: Comparison
"How do these approaches compare?"

Use the paper-comparison skill to generate a side-by-side comparison.

### Stage 5: New Paper Analysis
"I found a new paper. Can you analyze it?"

```
submit_paper(arxiv_id="XXXX.XXXXX", tasks=["pdf2md", "blog", "summary", "tags"])
```

Wait for processing, then:
```
get_paper(paper_id) → check status
get_paper_blog(paper_id) → read analysis
```

## Example Conversation

```
User: I'm researching AI agents for coding. What are the key papers?

Agent: Let me search PaperScope for you.
→ search_papers(query="AI coding agent", tags="Agent,Coding", sort="upvotes", limit=15)

User: Give me a quick summary of the top 5.

Agent: Getting summaries...
→ get_paper_summary × 5

User: Paper #2 looks interesting. Deep dive.

Agent: Fetching the full analysis...
→ get_paper_blog(paper_id)

User: How does it compare to Paper #4?

Agent: Let me compare them...
→ get_paper_blog(paper_id_4)
→ [Generate comparison table]

User: I just found a new paper on arXiv: 2503.XXXXX

Agent: Submitting to PaperScope for analysis...
→ submit_paper(arxiv_id="2503.XXXXX")
→ [Wait] → get_paper_blog
```

## Tips

- Start broad, then narrow. Let the search results guide your deep dives.
- Use tags to filter. PaperScope has 20 research direction tags.
- Conference papers are peer-reviewed — prioritize them for foundational understanding.
- High upvotes correlate with community-validated significance.
