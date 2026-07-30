# Workstream Specification: Players and Scores

## Roadmap Coverage

This workstream implements the first item from ROADMAP.md:

> **Players and scores** — add named players, increment and decrement each player's score with big tap targets, and show the current leader. Scores live in a small importable module so tests can exercise the logic directly.

## What We Will Build

A core game module (`scores.js`) that manages player state and score operations, plus a UI layer in `index.html` that:

1. **Player Management**
   - UI to add a new player with a text input and "Add Player" button
   - Display all players in a list with their current scores
   - Clean, clear name display for each player

2. **Score Controls**
   - Large tap-friendly buttons (+) and (-) next to each player's score
   - Each tap increments or decrements that player's score by 1
   - Visual feedback on button presses (active state)

3. **Leader Display**
   - Prominent display of the current leader (player with highest score)
   - Show the leader's name and score clearly
   - Update in real-time as scores change

4. **Scores Module** (`scores.js`)
   - Export an object with methods: `addPlayer(name)`, `incrementScore(playerId)`, `decrementScore(playerId)`, `getPlayers()`, `getLeader()`
   - Store an internal players array with unique IDs, names, and scores (all starting at 0)
   - Pure logic with no DOM dependencies — fully testable via `node --test`

## User-Visible Behavior & Acceptance Criteria

- A fresh load shows no players; user can input a player name and press "Add Player" to create one
- Each player appears as a row with: [Player Name] [- button] [Score] [+ button]
- Clicking +/- buttons immediately updates that player's score
- At the top or prominent location, the current highest scorer is shown as "Leader: [Name] ([Score])"
- If multiple players tie for the lead, the first one in player order is shown
- If there are no players, leader display shows "No players yet"
- Scores are fully functional with multiple players
- The `scores.js` module can be imported in tests and exercised without a browser

## Non-Goals

This slice does NOT include:
- Persistence (localStorage) — that is item #2 in the roadmap
- Round history or timestamps — that is item #3
- URL encoding or sharing — that is item #4
- Keyboard navigation or accessibility beyond basic HTML defaults — that is item #5
- Styling beyond basic readability (final polish comes later)
- Player removal or editing
- Score resetting for individual players (only new games later)
- Mobile-specific optimizations beyond reasonable defaults
