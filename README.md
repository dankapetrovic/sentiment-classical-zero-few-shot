# Sephora Sentiment: Classical ML vs. Zero-shot vs. Few-shot

Comparing a classical ML approach (TF-IDF + Random Forest) with zero-shot and few-shot LLM classification of sentiment in Sephora skincare product reviews.

## Data

The project uses the **Sephora Products and Skincare Reviews** dataset from Kaggle (author: nadyinky):
https://www.kaggle.com/datasets/nadyinky/sephora-products-and-skincare-reviews

The file `sephora_product_reviewss.csv` (about 270 MB) is **not included in this repository** because of GitHub's file size limit. Download it from Kaggle and place it in the same folder as `dp.ipynb`.

### Overview
- 602,130 reviews, 19 columns
- after removing empty and duplicate reviews: 508,467
- a random sample of 5,000 reviews is used for the analysis (`random_state=0`)

### Columns used
| Column | Description |
|---|---|
| `review_text` | review text, input for classification |
| `rating` | rating from 1 to 5, used to create the label |
| `review_title`, `is_recommended`, `skin_type` | additional review information |
| `product_id`, `product_name`, `brand_name`, `price_usd` | product information |

### Sentiment labels
| Rating | Class |
|---|---|
| 1–2 | Negative |
| 3 | Neutral |
| 4–5 | Positive |

The classes are imbalanced: the sample contains 82.4% positive, 10.4% negative and 7.2% neutral reviews.

## How to run
pip install pandas matplotlib seaborn scikit-learn imbalanced-learn spacy
python -m spacy download en_core_web_sm

Then open `dp.ipynb` and run the cells in order.
