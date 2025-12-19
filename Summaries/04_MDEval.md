# MDEval: Evaluating and Enhancing Markdown Awareness in Large Language Models

**Authors:** Zhongpu Chen, Yinfeng Liu, Long Shi, Zhi-Jie Wang, Xingyan Chen, Yu Zhao, Fuji Ren  
**Institutions:** Southwestern University of Finance and Economics, Chongqing University, UESTC  
**Date:** April-May 2025  
**Conference:** WWW '25 (The Web Conference 2025)

---

## Tags

`#Benchmark` `#Markdown` `#Output-Formatting` `#Readability` `#LLM-Evaluation` `#Web-Chatbots`

---

## Summary

MDEval introduces a novel benchmark for evaluating an overlooked yet important capability of large language models: Markdown Awareness. As web chatbots like ChatGPT and Claude increasingly deliver structured Markdown responses for enhanced readability, this paper addresses the fundamental question of how well LLMs can generate properly formatted, structured content without explicit formatting instructions.

The authors identify three major challenges in creating such a benchmark: (1) insufficient datasets where ground-truth outputs are model-dependent and difficult to establish, (2) metric validity issues where traditional metrics like BLEU depend on ground-truth while pure model-based evaluations are unstable, and (3) metric quantity challenges where structure-oriented evaluation differs fundamentally from content-oriented metrics.

To address these challenges, MDEval introduces several key innovations. First, it constructs a ground-truth-free dataset with 20K instances covering 10 subjects in both English and Chinese, acknowledging that expected Markdown output should be model-dependent. Second, it employs an intermediate rewrite phase that improves upon the "LLMs as judges" approach by introducing an additional generation task. This provides better interpretability by combining model-based generation tasks with statistical methods.

The benchmark demonstrates impressive alignment with human judgment, achieving a Spearman correlation of 0.791 and 84.1% accuracy, significantly outperforming existing evaluation methods. The researchers conducted comprehensive experiments comparing various input designs and prompt variants, including input format, format explanation, role prompting, partition marks, and zero-shot versus one-shot approaches.

A key contribution is the self-augmented prompting method, which motivates LLMs to generate intermediate structural knowledge by internally retrieving their own knowledge (e.g., critical value/range identification). When combined with carefully chosen input choices, these structural prompting methods yield promising improvements across multiple tabular reasoning tasks: TabFact (↑2.31%), HybridQA (↑2.13%), SQA (↑2.72%), Feverous (↑0.84%), and ToTTo (↑5.68%).

---

## Key Findings

- GPT-4o demonstrates superior Markdown capability even without explicit instructions
- Fine-tuning enables open-source models to match GPT-4o's Markdown performance
- Self-augmented prompting significantly improves structural understanding
- HTML with structural features and format explanation yields best results

---

## Relevance

Important for developers building web chatbots and evaluating LLM output quality beyond content accuracy.
