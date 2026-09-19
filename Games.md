# 🎮 Games in PhiliGo

PhiliGo has **4 fully playable games**. Each one earns coins, builds streaks, and unlocks achievements.

---

## 🏃 Pill Runner

**Type:** Endless runner  
**How to play:** Tap left or right on the screen (or use ← → arrow keys) to move your character between 3 lanes. Collect pills 💊 to earn coins. Dodge obstacles ⚡.  
**Scoring:** Each pill = 2 coins. Speed increases over time.  
**Best for:** Reflexes and quick decision-making.

**How to add this game to your own project:**
1. Copy the `Runner` IIFE from `js/games.js`
2. Make sure you have a `<canvas>` element with id `runnerCanvas`
3. Call `Runner.enter()` when the screen loads
4. Call `Runner.start()` when the player taps Start

---

## 🧩 Pill Match (Match-3)

**Type:** Match-3 puzzle  
**How to play:** Tap two adjacent tiles to swap them. Match 3 or more identical icons to clear them. New tiles fall from above.  
**Scoring:** Each matched tile = 10 coins. Use Hint for 5 coins.  
**Best for:** Pattern recognition and planning.

**How to add:**
1. Copy the `Match3` IIFE from `js/games.js`
2. Add a `<div id="matchGrid">` in your HTML
3. Call `Match3.enter()` on screen load

---

## 🎴 Memory Cards

**Type:** Memory matching  
**How to play:** Tap cards to flip them. Find all 8 matching pairs.  
**Scoring:** Each pair = 10 coins. Bonus points for finishing fast.  
**Best for:** Memory and concentration.

**How to add:**
1. Copy the `Memory` IIFE from `js/games.js`
2. Add a `<div id="memoryGrid">` in your HTML
3. Call `Memory.enter()` on screen load

---

## ❓ TB Quiz

**Type:** Educational quiz  
**How to play:** Answer 10 questions about TB treatment. Each answer comes with an explanation.  
**Scoring:** Each correct answer = 3 coins.  
**Best for:** Learning about TB in a low-pressure way.

**How to add:**
1. Copy the `Quiz` IIFE from `js/games.js`
2. Edit the `QUESTIONS` array to add your own questions
3. Add `<div id="quizOptions">` and `<div id="quizQ">` in your HTML

---

## 🏅 How Games Connect to Treatment

Games are not just for fun. In PhiliGo:

- **Coins earned in games** = motivation to keep playing
- **Real-life doses taken** = +2 coins and +1 streak
- **Perfect days** (all 3 doses) = +10 bonus coins
- **Achievements** unlock when streaks, coins, or game scores hit targets

The message is simple: **taking medicine makes you stronger — in the game and in real life.**

---

## 🎨 Adding Your Own Game

Want to add a 5th game?

1. Create a new file `js/games/yourgame.js`
2. Wrap it in an IIFE: `(function() { ... })();`
3. Read shared state via `window.__philigo`
4. Add a screen in `index.html`: `<section class="screen" id="sc-game-yourgame">`
5. Add a game card in the home grid
6. Call `YourGame.enter()` in the `nav.go()` function inside `app.js`
7. Expose it globally: `window.YourGame = YourGame;`

**Rules to follow:**
- Never declare `state`, `save`, `ui`, `sound`, `haptic`, `app`, `nav`, or `$` at the top level — read them from `window.__philigo`
- Always use the shared `state` object so game scores save correctly
- Call `app.addCoins()` and `app.setHighscore()` so achievements trigger