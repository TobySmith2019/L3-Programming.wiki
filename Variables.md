var arrayMap - array

var highscores - array

var sort - array

var alphabet - array with all alphabet key codes preloaded in

const BACKSPACE_KEY

var inputKey

**fundamentals, live counter, set difficulty, score etc**

var liveCount

var dead

var difficulty

var score

var gameStarting

var roundStarting

var menuDisplay

**variables concerned with username entry**

var user

var undoUser 

var userChange

var nameChange

**player variables and stated pixel size for whole map**

**steppedOn says which number is under the player on the array map**

const PIXEL_SIZE 

var pXpos

var pYpos 

var steppedOn 

var playerLocation 

**enemy variables for every different enemy which appears, all have the same speed but these code for different paths**

**enemyReversed is used to dictate when enemies are moving forward or back on their path**

**displacement to show how far enemies are from their original location, helps with path movement**

var enemySpeed

var enemyReversed 

var displacement 

var enemy1xPos

var enemy1yPos

var enemy1xMove 

var enemy1yMove

*above vars repeated from enemy1 to enemy8

**keycodes for arrow keys for player movement**

const W_KEY 

const A_KEY 

const S_KEY 

const D_KEY 

**establishes when each movement key has been pressed**
var wKeyPressed 

var aKeyPressed

var sKeyPressed 

var dKeyPressed 

var backSpacePressed 

**variables to make the player only move one square per press, aka can't hold down for fast movement**

var wOneClick 

var aOneClick

var sOneClick 

var dOneClick 

**variables for mouse coordinates and whether mouse has been pressed**

var mouseX 

var mouseY 

var mousePressed 

**powerup variables including timer vars**

var invincibilityLocation 

var invincibility

var powerUpPlaced

var timerStart 

var timeLeft 

**establishes which difficulty was selected**

var easyClicked

var mediumClicked 

var hardClicked

**sources for images used**

var logo = new Image();

logo.src = 'images/logo.png';

var mazeWall = new Image();

mazeWall.src = 'images/wall.png';

var bg = new Image();

bg.src = 'images/bg.png';

**used to create dummy walls in front of player when stepped on certain square**

var dummyWallLocation

**class to insert the player using the external js file**

var player = new Player()

**dictates variables for enemies from their external js file**

var enemy1 = new Enemy()

*enemy1 to enemy8