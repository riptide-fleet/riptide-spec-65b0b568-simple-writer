# Spec: Solaris — Single-Player Card Game

## 1. Overview

**Solaris** is a browser-based single-player card game with a generative-art visual theme. The player builds a hand from a shuffled deck and races to reach a target score before running out of cards. Every card is rendered procedurally — no image assets are required. The game runs entirely in a single HTML file with no build step, no server, and no external dependencies.

---

## 2. Target User

| Attribute | Detail |
|---|---|
| **Who** | Casual browser gamers aged 13 +; also developers/designers looking at generative-art card techniques |
| **Environment** | Modern desktop or mobile browser (Chrome 110+, Firefox 110+, Safari 16+) |
| **Session length** | 3 – 8 minutes per game |
| **Skill level** | No prior card-game knowledge required; rules explained in-game |

---

## 3. The Game — Solaris Rules

### 3.1 Deck

* Standard 52-card deck: four suits (♠ Spades, ♥ Hearts, ♦ Diamonds, ♣ Clubs), ranks Ace through King.
* Suits are colour-coded: Hearts and Diamonds are **red**; Spades and Clubs are **black**.
* The deck is shuffled (Fisher-Yates) at the start of every game.

### 3.2 Card Values

| Rank | Point value |
|---|---|
| 2 – 10 | Face value (2 – 10) |
| Jack | 11 |
| Queen | 12 |
| King | 13 |
| Ace | 1 or 11 (player chooses, see §3.5) |

### 3.3 Win Condition

Reach **exactly 100 points** or accumulate the **highest score ≤ 100** after the deck is exhausted.  
The player **busts** if their held score exceeds 100.

### 3.4 Turn Structure

1. The player is dealt **5 cards** face-up into their **hand** at game start.
2. On each turn the player must do one of:
   - **Play a card** — select one card from their hand, add its value to the running score, and draw a replacement card from the deck (if cards remain). Played cards go to a visible discard pile.
   - **Hold** — end the game voluntarily and lock in the current score.
3. After playing a card:
   - If score **= 100**: instant win.
   - If score **> 100**: bust — game over (lose).
   - If score **< 100** and deck is empty and hand is empty: game ends, score is locked.

### 3.5 Ace Rule

When an Ace is played the game immediately presents a modal asking the player to choose **1** or **11**. The choice is applied before bust/win detection.

### 3.6 Scoring & Result

| Outcome | Label |
|---|---|
| Score = 100 | **SOLARIS** (perfect win) |
| Score 80 – 99 | **WIN** |
| Score 50 – 79 | **DRAW** |
| Score < 50 or bust | **LOSS** |

A **high-score** (best result this browser session) is stored in `localStorage`.

---

## 4. Generative Art — Card Rendering

Each card face is drawn on an HTML `<canvas>` element (200 × 280 px logical, scaled via CSS). The art is deterministic per rank + suit combination.

### 4.1 Background

A radial gradient whose inner colour is derived from the suit hue and whose outer colour is a complementary darker tone. Exact HSL values:

| Suit | Inner HSL | Outer HSL |
|---|---|---|
| ♥ Hearts | hsl(350, 80%, 60%) | hsl(330, 60%, 25%) |
| ♦ Diamonds | hsl(25, 85%, 60%) | hsl(15, 65%, 25%) |
| ♠ Spades | hsl(210, 50%, 55%) | hsl(220, 60%, 18%) |
| ♣ Clubs | hsl(145, 55%, 45%) | hsl(150, 60%, 18%) |

### 4.2 Geometric Pattern

`(rank_value × 7 + suit_index × 13)` seeds a deterministic pattern of **N shapes** (N = rank value, clamped 2 – 13):

* Shape type cycles through: circle, triangle, diamond, star (4-pointed), star (6-pointed).
* Each shape is placed at position `(sin(i × φ) × rx + cx, cos(i × φ) × ry + cy)` where φ = golden-angle (137.508°), rx = card_width × 0.30, ry = card_height × 0.30, cx/cy = card centre.
* Shape size = `8 + (rank_value % 5) × 4` px.
* Fill colour = `hsl((seed + i × 37) % 360, 70%, 75%)` with 0.7 opacity.
* Shapes are stroked with white at 0.4 opacity, lineWidth 1.

### 4.3 Rank & Suit Labels

