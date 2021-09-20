# Changes Made to my Game

I made a few changes along the way to improve my game

## Score Timer 

Originally the timer would record in seconds from 0-60 and then stop. This was a problem for people that were not good at the game and were unable to win the game in 60 seconds or less. I modified the timer to have more than 60 seconds so that the scores can be higher, I did this by changing the Timer Interval. 

## Highscore List

Originally i made the high score board really simple and it would only record the highscores on the board. After some consideration and user feedback i decided to make them appear on the end form in descending order, from best score to worst.

## In Game Buttons

During my development I soon found out that in order to test some changes to the code i would have to actually play and complete my game, in order to do this I would have to get lucky and beat all the snakes. I added a (Debug) button in order to simulate a "win" without actually playing the game. This method works by simulating the player landing on square 100 and setting a random score between 0 and 50 as well as updating the Highscores Class. 

## Random Dice Roll

I had to figure out a way to declare each dice image (from 1-6) as a different image and to randomise them, i did this by using an IntRand Method and declaring dice1.jpg as 1 and dice2.jpg as 2 etc etc. This worked well and proved to be a good way of making the moves completely random.

