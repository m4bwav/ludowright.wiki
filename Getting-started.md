New to this? Do these in order, skipping any you already have.

1. Python 3.9 or later. Skip if `python --version` prints 3.9 or later; otherwise see [Install Python](Install-Python). Nothing else is needed.
2. The plugin, as in [Install](#install) below.

Stuck? See [Troubleshooting](Troubleshooting).

## Install

Claude Code:

```
claude plugin marketplace add m4bwav/ludowright
claude plugin install ludowright@ludowright
```

GitHub Copilot CLI: `copilot plugin marketplace add m4bwav/ludowright`, then `copilot plugin install ludowright@ludowright`.

Claude Desktop and claude.ai: download `ludowright.zip` from the [latest release](https://github.com/m4bwav/ludowright/releases/latest), then Customize > Skills > Upload skill.

Python 3.9 or newer runs `ldw.py`; nothing else is needed.

## First review

Ask in plain words, and say where things are:

```
Review the design of my game. The docs are in docs/ and the card data is in data/cards.csv.
```

You get `review-<game>-<date>.json` and a readable `.md` beside it. The top five findings come back in the reply, one line each. Then ask for the improvement list:

```
How do I make it better?
```

That writes `improve-<game>-<date>.json`, ranked by impact and effort.

## Other asks

- "Design a game about lighthouse keepers": a one-pager with two or three contrasting alternatives.
- "Is this card overpowered?", "Does my economy leak?": a counted answer from [ldw.py](Commands).
- Levels, onboarding, playtest questions, randomness, procedural generation, enemy AI: answers from the knowledge files, with book citations.

Game feel (screen shake, hit-stop) is handed to [game-juice](https://github.com/m4bwav/game-juice).
