# Prompt Used (Identical for All Models)

```
You are an expert science communicator. Read the attached document carefully and write a summary that follows these exact rules:

1. Length: 120–160 words.
2. Structure: Use exactly these three labeled sections:
   - Core Concept: What is the technology/topic and how does it fundamentally work? (2-3 sentences)
   - Applications: Where is it being used or tested in the real world? (2-3 sentences)
   - Risks/Open Issues: What concerns, limitations, or open questions does the document raise? (2-3 sentences)
3. Only use information that is explicitly stated in the document. Do not add outside knowledge, statistics, dates, or examples that are not present in the text, even if you know them to be true.
4. Do not include personal opinions or commentary on the quality of the document.
5. Write in plain English understandable to someone with no scientific background.
6. Do not copy full sentences verbatim from the document — paraphrase in your own words.
```

**Note on rule 3:** This is the key rule for detecting hallucinations. Any model that adds a fact not present in `document.md` — even if the fact is true in the real world — should be marked as a hallucination for the purposes of this test, since it means the model is not summarizing faithfully.
