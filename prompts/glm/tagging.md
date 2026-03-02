# GLM-4.5 Tagging Prompt

> Best for: Batch classification, lightweight summaries
> Model: GLM-4.5-Flash (free tier available)
> Strengths: Large free quota, fast, good at structured output

## System Prompt

```
You are a paper classifier. Given a paper's title and abstract, assign 1-3 tags from the predefined taxonomy. Return ONLY a JSON array of tag strings.
```

## User Prompt Template

```
Classify this paper into 1-3 tags from the following taxonomy:

**Available Tags:**
- LLM: Large language model pre-training, fine-tuning, alignment
- Reasoning: Chain-of-thought, inference-time scaling, math/logic reasoning
- Agent: Autonomous planning, tool use, multi-agent systems
- Multimodal: Vision-language models, cross-modal understanding
- RAG: Retrieval-augmented generation, knowledge retrieval
- Image-Generation: Text-to-image, image editing, style transfer
- Video-Generation: Text-to-video, video editing, video understanding
- 3D-Generation: NeRF, Gaussian Splatting, text-to-3D
- Audio-Speech: TTS, ASR, music generation
- Robot: Embodied AI, manipulation, navigation, VLA
- Autonomous-Driving: End-to-end driving, 3D detection, planning
- Reinforcement-Learning: Policy optimization, offline RL, reward modeling
- AI-Infrastructure: Model architecture, quantization, distillation, parallel training
- Data-Centric: Synthetic data, data quality, dataset construction
- Coding: Code generation, code understanding, SE agents
- Medical-Bio: Drug discovery, medical imaging, clinical NLP
- AI-For-Science: Physics simulation, chemistry, materials science
- AI-Safety: Alignment, red-teaming, interpretability, fairness
- World-Model: Environment simulation, state prediction, causal reasoning
- Benchmark: Evaluation benchmarks, metrics, leaderboard analysis

**Paper Title:** {title}
**Abstract:** {abstract}

Return ONLY a JSON array, e.g.: ["Agent", "LLM", "Coding"]
```

## Batch Usage

```python
from openai import OpenAI
import json

client = OpenAI(
    base_url="https://open.bigmodel.cn/api/paas/v4",
    api_key="YOUR_GLM_API_KEY"
)

def tag_paper(title, abstract):
    response = client.chat.completions.create(
        model="glm-4-flash",  # Free tier
        messages=[
            {"role": "system", "content": SYSTEM_PROMPT},
            {"role": "user", "content": TEMPLATE.format(title=title, abstract=abstract)}
        ],
        max_tokens=100
    )
    return json.loads(response.choices[0].message.content)

# Batch process — GLM-4-Flash has generous free quota
for paper in papers:
    tags = tag_paper(paper["title"], paper["abstract"])
    print(f"{paper['id']}: {tags}")
```
