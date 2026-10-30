# ldw.py commands

`skills/ludowright/scripts/ldw.py` is one standard-library Python file. The model decides what to measure; the script does the arithmetic. Table shapes are in [kb/balance-tables.md](https://github.com/m4bwav/ludowright/blob/main/skills/ludowright/kb/balance-tables.md).

| Command | Does |
|---|---|
| `findings validate FILE` | check a findings file against the contract |
| `findings md FILE [-o OUT]` | the readable view, sorted by severity, impact and effort |
| `findings new --game NAME` | an empty findings file to fill |
| `ev TABLE` | expected value, spread and odds of a weighted outcome table |
| `curve TABLE` | cost curve fit; flags over- and under-costed items |
| `economy TABLE` | sources and sinks per period; leak, drain and cap flags |
| `sim TABLE --steps N` | Monte Carlo over draws, a walk to a target, or a deck |

## ev

`roll.json`:

```json
{"rows": [{"outcome": "miss", "value": 0, "weight": 1}, {"outcome": "hit", "value": 6, "weight": 2}, {"outcome": "crit", "value": 12, "weight": 1}]}
```

```
$ python ldw.py ev roll.json
3 outcomes · EV 6 · SD 4.243 · range 0..12
  miss                     p 0.250  value 0
  hit                      p 0.500  value 6
  crit                     p 0.250  value 12
```

## economy

`eco.json`:

```json
{"periods": 20, "caps": {"energy": 10},
 "rows": [{"resource": "gold", "kind": "source", "name": "mine", "amount": 5},
          {"resource": "gold", "kind": "sink", "name": "upkeep", "amount": 2},
          {"resource": "food", "kind": "start", "amount": 10},
          {"resource": "food", "kind": "sink", "name": "colonists eat", "amount": 3}]}
```

```
$ python ldw.py economy eco.json
gold             +5 -2 = net 3/period · start 0 · after 20: 60  LEAK: grows without a sink to match and no cap
food             +0 -3 = net -3/period · start 10 · after 20: -50  DRAIN: runs out by period 4; NO-SOURCE
```

A period is the game's own clock (a turn, a day, a run). Declare the amounts a typical player gets under a named policy; another policy is another table.

## curve and sim

`curve` fits cost = intercept + weights x attributes over one comparable family of items and needs more items than attributes plus one. An R2 under 0.5 means the columns miss what the costs price in. `sim` takes `--runs` (default 10,000) and `--seed` (default 1) so runs repeat; report p05, p50 and p95, not only the mean.
