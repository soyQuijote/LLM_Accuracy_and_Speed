# SEALQA: Raising the Bar for Reasoning in Search-Augmented Language Models

**Authors:** Thinh Pham, Nguyen Nguyen, Weiyuan Chen, Pratibha Zunjare, Yu-Min Tseng, Tu Vu  
**Institution:** Virginia Tech  
**Date:** June 2025  
**arXiv:** 2506.01062v2

---

## Tags

`#Benchmark` `#Search-Augmented` `#Reasoning` `#RAG` `#Evaluation` `#Long-Context`

---

## Summary

SEALQA introduces a challenging benchmark for evaluating Search-Augmented Language models on fact-seeking questions where web search yields conflicting, noisy, or unhelpful results. Unlike existing benchmarks that focus on straightforward factual queries where top-ranked results directly answer questions, SEALQA tests models' abilities to navigate the messy, ambiguous nature of real-world search—filtering inconsistencies, reconciling contradictions, and identifying trustworthy signals.

The benchmark comes in three flavors: SEAL-0 (main), a carefully curated core set of 111 questions where even frontier models like GPT-4.1 with browsing consistently achieve near-zero accuracy; SEAL-HARD, a broader set of 254 questions including SEAL-0 plus additional difficult questions; and LongSEAL, a "needle-in-a-haystack" variant of 254 questions testing long-context, multi-document reasoning where correct answers are buried within irrelevant or misleading content.

The evaluation reveals critical limitations in current models. On SEAL-0, frontier agentic models like O3 and O4-MINI achieve only 17.1% and 6.3% accuracy respectively at their best reasoning efforts. Advanced reasoning models such as DeepSeek-R1-671B and O3-MINI are highly vulnerable to noisy search results. Notably, increasing test-time compute does not yield reliable gains—performance often plateaus or even declines early, contradicting the assumption that more reasoning time equals better results.

SEALQA questions probe a broad spectrum of complex reasoning skills: distinguishing between similar entities or events, tracking changes over time, interpreting search-result plots and tables, counting multiple items, reasoning over non-English content, and debunking false premises or misconceptions. Each question undergoes rigorous multi-round vetting by graduate-level reviewers followed by expert approval.

The benchmark is intentionally kept small due to the high cost of question development (six NLP researchers over eight months). This aligns with recent emphasis on high-quality, targeted evaluations over large, noisy ones. The authors commit to regular updates to maintain a stable and evolving benchmark for advancing search-augmented reasoning.

---

## Key Findings

- Frontier models achieve only 6-17% accuracy on SEAL-0
- Test-time scaling does not reliably improve performance on noisy search
- Advanced reasoning models are highly vulnerable to conflicting information
- "Lost-in-the-middle" issues persist despite model improvements

---

## Relevance

Critical for evaluating RAG systems and search-augmented LLMs in realistic, adversarial conditions.
