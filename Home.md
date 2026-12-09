# Brick Blaster – ECE 287 Final Project
**Ben Wilkins and Simon Lang** · Miami University · Fall 2026

![Brick Blaster at the start of level 1](https://github.com/wilkinsben/ECE-287-FINAL-PROJECT/blob/main/images/level1_start.jpg?raw=true)

**Contents:** [Problem Description](#problem-description) · [Background](#background) · [Design Process](#design-process) · [Design Description](#design-description) · [Results](#results) · [Conclusion](#conclusion) · [Video](#video) · [Citations](#citations)

## Problem Description
Our goal was to create a game using a Finite State Machine on a DE1-SoC board and use the VGA port to put it on a monitor. We ended up creating Brick Blaster, a game where there are many bricks at the top, a paddle at the bottom, and a ball that bounces off everything it hits, destroying bricks when it hits them. You stay alive and keep playing by making sure the ball doesn't touch the "ground."

## Background
In ECE 287, a main portion of the class has been dedicated to learning all the tools necessary to create finite state machines (FSM). We have learned the fundamentals of what makes a digital system function, down to the most basic circuit gates and binary numbers. In this project, we were able to put what we learned in this class to use by creating our own game on the DE1-SoC board utilizing an FSM. An FSM lets us break the game into steps, and the game keeps moving between those states until the player either completes the game or loses.

## Design Process
- We had to get the VGA port running, and we were able to get a blank blue screen of the correct dimensions. 
- We created the game FSM top file to control everything we would add: serving the ball, losing lives, game over, and winning.
- We added a paddle and made sure it moved with the keys and actually stopped when it hit the wall.
- We added a ball that bounced off the walls, including the bottom one, making sure it didn’t do anything weird 
- We added the bricks: 10 columns and 5 rows, each brick 64 x 16 pixels. Then we made the ball bounce off them and make them disappear.
- We made it so you “won” when the bricks were gone, and “lose” when the ball hits the bottom.
- We adjusted the speed of the ball to what we felt made the game entertaining and stimulating but not too hard. 
- We added 2 extra levels with unbreakable steel bricks and different layouts, plus a score and lives on the monitor and HEX displays.

- Each time we implemented one of these steps, we ran and tested it on the board/monitor. Whenever something weird happened, like the ball getting stuck, the paddle moving through the wall, or the ball not bouncing in the way we wanted, we would troubleshoot and test again. This process was repeated until all of the above worked together.

## Design Description

### VGA Display
The VGA driver uses the board's 50 MHz clock and a 25 MHz enable (pix_en) that is high every other clock. Two 10-bit counters, x (0–799) and y (0–524), step once per enable. Only 640×480 of that is visible. The rest is blank time, including the hsync and vsync pulses that tell the monitor to start a new line or frame. When x is 0 and y is 480, right after the last visible line, the driver sends a new_frame pulse, 60 times a second, and that's when the paddle, ball and bricks update. There's no stored picture: the top module takes the current x and y and decides that pixel's color right then, in priority order (ball, paddle, bricks, lives and level squares, then the background).

### Paddle
First we needed to make it so you can move it from side to side using the keys. Then we set the boundary. We considered the left edge of the paddle its location, so if the left key was pressed when it was at 0, it stays there. Since the paddle is 64 pixels wide, once it hit 576 and the right key was pressed, it stays where it was. Even though the screen is 640 pixels, we had to account for when the right edge hits the wall.

Then we had to get the ball bouncing logic down. We decided to make 4 different zones (16 pixels wide), each with different trajectories. This was defined in the ball file, though, since it changes the ball's speed in the x and y direction by different ratios based on the zone.

### Ball
The ball is an 8 x 8 square, and its position is its top left corner. For motion we had a direction and a speed defined for x and y. The direction was either 1 or 0. For left or right/up or down. We thought this would be easier than negative speed and then when there is a collision we can just flip the direction bit. The brick collision input comes from the brick file but there is a separate one for x and y. Side of the brick then x is flipped, top or bottom y is flipped. The speed’s ratio between x and y is what determines what direction the ball is traveling. In each of the 4 zones on the paddle there are 2 different ratios defined. The sharp angle on each edge and the more upward in the center 2 zones. We made these ratios match up to give a speed we felt made the game most fun. As well as the initial speed when you launch the ball.

The ball moves once per frame (60 times a second), so it moves smoothly across the screen. It starts sitting on the paddle until you press KEY1 to launch it. If it falls past the paddle, you lose a life, and it goes back on the paddle. One problem we had was the ball getting stuck in the same path forever, especially above the steel bricks. To fix it, we added an LFSR (a pseudo-random number generator), so when the ball hits steel or the ceiling, it picks a random angle (speed ratio) to bounce at.


![The ball in play on level 1](https://github.com/wilkinsben/ECE-287-FINAL-PROJECT/blob/main/images/level1_ball_in_play.jpg?raw=true)

### Bricks
The wall is 10 x 5 = 50 bricks, stored as two 50-bit registers: one says which bricks are still there and the other says which ones are steel. Each brick has a number from 0 to 49 (row × 10 + column), so brick 37 is row 3, column 7. Since the bricks are 64 pixels wide and 16 tall, we can find which brick the ball is in just by looking at certain bits of its x and y position. To check collisions, we look at two points on the ball: one on the top or bottom edge, which tells us if it hit the top or bottom of a brick(this activates y collisions for ball), and one on the side, which tells us if it hit the side(this activates x collisions for ball). The 4 points are in the center of each edge. The direction of the ball is what determines if the top or bottom will be checked, or left or right. For example if the ball is going up and to the left then the top and left edge will be checked for collision the whole time that is the direction. At first we only checked the top or bottom of the ball and this made the ball act weird when hitting the side of the brick. The edge check has made it work now. Our most tricky situation to figure out though is If both points land in the same brick (the ball hitting a corner). To figure this out, we compare how far the ball is past the side of the brick and how far it is past the top or bottom. The smaller one is the edge it just came through, so only that direction is flipped.

Normal bricks disappear and add a point, and steel bricks bounce the ball in a random direction which is defined in the ball file. The brick file just outputs if a brick has been hit in the x direction or y direction.
 There are 3 levels: a full wall, a pyramid behind a row of steel, and a wall with steel pillars. Each of these levels are defined at the beginning. It just states which of the 50 brick “spots” have a brick, and then which of those are steel. Then the level loaded is decided by the FSM.


![Breaking bricks on level 1](https://github.com/wilkinsben/ECE-287-FINAL-PROJECT/blob/main/images/level1_breaking_bricks.jpg?raw=true)

### Game FSM
The game is controlled by an FSM with 12 states. It starts in INIT (3 lives, level picked by switches SW9 and SW8), loads the level, then waits in SERVE until you launch the ball. In PLAY it watches for two things. If the ball is lost, it takes away a life and goes back to SERVE, or to GAME OVER if you're out of lives. If all the breakable bricks are gone, it goes to the next level, or to WIN after level 3. The screen turns green when you win and red when you lose. The current state also shows on the red LEDs, which helped a lot with debugging.

![The red game over screen, with gray steel bricks left](https://github.com/wilkinsben/ECE-287-FINAL-PROJECT/blob/main/images/game_over_screen.jpg?raw=true)

### Score and Displays
The score is kept as three decimal digits instead of one binary number, so each digit goes straight to a seven segment display without any converting. HEX4 shows lives, HEX3 shows the level, and HEX2–HEX0 show the score. There's no memory for the picture. Every pixel's color is decided while the monitor is drawing it, based on where the ball, paddle, and bricks are.

![The DE1-SoC board showing lives, level, and score on the HEX displays](https://github.com/wilkinsben/ECE-287-FINAL-PROJECT/blob/main/images/board.jpg?raw=true)

## Results
We were able to make a fully functional brick breaker game that uses the VGA port on the DE1-SoC board to display a series of bricks, a paddle, and a ball. The player is able to use the key inputs on the board to launch the ball from a starting position on the paddle and then move the paddle left and right to keep bouncing the ball back up at 4 different angles (from the paddle's 4 different zones). We were able to get through all 3 levels. Some things we had to change along the way: the ball got stuck bouncing above the steel bricks, it slid along inside the steel pillars, and some levels had bricks the ball could never reach. We fixed these with the random bounce angle, the corner collision rule, and by redesigning the levels. If we had more time, we would add bricks that take two hits, use a keyboard instead of the buttons, and add sound.

## Conclusion
Brick Blaster used almost everything we learned in ECE 287: an FSM, registers, counters, comparators, adders, and seven segment displays, plus the VGA port. Building it one piece at a time and testing each part before adding the next made it a lot easier to find problems. In the end we had a working game with 3 levels, steel bricks, lives, and a score, all built from digital hardware with no processor.

## Video
[![Brick Blaster demo video](https://img.youtube.com/vi/pYN-nrVFado/0.jpg)](https://youtu.be/pYN-nrVFado)

*Click the picture to watch the demo on YouTube.*

## Citations
- Dr. Peter Jamieson, "DE1_SoC_sets_up_pins.qsf": the pin assignments for the DE1-SoC board.
- "seven_segment.v" was based on the seven-segment decoder from our ECE 287 labs.
- AI help: we used Claude (by Anthropic) to help write and debug the Verilog code and the testbenches we used for simulation, and to help us understand how parts like VGA timing and collision detection work. We reviewed the code, tested every part ourselves on the board and in simulation, and made design decisions like the paddle zones, ball speeds, and level layouts.
- Our code: [GitHub repository](https://github.com/wilkinsben/ECE-287-FINAL-PROJECT)
