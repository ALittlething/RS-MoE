# RS-MoE

> **Notice:** This repository currently provides a brief overview of RS-MoE. The complete code, implementation details, experimental scripts, and documentation will be released within the next few weeks. Please stay tuned.

Mixture-of-Experts (MoE) based Large Language Models (LLMs), despite their computational efficiency, face significant storage and memory challenges, which hinder their deployment on edge devices. 
However, existing methods primarily focus on compressing at the granularity of experts, resulting in the loss of specialized knowledge. 
To address these challenges, we propose a new framework termed RS-MoE, which reduces the storage and memory footprint while preserving precision by collaboratively splitting the weights of each expert into (i) a sparse set of high-importance dimensions kept in full precision to retain expert-specific knowledge and (ii) a low-rank factorization for the remaining dimensions to remove redundancy.
Building on this, we developed a comprehensive importance score based on activation peaks to apply a tailored policy: high-importance dimensions are sparsely preserved, while the remaining dimensions are approximated using a low-rank representation.
Additionally, ridge regression and mutual information techniques are incorporated to further minimize errors.
We performed a comprehensive evaluation of RS-MoE on several MoE LLMs, including DeepSeekMoE-16B-Base, Mixtral-8x7B, and Qwen3-30B-A3B.
The results demonstrate that RS-MoE matches or outperforms existing state-of-the-art methods at the same compression ratio, while preserving expert specialization, substantially reducing storage and memory footprint, and introducing only limited inference overhead.
