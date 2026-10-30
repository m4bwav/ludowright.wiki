# Findings contract

Format `ludowright-findings`, version **1.1**. Other plugins and agents can ask ludowright for a review and read the result without parsing prose. Minor versions only add optional fields or categories; a breaking change would be 2.0. Files written as 1.0 still validate.

The full field table and an example are in the [README](https://github.com/m4bwav/ludowright#findings-contract). Required on every finding: `id`, `severity`, `category`, `title`, `location`, `principle`, `evidence`, `suggestion`. Improvement files also need `impact` and `effort`.

## Added in 1.1

| Field | Where | Values |
|---|---|---|
| `stage` | file | `concept`, `prototype`, `in-development`, `shipped`, `live` |
| `built` | finding | `no` or `partial`: the design or data has it, the code does not yet |

See [Reviewing a game in development](Reviewing-a-game-in-development).

## Checking a file

```
python skills/ludowright/scripts/ldw.py findings validate review-mygame-2026-10-29.json
python skills/ludowright/scripts/ldw.py findings md review-mygame-2026-10-29.json -o review-mygame-2026-10-29.md
```

`validate` exits 0 when the file meets the contract and 1 when it does not, and prints `OK: N findings, 0 errors, 0 warnings` on success.
