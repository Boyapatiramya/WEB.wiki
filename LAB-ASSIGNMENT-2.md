# CSEE5590/490: Web/Mobile Programming (Spring 2019)
## LAB ASSIGNMENT 2
### Team ID: 2
Boyapati Ramya    Class id - 4
Manda Aparna       Class id -14
Yenugu Lohitha     Class id - 34
YouTube Link: https://youtu.be/MrQ-1fTU1XU
1.Basic Snake Game with Angular
In this game, the player uses the arrow keys to move the snake around the board. There are three levels described below.
a.	Classic: In this level, the snake moves around the maze until it finds the food and thereby grows larger. When it touches the wall, the game ends.
b.	No Wall: This level is opposite to the classic level. When the end of the maze is reached, the snake can re-enter into the maze. When the snake collides with itself ,the game ends.
c.	Obstacle: In this level, snake moves around the maze till it finds the food and the game ends when it touches the obstacle.
Workflow of the Application:
•	This is the UI of the Snake game.
 
<img src="https://github.com/Boyapatiramya/WEB/blob/master/lab2-1/images/main.PNG?raw=true"/>

•	These are the different levels in the snake game.
<img src="https://github.com/Boyapatiramya/WEB/blob/master/lab2-1/images/slectlist.png?raw=true"/>


•	This is how the play button looks like. When the user clicks on the play button, snake game starts and the snake starts moving around the maze.  Once the game starts, play button is hidden and will be visible only after the game ends.

 
<img src="https://github.com/Boyapatiramya/WEB/blob/master/lab2-1/images/playbutton.PNG?raw=true"/>





•	When the snake finds the food, automatically its length is increased and the score is incremented. Along with the current score, the Best Score is also displayed on the screen.

<img src="https://github.com/Boyapatiramya/WEB/blob/master/lab2-1/images/bestscore.PNG?raw=true"/>

•	This is how the classic level UI looks like. 

<img src="https://github.com/Boyapatiramya/WEB/blob/master/lab2-1/images/classic.png?raw=true"/>
 
•	This is the No-Wall level. In this, snake can re-enter from the other end.

<img src="https://github.com/Boyapatiramya/WEB/blob/master/lab2-1/images/nowalls.png?raw=true"/>
 
•	This is the Obstacles level. In this, the obstacles are scattered around the maze, and when the snake touches it, the game stops.

    <img src="https://github.com/Boyapatiramya/WEB/blob/master/lab2-1/images/obstacles.png?raw=true"/>

•	On Game End, the following screen will be displayed .

   <img src="https://github.com/Boyapatiramya/WEB/blob/master/lab2-1/images/error.PNG?raw=true"/>

2.Google Knowledge Graph Search API

This is how the application looks like

<img src="https://github.com/Boyapatiramya/WEB/blob/master/lab2-1/images/home%20(1).PNG?raw=true"/>

We can search for notable entities either by keying in the input field or by voice search and the results are displayed using Google Knowledge Graph Search API.

1. Key in the search word and click on search icon for the results.

<img src="https://github.com/Boyapatiramya/WEB/blob/master/lab2-1/images/keying_in.PNG?raw=true"/>

                                                                                                                                                           
2. Click on voice recorder icon, next to search icon and speak to the computer
    voice recorder in English for the results. 

<img src="https://github.com/Boyapatiramya/WEB/blob/master/lab2-1/images/voice_search.png?raw=true"/>

 <img src="https://github.com/Boyapatiramya/WEB/blob/master/lab2-1/images/voice_search2.png?raw=true"/>


Once the service recognizes your keyword, the overlay is hidden and the results are displayed accordingly.

 <img src="https://github.com/Boyapatiramya/WEB/blob/master/lab2-1/images/voice_search3.PNG?raw=true"/>
	


References:

https://developer.mozilla.org/en-US/docs/Web/API/Web_Speech_API

https://developer.mozilla.org/en-US/docs/Web/API/SpeechRecognition

