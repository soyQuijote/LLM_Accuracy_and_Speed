# Table Meets LLM: Can Large Language Models Understand Structured Table Data? A Benchmark and Empirical Study

**Authors:** Yuan Sui, Mengyu Zhou, Mingjie Zhou, Shi Han, Dongmei Zhang  
**Institutions:** National University of Singapore, Microsoft Research Asia, University of Hong Kong  
**Date:** March 2024  
**Conference:** WSDM '24

---

## Tags

`#Benchmark` `#Tabular-Data` `#Structured-Understanding` `#Prompting` `#In-Context-Learning` `#Table-QA`

---

## Summary

This paper addresses a fundamental question in LLM capabilities: Can large language models truly understand structured tabular data? While LLMs have shown remarkable success with natural language tasks, their ability to comprehend tables—which require understanding both content and structure—remains understudied. The authors introduce the SUC (Structural Understanding Capabilities) benchmark to systematically evaluate and compare LLMs' abilities to process tabular data.

The benchmark includes seven tasks with unique challenges: cell lookup, row retrieval, size detection, and other structural understanding tasks. The authors identify that previous work on tabular tasks used various input designs in an ad-hoc manner without comprehensive investigation into what constitutes effective table serialization. For example, TaPEx uses special tokens like <HEAD> and <ROW>, TABBIE serializes both row-wise and column-wise, and TableGPT uses template-based attribute-value conversion.

Through comprehensive experiments on GPT-3.5 and GPT-4, the researchers evaluate multiple input choices including table input format, content order, role prompting, partition marks, and zero-shot versus one-shot approaches. Their findings reveal that LLMs have basic structural understanding capabilities but are far from perfect, struggling even on trivial tasks like table size detection. The choice of input design combination significantly impacts performance, with noticeable gaps between different serialization functions and options.

A key contribution is the self-augmented prompting method, a model-agnostic approach that motivates LLMs to generate intermediate structural knowledge by internally retrieving their own knowledge. This includes generating critical value/range identification by itself. Unlike Chain-of-Thought prompting, this approach focuses specifically on unlocking LLMs' capabilities to comprehend structured information.

When combined with carefully chosen input choices, the structural prompting methods yield improvements across multiple datasets: TabFact (↑2.31%), HybridQA (↑2.13%), SQA (↑2.72%), Feverous (↑0.84%), and ToTTo (↑5.68%). The authors recommend using markup language like HTML with structural features, format explanation, and partition marks for optimal results.

---

## Key Findings

- LLMs struggle with basic structural tasks like table size detection
- Input design choices significantly impact tabular understanding performance
- HTML format with structural features outperforms other serialization methods
- Self-augmented prompting improves structural understanding across tasks

---

## Relevance

Essential for researchers and practitioners working with LLMs on tabular data tasks and structured information extraction.
