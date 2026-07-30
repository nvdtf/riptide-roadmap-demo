# Workstream spec — Players and scores

## Roadmap item covered

> 1. **Players and scores** — add named players, increment and decrement each
>    player's score with big tap targets, and show the current leader. Scores
>    live in a small importable module so tests can exercise the logic
>    directly.

This is the foundation slice: nothing exists in the app yet, so this
workstream turns `index.html` from a placeholder into a working scoreboard.

## What will be built

Three files, keeping the project dependency-free (plain ES modules, no build
step):

1. **`game.js`** — a pure, importable game-logic module with no DOM access:
   - `createGame()` → a fresh game state (`{ players: [] }`).
   - `addPlayer(game, name)` → returns a new game with a player appended
     (`{ id, name, score: 0 }`). Names are trimmed; empty names are
     rejected (throws). Duplicate names are allowed (two "Sam"s at game
     night is normal) but each player gets a unique `id`.
   - `adjustScore(game, playerId, delta)` → returns a new game with the
     player's score changed by `delta` (used with +1 / −1). Unknown ids
     throw.
   - `removePlayer(game, playerId)` → returns a new game without the player.
   - `leaders(game)` → array of the player(s) with the highest score;
     empty when there are no players. Returns *all* tied leaders so the UI
     can show a tie honestly.
   - All functions are pure (return new state, never mutate the input), so
     the persistence and URL-sharing slices can later serialize state
     without surprises.

2. **`index.html`** — replaced with the actual app:
   - An "add player" form (text input + Add button) at the top.
   - One row per player: name, big **−** and **+** buttons (minimum
     ~56×56 px tap targets), the current score, and a small remove (✕)
     control.
   - A leader banner above the list: "Maya leads with 7" / "Maya & Sam
     tied at 7" / hidden when no players or all scores are 0-0 with one
     player (shown as soon as there is at least one player).
   - Inline `<style>` and a small inline `<script type="module">` that
     imports `game.js` and re-renders the list on every change. Mobile-first
     layout — this is used on a phone in the middle of a table.
   - State is held in memory only for this slice (a reload resets the game —
     that is roadmap item 2's job).

3. **`game.test.js`** — `node --test` coverage of the logic module:
   adding players (including trim/empty-name rejection and unique ids),
   score up/down (including going negative), removing players, single
   leader, tied leaders, empty game, and purity (inputs not mutated).

## User-visible behavior / acceptance criteria

- Opening `index.html` shows the Tally title, an add-player form, and an
  empty-state hint ("Add players to start scoring").
- Typing a name and pressing Add (or Enter) appends a player row with
  score 0; the input clears and refocuses for fast entry.
- Tapping **+** / **−** changes that player's score by 1 immediately;
  scores may go negative.
- The leader banner always names the current highest scorer(s), updating
  on every tap; ties list all tied players.
- ✕ removes a player after which the leader banner recomputes.
- Buttons are comfortably tappable on a phone (≥ 56 px targets for +/−).
- `node --test` passes with the new `game.test.js`; the logic is fully
  exercised without a browser.

## Non-goals (explicitly out of scope)

- **No persistence** — reload clears the game (roadmap item 2).
- **No round history / undo** (item 3).
- **No URL sharing / copy link** (item 4).
- **No dedicated accessibility pass** (item 5) — the markup will use
  sensible semantic elements and labeled buttons, but focus styling, ARIA
  audit, and contrast checks stay in that slice.
- No renaming players, no custom point increments, no sorting options.
