# Conference Tracker Workflow

Track and analyze papers from top AI conferences.

## Supported Conferences

| Conference | Source Code | Typical Date |
|------------|-----------|--------------|
| CVPR | `cvpr2025` | June |
| ACL | `acl2025` | July |
| NeurIPS | `neurips2025` | December |
| ICCV | `iccv2025` | October |
| EMNLP | `emnlp2025` | November |
| ICML | `icml2025` | July |
| ICLR | `iclr2025` | May |
| AAAI | `aaai2025` | February |

## Steps

1. **Fetch conference papers**
   ```
   get_conference_papers(conference="cvpr2025", limit=50)
   ```

2. **Get tags** for each paper to see the distribution of topics
   ```
   get_paper_tags(paper_id) × N
   ```

3. **Identify top papers** by upvotes

4. **Batch get summaries** for top papers
   ```
   get_paper_summary(paper_id) × 10
   ```

5. **Generate conference report**:

```markdown
# {Conference} {Year} — Paper Analysis

## Overview
- Total papers: {count}
- Top research directions: {tag distribution}

## Topic Distribution
| Tag | Count | % |
|-----|-------|---|
| Agent | XX | XX% |
| Multimodal | XX | XX% |
| ... | ... | ... |

## Top 10 Papers
1. **{Title}** — {summary}
2. ...

## Emerging Themes
Analysis of new topics that are gaining traction compared to last year.

## Best Paper Candidates
Papers with highest community engagement and novel contributions.
```

## Comparison Mode

Compare the same conference across years:

```
get_conference_papers(conference="neurips2024") → analyze topics
get_conference_papers(conference="neurips2025") → analyze topics
→ Compare: what's new, what's growing, what's declining
```
