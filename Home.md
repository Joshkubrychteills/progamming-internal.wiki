Variables  

playerXpos, playerYpos, playerSize(Const) 

playerXspeed, playerYspeed 

 
        playerYpos 
        PlayerXspeed 
        playerSize 


        yVel 
        jumpPower 
        fallRate 

        gameRun 

        RIGHT_KEY 
        LEFT_KEY 
        SPACE_KEY
        spaceKeyPressed 
        leftKeyPressed 
        rightKeyPressed 
        
        difficulty 
         pass 
        totalPipes

gameRun = true // this is for running game and game over 

 

Array  

Enemies (old muliple objects for enemy info) 

 

Object  

enemy 

Enemy variables 

 

enemyXpos,enemyYpos, 

enemySize,enemyXspeed 

,enemyYspeed 
(numbers)

 

Events 

Keydown // runs keyPressed function  

Keyup // runs keyPressed function 

 

Functions  

Mainloop // runs 60times per second basic runs game 

//if gameRun == true then run all functions inside it 

 

// if gameRun is false then display endgame score and username 

 

playerMove 

// if keypressed == true (eg left_key) 

Then change playerXpos by playerXspeed 

// same applies for vertrical movement by playerYpos and player Yspeed changes needed 

 

makeEnemy 

// get all pipe variables 

// create pipe object that holds variables 

// push pipe var object into pipes array 

  

drawEnemies 

//forEach loop through enemies array and draw using colorRect function 

 

moveEnemies  