* Top-left and bottom-right corners show rank character + suit symbol in white, font `bold 18px sans-serif`, with a subtle text-shadow.
* Bottom-right label is rotated 180°.

### 4.4 Card Back

A canvas with a dark navy radial gradient and a repeating diagonal line pattern in the suit accent colour, plus a centered sun/starburst made of 12 radiating lines — the Solaris logo.

### 4.5 Card State — Visual Feedback

| State | Visual |
|---|---|
| Default | Drop-shadow, slight rounded corners (8 px) |
| Hover | Scale 1.08, elevated shadow, cursor pointer |
| Selected | Gold border (3 px, `#FFD700`), scale 1.05 |
| Disabled | 40% opacity, no hover effect |

---

## 5. User Interface Layout

```
┌─────────────────────────────────────────────────────┐
│  SOLARIS               Score: 0   High: 85    [?]   │  ← Header bar
├─────────────────────────────────────────────────────┤
│                                                     │
│   [ Deck: 47 ]    Discard pile (face-up top card)   │  ← Game area top
│                                                     │
│         ┌────┐ ┌────┐ ┌────┐ ┌────┐ ┌────┐         │  ← Player hand
│         │card│ │card│ │card│ │card│ │card│         │
│         └────┘ └────┘ └────┘ └────┘ └────┘         │
│                                                     │
│         [  PLAY SELECTED CARD  ]  [  HOLD  ]        │  ← Action buttons
│                                                     │
│  Target: 100 pts · Bust if > 100                    │  ← Status line
└─────────────────────────────────────────────────────┘
```

Full wireframe is in `wireframe.html`.

---

## 6. Screens & States

### 6.1 Welcome Screen
* Game title **SOLARIS** with animated starburst (CSS).
* One-paragraph rules summary.
* **[New Game]** button → shuffles deck, deals hand, transitions to Play Screen.

### 6.2 Play Screen
* Header: title, live score counter, session high score, help icon.
* Deck counter (shows remaining cards).
* Discard pile showing top card (face-up).
* Player hand: up to 5 cards.
* **Play Selected Card** button (disabled until a card is selected).
* **Hold** button (always enabled).
* Clicking a card toggles its selected state (only one card selected at a time).

### 6.3 Ace Choice Modal
* Appears over the play screen (semi-transparent overlay).
* Text: "You played an Ace — choose its value:"
* Two buttons: **[1]** and **[11]**.
* No dismiss without choosing; keyboard shortcuts: `1` = value 1, `2` or `0` = value 11.

### 6.4 Result Screen
* Full-screen overlay showing result label (SOLARIS / WIN / DRAW / LOSS) in large styled text.
* Shows final score and high score.
* If a new high score was achieved: "🎉 New High Score!" message.
* **[Play Again]** → returns to Welcome Screen (or deals new hand immediately).
* **[View Hand]** → briefly shows the final hand before result screen re-appears (3-second auto-dismiss).

### 6.5 Help Modal
* Triggered by `[?]` icon.
* Displays full rules summary, ace rule explanation, and scoring thresholds table.
* Dismissed by **[Close]** or pressing `Escape`.

---

## 7. Functional Requirements

| ID | Requirement |
|---|---|
| FR-01 | The game runs in a single `index.html` file; no external network calls. |
| FR-02 | Deck is 52 unique cards; no duplicates. |
| FR-03 | Fisher-Yates shuffle applied at game start. |
| FR-04 | Hand always has up to 5 cards; replacement drawn immediately after playing. |
| FR-05 | Score updates immediately when a card is played. |
| FR-06 | Bust (score > 100) immediately ends the game with LOSS. |
| FR-07 | Score = 100 immediately ends the game with SOLARIS win. |
| FR-08 | Ace modal must be resolved before score is updated. |
| FR-09 | Each card face is rendered on a `<canvas>` using only the Canvas 2D API. |
| FR-10 | No card image files; all visuals are code-generated. |
| FR-11 | Session high score persisted in `localStorage` key `solaris_high`. |
| FR-12 | The UI is responsive: playable on viewport widths 360 px – 1440 px. |
| FR-13 | All interactive elements are keyboard-accessible (tab + enter/space). |
| FR-14 | Animations (card deal, card play) use CSS transitions ≤ 300 ms. |
| FR-15 | Deck counter and score display update synchronously with game state. |
| FR-16 | Hold button is available at any time during a turn. |
| FR-17 | Play button is disabled when no card is selected. |
| FR-18 | When deck is empty and hand is empty, game ends automatically. |

