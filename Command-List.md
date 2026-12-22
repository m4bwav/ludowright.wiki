<!-- wikiwright commands: written from the tool's own help. Run the command again instead of editing. -->

Every command of `ldw.py` 0.1.91, printed from the tool's own help.

| command | what it does |
|---|---|
| [`findings`](#findings) | the findings contract: validate, md, new |
| [`ev`](#ev) | expected value of a weighted outcome table |
| [`curve`](#curve) | cost curve fit and outliers |
| [`economy`](#economy) | sources, sinks, net flow and leaks |
| [`sim`](#sim) | Monte Carlo over a declared table |
| [`draw`](#draw) | hypergeometric draw odds for copies of a card |
| [`deck`](#deck) | card pool shape: cost histogram, keyword shares, pools, branching upgrades |
| [`ramp`](#ramp) | difficulty ramp check: uncapped growth, where it floors or caps, flat early |
| [`stop`](#stop) | stop-or-continue check: best settle threshold under attrition and noisy information |
| [`director`](#director) | event director: on/off windows, MTB, spacing, grace, adapt counter |
| [`backlog`](#backlog) | events that last and play one at a time: utilization, busy share, queue; SATURATED, NO-CALM |
| [`mood`](#mood) | mood meter: stacked effects with caps, seek rates, threshold and bands |
| [`grammar`](#grammar) | text grammar check: weights, conditions, priority, variety |
| [`growth`](#growth) | deck size per stage against a target band, thinning and resource ratio |
| [`quota`](#quota) | rising payments with countdowns against an income ramp: slack, TIGHT, LOOSE, CLIFF |
| [`craft`](#craft) | crafting economy: uncapped stacking multipliers, no gather cap, stock with no sink |
| [`dot`](#dot) | damage over time: expected ticks and damage, escape chance, no-exit spirals |
| [`counters`](#counters) | threat-versus-answer table: uncountered threats, dominant and dead options |
| [`ladder`](#ladder) | bank-or-go-deeper ladder: break-even survival per step and the best stop |
| [`telegraph`](#telegraph) | dodge window: lead time against reaction plus exit distance over speed |
| [`timers`](#timers) | countdowns: shown to the player, and plays that delay, pause or cancel them |
| [`runlength`](#runlength) | run length: in-game time per action against a run cap, real minutes, end warning |
| [`inherit`](#inherit) | parent and child tuning rows: resolve, missing parent, cycle, abstract used, same-as-parent |
| [`xp-budget`](#xp-budget) | XP faucets against the level curve: landing level per case and spread |
| [`beatmap`](#beatmap) | first-hour beat table: gaps, overlaps, rows without content, unknown ids, long stretches |
| [`names`](#names) | invented names against a denylist: exact, one edit off, duplicates |

## findings

The findings contract: validate, md, new

<details><summary>Usage and options</summary>

```text
usage: ldw findings [-h] [-o OUT] [--game GAME] [--kind {review,improve,design-check}]
                    {validate,md,new} [file]

positional arguments:
  {validate,md,new}
  file

options:
  -h, --help            show this help message and exit
  -o, --out OUT
  --game GAME
  --kind {review,improve,design-check}
```

</details>

## ev

Expected value of a weighted outcome table

<details><summary>Usage and options</summary>

```text
usage: ldw ev [-h] [--json] table

positional arguments:
  table

options:
  -h, --help  show this help message and exit
  --json
```

</details>

## curve

Cost curve fit and outliers

<details><summary>Usage and options</summary>

```text
usage: ldw curve [-h] [--attrs ATTRS] [--costs COSTS] [--tolerance TOLERANCE] [--json] table

positional arguments:
  table

options:
  -h, --help            show this help message and exit
  --attrs ATTRS         comma list of attribute columns
  --costs COSTS         several cost columns as column:rate pairs, folded into one cost
                        (gold:1,wood:0.5)
  --tolerance TOLERANCE
                        flag items whose cost is off the fit by more than this share (default
                        0.15)
  --json
```

</details>

## economy

Sources, sinks, net flow and leaks

<details><summary>Usage and options</summary>

```text
usage: ldw economy [-h] [--periods PERIODS] [--json] table

positional arguments:
  table

options:
  -h, --help         show this help message and exit
  --periods PERIODS
  --json
```

</details>

## sim

Monte Carlo over a declared table

<details><summary>Usage and options</summary>

```text
usage: ldw sim [-h] [--steps STEPS] [--runs RUNS] [--seed SEED] [--json] table

positional arguments:
  table

options:
  -h, --help     show this help message and exit
  --steps STEPS
  --runs RUNS
  --seed SEED
  --json
```

</details>

## draw

Hypergeometric draw odds for copies of a card

<details><summary>Usage and options</summary>

```text
usage: ldw draw [-h] --deck DECK --copies COPIES --drawn DRAWN [--json]

options:
  -h, --help       show this help message and exit
  --deck DECK
  --copies COPIES
  --drawn DRAWN
  --json
```

</details>

## deck

Card pool shape: cost histogram, keyword shares, pools, branching upgrades

<details><summary>Usage and options</summary>

```text
usage: ldw deck [-h] [--json] table

positional arguments:
  table

options:
  -h, --help  show this help message and exit
  --json
```

</details>

## ramp

Difficulty ramp check: uncapped growth, where it floors or caps, flat early

<details><summary>Usage and options</summary>

```text
usage: ldw ramp [-h] [--steps STEPS] [--json] table

positional arguments:
  table

options:
  -h, --help     show this help message and exit
  --steps STEPS  steps to check (formula ramps; default the ramp's steps or 100)
  --json
```

</details>

## stop

Stop-or-continue check: best settle threshold under attrition and noisy information

<details><summary>Usage and options</summary>

```text
usage: ldw stop [-h] [--runs RUNS] [--seed SEED] [--json] table

positional arguments:
  table

options:
  -h, --help   show this help message and exit
  --runs RUNS
  --seed SEED
  --json
```

</details>

## director

Event director: on/off windows, MTB, spacing, grace, adapt counter

<details><summary>Usage and options</summary>

```text
usage: ldw director [-h] [--days DAYS] [--runs RUNS] [--seed SEED] [--json] table

positional arguments:
  table

options:
  -h, --help   show this help message and exit
  --days DAYS
  --runs RUNS
  --seed SEED
  --json
```

</details>

## backlog

Events that last and play one at a time: utilization, busy share, queue; SATURATED, NO-CALM

<details><summary>Usage and options</summary>

```text
usage: ldw backlog [-h] [--steps STEPS] [--runs RUNS] [--seed SEED] [--json] table

positional arguments:
  table

options:
  -h, --help     show this help message and exit
  --steps STEPS
  --runs RUNS
  --seed SEED
  --json
```

</details>

## mood

Mood meter: stacked effects with caps, seek rates, threshold and bands

<details><summary>Usage and options</summary>

```text
usage: ldw mood [-h] [--hours HOURS] [--runs RUNS] [--seed SEED] [--trait TRAIT] [--json] table

positional arguments:
  table

options:
  -h, --help     show this help message and exit
  --hours HOURS
  --runs RUNS
  --seed SEED
  --trait TRAIT  active trait, repeatable
  --json
```

</details>

## grammar

Text grammar check: weights, conditions, priority, variety

<details><summary>Usage and options</summary>

```text
usage: ldw grammar [-h] [--root ROOT] [--samples SAMPLES] [--seed SEED] [--const CONST] [--json]
                   table

positional arguments:
  table

options:
  -h, --help         show this help message and exit
  --root ROOT
  --samples SAMPLES
  --seed SEED
  --const CONST      KEY=VAL, repeatable
  --json
```

</details>

## growth

Deck size per stage against a target band, thinning and resource ratio

<details><summary>Usage and options</summary>

```text
usage: ldw growth [-h] [--json] table

positional arguments:
  table

options:
  -h, --help  show this help message and exit
  --json
```

</details>

## quota

Rising payments with countdowns against an income ramp: slack, TIGHT, LOOSE, CLIFF

<details><summary>Usage and options</summary>

```text
usage: ldw quota [-h] [--json] table

positional arguments:
  table

options:
  -h, --help  show this help message and exit
  --json
```

</details>

## craft

Crafting economy: uncapped stacking multipliers, no gather cap, stock with no sink

<details><summary>Usage and options</summary>

```text
usage: ldw craft [-h] [--json] table

positional arguments:
  table

options:
  -h, --help  show this help message and exit
  --json
```

</details>

## dot

Damage over time: expected ticks and damage, escape chance, no-exit spirals

<details><summary>Usage and options</summary>

```text
usage: ldw dot [-h] [--json] table

positional arguments:
  table

options:
  -h, --help  show this help message and exit
  --json
```

</details>

## counters

Threat-versus-answer table: uncountered threats, dominant and dead options

<details><summary>Usage and options</summary>

```text
usage: ldw counters [-h] [--dominant DOMINANT] [--near NEAR] [--json] table

positional arguments:
  table

options:
  -h, --help           show this help message and exit
  --dominant DOMINANT
  --near NEAR
  --json
```

</details>

## ladder

Bank-or-go-deeper ladder: break-even survival per step and the best stop

<details><summary>Usage and options</summary>

```text
usage: ldw ladder [-h] [--json] table

positional arguments:
  table

options:
  -h, --help  show this help message and exit
  --json
```

</details>

## telegraph

Dodge window: lead time against reaction plus exit distance over speed

<details><summary>Usage and options</summary>

```text
usage: ldw telegraph [-h] [--speed SPEED] [--reaction REACTION] [--json] table

positional arguments:
  table

options:
  -h, --help           show this help message and exit
  --speed SPEED
  --reaction REACTION
  --json
```

</details>

## timers

Countdowns: shown to the player, and plays that delay, pause or cancel them

<details><summary>Usage and options</summary>

```text
usage: ldw timers [-h] [--json] table

positional arguments:
  table

options:
  -h, --help  show this help message and exit
  --json
```

</details>

## runlength

Run length: in-game time per action against a run cap, real minutes, end warning

<details><summary>Usage and options</summary>

```text
usage: ldw runlength [-h] [--json] table

positional arguments:
  table

options:
  -h, --help  show this help message and exit
  --json
```

</details>

## inherit

Parent and child tuning rows: resolve, missing parent, cycle, abstract used, same-as-parent

<details><summary>Usage and options</summary>

```text
usage: ldw inherit [-h] [--json] table

positional arguments:
  table

options:
  -h, --help  show this help message and exit
  --json
```

</details>

## xp-budget

XP faucets against the level curve: landing level per case and spread

<details><summary>Usage and options</summary>

```text
usage: ldw xp-budget [-h] [--json] table

positional arguments:
  table

options:
  -h, --help  show this help message and exit
  --json
```

</details>

## beatmap

First-hour beat table: gaps, overlaps, rows without content, unknown ids, long stretches

<details><summary>Usage and options</summary>

```text
usage: ldw beatmap [-h] [--content CONTENT] [--long LONG] [--hour HOUR] [--json] table

positional arguments:
  table

options:
  -h, --help         show this help message and exit
  --content CONTENT  known content ids: JSON list, or text with one id per line
  --long LONG
  --hour HOUR
  --json
```

</details>

## names

Invented names against a denylist: exact, one edit off, duplicates

<details><summary>Usage and options</summary>

```text
usage: ldw names [-h] [--deny DENY] [--near-min NEAR_MIN] [--min-len MIN_LEN] [--json] table

positional arguments:
  table

options:
  -h, --help           show this help message and exit
  --deny DENY          text file of denied names, one or more per line, # comments
  --near-min NEAR_MIN
  --min-len MIN_LEN
  --json
```

</details>
