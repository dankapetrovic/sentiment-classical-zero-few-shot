# Sephora Sentiment: Classical ML vs. Zero-shot vs. Few-shot

Comparing a classical ML approach (TF-IDF + Random Forest) with zero-shot and few-shot LLM classification of sentiment in Sephora skincare product reviews.

## Data

The project uses the **Sephora Products and Skincare Reviews** dataset from Kaggle (author: nadyinky):
https://www.kaggle.com/datasets/nadyinky/sephora-products-and-skincare-reviews

The data file (about 270 MB) is **not included in this repository** because of GitHub's file size limit. Download `reviews_0-250.csv` from Kaggle, rename it to `sephora_product_reviewss.csv` and place it in the same folder as `sephorareviews.ipynb`.

### Overview
- 602,130 reviews, 19 columns
- after removing empty and duplicate reviews: 508,467
- a random sample of 3,000 reviews is used for the analysis (`random_state=0`)

### Sentiment labels
| Rating | Class |
|---|---|
| 1–2 | Negative |
| 3 | Neutral |
| 4–5 | Positive |

The classes are imbalanced: the sample contains 83.1% positive, 10.2% negative and 6.6% neutral reviews.

## Results

Balanced sample of 99 test reviews (33 per class), LLM: llama3.2:3b

| Approach | Accuracy | Macro F1 |
|---|---|---|
| Random Forest | 0.41 | 0.35 |
| Zero-shot | 0.82 | 0.82 |
| Few-shot | 0.87 | 0.87 |

The LLM answers are saved in the `*_results.csv` (first experiment) and `*_results_2.csv` (second experiment) files.

## How to run

```
pip install pandas matplotlib seaborn scikit-learn imbalanced-learn spacy langchain-ollama langchain-core
python -m spacy download en_core_web_sm
ollama pull llama3.2:1b
ollama pull llama3.2:3b
```

Then open `sephorareviews.ipynb` and run the cells in order.
