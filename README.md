# huggingface-tokenizer-learning-lab

A beginner-friendly learning repository where I practice Hugging Face basics step by step: login, datasets, tokenization, and training custom tokenizers.

## Why this repo exists
I built this project for learning. The goal is to keep examples simple, repeatable, and easy to revisit later.

## Project structure

- `notebooks/`
  - `01_intro.ipynb`
  - `02_login.ipynb`
  - `03_dataset.ipynb`
  - `04_custom_dataset.ipynb`
  - `05_tokenization.ipynb`
  - `06_train_own_tokenizer.ipynb`
- `artifacts/`
  - `tokenizers/` (generated tokenizer files)
  - `models/` (saved model outputs)
- `requirements.txt`

## Quick start

1. Create and activate a virtual environment.
2. Install dependencies:

   ```bash
   pip install -r requirements.txt
   ```

3. Open notebooks in order from `notebooks/01_intro.ipynb` to `notebooks/06_train_own_tokenizer.ipynb`.

## Notes

- Tokenizer and model outputs are generated under `artifacts/`.
- This is a learning project, so code is intentionally straightforward.