---

## 8. Non-Goals

* **No multiplayer** — single-player only; no networking code.
* **No server or backend** — pure client-side HTML/CSS/JS.
* **No card images or external fonts** — fully self-contained.
* **No mobile-native app** — web browser only.
* **No persistent accounts or leaderboards** — only in-session `localStorage` high score.
* **No sound effects or music** — visual feedback only.
* **No undo/redo** — played cards are final.
* **No difficulty levels** — one rule set only.
* **No animation library** — CSS transitions and `requestAnimationFrame` only.
* **No drag-and-drop** — click/tap to select, button to play.

---

## 9. Acceptance Criteria (User Stories)

### US-01 — New Game
> As a player, I want to start a new game so that I can play Solaris.

**AC:**
- Clicking **New Game** shuffles a 52-card deck and deals 5 face-up cards.
- Score resets to 0.
- Deck counter shows 47 (52 − 5 dealt).
- Play screen is visible.

### US-02 — Play a Card
> As a player, I want to select and play a card to increase my score.

**AC:**
- Clicking a card highlights it with a gold border.
- Clicking the same card again de-selects it.
- Clicking a different card moves the highlight.
- Clicking **Play Selected Card** adds the card's value to the score.
- The played card moves to the discard pile.
- A replacement card is drawn (if available) into the hand.
- Score display updates immediately.

### US-03 — Ace Choice
> As a player, I want to choose whether my Ace is worth 1 or 11.

**AC:**
- Playing an Ace shows the Ace Choice modal before score updates.
- Choosing 1 or 11 adds that value to the score.
- Pressing keyboard key `1` selects value 1; pressing `0` or `2` selects value 11.
- Modal disappears after choice; bust/win check then runs.

### US-04 — Win (SOLARIS)
> As a player, I want to know when I reach exactly 100 points.

**AC:**
- When score reaches exactly 100 the Result Screen appears immediately.
- Result label is "SOLARIS".
- High score updates if 100 > previous high.

### US-05 — Bust
> As a player, I want to know when I go over 100 points.

**AC:**
- When score exceeds 100, Result Screen appears with label "LOSS".
- Score shown is the busted value.

### US-06 — Hold
> As a player, I want to lock in my score early before I bust.

**AC:**
- Clicking **Hold** at any point shows the Result Screen with the current score.
- Correct label shown per §3.6 thresholds.

### US-07 — High Score
> As a player, I want my best score saved across page refreshes.

**AC:**
- After each game, if final score > stored high score, it is saved to `localStorage`.
- Header shows the loaded high score on next page load.

### US-08 — Help
> As a player, I want to read the rules at any time.

**AC:**
- Clicking `[?]` opens the Help modal.
- Pressing `Escape` or clicking Close dismisses it.
- Help modal does not affect game state.

### US-09 — Responsive Layout
> As a mobile user, I want the game to be playable on my phone.

**AC:**
- At 360 px viewport width all cards and buttons are visible without horizontal scroll.
- Cards scale down proportionally below 600 px viewport width.
- Touch events trigger the same actions as mouse clicks.

### US-10 — Deck Exhaustion
> As a player, I want the game to end naturally if the deck runs out.

**AC:**
- When deck is empty and hand becomes empty, Result Screen appears automatically.
- No error or broken state occurs.

---

## 10. Technical Constraints

| Constraint | Detail |
|---|---|
| Language | Vanilla JavaScript (ES2020+), no frameworks |
| Styling | Inline `<style>` block, CSS custom properties for theming |
| Canvas API | 2D context only, no WebGL |
| Storage | `localStorage` for high score only |
| File delivery | Single `index.html`; spec also ships a separate `wireframe.html` |
| Browser support | Chrome 110+, Firefox 110+, Safari 16+ |
| Performance | 60 fps idle; no layout jank during card animations |

---

## 11. Success Criteria

A delivered build is considered successful when:

1. A complete game of Solaris can be played from start to result with no errors in the browser console.
2. All 17 functional requirements (FR-01 – FR-18) are satisfied.
3. All 10 acceptance criteria (US-01 – US-10) pass manual verification.
4. Card visuals are visually distinct for every rank × suit combination (verified by inspecting all 52 rendered cards).
5. High score persists across two page reloads (verified manually).
6. The game is playable at 360 px and 1440 px viewport widths without layout breakage.
