# Reviewing a game in development

A game still being built has a to-do list, and a careless review reads it as defects. The first real review (October 2026, a deck-builder in Unity) led with "the Shuttle win is unreachable" and "70 of 82 reward cards are not coded". Both were true, and both were simply not built yet.

Since 0.1.0 the review:

1. **Settles the stage first** (`concept`, `prototype`, `in-development`, `shipped`, `live`) from the docs, or asks.
2. **Marks gaps in the build** with `built: no` or `partial` on the finding (rubric item R-53, "Authored, not built"). The design as written is still graded, and the finding says what the gap blocks: a win path, a core loop.
3. **Reports flaws in what exists first**, then the gaps.

In a shipped or live game the same gap is a `broken-promise` and is graded as one.
