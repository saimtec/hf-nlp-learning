# hf-nlp-learning

A beginner-friendly learning repository for practical Hugging Face NLP workflows.

It covers login, datasets, tokenization, and training custom tokenizers in a simple notebook sequence.

## Learning flow

1. `notebooks/01_intro.ipynb`
2. `notebooks/02_login.ipynb`
3. `notebooks/03_dataset.ipynb`
4. `notebooks/04_custom_dataset.ipynb`
5. `notebooks/05_tokenization.ipynb`
6. `notebooks/06_train_own_tokenizer.ipynb`

## Project structure

- `notebooks/` : source learning notebooks
- `artifacts/tokenizers/` : generated tokenizer outputs
- `artifacts/models/` : generated model outputs
- `requirements.txt` : Python dependencies

## Setup (step by step)

1. Create and activate a virtual environment.
2. Install dependencies:

```bash
pip install -r requirements.txt
```

3. Add a local `.env` file in the project root.
4. Put your Hugging Face token in `.env`:

```env
HF_TOKEN=your_huggingface_token_here
```

Notes:
- `HF_TOKEN` is the recommended variable name.
- `notebooks/02_login.ipynb` also supports fallback variables used during learning (`write` and `read`).

## Hugging Face token safety

1. Never hardcode tokens in notebook cells.
2. Never print token values in outputs.
3. Keep `.env` local only (already ignored by git).
4. If a token is ever exposed, rotate/revoke it immediately in Hugging Face settings.

## What is pushed vs not pushed

Source files pushed to GitHub:
- `notebooks/*.ipynb`
- `README.md`
- `requirements.txt`
- `.gitignore`

Generated files not pushed by default:
- `artifacts/**`

Reason:
- Artifact files are generated outputs and can be recreated by running the notebooks.
- Keeping them out of git keeps the repository cleaner and lighter.

## How to regenerate artifacts

1. Run `notebooks/06_train_own_tokenizer.ipynb`.
2. Tokenizer outputs will be created under `artifacts/tokenizers/`.
3. Other generated outputs can be saved under `artifacts/models/`.

## Final note

This repository is intentionally simple and learning-focused. 
