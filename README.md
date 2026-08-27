🎲 A fast, lightweight 2-player dice game for instant head-to-head showdowns right in your browser.

⚙️ How It Works

🎯 The Trigger: The round begins as soon as the user triggers the roll by refreshing the page or clicking the play action.

🔢 RNG Generation: JavaScript executes Math.random() to generate two separate random integers strictly between 1 and 6.

🖼️ DOM Manipulation: The script dynamically selects both dice image elements and swaps their src attributes to match the rolled values (e.g., dice1.png through dice6.png).

⚖️ Conditional Comparison: An if-else control flow compares both values to determine which player has the higher score or if both numbers match.

🏆 Dynamic Outcome: The main header text updates in real time to display "🚩 Player 1 Wins!", "Player 2 Wins! 🚩", or "🤝 Draw!".

✨ Key Features

⚡ Pure Vanilla Stack: Built entirely with clean HTML5, CSS3, and Vanilla JavaScript—zero external frameworks or heavy dependencies.

📱 Fluid & Responsive: Centered, distraction-free interface optimized for seamless play on both mobile devices and desktop screens.

🚀 Instant Execution: Lightweight visual assets ensure lightning-fast load times and immediate feedback on every roll.

🏁 Ready to play? Launch the demo, roll the dice, and let luck decide the winner!
