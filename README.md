# ♟️ Vanilla JavaScript Chess Game

A fully playable chess game built using **HTML, CSS and Vanilla JavaScript**. It includes a custom chess rule engine that handles legal moves, special chess rules, check, checkmate and stalemate.

No frameworks, no complicated setup — just open the game and start playing!

## 🎯 About the Project

I wanted to build a chess game where I could understand how the actual rules of chess work behind the scenes, instead of simply creating a board with pieces that move around.

The main goal was to implement the chess logic myself using JavaScript and connect it with an interactive user interface.

It turned out to be more challenging than I expected. A piece moving to an empty square is easy, but making sure every move follows the actual chess rules? That's a different story. 😅

## ✨ Features

- **Complete Piece Movement:** Legal move generation for Pawns, Knights, Bishops, Rooks, Queens and Kings.
- **Check, Checkmate & Stalemate:** Detects the different game-ending situations.
- **Castling:** Supports both kingside and queenside castling with the required conditions.
- **En Passant:** Supports the special pawn capture rule.
- **Pawn Promotion:** Choose between Queen, Rook, Bishop or Knight when a pawn reaches the opposite end.
- **Move History:** Displays moves using algebraic chess notation.
- **Captured Pieces:** Tracks captured pieces for both players.
- **Undo Move:** Restores the previous game state using saved state snapshots.
- **Turn Indicator:** Shows whose turn it is.
- **Live Game Status:** Displays whether the game is in progress, check, checkmate or stalemate.
- **Custom UI:** Dark and gold themed chessboard with custom styling and animations.

## 🛠️ Tech Stack

| Technology | Purpose |
|---|---|
| HTML5 | Structure of the chess game |
| CSS3 | Styling, layout, board design and animations |
| JavaScript | Chess logic, game state and user interactions |

The project uses **Vanilla JavaScript**, so there is no need for React or any other JavaScript framework.

## 🧠 How the Chess Engine Works

One of the main parts of this project is the chess rule engine.

Instead of allowing every possible movement directly, the engine first generates possible moves and then checks whether those moves are actually legal.

Here's the basic flow:

1. **Pseudo-Legal Moves:** `getPseudoMoves()` generates possible moves based on each piece's movement rules.
2. **Attack Detection:** `isAttacked()` and `isInCheck()` check whether a square or king is under attack.
3. **Legal Move Filtering:** `getLegalMoves()` simulates each possible move on a copied board and removes moves that leave the player's own king in check.
4. **Checkmate & Stalemate:** `hasAnyLegalMoves()` checks whether the current player has any legal moves.
5. **Move Notation:** `buildMovesNotation()` converts moves into algebraic notation for the history panel.

This separation makes the chess logic easier to understand and maintain.

## 🏗️ Project Structure

```text
Chess Game/
│
├── index.html
├── style.css
├── pieces.js
├── moves.js
├── board.js
└── game.js
```

### File Responsibilities

- **pieces.js** – Contains piece definitions, the initial board setup and utility functions.
- **moves.js** – Handles pseudo-legal moves, legal moves, attack detection and chess rule validation.
- **board.js** – Handles board rendering, DOM updates, game panels and the pawn promotion modal.
- **game.js** – Manages the game state, user interactions, move execution and undo functionality.
- **index.html** – Main page structure.
- **style.css** – Handles the visual appearance of the game.

## ⚙️ Getting Started

You don't need to install any packages or configure a build tool to run this project.

### Prerequisites

- A modern web browser (Chrome, Firefox, Edge or Safari).
- Git (optional, if you want to clone the repository).
- Visual Studio Code (optional).

### Installation

**1. Clone the repository**

```bash
git clone YOUR_GITHUB_REPOSITORY_URL
```

**2. Open the project folder**

```bash
cd Chess-Game
```

**3. Run the game**

You can simply open `index.html` in your browser.

Alternatively, if you're using VS Code:

1. Open the project folder in VS Code.
2. Install the Live Server extension.
3. Right-click `index.html`.
4. Select **Open with Live Server**.

That's it! Your chess game should be ready to play. ♟️

## 🎮 How to Play

1. Click on a piece belonging to the player whose turn it is.
2. The available legal destination squares will be highlighted.
3. Click on a highlighted square to move the selected piece.
4. Click the selected piece again or click an invalid square to deselect it.
5. When a pawn reaches the opposite end of the board, select a promotion piece from the popup.
6. Use the **Undo** button to reverse the previous move.
7. Use **New Game** to start a fresh game.

### Controls

| Action | Control |
|---|---|
| Select a piece | Left mouse click |
| Move a piece | Click a highlighted square |
| Deselect a piece | Click it again or an invalid square |
| Undo | Click the Undo button |
| Restart | Click the New Game button |
| Promote a pawn | Select a piece from the promotion popup |

## 💡 Challenges & What I Learned

Building this project helped me understand that implementing chess is not just about moving pieces across a board.

Some of the challenging parts were:

- **Legal Move Validation:** Generating possible moves was only the first step. I also had to check whether a move would expose my own king to an attack.
- **Special Chess Rules:** Castling, en passant and pawn promotion required additional conditions and careful state handling.
- **Game State Management:** Keeping track of turns, captured pieces, castling rights and en passant eligibility was challenging.
- **Undo Functionality:** I used state snapshots to restore the board and other game information correctly after undoing a move.
- **Separating Logic and UI:** Keeping chess rules separate from DOM manipulation made the code easier to organise and maintain.

There were quite a few situations where one small condition could affect the entire game. Debugging those cases was probably one of the most interesting parts of this project.

## 📸 Screenshots
## 1. Full Chess Board
![Full Chess Board](assests/screenshots/full_screen.png)

## 2. Move History
![Move History](assests/screenshots/move_history.png)

## 3. Piece Promotion
![Pawn Promotion](assests/screenshots/piece_promotion.png)

## 4. Winning Screen
![Winning Screen](assests/screenshots/wins.png)



## ⚠️ Current Limitations

The following are limitations documented in the current project description:

- **Move Disambiguation:** The move notation does not yet handle every situation where two identical pieces can legally reach the same square.
- **Draw Detection:** Threefold repetition and the 50-move rule are not fully implemented.
- **Resignation and Draw Offers:** Options to resign or offer a draw are not currently included.
- **Sound Effects:** Move sounds and other audio feedback could improve the experience.
- **Piece Movement Animations:** More detailed movement animations could make the playing experience better.

## 🤖 AI Disclosure

Claude was used for debugging.

It was used for limited assistance during debugging, rather than being presented as the creator of the entire project.

## 👨‍💻 Developer

**SRISABARI S**

Built as a project to explore JavaScript, chess algorithms, game logic and interactive web development.

---

*Thanks for checking out my project! Hope you enjoy playing it. And remember, think twice before moving your queen... lol.* ♟️
