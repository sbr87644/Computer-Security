## Dataset

This project uses the LANL Authentication Dataset, a large-scale enterprise authentication log dataset released by Los Alamos National Laboratory for cybersecurity research.

Due to the size of the dataset, the raw data files are **not included in this repository**.

### How to Obtain the Dataset
The dataset can be downloaded from the official LANL release page:

https://csr.lanl.gov/data/cyber1/

For our experiments, we used the following files:
- `lanl-auth-dataset-1-00.bz2`
- `lanl-auth-dataset-1-01.bz2`
- `lanl-auth-dataset-1-02.bz2`

### Expected Directory Structure
After downloading, place the files in a local `data/` directory:







### This Project

AI-Driven Detection of Credential Misuse Using LLM-Based Log Analysis

This repository contains the code and experiments for an AI/ML security project focused on detecting credential misuse in authentication logs using Large Language Model (LLM) embeddings. The project compares traditional rule-based detection with LLM-based semantic analysis on real enterprise authentication data.

Project Overview

Credential misuse attacks—such as unauthorized access using valid credentials—are difficult to detect because they often resemble normal user behavior. Traditional rule-based security systems rely on rigid heuristics (e.g., rarity thresholds or simple anomaly rules), which can miss subtle malicious activity.

This project explores whether LLM-generated embeddings of raw authentication logs, combined with lightweight classifiers, can improve detection performance by capturing semantic and contextual patterns that rules alone cannot.



Notebook Descriptions
1. Synthetic Proof of Concept (proof_of_concept_trial.ipynb)

This notebook represents an early exploratory phase of the project.

Uses synthetically generated authentication logs

Designed to validate:

Log normalization strategy

Labeling heuristics

Rule-based baseline detector

Feasibility of LLM embeddings for log analysis

Helped establish:

Feature representations

Evaluation metrics

Visualization approaches

Note: This notebook is included for transparency and methodological context only. Results from this notebook are not used in the final evaluation.



2. Final LANL-Based Pipeline (Project_Final.ipynb)

This is the primary and final implementation used for the report and analysis.

Uses the Los Alamos National Laboratory (LANL) authentication dataset

Processes real enterprise authentication logs

Pipeline includes:

Log preprocessing and normalization

Text-based log representation

LLM embedding generation

Multiple downstream classifiers:

Logistic Regression

Linear SVM

Random Forest

Class-balanced Logistic Regression

Rule-based rarity detector for comparison

Evaluates models using:

Precision, Recall, F1-score

Confusion matrices

Comparative plots

All experimental results discussed in the report are derived from this notebook.



Key Findings

Rule-based rarity detection achieves high precision but very low recall, missing many suspicious events.

LLM-based classifiers substantially improve recall on subtle or ambiguous behaviors.

Different classifiers exhibit meaningful tradeoffs:

SVM favors majority-class separation

Random Forest achieves high precision but low recall

Balanced logistic regression offers the most stable tradeoff



Dataset Access

The LANL authentication dataset is not included in this repository due to access restrictions.

To reproduce the experiments:

Obtain access to the LANL dataset

Place the authentication log files in the data/ directory

Update file paths in lanl_llm_pipeline.ipynb as needed



Notes

This project emphasizes methodology, comparison, and interpretability rather than training large models end-to-end.

The use of LLM embeddings enables semantic analysis without requiring fine-tuning on sensitive security data.
