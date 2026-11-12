ludowright works on its own. These are the plugins it hands work to or takes work from, and why each pair is worth installing together.

## everscout

Repository: https://github.com/m4bwav/everscout

ludowright's rules only stay current if someone keeps reading. The everscout `game-design` beat scans the craft and AI-for-design communities, and its book distillations have already landed as new ludowright rules (R-58 to R-61 came from one read). Flow: the beat files a lead, the next `refresh ludowright` checks it against the rules, and a confirmed lead becomes a rule with its source. Use both when you want the review rules to keep up with the field instead of freezing at the last read.

## grindwright

Repository: https://github.com/m4bwav/grindwright

grindwright decides what to work on next across art, sound, balance and the rest, and it sends one-off design questions to ludowright instead of guessing. ludowright's findings come back with a severity and a fix, and grindwright turns them into ledger items. Flow: grindwright picks the balance lane, asks ludowright to review the economy, and files the top findings as work. Use both on a long project where design review has to happen regularly, not once.

## sfxwright

Repository: https://github.com/m4bwav/sfxwright

A review often finds that an action has no sound, or that two cues are hard to tell apart. ludowright names the problem; sfxwright makes the sound list and the files, then checks them. Use both when a review's audio findings should end as shipped sounds instead of notes.

## pixelwright

Repository: https://github.com/m4bwav/pixelwright

ludowright's UX rules flag text that is too small or has too little contrast to read; pixelwright draws the pixel font or sprite that fixes it. Use both on pixel-art games where legibility findings need new art.

## madnesswright

Repository: https://github.com/m4bwav/madnesswright

ludowright says what to change and why; madnesswright knows how to change it in MADNESS: Project Nexus (MadCards, waves, SceneTools levels) and holds the playtest templates for that game. Flow: a review finds a wave spike, madnesswright edits the wave table, and its playtest template measures the fix. The same split applies to unity-agent and roblox-agent.

## game-juice

Repository: https://github.com/m4bwav/game-juice

ludowright judges rules and balance; game-juice owns feel (screen shake, hit-stop, squash and stretch, coyote time). A finding that depends on feel gets `category: feel` and `handoff: juice-scan`, and juice-scan turns it into ranked suggestions with a file, a function and starting numbers. When combat lands weakly but the damage numbers are fine, ludowright says so and juice-scan finds the missing hit-stop and flash. Use both when a game feels wrong and you don't yet know whether the cause is the rules or the feedback.

## askwright

Repository: https://github.com/m4bwav/askwright

Some findings are judgement calls only the developer should make. askwright puts each one on a decision page with a recommended answer and the evidence, and records the choice on disk where the next session finds it. Use both when a review produces more decisions than fit in a chat reply.
