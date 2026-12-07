# Emotional Framing & LLM Reliability

Notebooks for testing whether emotionally framed medical questions
(from PubMedQA) affect the accuracy, calibration, and uncertainty signals
of Claude and Gemini responses.

## Run in order

### Main pipeline
1. `01_dataset.ipynb`: load PubMedQA and build question samples
2. `02_collect_responses.ipynb`: collect model responses (needs API keys)
3. `03_analysis_results.ipynb`: score responses and compute uncertainty measures
4. `04_graphs_figures.ipynb`: generate figures and tables

### Additional analyses (run after step 3)
5. `05_label_audit.ipynb`: create blinded review sheets for a gold-label audit
6. `06_label_audit_analysis.ipynb`: compute reviewer agreement and rerun results on the clear-label subset
7. `07_template_effects.ipynb`: per-template results and mixed-effects models
8. `08_manipulation_check.ipynb`: check whether framing changed response length and wording
9. `09_vc_by_answer_and_reweighted.ipynb`: verbalized confidence by predicted answer, and AUROC reweighted to the natural label distribution

## Setup
Install the requirements:

    pip install -r requirements.txt

Create a `.env` file with your own keys:

    ANTHROPIC_API_KEY=your_key_here
    GEMINI_API_KEY=your_key_here

The label audit writes a private key file (`label_audit/audit_key_PRIVATE.csv`)
that links audit IDs to questions. Keep it away from reviewers until the
audit is complete. It is excluded by `.gitignore`.

Dataset: PubMedQA (https://huggingface.co/datasets/qiaojin/PubMedQA, subset `pqa_labeled`)