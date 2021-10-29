Array Map 50x25

**game.html page functions**

window.onload = function ()
> function to put event listeners in for detecting key and mouse presses

function mainloop()
> runs so many frames per second and everything that runs is references from here

function usernameEntry()
> draws username entry box and if clicked, allows box to be typed in and enables backspace

function easyButton()
> draws easy button

function mediumButton()
> draws medium button

function hardButton()
> draws hard button

function menuBg()
> animates background of the menu screen with moving enemies in the maze and inserts the game logo and transparent box for buttons to sit on

function startGameEasy()
> triggers game to start in easy mode when easy button pressed, changes life count and speed of enemies accordingly as well as only draws a small number of enemies. score decreases all the time, game only runs while liveCount > 0

function startGameMedium()
> triggers game to start in medium mode when medium button pressed, changes life count and speed of enemies accordingly as well as draws a few enemies. score decreases all the time, game only runs while liveCount > 0

function startGameHard()
> triggers game to start in hard mode when hard button pressed, changes life count and speed of enemies accordingly as well as draws a large number of enemies. score decreases all the time, game only runs while liveCount > 0

function menuHitBoxes()
> makes hotboxes active for menu buttons only while the menu screen is active, changes vars to trigger the different game modes when their corresponding button is pressed

function activePlayerLocation()
> tracks player in array map by setting their array map location to 1

function timerDisplay()
> shows a timer in the upper right corner when invincibility power up is active

function powerUps()
> places power in a random location making sure it is on the track, displays label and timer in corner when active

function trapWall()
> causes a wall to appear from nowhere when trigger is stepped on, makes wall disappear when trigger stepped off

function mazeDraw()
> draws maze according to array map and the corresponding numbers for the different squares, 0 being track, 2 being wall etc

function scoreTable()
> retrieves stored high score values and pushes them onto the win screen in a table layout, sorted high to low, only displays as many values as available, up to 7

function gameLose()
> stops game from running when out of lives and displays end of game screen and back to menu button, when pressed this refreshes the page

function setEnemyVars()
> function to reset all enemy vars when a difficulty is selected so their background animation does not affect their operation during the game. necessary because otherwise they bug out with speed and displacement changes

function keyPressed(evt)
> detects when keys associated with each key code are pressed and change corresponding variables with them

function keyReleased(evt)
> detects when keys associated with each key code are released and change corresponding variables with them

function mouseAction(evt)
> gives (x,y) coordinates for the mouse location, stored in variables, used for using on screen buttons to detect if it is being pressed or not

function timer(num)
> sets up a timer to run once per second, timer used for powerup

function colorRect(x, y, w, h, c, z)
> setup function for drawing coloured rectangles on canvas

function drawImg(src, x, y, w, h)
> setup function for inserting images on canvas

**player.js page functions**
external js files used as classes

constructor(x, y, w, h, c)
> constructor for imported vars from the main page

drawRect()
> draws player using assigned vars

move()
> allows player to move as WASD keys pressed, both changes player location on array map and physical location on canvas

power()
> detects when power has been picked up, starts timer and changes colour

sort()
> call upon function to sort all high scores in localStorage in order of size, moving accompanying values like username with them

win()
> detects when user steps on win square and initiates win screen, stops gameplay, displays win message, high scores and back to menu button. compares player score to high scores to determine whether to add it or not. sets up hitboxes and refresh for back to menu button

dead()
> triggers the player back to the start and removes one life

draw()
> draws player according to playerLocation var

**enemy.js page functions**

constructor(x, y, w, h, c, v, xMove, yMove, d, ed)
> stores variables from main page into this.vars on this page, vars for xpos, ypos, width, height, colour, speed, xdistancemoved, ydistancemoved, displacement and enemy direction

drawRect()
> sets up for enemies to be drawn as squares

move()
> first sets enemy speed based on which difficulty was selected, sets enemy movement based on their original xMove and yMove vars and displacement to tell them when to change direction and backtrack on their path

collision()
> detects when player touches any part of enemy and triggers player.dead() function
