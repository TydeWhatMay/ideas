# Game ideas

Ideas for mobile and family games, one markdown file per idea. Anyone can add one.

## Adding an idea

1. Copy `_template.md` to a new file named after the idea, in lowercase with hyphens, for example `paper-boat-racer.md`.
2. Fill in as much as you know. An idea with only a pitch is fine.
3. Commit it, or drop it in the folder and ask Claude to commit it.

## Status

Each idea has a status at the top of its file:

| Status | Meaning |
|---|---|
| `raw` | Just written down |
| `discussing` | Being talked through, on claude.ai or with the family |
| `prototype` | Has its own repo with a playable test |
| `building` | Being made properly, from a PRD |
| `parked` | Not now, maybe later |

## From idea to game

1. **Discuss it.** Use the claude.ai project, the family or both. Add what comes out of it to the idea's file.
2. **Prototype it.** When it is worth testing, create a repo for it in `../<game-name>/`. Set the idea's status to `prototype` and add the repo link.
3. **Build it.** Write a PRD in the game's repo under `prds/`. Then run `norman import` and `continue norman` in Claude Code.

## Ideas

| Idea | Status | Pitch |
|---|---|---|
| [Linen & Legends](linen-and-legends.md) | building | A mummy helps fairytale characters to win back their human body. Family project. |
| [Saltways](bridgeheads.md) | prototype | Island conquest puzzle where every level changes one rule. Lance's solo game, was Bridgeheads |