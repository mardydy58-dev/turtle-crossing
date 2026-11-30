Turtle Crossing

A simple arcade game built with Python's turtle module. Guide the turtle across a busy road without getting hit by a car. Every time you make it to the other side, the cars get faster.

<!-- Add a screenshot or GIF of the game here, e.g.: --> <!-- ![Gameplay](screenshot.png) -->
How to play
You control a green turtle at the bottom of the screen.
Press W to move the turtle up.
Cars spawn at random heights on the right side and drive to the left.
Reach the top of the screen to complete a level. The turtle returns to the start, the level goes up by one, and the cars speed up.
If a car hits the turtle, the game ends with GAME OVER. Click the window to close it.
Requirements
Python 3.6 or newer
turtle and tkinter (included with the standard Python installation on Windows and macOS)

On some Linux distributions, tkinter must be installed separately:

bash
sudo apt install python3-tk

No other packages are needed.

Run the game
Clone the repository:
bash
git clone https://github.com/mardydy58-dev/turtle-crossing.git
cd turtle-crossing
Start the game:
bash
python main.py
Project structure
turtle-crossing/
├── main.py           # Game loop, screen setup, keyboard binding and collision detection
├── player.py         # Player class: movement, start position and finish line check
├── car_manager.py    # CarManager class: creates, moves and speeds up the cars
└── scoreboard.py     # Scoreboard class: level display and game over message
How it works
File	What it does
main.py	Creates the 600x600 screen, runs the main loop (about 10 frames per second), checks for collisions (a car closer than 20 pixels to the player) and for the finish line.
player.py	Player extends Turtle. It starts at (0, -280), moves 10 pixels per key press and finishes when it passes y = 280.
car_manager.py	Each frame there is a 1 in 6 chance to create a new car with a random color and height. Cars start at x = 300 and move left. The speed starts at 5 and increases by 10 on every level.
scoreboard.py	Shows the current level in the top left corner and prints "GAME OVER" in the center when the game ends.
Settings you can change
Setting	File	Default
Starting car speed	car_manager.py (STARTING_MOVE_DISTANCE)	5
Speed increase per level	car_manager.py (MOVE_INCREMENT)	10
Car colors	car_manager.py (COLORS)	red, orange, yellow, pink, blue, purple
Player step size	player.py (MOVE_DISTANCE)	10
Finish line height	player.py (FINISH_LINE_Y)	280
Game speed	main.py (time.sleep(0.1))	0.1 seconds per frame
Ideas for improvement
Add arrow-key controls and a restart option after game over.
Save and show the high score.
Remove cars that have left the screen to keep the game fast at high levels.
License

This project is licensed under the MIT License. See the LICENSE file for details.
https://github.com/mardydy58-dev/turtle-crossing.git
