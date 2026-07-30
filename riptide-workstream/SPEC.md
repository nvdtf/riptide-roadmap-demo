# SPEC — Players and scores

## Roadmap item covered

> 1. **Players and scores** — add named players, increment and decrement each
>    player's score with big tap targets, and show the current leader. Scores
>    live in a small importable module so tests can exercise the logic
>    directly.

This is the first slice of Tally. Nothing is built yet (repo is a bare
`index.html` shell), so this workstream lays the foundation everything else
(persistence, history, sharing, a11y) will build on.

## What I will build

- `src/scoreboard.js` — a dependency-free ES module exporting a small,
  pure/testable API for managing game state in memory:
  - `createGame()` → `{ players: [] }`
  - `addPlayer(game, name)` → returns a new game state with a player added
    (`{ id, name, score: 0 }`); rejects empty/whitespace-only names.
  - `removePlayer(game, id)` → returns a new game state without that player.
  - `increment(game, id, amount = 1)` / `decrement(game, id, amount = 1)` →
    returns a new game state with that player's score adjusted. Score is
    never allowed to go below 0 unless negative scores are explicitly
    permitted by an `allowNegative` flag (default: floor at 0 for
    decrement, since most party-game scoreboards don't go negative — this
    will be documented and covered by a test either way).
  - `leader(game)` → returns the player object with the highest score, or
    `null` if there are no players or it's a tie (ties return `null` so the
    UI can show "tied" rather than picking one arbitrarily).
  - State is treated as immutable data (plain objects/arrays) so the module
    has no hidden mutation and is trivial to unit test.
- `index.html` — wires up a real UI on top of `scoreboard.js`:
  - A form to add a new player by name (Enter or a button submits).
  - Each player renders as a card/row with: name, current score (large
    text), a big "+1" button and a big "−1" button (large tap targets,
    per the roadmap wording — sized for touch, not just click).
  - A remove/"x" control per player to drop them from the game.
  - A leader indicator: the current leader's card is visually highlighted
    and/or a banner reads "Leading: <name>" — or "Tied" / "No players yet"
    as appropriate.
  - No persistence yet (that's item 2) — reloading the page resets state.
    This is called out in the UI copy so it's not mistaken for a bug.
- `scoreboard.test.js` — `node --test` coverage for the module: adding
  players, rejecting blank names, incrementing/decrementing, the score
  floor at 0, leader detection with a clear winner, leader detection when
  tied, leader detection with zero/one player, and removing a player.
- Update `README.md`'s "nothing built yet" framing isn't touched beyond
  what's naturally true after this slice (I will leave README top copy as
  is or make a minimal truthful tweak if the "nothing built yet" line in
  `index.html` becomes inaccurate — see below).

## User-visible behavior

1. Open `index.html`. See an empty scoreboard with a "add player" input.
2. Type a name, submit → a new score card appears with score 0 and +/−
   buttons.
3. Tap "+1" → score goes up by 1 immediately, no reload.
4. Tap "−1" → score goes down by 1, floored at 0.
5. Add a second player and give them more points → the leader banner/
   highlight updates live to show who's ahead.
6. Score two players equally → banner reads "Tied", no card is highlighted
   as leader.
7. Remove a player → their card disappears and the leader recalculates.

## Acceptance criteria

- `scoreboard.js` has no DOM dependency and can be imported and exercised
  directly from a test file with plain Node (`node --test`).
- All new logic in `scoreboard.js` is covered by tests in
  `scoreboard.test.js`, and `run_tests` / `node --test` passes.
- `index.html` needs no build step or external assets: it loads
  `scoreboard.js` as an ES module via `<script type="module">` and inline
  or a small linked stylesheet.
- Tap targets for +/− controls are large enough to be usable on a phone
  (documented target: at least 44×44 CSS px, per common touch-accessibility
  guidance) — this slice does not do a full a11y pass (that's item 5) but
  won't regress obviously on tap-target size.
- Adding a player with an empty/whitespace name is a no-op (no crash, no
  blank card).
- The leader is recalculated and displayed correctly after every
  add/remove/increment/decrement action.

## Non-goals (explicitly out of scope for this slice)

- **Persistence** (roadmap item 2): no `localStorage`, no restore-on-load.
  Refreshing the page clears the game; the UI will say so.
- **Round history** (roadmap item 3): no timestamped log, no collapsible
  history panel, no way to trace a disputed point yet.
- **Shareable state / URL hash** (roadmap item 4): no encoding of game
  state into a URL, no "copy link" button.
- **Full accessibility/keyboard pass** (roadmap item 5): I will use
  semantic elements (`<button>`, `<form>`, `<label>`) and won't create
  obvious keyboard traps, but I will not do a dedicated ARIA/contrast audit
  or full keyboard-only walkthrough — that is its own roadmap slice.
- No visual design system, theming, or animation beyond what's needed to
  make the leader/scores legible.
- No multi-game / multi-tab / multiplayer sync of any kind — single browser
  tab, single in-memory game.
