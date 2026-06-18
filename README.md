# Cross-Lingual Robustness Thesis

This repository contains the generated responses, analysis scripts, intermediate results, and figures used for the bachelor thesis:

"Conversational History as Contextual Memory in Cross-Lingual Robustness Evaluation of Large Language Models"

## Contents

- baseline_gpt41mini/: GPT-4.1-mini baseline CLEF outputs
- structured_gpt41mini/: GPT-4.1-mini structured condition outputs
- evidence_gpt41mini/: GPT-4.1-mini evidence condition outputs
- concise_gpt41mini/: GPT-4.1-mini concise condition outputs
- thesis_history_experiment/data/: prompt and history-condition files
- thesis_history_experiment/scripts/: analysis and generation scripts
- thesis_history_experiment/outputs/: generated model outputs
- thesis_history_experiment/results/: CSV results and LaTeX tables
- thesis_history_experiment/figures/: figures used in the thesis

## Reproducing the analyses

The OpenAI generation scripts require an API key to be available as an environment variable:

export OPENAI_API_KEY=your_key_here

The main analysis scripts are located in thesis_history_experiment/scripts/.

## Original benchmark

The original Cultural Robustness benchmark data are available through the CLEF 2026 ELOQUENT task resources.
