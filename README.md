# ♟️ Vanilla JavaScript Chess Game

This is a chess game where you can play using the normal chess rules. I built this project using HTML, CSS and Vanilla JavaScript. The main  idea was to create a playable chess game with a custome design and implement the actual chess rules using JavaScript.

Building this project was qUite challenging because chess has many rules and special moves.I wanted to understand how the game logic works behind the scenes instead of just creating a chessboard with movable piece.

## Features :
- Complete movement rules for all six chess pieces.
- Detects check, checkmate and stalemate.
- Supports both kingside and queenside castling.
- Supports en passant and pawn promotion.
- Move history with chess notation.
- Tracks captured pieces for both players.
- Undo option to revese the previous move.
- Turn indicator to show whose turn it is.
- Custom dark and gold themed chessboard.
- live game status updates.

## Tech Stack :
- HTML5 - Used for creating the basic structure of the game.
- CSS3 - Used for styling, layout and animations.
- Vanilla JavaScript - Used for chess logic, legal moves and updatng the game.

## How the Game Works :
- First, the player selects a chess piece.
- The available legal moves are highlighted on the board.
- The player selects a highlighted square to move the piece.
- The game checks whether the move follows the chess rules.
- The game automaticaly updates the board, turn and game status.
- You can use the Undo Button to reverse the previous move.

## Problems I Faced :
Before building this project, I was still learning how to handle complex JavaScript logic. Some parts were quite confusing, especially implementing chess rules and checking whether a move was legal.

- Handling the movement rules of all chess pieces.
- Checking whether the king is under attack.
- Implementing special Moves like castling and en passant.
- Managing pawn promotion and captured pieces.
- Implementing undo functionality without losing the previous game state.
- Detecting checkmate and stalemate correctly.

Working on these things Helped me understand JavaScript functions, conditions, arrays, objects, DOM manipulation and game state management better.

## How to Run :
You don't need to install any packages or dependencies to run this project.

1. Clone the repository:
   `git clone YOUR_GITHUB_REPOSITORY_URL`

2. Move into the project folder:
   `cd Chess-Game`

3. Open `index.html` in your Browser or use VS Code Live Server.




## Screenshots :

### Full Chess Board
![Full Chess Board](assests/screenshots/full_screen.png)

### Move History
![Move History](assests/screenshots/move_history.png)

### Piece Promotion
![Pawn Promotion](assests/screenshots/piece_promotion.png)

### Winning Screen
![Winning Screen](assests/screenshots/wins.png)

## Current Limitations :
- Advanced move disambiguation is not fully implemented.
- Threefold repetition and the 50-move draw rule are not fully supported.
- Resignation and draw offers are not available.
- Sound effects and more detailed piece movement animations could be added.

## AI Disclosure :
I used Claude for debugging some issues while working on this project.

## Developer :
**SRISABARI S**

GitHub: https://github.com/srisabari843-hub

---

Thanks for checking out my project! Hope you enjoy playing it. ♟️