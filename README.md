# LLMs from Scratch: My Work

My notebooks from working through [*Build a Large Language Model (From Scratch)*](https://www.manning.com/books/build-a-large-language-model-from-scratch) by Sebastian Raschka. The goal is to understand how an LLM works by building each piece myself, starting from PyTorch basics.

The book's official code is at [rasbt/LLMs-from-scratch](https://github.com/rasbt/LLMs-from-scratch). My notebooks follow it closely, with my own experiments added.

## How I'm working

1. Read a section of the book.
2. Type the code into my own notebook and run it.
3. Change inputs, shapes and layers to see what happens.
4. Push to this repo when a notebook or section is done.

## What's here

| Notebook | What it covers |
|---|---|
| [`Chapter-1/code-part1/code-part1.ipynb`](Chapter-1/code-part1/code-part1.ipynb) | PyTorch basics: tensors, matrix multiplication, gradients, a first neural network |
| [`Chapter-1/code-part1/Sample_traning.ipynb`](Chapter-1/code-part1/Sample_traning.ipynb) | `Dataset` and `DataLoader`, a training loop, and predictions on a small toy dataset |
| [`Ch02/tokenizer.ipynb`](Ch02/tokenizer.ipynb) | Splitting text into tokens, building a vocabulary, and a simple tokenizer that handles unknown words |

`Chapter-1` follows the book's Appendix A (introduction to PyTorch). `Ch02/the-verdict.txt` is the short story by Edith Wharton that the book uses as sample text.

## Running the notebooks

You need Python 3.

```bash
git clone https://github.com/jagdishpatel-dev/llms-from-scratch-my-work.git
cd llms-from-scratch-my-work
python3 -m venv .venv
source .venv/bin/activate
pip install torch numpy jupyterlab
jupyter lab
```

No GPU is needed for the notebooks so far.

## Pushing my changes

Save the notebook first, then run these from inside the `my-work` folder:

```bash
git status                               # see what changed
git add -A                               # include all changes
git commit -m "Describe what I finished" # save a snapshot
git push                                 # upload to GitHub
```

If `git push` is rejected because GitHub has newer changes, run this and then push again:

```bash
git pull --rebase
```

This repo is public, so check `git status` for passwords, API keys or private files before committing.
