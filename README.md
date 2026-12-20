# Gideon

A small text-generating language model I wrote from scratch in PyTorch. It has the same basic design as ChatGPT, just much smaller. I built it to learn how these models work.

It's trained on Shakespeare, so it writes something that looks like a play but doesn't make much sense. Most of my time went into making it generate text faster: it remembers work it has already done instead of repeating it, and it can be shrunk to about a quarter of its size.

## Installation

You need Python 3.10 or newer.

```bash
git clone https://github.com/sharansrinivas25/Gideon.git
cd Gideon
pip install -e ".[dev]"
```

## Running it

```bash
make test    # run the tests
make train   # train the model (about 45 minutes on a CPU, a few minutes on a GPU)

python -m gideon.generate --ckpt results/ckpt.pt --prompt "ROMEO:" --tokens 500
```

## Licence

MIT
