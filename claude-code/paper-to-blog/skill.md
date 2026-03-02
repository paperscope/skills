# Paper to Blog

Transform an academic paper into a readable, engaging blog post suitable for WeChat, Medium, or personal blogs.

## Steps

1. **Fetch the paper** — Use `get_paper` to get title, abstract, authors, and metadata.

2. **Get the AI blog post** — Use `get_paper_blog` to retrieve the existing AI-generated analysis (~10K words in Markdown).

3. **Get the summary** — Use `get_paper_summary` for a concise overview.

4. **Rewrite for your audience** — Transform the content into a blog post. Adjust tone, length, and depth based on the target audience:

   ### Output Format

   ```markdown
   # [Catchy Title — not just the paper title]

   > One-line hook that makes readers want to keep reading.

   ## Why This Matters
   Connect the paper to a real-world problem or trending topic.
   Keep it accessible — no jargon in the opening.

   ## The Problem
   What challenge were the researchers trying to solve?
   Use analogies to explain complex concepts.

   ## The Solution
   Explain the core idea in plain language.
   Include 1-2 key figures or diagrams if available.
   Use bullet points for technical details.

   ## Results That Matter
   Cherry-pick the most impressive numbers.
   Compare with what came before ("X% better than...").

   ## What This Means For You
   Practical implications for practitioners/researchers.

   ## One More Thing
   Interesting detail, limitation, or future direction.

   ---
   Paper: [Title] ([arXiv link])
   Authors: [Names]
   ```

5. **Adapt for platform**:
   - **WeChat**: Chinese language, ~3000 words, conversational tone, more analogies
   - **Medium/Blog**: English, ~2000 words, slightly technical, SEO-friendly title
   - **Twitter/X thread**: 8-12 tweets, key insights only, hook in first tweet

## Example Usage

```
/paper-to-blog 2501.12948
```

```
/paper-to-blog 2501.12948 --platform wechat --language zh
```

## Tips

- The PaperScope blog is comprehensive (~10K words) — your job is to distill, not expand.
- Lead with impact, not methodology. Why should a busy person care?
- Use concrete examples and analogies for abstract concepts.
- If the blog content isn't available, use `submit_paper` to trigger generation first.
