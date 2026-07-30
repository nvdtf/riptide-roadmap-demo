# Spec — Players and scores

## Roadmap item covered

> 1. **Players and scores** — add named players, increment and decrement each
>    player's score with big tap targets, and show the current leader. Scores
>    live in a small importable module so tests can exercise the logic
>    directly.

This is the foundational slice: the app currently has no scoreboard at all,
just a placeholder `index.html`. This slice makes Tally actually usable for a
single game night on one device.

## What I will build

Keeping the project dependency-free (plain ES modules, `node --test`,
`index.html` as entry point):

- **`scoreboard.js`** — a pure, importable ES module holding the game logic,
  with no DOM references so `node --test` can exercise it directly. It exposes
  a small API operating on a plain game state object:
  - `createGame()` → returns a fresh empty game state (`{ players: [] }`).
  - `addPlayer(game, name)` → returns a new game state with a player appended
    (`{ id, name, score: 0 }`); trims the name and rejects empty/whitespace
    names by throwing.
  - `changeScore(game, id, delta)` → returns a new game state with that
    player's score adjusted by `delta` (typically `+1` / `-1`).
  - `removePlayer(game, id)` → returns a new game state without that player.
  - `leaders(game)` → returns the array of players tied for the highest score
    (empty when there are no players or every score is 0-and-tied per the
    rules below).
  - The module treats state as immutable (returns new objects) so it is easy
    to reason about and test.

- **`app.js`** — a browser-only ES module that wires `scoreboard.js` to the
  DOM: renders the player list, handles the add-player form, and handles the
  +/- tap buttons. Not covered by `node --test` (DOM-dependent); the logic it
  calls is what the tests cover.

- **`index.html`** — replaces the placeholder with the real single-page UI:
  an "add player" form, a list of player rows each with a large `−` button,
  the name, the score, and a large `+` button, plus a leader banner. Styling
  is inline/`<style>` in the page (no external assets, no build step).

- **`scoreboard.test.js`** — `node --test` coverage for every `scoreboard.js`
  function, including edge cases (empty name rejected, decrement below zero
  allowed to go negative *or* clamped — see acceptance criteria, single leader,
  tie, no players).

## User-visible behavior & acceptance criteria

1. On load, the page shows a heading, an "Add player" input with an **Add**
   button, and an empty area with a hint when there are no players.
2. Typing a name and pressing Add (or Enter) adds a player row with score `0`;
   the input clears and refocuses. Empty/whitespace-only names are ignored (no
   row added).
3. Each player row has a large `+` button and a large `−` button (comfortable
   tap targets, min ~44px) that raise/lower that player's score by 1. Scores
   may go negative (a legitimate scoring situation in many games).
4. A **leader banner** shows the current leader's name and score. With a tie it
   names all tied leaders (e.g. "Leaders: Ann, Bo — 5"). With no players it
   shows a neutral prompt to add players. When all players are at 0 it still
   reports them as tied leaders at 0.
5. Each row has a small **remove** control to drop a player from the game.
6. `scoreboard.js` can be imported in Node and all its functions behave per the
   tests; `node --test` passes green.

## Non-goals (explicitly out of scope for this slice)

- **Persistence** — nothing is saved to `localStorage`; a reload starts fresh.
  That is roadmap item 2.
- **Round history / timestamps** — item 3.
- **Shareable URL state** — item 4.
- **Full keyboard/accessibility/contrast pass** — item 5. This slice will use
  sensible semantic HTML and button labels, but the dedicated a11y audit is a
  separate slice.
- No editing of a player's name after creation, no reordering, no undo.
- No backend, no networking, no multi-device sync.

## Files touched

- `index.html` (rewritten)
- `app.js` (new)
- `scoreboard.js` (new)
- `scoreboard.test.js` (new)
