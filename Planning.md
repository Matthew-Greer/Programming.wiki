Variables -

snakeX, snakeY, BOX(Const) 

fruitX, fruitY, score

various mp3 files
 
Array -

snake (hold multiple objects for snake info eg length/position) 

fruit (hold multiple objects for fruit info, eg position) 

Objects -  

fruit 

Events -

Keydown // runs keyPressed function  

Keyup // runs keyPressed function 

Keyleft // runs keyPressed function

Keyright // runs keyPressed function  

 

Functions -

draw (Mainloop) // runs x times per second based on difficulty set by player 

//if gameRun == true then run all functions inside it 

 

// if gameRun is false then display endgame score and username 

 

snake move -

// if keypressed == true (eg left_key) 

Then change snakeX/Y by BOX 

// same applies for vertrical movement by snakeY changes needed 

score -

// takes information from fruit and changes score var accordingly 

// if enemy is out of bottom edge of canvas then move back to top and move down the screen again  

// if touching player then set gamerun to false 

 

 

fillText -

// displays score and player name

Evaluation:
 - I decided to leave out a game over alert and instead let the game reload when the snake dies. I chose to do this because I felt it fit better with snake as a game to continuously let the player replay the game.
- I used photoshop to create the background image and apple image to make them handcrafted specifically to fit my game.
- I used the const "BOX" as a measurement of 32 x/y in my game and code because I made the background image to fit squares to those exact measurements.


