# Qwen3 Paper Comparison Prompt

> Best for: Technical comparison, methodology analysis
> Model: Qwen3-235B-A22B
> Strengths: Strong reasoning, precise technical analysis, good at structured comparisons

## System Prompt

```
You are a rigorous technical reviewer specializing in comparing AI/ML methodologies. You focus on precise technical differences, fair benchmarking, and actionable recommendations for practitioners.
```

## User Prompt Template

```
Compare the following {n_papers} papers in detail:

{papers_with_content}

Generate a structured technical comparison:

## 1. Executive Summary
In 3-4 sentences, what is the key takeaway from comparing these papers?

## 2. Problem Definition Comparison
How does each paper frame the problem? Are they solving exactly the same thing?

| Paper | Problem Statement | Scope | Assumptions |
|-------|------------------|-------|-------------|
{paper_rows}

## 3. Methodology Deep Dive

For each paper:
### {paper_title}
- **Architecture**: Describe the model/system architecture
- **Key Innovation**: What is novel compared to prior work?
- **Training Strategy**: Data, optimization, compute requirements
- **Inference**: Latency, throughput, resource requirements

## 4. Quantitative Comparison

| Benchmark | {paper_1} | {paper_2} | {paper_3} | Notes |
|-----------|-----------|-----------|-----------|-------|
(Fill with actual numbers from the papers)

## 5. Qualitative Analysis

| Dimension | {paper_1} | {paper_2} | {paper_3} |
|-----------|-----------|-----------|-----------|
| Scalability | | | |
| Generalization | | | |
| Reproducibility | | | |
| Compute Cost | | | |

## 6. Decision Framework

When should a practitioner choose each approach?

- **Choose {paper_1} if**: ...
- **Choose {paper_2} if**: ...
- **Choose {paper_3} if**: ...

## 7. Gaps & Future Work
What does none of these papers address? What's the logical next step?

Requirements:
- Be technically precise — cite specific architecture choices, loss functions, training details
- Fair comparison — acknowledge when papers have different scopes or evaluation setups
- Quantitative wherever possible — include exact numbers from results tables
```

## Usage with PaperScope API

```python
import requests

paper_ids = ["2501.12948", "2412.03555", "2502.11089"]
papers_content = []

for pid in paper_ids:
    paper = requests.get(
        f"https://www.paperscope.ai/v1/papers/{pid}",
        headers={"Authorization": "Bearer YOUR_API_KEY"}
    ).json()

    blog = requests.get(
        f"https://www.paperscope.ai/v1/papers/{pid}/blog",
        headers={"Authorization": "Bearer YOUR_API_KEY"}
    ).json()

    papers_content.append(
        f"### Paper: {paper['title']} ({pid})\n"
        f"**Abstract:** {paper['abstract']}\n\n"
        f"**Full Analysis:**\n{blog.get('content', 'N/A')[:5000]}"
    )

# Call Qwen3
from openai import OpenAI
client = OpenAI(
    base_url="https://dashscope.aliyuncs.com/compatible-mode/v1",
    api_key="YOUR_QWEN_API_KEY"
)
response = client.chat.completions.create(
    model="qwen3-235b-a22b",
    messages=[
        {"role": "system", "content": SYSTEM_PROMPT},
        {"role": "user", "content": TEMPLATE.format(
            n_papers=len(paper_ids),
            papers_with_content="\n\n---\n\n".join(papers_content)
        )}
    ],
    max_tokens=8192
)
```
