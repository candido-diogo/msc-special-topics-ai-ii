# Special Topics in Artificial Intelligence II — MSc Coursework

## Overview

This repository presents coursework in **Special Topics in Artificial Intelligence II** (*Tópicos Especiais em Inteligência Artificial II*), completed during my Master's degree in Applied Computing at the Federal Institute of Espírito Santo (IFES), Brazil.

The experiments focus on natural language processing (NLP), especially named entity recognition (NER) and sequence labeling across news, business process descriptions, and Wikipedia-derived text. They explore data preparation, contextual string embeddings, conditional random fields (CRFs), and neural sequence tagging with Flair.

## Experiments

| Notebook | Description | Colab |
| --- | --- | --- |
| [CoNLL-2003](run_flair_conll03.ipynb) | Corpus conversion, feature engineering, exploratory CRF baselines, and Flair sequence tagging. | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/candido-diogo/msc-special-topics-ai-ii/blob/main/run_flair_conll03.ipynb) |
| [PET](run_flair_pet.ipynb) | Business process text: token classification data preparation, train/validation/test splits, and Flair sequence tagging. | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/candido-diogo/msc-special-topics-ai-ii/blob/main/run_flair_pet.ipynb) |
| [WikiNEuRal](run_flair_wikineural.ipynb) | English corpus preparation, label distribution analysis, dataset sampling, and Flair sequence tagging. | [![Open in Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/candido-diogo/msc-special-topics-ai-ii/blob/main/run_flair_wikineural.ipynb) |

## Technologies

- Python, Jupyter Notebook, Google Colab
- Flair, Hugging Face Datasets, NLTK
- scikit-learn, sklearn-crfsuite, Matplotlib
- Named entity recognition, CRFs, contextual embeddings, sequence labeling

## Data and reproducibility

The notebooks reference external datasets: CoNLL-2003, PET (Process Extraction from Text; `patriziobellan/PET` on Hugging Face), and WikiNEuRal (`Babelscape/wikineural` on GitHub). Dataset files and trained model weights are not redistributed here. Obtain the data from its original provider and respect the corresponding usage terms.

These 2023 notebooks are archived coursework, not a maintained benchmark or a reproducible production pipeline. Their original dependency install commands and exploratory code may require adaptation for current package versions. The public copies have execution outputs and Colab runtime metadata removed; two illustrative hard-coded corpus excerpts in the CoNLL-2003 notebook have been replaced with synthetic examples. The notebooks have not been rerun after this curation.

## Academic context

- **Institution:** Federal Institute of Espírito Santo (IFES), Brazil
- **Program:** Master's in Applied Computing
- **Course:** Special Topics in Artificial Intelligence II
- **Author:** [Diogo de Santana Candido](https://github.com/candido-diogo)

## Project status

Completed academic coursework, maintained for educational and historical purposes as part of my research portfolio.
