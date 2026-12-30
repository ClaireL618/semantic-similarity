# Semantic Similarity - ESC180 Project #3 

A Python implementation of a distributional semantic similarity solver that answers multiple-choice synonym questions (such as TOEFL-style prompts) using sentence-level co-occurrence vectors and cosine similarity. Built from the standard library only (`math`, `re`), with no external NLP or linear-algebra dependencies.

## How It Works

1. **Corpus Ingestion & Cleaning (`build_semantic_descriptors_from_files`)**: Reads Latin-1 encoded text files, lowercases text, strips punctuation (`,`, `-`, `--`, `:`, `;`), splits on sentence boundaries (`.`, `!`, `?`), and tokenizes each sentence into words.
2. **Co-Occurrence Vectors (`build_semantic_descriptors`)**: Builds nested dictionaries mapping each word to a sparse co-occurrence vector (counting how many sentences contain both words, excluding self-co-occurrence).
3. **Similarity Scoring (`cosine_similarity`, `norm`)**: Computes cosine similarity over shared non-zero keys between two sparse dictionary vectors.
4. **Synonym Selection & Evaluation (`most_similar_word`, `run_similarity_test`)**: Scores candidate choices against a target word (breaking ties by earliest index and falling back to `-1` for missing/empty vectors), then evaluates accuracy against a test file.

## Project Structure

- `synonyms.py` — Core implementation (`norm`, `cosine_similarity`, `build_semantic_descriptors`, `build_semantic_descriptors_from_files`, `most_similar_word`, `run_similarity_test`)
- `wp.txt` — *War and Peace* corpus text (Project Gutenberg)
- `sw.txt` — *Swann's Way* corpus text (Project Gutenberg)
- `test.txt` — Synonym evaluation questions (`target answer choice1 choice2 ...` per line) 

## Usage

Place `wp.txt`, `sw.txt`, and `test.txt` in the working directory, then run:

```bash
python synonyms.py
```

## Credits

- Starter code and assignment specification: Michael Guerzhoy (University of Toronto ESC180, Project #3).
- Corpus texts: *War and Peace* and *Swann's Way* via Project Gutenberg.