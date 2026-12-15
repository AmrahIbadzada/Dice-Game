# 🎲 Dice Game

A simple and fun two-player dice game ("Pig") built with vanilla HTML, CSS and JavaScript. Roll the dice, build up your score, and be the first to reach **100 points**.

---

## Screenshots

| Start | Gameplay | Winner |
| :---: | :------: | :----: |
| ![Start screen](screenshots/01-start.png) | ![Gameplay](screenshots/02-gameplay.png) | ![Winner screen](screenshots/03-winner.png) |

---

## How to Play

1. Two players take turns on the same device. Player 1 starts.
2. Click **Roll** to roll the dice.
   - If you roll **2–6**, the number is added to your **current score** (the "Dice" box) and you may roll again.
   - If you roll **1**, you lose your current score and the turn passes to the other player.
3. Click **Hold** to add your current score to your **total score** and pass the turn.
4. The first player to reach **100 points** wins.
5. Click **New Game** at any time to start over.

---

## Features

- Two-player local game with an active-player highlight
- Random dice roll (1–6) with dice face images
- Current score and total score tracking for each player
- Winner screen with a highlighted panel
- One-click game reset

---

## 📁 Project Structure

```
Dice-Game/
├── index.html      # Game layout (players, dice, buttons)
├── script.js       # Game logic (roll, hold, switch player, reset)
├── style.css       # Styling
├── dice-0.png      # Initial dice image
└── dice-1.png … dice-6.png   # Dice faces
```

---

## Getting Started

1. Clone the repository:
   ```bash
   git clone https://github.com/AmrahIbadzada/Dice-Game.git
   ```
2. Go to the project folder:
   ```bash
   cd Dice-Game
   ```
3. Open `index.html` in your browser.

No installation, build step or server is required.

---

## Customization

The winning score is set in `script.js` (inside the **Hold** button handler):

```js
if (scores[activePlayer] >= 100) {
```

Change `100` to make the game shorter or longer.

---

## Live Demo

---

## Built With

- HTML5
- CSS3 (Flexbox, `backdrop-filter`)
- JavaScript (Vanilla, DOM manipulation)

---

## 📝 Notes and Plans

---

## Author

**Amrah Ibadzada**
GitHub: [@AmrahIbadzada](https://github.com/AmrahIbadzada)
