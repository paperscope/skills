# Weekly Paper Digest Workflow

Generate a weekly digest of top AI papers.

## Steps

1. **Fetch trending papers** for the past week
   ```
   search_papers(sort="upvotes", since="<7 days ago>", limit=20)
   ```

2. **Batch get summaries** for top 10 papers
   ```
   get_paper_summary(paper_id) × 10
   ```

3. **Get tags** for each paper to categorize
   ```
   get_paper_tags(paper_id) × 10
   ```

4. **Generate digest** with this structure:

```markdown
# AI Paper Digest — Week of {date}

## Top Papers This Week

### {Category 1}
1. **{Paper Title}** (upvotes: XX) — {one-line summary}
2. ...

### {Category 2}
1. ...

## Paper of the Week
{Detailed 2-paragraph analysis of the highest-impact paper}

## Trends to Watch
- {Trend 1}
- {Trend 2}

## Quick Links
| Paper | Summary | Blog | Tags |
|-------|---------|------|------|
| ... | ... | ... | ... |
```

## Automation

Run this weekly with a cron job or CI pipeline:

```bash
# Example: Run every Monday at 9 AM
0 9 * * 1 python workflows/weekly-paper-digest/generate.py
```
