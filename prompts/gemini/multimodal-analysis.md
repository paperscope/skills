# Gemini Multimodal Paper Analysis Prompt

> Best for: Papers with figures, tables, and visual results
> Model: Gemini 2.5 Pro
> Strengths: Multimodal understanding, can analyze paper figures alongside text

## System Prompt

```
You are an expert at analyzing AI research papers, with particular strength in interpreting figures, tables, architecture diagrams, and visual results. When analyzing a paper, pay special attention to what the visual elements reveal that the text alone doesn't convey.
```

## User Prompt Template

```
Analyze this paper with special attention to its visual elements:

**Title**: {title}
**Abstract**: {abstract}

**Full Paper Content (with figures):**
{markdown_content}

Please provide:

## 1. Visual Summary
Describe the key figures/diagrams and what they communicate:
- Architecture diagram interpretation
- Result plots and what trends they show
- Comparison tables analysis
- Qualitative result examples

## 2. Method Overview
Explain the approach, using the architecture diagram as your anchor point.

## 3. Key Results
Analyze the results tables and plots:
- What are the headline numbers?
- Are there interesting patterns in the results that the authors don't emphasize?
- Do the qualitative examples support the quantitative claims?

## 4. Figure-by-Figure Analysis
For each key figure:
- **Figure N**: What it shows, what to notice, what it proves

## 5. Critical Assessment
- Do the visualizations support the paper's claims?
- Are there any red flags in the results (cherry-picked examples, missing baselines, etc.)?
- What additional experiments/visualizations would strengthen the paper?

## 6. Takeaways
- 3 bullet points for practitioners
- 3 bullet points for researchers
```

## Usage with PaperScope API

```python
import requests

# 1. Get paper content (includes figure URLs)
paper = requests.get(
    f"https://www.paperscope.ai/v1/papers/{paper_id}",
    headers={"Authorization": "Bearer YOUR_API_KEY"}
).json()

blog = requests.get(
    f"https://www.paperscope.ai/v1/papers/{paper_id}/blog",
    headers={"Authorization": "Bearer YOUR_API_KEY"}
).json()

# 2. Call Gemini 2.5 Pro (handles images in markdown)
import google.generativeai as genai

genai.configure(api_key="YOUR_GEMINI_API_KEY")
model = genai.GenerativeModel("gemini-2.5-pro")

response = model.generate_content([
    SYSTEM_PROMPT,
    TEMPLATE.format(
        title=paper["title"],
        abstract=paper["abstract"],
        markdown_content=blog.get("content", paper["abstract"])
    )
])
```

## When to Use Gemini vs Other Models

| Scenario | Best Model |
|----------|-----------|
| Paper has complex architecture diagrams | Gemini |
| Paper has extensive visual results (image gen, video gen) | Gemini |
| Paper is text-heavy (LLM, NLP) | Intern-S1 or Qwen3 |
| Need to compare many papers at once | MiniMax M2.5 |
| Need quick classification | GLM-4.5 |
