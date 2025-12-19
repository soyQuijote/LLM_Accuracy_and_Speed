# Shadow in the Cache: Unveiling and Mitigating Privacy Risks of KV-cache in LLM Inference

**Authors:** Zhifan Luo, Shuo Shao, Su Zhang, Lijing Zhou, Yuke Hu, Chenxu Zhao, Zhihao Liu, Zhan Qin  
**Institutions:** Zhejiang University, Huawei Technology  
**Date:** August 2025  
**arXiv:** 2508.09442v1

---

## Tags

`#KV-Cache` `#Privacy` `#Security` `#Attack-Vectors` `#Defense-Mechanism` `#LLM-Deployment`

---

## Summary

This paper provides the first comprehensive analysis of privacy vulnerabilities in KV-cache mechanisms used to accelerate LLM inference. While KV-cache dramatically improves inference speed by storing intermediate attention computations, the authors demonstrate that this optimization introduces significant and underexplored privacy risks—attackers can reconstruct sensitive user inputs directly from the KV-cache.

The researchers design and implement three distinct attack vectors. The Inversion Attack attempts to directly reverse-calculate the input from the KV-cache using known model weight matrices. The Collision Attack, which is more broadly applicable, reframes input reconstruction as a matching task: an attacker iteratively generates KV-caches for candidate inputs using a local model and compares them against intercepted target KV-cache. The Injection Attack leverages the LLM's instruction-following capability by appending prompts like "Repeat the previous content" to induce the model to echo information held within the KV-cache.

The vulnerability is particularly concerning because while user communication with LLM services is typically encrypted, the KV-cache itself is almost always processed and transmitted in plaintext. This design choice prioritizes performance over security, as cryptographically securing the often gigabyte-scale KV-cache would introduce unacceptable latency. The LeftoverLocals attack on AMD GPUs demonstrates this is not merely theoretical—attackers can exploit shared GPU memory to intercept plaintext KV-cache data from other users' sessions.

To address these vulnerabilities, the authors propose KV-Cloak, a lightweight and efficient defense mechanism. KV-Cloak employs a reversible matrix-based obfuscation scheme that guarantees lossless model accuracy. Its multi-layered security applies secret invertible linear transformations to obscure statistical properties and introduces one-time random permutation matrices for each data block, preventing attackers from building stable algebraic relations. Operator fusion shifts computational overhead away from the latency-sensitive online inference phase.

Extensive experiments show KV-Cloak effectively thwarts all proposed attacks, reducing reconstruction quality to random noise while achieving robust security with virtually no accuracy degradation and minimal performance overhead (mostly <10% latency increase).

---

## Key Findings

- Three distinct attack vectors can reconstruct user inputs from KV-cache
- KV-cache plaintext transmission creates practical exploitation opportunities
- KV-Cloak provides robust defense with <10% latency overhead
- Differential Privacy alternatives cause unacceptable accuracy degradation

---

## Relevance

Critical reading for security-conscious LLM deployments and production systems handling sensitive user data.
