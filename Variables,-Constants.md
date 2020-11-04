     var canvas, ctx;

        var mouseX, mouseY;
  //paddle variables
        var paddleXpos = 0;
        var paddleYpos = 0;
        const PADDLE_WIDTH = 110;
        const PADDLE_HEIGHT = 20;
        var paddleXspeed = 10;
        var paddleYspeed = 5;
        var paddleColor = 'black';
        var gameStart = false;

        //ball variables

        //               var ballXpos = 0;
        //               var ballXpos = 0;
        //             var ballYpos = 0;
        var ballDiameter = 30;
        //        var ballXspeed = 50;
        var balls = [];
        var ballCount = 0;
        var ballMaxCount = 0;
        var a = 0;
        var b = 2 * Math.PI;
        var ballYspeed = 5;
        var ballBaseSpeed = 5
        var ballColor = 'red';
        var ballActive = false;
        var ballMaxSize = 80;

        //for arrow and wasd keys 
        const WKEY = 87;
        const AKEY = 65;
        const SKEY = 83;
        const DKEY = 68;
        const LEFT_KEY = 37;
        const TOP_KEY = 38;
        const RIGHT_KEY = 39;
        const BOT_KEY = 40;
        var upKeyPressed = false;
        var rightKeyPressed = false;   //these are for the mouse buttons
        var leftKeyPressed = false;
        var downKeyPressed = false;


        //images 


        var ball2 = new Image();
        var brickImg = new Image();
        var b0 = new Image();

        var pImage = new Image();
        var gameOverScreen = new Image();
        var powerUpImg = new Image();

        ball2.src = 'Img/ball.png';
        brickImg.src = 'Img/brick.png';
        b0.src = 'Img/b0.png';
        //        b1.src = 'Img/b1.png';
        //        b2.src = 'Img/b2.png';
        //        b3.src = 'Img/b3.png';
        pImage.src = 'Img/paddle.png';
        gameOverScreen.src = 'Img/gameOver.png';
        powerUpImg.src = 'Img/powerUp.png';


        //bricks variables
        var bricks = [];
        var brickCount = 0;
        var brickMaxCount = 0; //in mainloop is based of rowCount times rowWidth
        var brickWidth = 40;
        var brickSpace = 0;
        var brickHeight = 50;
        var brickXpos = 0;
        var brickYpos = 0;
        var brickStrength = 0;   
        var tBrickHeight = 0.28;
        var tBrickWidth = 1;

        var brickTopGap = 50;
        var brickLeftGap = 0;
        var brickXgap = 7;
        var brickYgap = 2;
        var rowCount = 1;
        var rowMaxCount = 0;
        var columnCount = 1;
        var columnMaxCount = 0;


        //powerup variables 
        
        var powerUpCount = 0;
        var pUpActive = false;
        var pUpXpos = 0;
        var pUpYpos = 0;
        var pUpWidth = 0;
        var pUpHeight = 0;
        var powerUpYspeed = 3;
        var powerUpChance = 0;
        // general game variables
        var score = 0;
        var lifes = 3;
        var level = 0;
        var gameActive = false;
        var difficulty = 'normal';