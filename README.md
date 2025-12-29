🎰 JavaScript Slot Machine (CLI)

A simple command-line slot machine game built with JavaScript and Node.js.
Players can deposit money, place bets on multiple lines, spin the reels, and win payouts based on matching symbols.

This project was built to practice:

JavaScript fundamentals

Functions, loops, and objects

Arrays and randomization

User input handling in Node.js

📌 Features

Deposit money to start playing

Choose number of lines to bet on (1–3)

Set a bet amount per line

Randomly generated slot reels

Symbol-based payout system

Balance tracking

Option to play again until balance runs out

🛠️ Technologies Used

JavaScript (ES6)

Node.js

prompt-sync for synchronous user input

📦 Installation & Setup
1️⃣ Clone the repository
git clone <your-repo-url>
cd JS-slot-machine-project

2️⃣ Install dependencies
npm install prompt-sync

3️⃣ Run the game
node project.js

🎮 How to Play

Enter a deposit amount.

Choose how many lines you want to bet on (1–3).

Enter your bet amount per line.

The slot machine spins automatically.

If all symbols in a line match, you win.

Your balance updates.

Choose whether to play again.

🧮 Game Rules & Payouts
Symbols & Frequencies
Symbol	Count	Payout Multiplier
A	2	×5
B	4	×4
C	6	×3
D	8	×2

Rarer symbols have higher payouts.

A winning line requires all symbols in that row to match.

Only the number of lines you bet on are checked.

🧠 How the Game Works (High Level)

deposit() – Gets and validates the player’s starting balance

getNumberOfLines() – Ensures betting lines are between 1–3

getBet() – Prevents betting more than available balance

spin() – Randomly generates slot reels based on symbol frequency

transpose() – Converts reels into rows

getWinnings() – Calculates winnings for matching rows

game() – Main game loop

📂 Project Structure
JS-slot-machine-project/
│
├── project.js
├── package.json
└── README.md
