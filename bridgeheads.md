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

Two to four towers on one screen, you against one simple AI. Each tower gains one troop per second, drag to send half your troops, capture when the count goes below zero. Then levels 1 to 4 of the rule ladder below. Levels are data (a list of towers, positions, links and active rules), not hard-coded scenes.

First rule ladder (a menu to cut down, not a plan):

1. Basics: two towers, drag to send, capture the neutral one.
2. Growth: bigger towers grow faster.
3. Empty tower: troops sent are gone from the tower, so a counter-attack can punish you.
4. Bridges on a timer: one lane opens and closes.
5. Chokepoint: a single lane everyone must cross.
6. Fortress tower: cannot be attacked directly.
7. Siphon tower: steals troops from neighbouring towers.
8. One-way lanes.
9. Two enemies who also fight each other.
10. Mix of rules from 4 and 7.

## Open questions

- What is the working title? "Bridgeheads" is a placeholder.
- Which of the ten rules turn out to be fun? Expect to cut some.
- How should the AI behave? Start with: send half the troops from its strongest tower to your weakest. Later, give factions different personalities (rusher, turtle, goes after the leader).
- Is a roguelite wrapper (a run of levels with random modifiers between) worth adding later, or does the curated set stand alone?
- How readable is it on a phone when lanes overlap and many units move at once?
- Rare special action (like a missile) on a cooldown, not paid for with coins? Decide after the basics are fun.

## Notes

2026-12-12: Started from a full Red Alert style RTS, judged too big for a first project (pathfinding, enemy AI, touch controls). Moved to a node-conquest game. Main complaint about existing games of this type: after 2,000 levels only the enemy strength changes, so the maps feel the same. Decision: curated set, one rule per level, difficulty from new rules and not bigger numbers. Everything needed (Godot 4, Xogot, own art) is free; nothing here depends on a paid service. Name and art must be original.
