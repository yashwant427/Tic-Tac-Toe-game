# 🎮 Tic Tac Toe Game

A simple and interactive **Tic Tac Toe Game** built using HTML, CSS, and JavaScript.

This is a two-player game where players take turns placing **O** and **X** on a 3×3 grid. The game automatically checks the winning combinations and displays the winner.

## 🚀 Features

* 🎮 Two-player gameplay
* ❌ Player X
* ⭕ Player O
* 🏆 Automatic winner detection
* 🔄 Reset Game functionality
* 🆕 New Game functionality
* ⚡ Interactive buttons
* 📱 Simple and responsive UI
* 🧠 Win-pattern based game logic

## 🛠️ Technologies Used

* HTML5
* CSS3
* JavaScript
* DOM Manipulation
* Event Listeners

## 📂 Project Structure

```text
Tic-Tac-Toe-game/
│
├── index.html
├── style.css
├── Script.js
└── README.md
```

## 💻 How to Run

1. Clone the repository:

```bash
git clone https://github.com/yashwant427/Tic-Tac-Toe-game.git
```

2. Open the project folder.

3. Open `index.html` in your browser.

4. Start playing Tic Tac Toe.

5. Use **Reset Game** or **New Game** to start another round.

## 🧠 How It Works

The game uses JavaScript to control the gameplay.

### 1. Player Turns

The game starts with player **O**. After every move, the turn changes between O and X.

### 2. Win Patterns

The game stores all possible winning combinations:

```javascript
const winPatterns = [
  [0,1,2],
  [0,3,6],
  [0,4,8],
  [1,4,7],
  [2,5,8],
  [2,4,6],
  [3,4,5],
  [6,7,8]
];
```

### 3. Winner Detection

After every move, the `checkWinner()` function checks whether any of the winning patterns contains the same symbol.

### 4. Ending the Game

When a winner is found:

* The winner message is displayed.
* All boxes are disabled.
* The current game stops.

### 5. Reset / New Game

The `resetGame()` function clears the board, enables all boxes and starts the game again.

## 📚 What I Learned

While building this project, I practiced:

* DOM selection
* `querySelector()` and `querySelectorAll()`
* Event listeners
* JavaScript functions
* Arrow functions
* Arrays
* Loops
* Conditional statements
* Game logic
* DOM manipulation
* Button states
* Dynamic messages
* Working with multiple elements
* Basic problem-solving

## 🔮 Future Improvements

* Add draw/tie detection
* Add score tracking
* Add player name input
* Add single-player mode
* Add computer/AI opponent
* Add difficulty levels
* Add sound effects
* Improve animations
* Add dark/light mode
* Improve mobile responsiveness

## 👨‍💻 Author

**Yashwant Chauhan**

* GitHub: https://github.com/yashwant427
* LinkedIn: https://www.linkedin.com/in/yashwant-chauhan-8b41a8359/

---

⭐ If you like this project, consider giving the repository a star!
