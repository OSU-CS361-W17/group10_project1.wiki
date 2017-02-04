

# First User Story – Ship Placement -- Liv

***

**Card:** As a user, I want to be able to place my own ships onto the board so that I can implement strategies.

**Conversation:**
* 	Ships should be able to be placed anywhere on the board
* 	Starting coordinates should be able to be decided
* 	Orientation should be able to be chosen

**Confirmation:**

*       Test to make sure that all parts of the ship are inside the bounds of the array
*       Test to ensure no ships can be placed on top of each other
*       Test to ensure the entered coordinates are actually where ship gets placed

# Second User Story – Fire Check  -- Max

**Card:** As a user, I want to be able to see when my/computers shot has hit or missed so that I can determine the progress of the game.

**Conversation:**
* 	A check will need to be implemented to determine if a/no ship is present at those coords.
* 	Coordinates for each shot should be able to be chosen.
* 	User should be able to fire anywhere on the gameboard

**Confirmation:**

*       Ensure entered coordinates are inside bounds of array.
*       Ensure where user fires is actually the spot that gets shot at.
      

# Third User Story – Sunk ship -- Nathan
**Card:** As a user, I want to know when I have sunk a ship so that I can determine the progress of the game.

**Conversation:**

* 	A check will be need to be made every time a hit is made to check to see if all of the ship slots are hit
* 	If and only if all the spots are hit, should a ship be sunk

**Confirmation:**

*       Ensure all spots of the ship have been hit before ship is sunk
*       Ensure user knows when a ship is sunk

# Fourth User Story – Computer generated Board -- Brandon
**Card:**  As a user, I want the computer player to initialize its own board so that I do not know where its pieces are.

**Conversation:**
* 	Computer must place its own pieces without user input
* 	Once pieces are placed, they should remain hidden from sight
* 	

**Confirmation:**

*       Computer should place pieces on the board when everything else is initializing
*       If user fires and hits a ship, it will become obvious that placement worked.



## Additional user stories for future consideration


1.	As a user, I want to be able to see if it is my turn or the computers turn so that I know when to make a move.

2.	As a user, I want to be able to know which ships have already been placed so that I do not attempt to place the same one multiple times.

3.	As a user, I want to be able to orient my pieces while placing them so that I can choose between horizontal and vertical pieces.

4.	As a user, I want to be to choose where I attack so that I can progress through the game.

5.	As a user, I want to be notified when the game ends and I win or lose so that I know when to stop playing.

6.	As a user, I want to be able to enter a name/username so that the game feels more personal.

7.	As a user, I want to be able to restart the game at any point so that if I feel like there is no chance of winning I can try again.

8.	As a user, I want to be able to hear audio when the ships make actions so that the game becomes more immersive.

9.	As a user, I want to be able to select a difficulty of CPU so that I can add/remove challenge from the game.

10.	As a user, I want multiplayer functionality so that I can play against my friends.

11.	As a user, I want the rows and columns labeled so that I do not have to count them every turn.

12.	As a developer, I want to prevent users from selecting coordinates out of array bounds so that they do not break the program.

