Window.onload will setup the game and canvas before starting the mainloop.

mainloop() will be the be run 60 times per second and call the other functions too to make the gamer work.
Updatelevel() will be an important function that updates each level when game starts and when the player reaches a new level. This will control mainly control the new bricks.

drawBalls() these draw the two arrays of balls and brick
drawBricks()

addBrick() these add functions add a new object giving them their own variables with forEach function so can have 
addBall() multiple at once

ballmove() will make ball move.


gameOver() will end the game bring up game over screen

 drawPaddle(); //funciotns to create draw and make paddle move
   paddleMove();  //makes the paddle move and checks if it is of screen
  drawScore();     //draws the lifes and level count at top of screen
  drawBalls();      //draws the balls with foreach(drawIMG()>..
  ballMove();    //makes the ball move and checks if tocuhing paddle walls roof or bricks
  nlBall();       //makes the ball follow the paddle at the start of each level until player clicks mouse
  drawBricks();   //draws the bicks in array with foreach loop 
   updateLevel();   //updates the variablse for new level eg rowCouunt, columnCounty, speeds and height/ widths
   gameOver();      //activates when lives is less than zero and brings up the game over screen 
   drawPowerUp();    // draws the powerup when active and makes it move down till hits bottom of screen of playeree cathes it