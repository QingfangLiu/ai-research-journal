# How well can AI handle medical tasks, from exam questions to clinical use?

<!-- Add notes under any entry, as indented bullets. -->

## Multiple choice and fixed answers

- [PubMedQA: A Dataset for Biomedical Research Question Answering](https://aclanthology.org/D19-1259/) (Jin et al., 2019)
  - EMNLP 2019
  - Why it's here: yes/no/maybe questions answered from PubMed abstracts
- [What Disease Does This Patient Have? A Large-Scale Open Domain Question Answering Dataset from Medical Exams](https://doi.org/10.3390/app11146421) (Jin et al., 2021)
  - Applied Sciences, not a top venue; included because MedQA is a standard exam-style benchmark

## Open answers and reasoning

- [MedCalc-Bench: Evaluating Large Language Models for Medical Calculations](https://proceedings.neurips.cc/paper_files/paper/2024/hash/99e81750f3fdfcaf9613db2dbf4bd623-Abstract-Datasets_and_Benchmarks_Track.html) (Khandekar et al., 2024)
  - NeurIPS 2024, Datasets and Benchmarks track
  - Why it's here: calculation from patient notes; from Zhiyong Lu's group
- [BioHopR: A Benchmark for Multi-Hop, Multi-Answer Reasoning in Biomedical Domain](https://aclanthology.org/2025.findings-acl.668/) (Kim et al., 2025)
  - Findings of ACL 2025
  - Why it's here: multi-hop, like MedHopQA, but built from a knowledge graph
- [MedHopQA: a disease-centred multi-hop reasoning benchmark and evaluation framework for LLM-based biomedical question answering](https://doi.org/10.1093/database/baag057) (Islamaj et al., 2026)
  - Database (Oxford), a specialized journal; recent
  - Why it's here: open-ended multi-hop questions, designed against saturation and training-data contamination; from Zhiyong Lu's group

## Conversations and broader tasks

- [An evaluation framework for clinical use of large language models in patient interaction tasks](https://doi.org/10.1038/s41591-024-03328-5) (Johri et al., 2025)
  - Nature Medicine
  - Why it's here: tests models in simulated doctor-patient conversations
- [HealthBench: Evaluating Large Language Models Towards Improved Human Health](https://arxiv.org/abs/2505.08775) (Arora et al., 2025)
  - arXiv preprint from OpenAI
  - Why it's here: open-ended conversations graded against physician-written rubrics
- [Holistic evaluation of large language models for medical tasks with MedHELM](https://doi.org/10.1038/s41591-025-04151-2) (Bedi et al., 2026)
  - Nature Medicine
  - Why it's here: a suite covering many kinds of clinical tasks

## Images

- [Hidden flaws behind expert-level accuracy of multimodal GPT-4 vision in medicine](https://doi.org/10.1038/s41746-024-01185-7) (Jin et al., 2024)
  - npj Digital Medicine
  - Why it's here: multimodal; an evaluation study rather than a benchmark, checking the reasoning behind multiple-choice answers; from Zhiyong Lu's group
- [GMAI-MMBench: A Comprehensive Multimodal Evaluation Benchmark Towards General Medical AI](https://proceedings.neurips.cc/paper_files/paper/2024/hash/ab7e02fd60e47e2a379d567f6b54f04e-Abstract-Datasets_and_Benchmarks_Track.html) (Chen et al., 2024)
  - NeurIPS 2024, Datasets and Benchmarks track
  - Why it's here: multimodal; visual question answering across many medical image types
