# Designing Intelligent Multimodal Assistants for Digital Humanities: A Comparative Study of Models, Modalities, and Domains

## Abstract

The study addresses the problem of underutilization of the capabilities of modern Multimodal Large Language Models in the Digital Humanities. We propose an architecture for a scalable and adaptive multimodal virtual intelligent assistant based on the Retrieval-Augmented Generation approach. The architecture was tested on heterogeneous data in Russian from three subject domains: history, literature, and botany. Three modality processing strategies were used: text-only, images-only, and combined (text and images).

In the retrieval experiments, full-text search, semantic text search, image search, and hybrid variants were compared. The most effective combination proved to be full-text search, semantic text search using the KaLM-Embedding model, and image search using the MetaCLIP 2 model.

In the generation experiments, six open-weight Multimodal LLMs were compared using the LLM-as-Judge approach. The most performative model for the combined modality was Gemma3, while for the text-only modality it was Qwen-3-VL Instruct. When working with images all models demonstrated relatively low performance.

The study confirms the practical applicability of the proposed architecture and identifies candidate models for developing virtual intelligent assistants capable of working with complex multimodal databases in digital humanities projects.

## Structure

* `data` - data used in the study
    * `content` - dataset with images and texts of three diffrent subject domains
    * `prompts` - prompts to generate questions, answers and scores
    * `questions_search` - sets of questions used in search experiments
    * `questions_generation` - sets of questions used in generation experiments
    * `answers` - generated answers of the considered Multimodal LLMs
    * `scores` - generated scores of the MLLMs answers by GPT-5.1
* `notebooks` - scripts to replicate experiments:
    * `generate_questions.ipynb` - script to generate questions for different subject domains
    * `generate_answers.ipynb` - script to generate answers by Multimodal LLMs using OpenAI-compatible API
    * `generate_scores.ipynb` - script to generate scores of the model's answers
    * `analyze_scores.ipynb` - script to analyze generates scores
