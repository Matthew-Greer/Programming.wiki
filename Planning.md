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

// if enemy is out of edge of canvas game ends  

// if snake is touching border or overlaps itself game ends and reloads 

 

 

fillText -

// displays score and player name

Evaluation:
 - I decided to leave out a game over alert and instead let the game reload when the snake dies. I chose to do this because I felt it fit better with snake as a game to continuously let the player replay the game.
- I used photoshop to create the background image and apple image to make them handcrafted specifically to fit my game.
- I used the const "BOX" as a measurement of 32 x/y in my game and code because I made the background image to fit squares to those exact measurements.
- When building the program the initial planning helped set the larger targets / needs of the program. When using the projects area of GitHub where I created the tickets for the smaller parts steps of the program it was very helpful for the efficiency that the game was made. I was constantly evaluating what are the next small steps that help me stay on track and productive as it stopped me trying to take on a big problem all at once but do smaller steps and this helped me pick up problems and solve them while they were easier to manage.  
The version control was helpful as I did lose some of my code somehow but that part was in an older version so I was able to go back and get it and incorporate it back into the current file.   


