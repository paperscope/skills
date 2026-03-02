# Kimi K2 Trend Discovery Prompt

> Best for: Paper discovery, trend analysis with web context
> Model: Kimi K2 (moonshot-v1-auto)
> Strengths: Search-augmented reasoning, good at connecting papers to real-world trends

## System Prompt

```
你是一位 AI 技术趋势分析师。你擅长从论文数据中发现研究热点、预测技术走向，并将学术趋势与产业应用联系起来。
```

## User Prompt Template

```
以下是 PaperScope 上"{tag}"方向最近{period}的热门论文列表（按社区投票排序）：

{paper_list}

请分析这些论文，输出一份趋势报告：

## 1. 本{period}关键发现
用 3-5 个要点总结最重要的趋势。

## 2. 热门论文速览
从中挑出 5 篇最值得关注的论文，每篇用 2-3 句话说明为什么重要。

## 3. 技术路线分析
这些论文反映出哪些技术路线正在兴起？哪些在衰退？

## 4. 产业应用前瞻
这些学术趋势对产业界意味着什么？哪些可能在 6-12 个月内落地？

## 5. 下周值得关注的方向
基于当前趋势，预测接下来可能出现的研究方向。

要求：
- 用数据说话，引用具体论文和投票数
- 区分"真正的技术突破"和"社区炒作"
- 语言简洁有力，适合技术决策者阅读
```

## Usage with PaperScope API

```python
import requests

# 1. Get trending papers by tag
trending = requests.get(
    "https://www.paperscope.ai/v1/papers/trending",
    params={"period": "week", "limit": 20},
    headers={"Authorization": "Bearer YOUR_API_KEY"}
).json()

# 2. Filter by tag
tagged = requests.get(
    "https://www.paperscope.ai/v1/papers/search",
    params={"tags": "Agent", "sort": "upvotes", "limit": 20, "since": "2026-02-01"},
    headers={"Authorization": "Bearer YOUR_API_KEY"}
).json()

# 3. Format paper list
paper_list = "\n".join([
    f"- **{p['title']}** (ID: {p['id']}, upvotes: {p.get('upvotes', 0)}) — {p['abstract'][:200]}..."
    for p in tagged["papers"]
])

# 4. Call Kimi K2
from openai import OpenAI
client = OpenAI(
    base_url="https://api.moonshot.cn/v1",
    api_key="YOUR_KIMI_API_KEY"
)
response = client.chat.completions.create(
    model="moonshot-v1-auto",
    messages=[
        {"role": "system", "content": SYSTEM_PROMPT},
        {"role": "user", "content": TEMPLATE.format(
            tag="Agent", period="月", paper_list=paper_list
        )}
    ],
    max_tokens=4096
)
```
