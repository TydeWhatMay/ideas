# Saltways (working title was Bridgeheads)

Status: prototype
Added: 2026-12-12 by Lance
Repo: [TydeWhatMay/saltways](https://github.com/TydeWhatMay/saltways) (local folder `../bridgeheads/`)

## Pitch

Drag troops between towers to conquer a map, but every level changes one rule, so each one is a small puzzle and not a bigger copy of the last. A short, hand-built set of about 30 levels instead of an endless treadmill.

## Feels like

- Galcon and Nano Wars style node-conquest games (as played on the phone): one-gesture control, towers with troop counts, short levels. Take the control scheme and the clarity.
- Puzzle games that teach one new idea per level. Take the "aha" per level, not the number of levels.
- Leave behind: the endless level count where only the enemy gets stronger, and the coin economy.

## Core loop

1. Look at the map and work out this level's rule.
2. Drag from one of your towers to a neighbouring tower to make a standing link. While the link stands, the tower streams troops along the lane, one at a time.
3. Each tower can hold only a few links (its link slots). Tap a link to cut it and free the slot.
4. Towers grow troops over time. Take a tower by streaming in more troops than it holds. Streams meeting head-on on a lane destroy each other one for one.
5. Win by capturing the enemy towers before they take yours.

Streaming costs something: a linked tower drains while it feeds the link, so where you point your few links is the real decision, and the opponent can punish a drained tower.

## Platform and controls

Phone first, portrait, touch only. One gesture: drag from tower to tower to link, tap a link to cut it. No selection boxes, no menus during play. Test on a real phone from the first prototype.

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

2026-12-12, from screenshots of the reference game:
- Switched the core loop from "send half once" to standing links that stream troops, with a limited number of link slots per tower. Where to point your links becomes the puzzle.
- Ideas worth taking (mechanics only, not the look): lanes coloured by the owner using them; rivers with single bridges as natural chokepoints; "+2" gates on a lane that add troops passing through; more than one enemy colour; neutral objectives that charge up and fire.
- Candidate rules for the ladder: gates on lanes (+2), charging objectives, link slots that grow with troop count.
- Still left out: coins, gems, random rewards, ads, bought missiles, endless level numbers.

2026-12-13, phone test of levels 1 to 4 (prototype build 2 on iPhone 15 Plus): GO.
- Build 1 frustrations: linking took two or three tries, and troops could not be seen moving along a link. Build 2 fixed both (a drag now links within about twice the old distance, with a ring on the target tower; troops are white with a coloured ring). Lance: "That played better".
- The core loop is fun enough to continue past the prototype. Rules 5 onward may now be built.
- Next: Lance creates TydeWhatMay/bridgeheads on GitHub and the local repo is pushed; TestFlight waits on registering eu.tydewhatmay.bridgeheads and the App Store Connect app.

2026-12-13: Theme decided: tides and islands (not war).
- Towers become islands, links become causeways or ferry routes, troops become boats or walkers. Timed lanes are tides: a sandbar that floods and drains, readable without text.
- Fits the existing Tidegate level and the TydeWhatMay name, and stands apart from the war games in this genre and from the reference game's look.
- Rule ideas in this setting: rivers or channels with one crossing, currents that speed movement, lighthouses that charge and fire, harbour gates that add to what passes through.
- Name to follow from the theme ("Bridgeheads" stays the working title). The shortlist is to be checked against the App Store, Steam and trademarks before choosing. The bundle ID eu.tydewhatmay.bridgeheads can stay whatever the name.

2026-12-13: Name: Saltways (chosen, pending a trademark check).
- Web search 2026-12-13 found no game, app or mark called Saltways. Rejected: Tidewright (three tide games already use it, one on Google Play) and Causeway (a Steam game of that name, plus a studio and business apps).
- Still to do before committing: EUIPO eSearch / TMview, USPTO, and a search in the App Store app itself.

2026-12-13: Money: free first chapter, one-time unlock.
- Free download with the first chapter (about 10 to 12 levels) playable in full. One purchase (around EUR 3.99 to 4.99) unlocks every island. No ads, no tracking, no consumables, no coins or gems.
- Later, once the game has players: paid level packs, one per new rule (6 to 9 levels each). A Steam version is possible later as a paid game.
- Apple's cut is the same 15% on a paid download or an in-app purchase (Small Business Program), so the fee did not decide this. EU alternative payments were considered and not worth the extra fees and paperwork at this size.
- For the next PRD: the end of chapter 1 must feel like a natural stopping point, and the game needs in-app purchase support (a Godot plugin or a small native StoreKit bridge), restore purchases, and an App Store Connect product.

2026-12-13: Chapter size: about 20 levels per chapter.
- A chapter is a group of islands built around one or two rules. Per rule roughly: introduce 2, twist 3, combine 3, master 2, plus chapter openers and finales.
- Launch target: 5 chapters, about 100 levels. Chapter 1 (basics plus tides) is the free chapter, about a fifth of the game. Later level packs add a chapter each.
- Consequence for the next PRD: about 100 hand-made levels is the bulk of the work, so it needs level tooling: a simple level editor and a solver or checker that proves a level can be won and records the winning line for the tests.
