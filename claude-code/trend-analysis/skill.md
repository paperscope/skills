# Trend Analysis

Analyze research trends in a specific AI subfield using PaperScope data.

## Steps

1. **Get trending papers** — Use `get_trending_papers` with different time periods:

   ```
   get_trending_papers(period="week", limit=20)
   get_trending_papers(period="month", limit=20)
   ```

2. **Search by tag** — Use `search_papers` with the target tag, sorted by date:

   ```
   search_papers(tags="<tag>", sort="date", limit=50, since="2025-01-01")
   ```

3. **Get tags distribution** — For each paper, use `get_paper_tags` to see co-occurring tags and sub-themes.

4. **Optionally check conference papers** — Use `get_conference_papers` for the latest accepted papers:

   ```
   get_conference_papers(conference="cvpr2025", limit=50)
   ```

5. **Synthesize the trend report**:

   ### Output Format

   ```markdown
   # Trend Report: [Research Direction]
   *Analysis period: [date range]*

   ## Key Findings
   - Bullet point summary of the top 3-5 trends.

   ## Trending Papers This [Week/Month]
   Top 5-10 papers by upvotes with one-line descriptions.

   ## Sub-theme Breakdown
   ### [Sub-theme 1]
   Papers and activity in this direction.

   ### [Sub-theme 2]
   ...

   ## Rising Topics
   New themes gaining traction (papers appearing recently that didn't exist 3 months ago).

   ## Conference Spotlight
   Notable papers from recent top conferences in this area.

   ## Predictions
   Based on current trends, what's likely to gain momentum next?

   ## Papers to Watch
   5-10 papers that practitioners should read now.
   ```

## Example Usage

```
/trend-analysis Agent
```

```
/trend-analysis Video-Generation --period 3months
```

## Available Tags

`LLM` · `Reasoning` · `Agent` · `Multimodal` · `RAG` · `Image-Generation` · `Video-Generation` · `3D-Generation` · `Audio-Speech` · `Robot` · `Autonomous-Driving` · `Reinforcement-Learning` · `AI-Infrastructure` · `Data-Centric` · `Coding` · `Medical-Bio` · `AI-For-Science` · `AI-Safety` · `World-Model` · `Benchmark`

## Tips

- Cross-reference trending papers with conference acceptances to distinguish "hype" from "substance."
- Look at tag co-occurrence patterns — e.g., `Agent` + `Coding` papers rising = AI coding agents trend.
- Compare upvote distributions across time periods to detect acceleration.
