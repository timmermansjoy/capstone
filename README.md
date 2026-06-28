# AI Programming Foundations Project

This project builds a reproducible Python data workflow for the UCI Wine Quality red wine dataset. The notebook loads the local CSV, cleans and transforms the data, runs exploratory analysis, creates three visualizations, and summarizes the main findings for future AI work.

GitHub repository: https://github.com/timmermansjoy/capstone

## Dataset

- Name: Wine Quality - red wine samples
- Source: UCI Machine Learning Repository
- Link: https://archive.ics.uci.edu/dataset/186/wine+quality
- Local file: `winequality-red.csv`

## Files

- `data_workflow.ipynb`: executable notebook workflow
- `winequality-red.csv`: dataset used by the notebook
- `module_summary.pdf`: written report with citations
- `module_summary.docx`: APA-template source version of the written report
- `apa-7-template-word-doc.docx`: Word template used for the summary format
- `requirements.txt`: Python environment exported with `pip freeze`

## How to Run

Install dependencies:

```bash
pip install -r requirements.txt
```

Open the notebook:

```bash
jupyter notebook data_workflow.ipynb
```

Run all cells from top to bottom.

## Reflection Questions

Poor data cleaning could introduce bias if exact duplicates are wrongly removed, if rare quality scores are treated as errors, or if missing values are filled in ways that hide real differences between wine groups.

For an ML workflow, I would add train/validation/test splits, feature scaling, leakage checks, baseline models, and metrics that handle the imbalanced quality scores.

For neural network preparation, I would separate features and labels, scale numeric inputs, encode the target consistently, and monitor whether rare scores are ignored during training.

Agentic automation could rerun the notebook, refresh dependency checks, flag data drift, and draft reports, but a human should still approve cleaning assumptions and interpretation.
