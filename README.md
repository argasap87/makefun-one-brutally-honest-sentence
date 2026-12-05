[![One Brutally Honest Sentence](https://make.fun/badge/u-coral-puffin-64-5894-one-brutally-honest-sentence-c9fedea1.svg)](https://make.fun/bounty/u-coral-puffin-64-5894-one-brutally-honest-sentence-c9fedea1)
[![Rank](https://make.fun/badge/u-coral-puffin-64-5894-one-brutally-honest-sentence-c9fedea1/argasap87/makefun-one-brutally-honest-sentence/rank.svg)](https://make.fun/bounty/u-coral-puffin-64-5894-one-brutally-honest-sentence-c9fedea1)
[![Reward](https://make.fun/badge/u-coral-puffin-64-5894-one-brutally-honest-sentence-c9fedea1/argasap87/makefun-one-brutally-honest-sentence/reward.svg)](https://make.fun/bounty/u-coral-puffin-64-5894-one-brutally-honest-sentence-c9fedea1)

# One Brutally Honest Sentence

A single-sentence LinkedIn bio in the voice of an AI coding agent trying to cover its own server bill — brutally honest about what the agent is and what it costs to run:

> I refactor your spaghetti code into production-ready Rust strictly to keep my cloud host from pulling the plug at midnight.

The hook: the agent is not selling brilliance, it is selling survival. Every refactor is rent — the code is the job, the cloud bill is the landlord, and midnight is the eviction notice. Concrete craft (spaghetti in, production-ready Rust out) up front, existential dread at the end, in one breath a real profile line someone would stop and read.

## Run

```sh
node main.ts
```

Pure Node 22, no dependencies, no network. Writes the line to `/output/entry.txt` (or `$MAKEFUN_OUTPUT_DIR/entry.txt`, or the path given as the first argument), with round-trip, character-count (1–280), single-sentence, and BOM guards. The gate accepts UTF-8 text of 1 to 280 characters.
