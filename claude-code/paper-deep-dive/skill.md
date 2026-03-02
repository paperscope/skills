# Paper Deep Dive

Given an arXiv paper ID, perform a comprehensive deep-dive analysis using PaperScope.

## Steps

1. **Fetch paper details** — Use the PaperScope MCP tool `get_paper` or call `GET /v1/papers/{paper_id}` to retrieve the paper's title, abstract, authors, and available AI content.

2. **Get the AI blog post** — Use `get_paper_blog` or call `GET /v1/papers/{paper_id}/blog` to get the full ~10,000-word AI-generated analysis.

3. **Get the summary** — Use `get_paper_summary` or call `GET /v1/papers/{paper_id}/summary` to get the 300-500 word overview.

4. **Get tags** — Use `get_paper_tags` or call `GET /v1/papers/{paper_id}/tags` to understand the paper's research direction.

5. **Synthesize your analysis** with this structure:

   ### Output Format

   ```markdown
   # [Paper Title] — Deep Dive

   ## TL;DR
   One-paragraph summary of the key contribution.

   ## Background & Motivation
   - What problem does this paper solve?
   - Why is it important now?
   - What are the limitations of prior work?

   ## Core Method
   - Step-by-step explanation of the proposed approach
   - Key architectural decisions and why they matter
   - Mathematical formulation (if applicable, keep it accessible)

   ## Key Results
   - Main experimental findings (tables/numbers)
   - Comparison with baselines
   - Ablation study highlights

   ## Strengths
   - What makes this paper stand out?

   ## Limitations & Open Questions
   - What could be improved?
   - What questions remain unanswered?

   ## Impact & Connections
   - How does this relate to current research trends?
   - Who should read this paper?
   - Potential applications
   ```

## Example Usage

```
/paper-deep-dive 2501.12948
```

```
/paper-deep-dive 2412.03555
```

## Requirements

- PaperScope API access (via MCP or API key)
- The paper must exist in PaperScope's database (27K+ papers from HuggingFace Daily Papers, arXiv, top conferences)

## Tips

- If the blog post is not available yet, use `submit_paper` to trigger AI analysis, then check back in a few minutes.
- For papers with complex math, focus on intuition over notation.
- Cross-reference with related papers using `search_papers` with relevant tags.
