# Paper Comparison

Compare 2-5 papers side by side, highlighting differences in approach, results, and trade-offs.

## Steps

1. **Fetch all papers** — For each paper ID, use `get_paper` to get metadata, and `get_paper_summary` for the overview.

2. **Get detailed analysis** — Use `get_paper_blog` for each paper to understand the full methodology.

3. **Get tags** — Use `get_paper_tags` for each paper to understand their research directions.

4. **Build the comparison** with this structure:

   ### Output Format

   ```markdown
   # Comparison: [Common Theme]

   ## Papers Compared
   | # | Paper | arXiv | Year | Upvotes |
   |---|-------|-------|------|---------|
   | 1 | [Title] | [ID] | 2025 | XX |
   | 2 | [Title] | [ID] | 2025 | XX |

   ## TL;DR
   One paragraph summarizing the key difference between these papers.

   ## Approach Comparison
   | Aspect | Paper 1 | Paper 2 | Paper 3 |
   |--------|---------|---------|---------|
   | Core Idea | ... | ... | ... |
   | Architecture | ... | ... | ... |
   | Training Data | ... | ... | ... |
   | Key Innovation | ... | ... | ... |

   ## Results Comparison
   | Benchmark | Paper 1 | Paper 2 | Paper 3 |
   |-----------|---------|---------|---------|
   | [Metric 1] | ... | ... | ... |
   | [Metric 2] | ... | ... | ... |

   ## Strengths & Weaknesses
   ### Paper 1: [Short Name]
   - Strengths: ...
   - Weaknesses: ...

   ## When to Use Which
   - Choose Paper 1 if you need...
   - Choose Paper 2 if you need...

   ## The Bigger Picture
   How do these papers collectively advance the field?
   ```

## Example Usage

```
/paper-comparison 2501.12948 2412.03555 2502.11089
```

## Tips

- Compare papers that tackle the same problem from different angles for the most useful analysis.
- Focus on practical differences — what would a practitioner choose and why?
- Use `search_papers` with tags to find comparable papers if you only have one starting point.
