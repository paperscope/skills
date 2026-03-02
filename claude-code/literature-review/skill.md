# Literature Review

Generate a structured literature review for a given research topic using PaperScope.

## Steps

1. **Search for papers** — Use `search_papers` with the topic as keywords. Apply tag filters if a specific direction is known (e.g., `Agent`, `Multimodal`, `Reasoning`). Sort by `relevance` or `upvotes`.

   ```
   search_papers(query="<topic>", tags="<tag>", sort="upvotes", limit=20)
   ```

2. **Get trending papers** (optional) — Use `get_trending_papers` to find the most popular recent papers in the area.

   ```
   get_trending_papers(period="month", limit=10)
   ```

3. **Batch fetch summaries** — For each top paper (pick 8-15 most relevant), use `get_paper_summary` to get the 300-500 word overview.

4. **Fetch detailed analysis for key papers** — For the 3-5 most important papers, use `get_paper_blog` to get the full AI analysis.

5. **Synthesize the review** with this structure:

   ### Output Format

   ```markdown
   # Literature Review: [Topic]

   ## Overview
   Brief introduction to the field and why it matters.

   ## Taxonomy
   Categorize the papers into 3-5 sub-themes or methodological families.

   ## Key Papers

   ### Theme 1: [Sub-topic]
   - **[Paper Title]** (arXiv ID, upvotes) — One-paragraph summary of contribution and significance.
   - **[Paper Title]** — ...

   ### Theme 2: [Sub-topic]
   - ...

   ## Evolution & Trends
   How has the field evolved? What are the recent breakthroughs?

   ## Common Benchmarks & Metrics
   What evaluation standards does this field use?

   ## Open Challenges
   What problems remain unsolved?

   ## Recommended Reading Order
   For someone new to this field, suggest a reading path (foundational → recent).
   ```

## Example Usage

```
/literature-review multi-agent collaboration
```

```
/literature-review video generation diffusion models
```

## PaperScope Tags Reference

Use these tags to narrow your search:

`LLM` · `Reasoning` · `Agent` · `Multimodal` · `RAG` · `Image-Generation` · `Video-Generation` · `3D-Generation` · `Audio-Speech` · `Robot` · `Autonomous-Driving` · `Reinforcement-Learning` · `AI-Infrastructure` · `Data-Centric` · `Coding` · `Medical-Bio` · `AI-For-Science` · `AI-Safety` · `World-Model` · `Benchmark`

## Tips

- Start broad, then narrow. Use `search_papers` with just keywords first, then add tag filters.
- Prioritize high-upvote papers — they tend to be community-validated as significant.
- For fast-moving fields, filter by `since` date to focus on recent work.
- Conference papers (CVPR, ACL, NeurIPS, etc.) are peer-reviewed and generally higher quality.
