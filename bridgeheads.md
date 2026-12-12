# Bridgeheads

Status: discussing
Added: 2026-12-12 by Lance
Repo: none yet

## Pitch

Drag troops between towers to conquer a map, but every level changes one rule, so each one is a small puzzle and not a bigger copy of the last. A short, hand-built set of about 30 levels instead of an endless treadmill.

## Feels like

- Galcon and Nano Wars style node-conquest games (as played on the phone): one-gesture control, towers with troop counts, short levels. Take the control scheme and the clarity.
- Puzzle games that teach one new idea per level. Take the "aha" per level, not the number of levels.
- Leave behind: the endless level count where only the enemy gets stronger, and the coin economy.

## Core loop

1. Look at the map and work out this level's rule.
2. Drag from one of your towers to another to send half of its troops along a lane.
3. Towers grow troops over time. Take a tower by arriving with more troops than it holds.
4. Win by capturing the enemy towers before they take yours.

Sending troops costs something: the tower you sent them from is left weaker until it regrows, so attacking is a risk and the opponent can punish it.

## Platform and controls

Phone first, portrait, touch only. One gesture: drag from tower to tower. No selection boxes, no menus during play. Test on a real phone from the first prototype.

## Look and sound

Simple, clear shapes with big readable numbers. Original towers, colours and characters, not the look of any existing game. Placeholder shapes are fine for the first tests.

## Who it is for

Lance, solo project. Short sessions of one to three minutes per level, played alone against an AI.

## Smallest playable test

Two to four towers on one screen, you against one simple AI. Each tower gains one troop per second, drag to send half your troops, capture when the count goes below zero. Then levels 1 to 4 of the rule ladder below. Go/no-go check: after levels 1 to 4 on a real phone, do you want to replay level 4? If not, rethink the core loop before adding rules. Levels are data (a list of towers, positions, links and active rules), not hard-coded scenes.

First rule ladder (a menu to cut down, not a plan):

1. Basics: two towers, drag to send, capture the neutral one. Sent troops leave the tower, so a counter-attack can punish you (base mechanic, not a later rule).
2. Growth: bigger towers grow faster.
3. Bridges on a timer: one lane opens and closes.
4. Chokepoint: a single lane everyone must cross.
5. Fortress tower: cannot be attacked directly. Counter still to decide (for example: falls when you hold all its neighbours).
6. Siphon tower: steals troops from neighbouring towers.
7. One-way lanes.
8. Two enemies who also fight each other.
9. Mix of rules from 3 and 6.

Each rule needs a written counter (how the player beats it) before it is built, and must show what it does visually, with no text. Plan about three levels per rule: introduce it, twist it, combine it.

## Open questions

- What is the working title? "Bridgeheads" is a placeholder.
- Which of the nine rules turn out to be fun? Expect to cut some.
- Which AI behaviours does each level need? The AI is predictable (decided 2026-12-12); personalities (rusher, turtle, goes after the leader) can be fixed scripts per level.
- Is a roguelite wrapper (a run of levels with random modifiers between) worth adding later, or does the curated set stand alone?
- How readable is it on a phone when lanes overlap and many units move at once?
- Rare special action (like a missile) on a cooldown, not paid for with coins? Decide after the basics are fun.

## Notes

2026-12-12: Started from a full Red Alert style RTS, judged too big for a first project (pathfinding, enemy AI, touch controls). Moved to a node-conquest game. Main complaint about existing games of this type: after 2,000 levels only the enemy strength changes, so the maps feel the same. Decision: curated set, one rule per level, difficulty from new rules and not bigger numbers. Everything needed (Godot 4, Xogot, own art) is free; nothing here depends on a paid service. Name and art must be original.

2026-12-12, after review: decisions taken.
- Predictable AI: each level's AI follows a fixed, deterministic script, so a level has a solution the player can learn. Losing should mean a wrong idea, not bad luck.
- "Sent troops leave the tower" is the base mechanic, so the old rule 3 (Empty tower) is dropped from the ladder.
- Every rule gets a written counter and a visual explanation before it is built.
- About three levels per rule.
- The levels 1 to 4 phone test is the gate: no rule 5 onward until the core loop is fun on its own.
