# Text Data Extraction & NLP Pipeline (data.gov.ma)

Jupyter notebooks implementing text extraction, French preprocessing, and feature engineering using datasets from [data.gov.ma](https://data.gov.ma/).

## Project Structure

```text
├── notebooks/
│   ├── 01_data_extraction/   # Data extractio (Recipes 1–8)
│   ├── 02_data_exploring_and_processing/   # Cleaning, morphology & EDA (Recipes 1–10)
│   └── 03_data_converting/   # Feature engineering & embeddings (Recipes 1–8)
├── data/
│   ├── raw/         # Extracted CSVs from Chapter 1
│   └── processed/   # Cleaned datasets & feature outputs from Chapters 2–3
├── requirements.txt
└── .gitignore
```

## Setup

```bash
pip install -r requirements.txt
python -m spacy download fr_core_news_sm
```

## Chapter 1 — Extracting Data

One notebook per recipe, saving extracted datasets from `data.gov.ma` to `data/raw/`.

- **`01_api_extraction.ipynb`** — Queries the `data.gov.ma` CKAN API (`package_search`) for dataset titles and descriptions.
- **`02_pdf_extraction.ipynb`** — Extracts text page by page from a PDF using `pypdf`.
- **`03_docx_extraction.ipynb`** — Reads non-empty paragraphs from a `.docx` file with `python-docx`.
- **`04_json_extraction.ipynb`** — Fetches dataset records as JSON (title, organization, notes, resource count).
- **`05_html_extraction.ipynb`** — Parses headings and paragraphs (`h1`–`h3`, `p`) from a dataset HTML page with `BeautifulSoup`.
- **`06_regex_extraction.ipynb`** — Extracts years, percentages, currency amounts, emails, and URLs from `pdr-rcs-2022-2027.pdf` using `re`.
- **`07_string_handling.ipynb`** — Applies Python string operations (casing, slicing, replace, join, search) to PDF text lines.
- **`08_web_scraping.ipynb`** — Scrapes dataset listing pages with `BeautifulSoup` (title, description, URL, and tags) into `08_web_scraping_data_gov.csv`.

## Chapter 2 — Exploring & Processing Text Data

Groups the 10 recipes into 3 notebooks using `data/raw/08_web_scraping_data_gov.csv`, saving results to `data/processed/`.

- **`01_text_cleaning.ipynb`** *(Recipes 1–5)* — Lowercasing and Unicode normalization, punctuation removal, French abbreviation expansion (`pdr`, `gov`, `info`, `stats`, `doc`), French stop-word/elision removal, and French spelling correction (`pyspellchecker`).
- **`02_tokenization_and_morphology.ipynb`** *(Recipes 6–8)* — Compares French sentence/word tokenization (NLTK), stemming (`SnowballStemmer("french")`), and lemmatization (spaCy `fr_core_news_sm`).

  **Example (stemming vs. lemmatization):**

  | Original | Stemmed | Lemmatized |
  | :--- | :--- | :--- |
  | `journalière` | `journali` | `journalier` |
  | `barrages` | `barrag` | `barrage` |
  | `statistiques` | `statist` | `statistique` |
  | `organismes` | `organ` | `organisme` |
  | `unités` | `unit` | `unité` |
  | `mises` | `mis` | `mettre` |

- **`03_eda_and_pipeline.ipynb`** *(Recipes 9–10)* — Runs a reusable preprocessing pipeline (`clean_text`, `stemmed_text`), computes basic stats (counts, vocabulary size, top 15 words), and plots a frequency bar chart.

## Chapter 3 — Converting Text to Features

Groups the 8 recipes into 3 notebooks using `data/processed/03_eda_and_pipeline.csv`, saving outputs to `data/processed/`.

- **`01_basic_vectorization.ipynb`** *(Recipes 1–4)* — One-Hot Encoding, `CountVectorizer`, N-grams (`nltk.util.ngrams`), and a per-document word co-occurrence matrix.
- **`02_hashing_and_tfidf.ipynb`** *(Recipes 5–6)* — Compares fixed-size `HashingVectorizer` features and `TfidfVectorizer` weights (lowest/highest IDF terms).
- **`03_word_embeddings_and_fasttext.ipynb`** *(Recipes 7–8)* — Trains reproducible 50-D `Word2Vec` and `FastText` models (`gensim`), tests FastText on an unseen French word, plots a 2D PCA chart, and saves both embedding tables.
