# ReaderLM-v2: Small Language Model for HTML to Markdown and JSON

**Authors:** Feng Wang, Zesheng Shi, Bo Wang, Nan Wang, Han Xiao  
**Institution:** Jina AI GmbH, Berlin, Germany  
**Date:** March 2025  
**arXiv:** 2503.01151v1

---

## Tags

`#Small-Language-Model` `#HTML-Conversion` `#Markdown` `#JSON-Extraction` `#Data-Synthesis` `#Long-Context`

---

## Summary

ReaderLM-v2 presents a compact 1.5 billion parameter language model specifically designed for efficient web content extraction. The model transforms messy HTML documents into clean Markdown or JSON formats with high accuracy, making it an ideal tool for grounding large language models with structured web data. Remarkably, despite its small size, ReaderLM-v2 can process documents up to 512K tokens and outperforms GPT-4o-2024-08-06 and other larger models by 15-20% on carefully curated benchmarks.

The model's effectiveness stems from two key innovations. First, a three-stage data synthesis pipeline called Draft-Refine-Critique generates high-quality, diverse training data through iterative improvement. The Draft stage generates synthetic Markdown or JSON based on specific instructions. The Refine stage improves upon initial outputs, and the Critique stage evaluates the quality of outputs to create preference pairs for training. This pipeline addresses the lack of existing datasets for HTML-to-Markdown conversion tasks.

Second, a unified training framework combines multiple optimization stages: continuous pre-training for length extension, supervised fine-tuning with specialized checkpoints, direct preference optimization (DPO), and self-play iterative tuning. The model is built on top of Qwen2.5-1.5B-Instruct and uses Qwen2.5-32B-Instruct as the refiner model during data synthesis.

The authors construct WebMarkdown-1M, a dataset of one million web pages converted to Markdown and JSON from top Common Crawl domains. The dataset shows English (62.7%) and Chinese (20%) dominance, with documents averaging 56,000 tokens. The model supports two main objectives: Instructed Markdown Extraction (converting HTML to Markdown based on user instructions) and Schema-Guided JSON Extraction (extracting data conforming to predefined JSON schemas).

ReaderLM-v2 particularly excels at documents exceeding 100K tokens while maintaining significantly lower computational requirements than larger models. The model addresses real-world challenges including HTML complexity with legacy markup and embedded scripts, length variability in documents, inference bottlenecks from long inputs, and training misalignment in general-purpose LLMs not optimized for extraction tasks.

---

## Key Findings

- Outperforms GPT-4o by 15-20% on web content extraction benchmarks
- Processes documents up to 512K tokens despite 1.5B parameter size
- Draft-Refine-Critique pipeline generates high-quality synthetic training data
- Excels particularly on long documents (>100K tokens)

---

## Relevance

Highly practical for RAG pipelines, web scraping, and content structuring applications requiring efficient local deployment.
