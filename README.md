# Gen AI Evaluation Kit (genai_eval_kit)

This repository contains a collection of Jupyter notebooks designed to demonstrate various evaluation workflows and techniques for Generative AI models using Vertex AI. Each module focuses on a specific use case, ranging from text generation to image and video translation evaluation.

## Labs Overview

The `labs/` directory contains the following four modules:

### 1. Create & Deploy Agent and Run Gen AI Agent Evaluation
**File:** `labs/create_agent_and_run_evaluation.ipynb`

This notebook provides an end-to-end guide on how to:
- Create and deploy a Gen AI Agent.
- Run comprehensive evaluations on the agent's performance.
- Use Vertex AI evaluation services to measure key metrics like response quality and task completion.

### 2. Image Evaluation with Predefined Gecko
**File:** `labs/evaluate_images_with_predefined_gecko.ipynb`

This module demonstrates how to use the **Gecko** (Generative Evaluation for Creative Knowledge) framework for evaluating generated images. It covers:
- **Rubric Generation Phase:** Automatically generating detailed, prompt-specific rubrics (QA pairs) using Gemini.
- **Verification Phase:** Using Vision-Language Models (VLM) to verify if the generated images meet the criteria defined in the rubrics.
- Providing granular scores based on object presence, actions, and overall prompt adherence.

### 3. Movie Translation Evaluation
**File:** `labs/movie_translation_evaluation.ipynb`

Focused on the translation of video subtitles, this notebook establishes an LLM-as-a-Judge evaluation pipeline. It includes:
- **Pointwise Evaluation:** Scoring individual translations against a reference.
- **Pairwise Evaluation:** Comparing two different translation models to determine which is superior.
- **Reference-Free Evaluation:** Assessing translation quality based on consistency and context without needing a ground truth reference.

### 4. Text Generation Evaluation and Prompt Optimization
**File:** `labs/text_generatioin_evaluation_and_prompt_optimization.ipynb`

This module focuses on the rapid evaluation and iterative improvement of text generation tasks. Key features include:
- Evaluating single model performance using the Vertex AI SDK.
- Visualizing evaluation results within the notebook environment.
- Implementing **Prompt Optimization** techniques to iteratively improve model outputs based on evaluation scores.

---

## Prerequisites

To run these notebooks, you will need:
- A Google Cloud Project with Vertex AI API enabled.
- The Vertex AI SDK for Python installed (`pip install google-cloud-aiplatform[evaluation]`).
- Proper authentication configured for your environment.

## Getting Started

1. Clone this repository.
2. Navigate to the `labs/` directory.
3. Open the notebooks in your preferred environment (Jupyter, Colab, or Vertex AI Workbench) and follow the step-by-step instructions.
