# Usage Examples

Real-world examples of PaperScope Skills in action.

## Example 1: Quick Paper Lookup

**Prompt**: "What is paper 2501.12948 about?"

**Tools used**: `get_paper`, `get_paper_summary`

**Output**: Title, authors, 300-word summary, and tags for DeepSeek-R1.

---

## Example 2: Weekly Digest for a Research Group

**Prompt**: "Generate a digest of the top Agent papers from the past week."

**Tools used**: `search_papers(tags="Agent", sort="upvotes", since="7d ago")`, `get_paper_summary × 10`

**Output**: Categorized list of 10 papers with summaries.

---

## Example 3: Conference Preparation

**Prompt**: "I'm attending CVPR 2025. What are the must-read papers?"

**Tools used**: `get_conference_papers(conference="cvpr2025")`, `get_paper_tags × 50`, `get_paper_summary × 10`

**Output**: Topic distribution chart + top 10 paper summaries.

---

## Example 4: Paper Deep Dive for Journal Club

**Prompt**: "/paper-deep-dive 2501.12948"

**Tools used**: `get_paper`, `get_paper_blog`, `get_paper_summary`, `get_paper_tags`

**Output**: 10K-word structured analysis covering background, method, results, and critical assessment.

---

## Example 5: Literature Review for a Grant Proposal

**Prompt**: "/literature-review multimodal reasoning"

**Tools used**: `search_papers × 3` (different query variations), `get_paper_summary × 15`, `get_paper_blog × 5`

**Output**: 5000-word literature review with taxonomy, paper summaries, trends, and reading recommendations.

---

## Example 6: New Paper Submission + Analysis

**Prompt**: "Analyze this new arXiv paper: 2503.15847"

**Tools used**: `submit_paper(arxiv_id="2503.15847", tasks=["pdf2md","blog","summary","tags"])`, then `get_paper_blog` after processing

**Output**: Full AI analysis available within minutes.
