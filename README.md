# LLM Comparison — Document Summarization

## Objective
Evaluate and compare how different LLMs summarize the same document under an identical prompt, scoring each on Summary Quality, Accuracy, Conciseness, and Hallucinations.

## Document Used
`document.md` — an original ~600-word explainer on CRISPR-Cas9 gene editing, written specifically for this test. Using an original document (rather than a famous paper) makes hallucination-checking unambiguous: every fact, date, and name in any model's summary can be checked directly against this one source, with no ambiguity about what "outside knowledge" a model might be drawing on.

## Prompt Used
See `prompt.md`. Structured prompt requiring: fixed word count, three labeled sections (Core Concept / Applications / Risks), explicit "no outside knowledge" instruction, plain-English requirement, and a no-verbatim-copying rule.

## Models Tested
- [x] Claude — summary generated, see `summaries/claude.md`
- [x] GPT (ChatGPT) — see `summaries/gpt.md`
- [x] Llama (via Groq) — see `summaries/llama-groq.md`
- [x] Mistral — see `summaries/vibe-mistral.md`

## Tokenization Comparison
This ties back to the "how LLMs work" concept from the assignment — models don't read raw text, they read *tokens*, and different providers use different tokenizers, so the same text produces a different token count (and a different cost) on each one.

**Method:** Word/character counts were measured directly on the actual files in this repo. Exact token counts require each provider's specific tokenizer; live tokenizer downloads weren't reachable from this environment's network, so token counts below are estimated using the standard ~0.75 tokens-per-word rule of thumb that OpenAI, Anthropic, and Google all cite in their own documentation for English text. Treat these as approximate — see "Get exact counts yourself" below to replace them with real numbers.

| File | Word Count | Character Count | Estimated Tokens (~0.75 tokens/word) |
|---|---|---|---|
| `document.md` (source) | 556 | 3,500 | ~741 |
| `summaries/claude.md` | 219 | 1,338 | ~292 |
| `summaries/gpt.md` | 174 | 1,124 | ~232 |
| `summaries/llama-groq.md` | 134 | 811 | ~179 |
| `summaries/mistral.md` | 155 | 1,010 | ~207 |

**Observation:** Token count roughly tracks word count here, but real tokenizers diverge more on things like punctuation-heavy text, non-English words, or code — where GPT's, Claude's, and Gemini's tokenizers can produce meaningfully different counts for identical text. Token count matters practically because API pricing is per-token: a model that says the same thing in fewer tokens is cheaper to run at scale, which is part of why Groq/Llama's shorter (if less complete) summary above is also the cheapest of the four.

## Context Window Comparison
The "context window" is the maximum number of tokens a model can hold in memory at once (prompt + conversation history + output). It's unrelated to summary quality in this test — our document is tiny (~740 tokens) compared to any of these — but it matters a lot for larger real-world documents, and it's a common way these models get compared. Figures below are current as of mid-2026 and change frequently as providers release new versions, so verify against the provider's own docs before citing this elsewhere:

| Model / Provider | Context Window (as of mid-2026) |
|---|---|
| Claude (Sonnet 5, Anthropic) | 1,000,000 tokens |
| GPT (GPT-5.5/5.6 family, OpenAI) | ~1,000,000–1,050,000 tokens (API); consumer ChatGPT app limits can be lower depending on plan |
| Gemini (3.x Pro, Google) | 1,000,000 tokens (some newer variants advertise up to 2,000,000) |
| Mistral (Large 3) | 262,144 tokens (~256K) |
| Llama (hosted on Groq) | 128,000 tokens (note: Groq deprecated the specific `llama-3.1-8b-instant` and `llama-3.3-70b-versatile` models in June 2026 in favor of newer open-weight models like `gpt-oss-120b` — worth checking which exact model you actually queried) |

**Observation:** Context window size had zero effect on this test since our document was so short — every model here had more than enough room. It becomes the deciding factor only for large-document tasks (e.g., summarizing a 200-page report), where Mistral's 256K window would be the first to become a real constraint, and Gemini's larger window would have the most headroom.

## Comparison Table
See `comparison_table.md`.

## Conclusion
**GPT and Mistral tied for the top overall score (9.6/10 each), with Claude close behind (9.5/10) and Llama (via Groq) trailing (8.6/10).**

The most important finding is that **none of the four models hallucinated.** Every claim in every summary could be traced back to `document.md`. This suggests that for short, single-document summarization, explicit prompt instructions ("only use information stated in the document") are highly effective at preventing fabrication across model providers — hallucination risk in this test was near zero regardless of model choice.

Given that accuracy was a clean sweep, the real differences came down to **completeness and information density**:
- **Mistral** stood out for including specific, verifiable details (the therapy name "Casgevy," the "UK and US" authorization) rather than vaguely paraphrasing them away — this made its summary more informative without introducing any risk, since those facts are directly in the source.
- **GPT** produced the tightest, most efficiently structured prose, hitting the requested section format precisely with no wasted words.
- **Claude** was accurate and well-balanced but made a more conservative choice to paraphrase around specific names rather than state them, which is safe but slightly less informative than Mistral's approach.
- **Llama (via Groq)** was fully accurate but ran short of the required word count and left out real content from the source (the lab-research use case, newer base/prime editing techniques, and the 2018 embryo controversy) — consistent with Groq's positioning as an inference speed provider rather than a source of the most detailed reasoning; the tradeoff for very fast inference appeared to be a thinner, more compressed summary.

**Recommendation:** For tasks where informational density and accurate specificity matter (e.g., technical or research summaries), **Mistral** and **GPT** are the strongest choices here. For tasks prioritizing safe, conservative language over specific names/details, **Claude** is a solid choice. For tasks where speed matters more than exhaustive completeness, **Llama via Groq** is accurate and fast, but plan to prompt it more explicitly to hit target length and cover all key sections.
