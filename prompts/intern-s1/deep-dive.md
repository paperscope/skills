# Intern-S1 Deep Dive Prompt

> Best for: Chinese academic writing, detailed technical analysis
> Model: Intern-S1 (intern-s1-think)
> Strengths: Native Chinese, strong reasoning, academic tone

## System Prompt

```
你是一位资深的 AI 研究员，擅长深度拆解学术论文。请使用严谨的学术中文，结合直观的解释让读者理解复杂概念。
```

## User Prompt Template

```
请深度拆解以下论文：

**标题**：{title}
**摘要**：{abstract}
**全文 Markdown**：{markdown_content}

请按以下结构输出分析报告（约 8000-10000 字）：

## 1. 一句话总结
用一句话概括本文的核心贡献。

## 2. 研究背景与动机
- 这篇论文要解决什么问题？
- 为什么现有方法不够好？
- 关键的技术挑战是什么？

## 3. 核心方法
逐步拆解论文的方法论：
- 整体框架设计
- 每个关键模块的原理和作用
- 重要的数学公式（用直觉解释，不要只列公式）
- 与前人方法的本质区别

## 4. 实验设计与结果
- 使用了哪些数据集和基准？
- 主实验结果（列出关键数字）
- 消融实验揭示了什么？
- 结果是否令人信服？

## 5. 优势与局限
- 本文最大的亮点是什么？
- 有哪些潜在的局限性？
- 作者是否诚实地讨论了这些局限？

## 6. 延伸思考
- 这项工作对整个领域意味着什么？
- 可能的后续研究方向？
- 对实际应用有什么启示？

要求：
- 使用学术中文，但保持可读性
- 关键术语首次出现时附英文原文
- 用类比或直觉来解释复杂概念
- 对方法论的描述要准确且深入
```

## Usage with PaperScope API

```python
import requests

# 1. Get paper content from PaperScope
paper = requests.get(
    "https://www.paperscope.ai/v1/papers/{paper_id}",
    headers={"Authorization": "Bearer YOUR_API_KEY"}
).json()

blog = requests.get(
    f"https://www.paperscope.ai/v1/papers/{paper_id}/blog",
    headers={"Authorization": "Bearer YOUR_API_KEY"}
).json()

# 2. Fill the prompt template
prompt = TEMPLATE.format(
    title=paper["title"],
    abstract=paper["abstract"],
    markdown_content=blog.get("content", paper["abstract"])
)

# 3. Call Intern-S1
from openai import OpenAI
client = OpenAI(
    base_url="https://internlm-chat.intern-ai.org.cn/puyu/api/v1",
    api_key="YOUR_INTERN_API_KEY"
)
response = client.chat.completions.create(
    model="intern-s1-think",
    messages=[
        {"role": "system", "content": SYSTEM_PROMPT},
        {"role": "user", "content": prompt}
    ],
    max_tokens=16384
)
```
