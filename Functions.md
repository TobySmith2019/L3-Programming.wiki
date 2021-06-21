Array Maps 50x25?

function drawMaze()
> arrayMap array will be a double array with the first array being level and second array being each levels array map.
> if statement about which level var level is on dictating which map is drawn
> colours all the 1 values in array map red while the 0 values remain black

key event listener functions to activate keypresses.

function playerMove() - (in player js file)
> makes it so player can move around map, but cannot walk into red squares/walls by saying if(arrayMap[level[i+1]] == 0 => for moving right, slightly more complicated when it comes to last column in row though.

function nextLevel()
> if statement for if player is on square to go to next level, if(arrayMap[level[i+1]] == 2 => for example if moving right and next level square id is 2

function levelScroll()
> make every value in array map move to the left one by one with delay in between. Unsure how to do that yet.

function gameStarting()
store answer to username prompt in username var. Work out how to include buttons in a prompt for difficulty selection
Username and Difficulty Selection

Power Ups done by assigning each different power up its own number in the array map, make picked up power up appear under maze
Teleport
Wall Breaking
Invincibility

Keys and Doors
Added keys and doors around the map so you have to collect the keys to escape the maze

Enemy Spawning at set places by functions

Probably spawning at set positions in the map and being unmoving obstacles, like they fire bullets or try and hit you with a sword