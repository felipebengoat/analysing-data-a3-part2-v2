# Assignment 3 — Part 2 (V2): Prompting Large Language Models

**Course:** Analysing Data — Week 7  
**Program:** Master in Digital Humanities, University of Groningen  

---

## Overview

This is the second version of the genre classification experiment, run on Google Colab with a T4 GPU using `gemma3` on the full test set (1,499 songs). It complements [Part2 V1](https://github.com/felipebengoat/analysing-data-a3-part2), which used `llama3.2:3b` on a stratified sample of 110 songs running locally.

Two prompting strategies are compared:

- **Zero-shot prompting** — the model classifies lyrics with no examples, only a genre list
- **Few-shot prompting** — the model is given one example per genre before classifying

Performance is evaluated using **Precision**, **Recall**, and **F1 Score** per genre.

---

## Differences from V1

| | V1 (local) | V2 (this repo) |
|---|---|---|
| Model | llama3.2:3b | gemma3 |
| Test set | 110 songs (stratified sample) | 1,499 songs (full) |
| Hardware | 8 GB RAM, local machine | T4 GPU, Google Colab |
| Lyrics truncation | 500 characters | 500 characters |
| Few-shot examples | 1 per genre | 1 per genre |

---

## Dataset

The dataset contains song lyrics labeled with one of 11 genres:

`Country`, `Electronic`, `Folk`, `Hip-Hop`, `Indie`, `Jazz`, `Metal`, `Other`, `Pop`, `R&B`, `Rock`

The files are tab-separated (TSV) with multiline lyrics fields. A custom parser is used to load them correctly.

The dataset files are loaded directly from Google Drive in the notebook. To run this notebook, upload `genreLyrics_train.csv` and `genreLyrics_test.csv` to your Google Drive and update the path in the notebook accordingly.

---

## Repository Structure

```
Part2_V2/
├── notebook/
│   └── A3_V2.ipynb         # Main notebook (Google Colab)
├── results/
│   ├── classification_results_full.png   # F1 bar chart + Precision/Recall scatter
│   ├── metrics_per_genre_full.csv        # Per-genre P/R/F1 for both strategies
│   └── predictions_full.csv             # All predictions vs. true labels
└── README.md
```

---

## How to Run

1. Open `notebook/A3_V2.ipynb` in [Google Colab](https://colab.research.google.com)
2. Set runtime to **T4 GPU** (Runtime → Change runtime type)
3. Upload the dataset files to Google Drive and update the path in the notebook
4. Run all cells in order

> **Note:** Cells 1 and 2 install Ollama and pull the gemma3 model (~5 GB). This takes 3-5 minutes on first run.

---

## Results Summary

| Strategy | Weighted F1 |
|----------|-------------|
| Zero-shot | 0.34 |
| Few-shot | 0.30 |

Compared to V1 (llama3.2:3b, F1 = 0.18/0.19), gemma3 shows a significant improvement. Notably, zero-shot outperformed few-shot in this experiment, suggesting that with a more capable model, a single example per genre may introduce noise rather than useful signal. Hip-Hop remained the best-performing genre (F1 = 0.70 zero-shot), while Jazz, Indie, and R&B remained the most challenging.

See `results/` for full metrics and visualizations.
