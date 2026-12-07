# Maze-goal-game
🎯 Maze Game

A simple, lightweight maze game built with plain HTML, CSS, and JavaScript, with no external libraries. Move the player (the white circle) through the walls until you reach the green goal 🎯.

✨ Features
Clean, soft pink interface 🌸
Keyboard arrow-key controls
Wall collision detection (the player can't pass through walls)
Congratulations message when the goal is reached
Arabic-language UI (lang="ar")
Single file, with no installation or setup needed
🎮 How to Play
Key	Movement
⬆️	Up
⬇️	Down
⬅️	Left
➡️	Right
The player starts in the top-left corner.
Navigate around the walls and find the right path.
Reach the green square 🎯 to see the win message.
🚀 Getting Started
Download the file or clone the repository:
bash
git clone <repository-url>
Open the .html file in any browser (Chrome, Firefox, Safari, Edge).
Start playing right away!
🛠️ Built With
HTML5: page structure
CSS3: styling for the walls, player, and goal
Vanilla JavaScript: player movement, collision detection, and win check
⚙️ How It Works
Movement: Each arrow key press moves the player by 20px (the step variable), while keeping it inside the game area.
Collision: isCollidingWithWall() compares the player's bounding rectangle with each wall's using getBoundingClientRect(). If they overlap, the player is moved back to the previous position.
Winning: checkWin() checks whether the player overlaps the goal and shows the congratulations message.
🧩 Customizing the Maze

Add or edit wall elements inside game-area:

html
<div class="wall" style="top:100px; left:0; width:400px; height:20px;"></div>
top and left: wall position
width and height: wall size

You can also change the player's speed via the step value in the script, and the colors in the CSS section.

💡 Future Ideas
[ ] Add a timer or move counter
[ ] Add multiple levels with increasing difficulty
[ ] Touch controls for mobile
[ ] Restart button
[ ] Randomly generated mazes
👩‍💻 Author

Dhay Bandar Alharthi ✉️ 444927708@student.ksu.edu.sa

Made with 💖 using HTML, CSS, and JavaScript
