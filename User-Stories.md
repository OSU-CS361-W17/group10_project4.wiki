# First User Story – Difficulty Button - Brandon
***

**Card:** As a developer, I want to implement a difficulty button so that users can feel more challenged by the game if they so choose.

**Conversation:**
* 	Buttons have to show on UI
* 	Buttons have to send data to backend
* 	Buttons have to set difficulty accordingly

**Confirmation:**

*       Confirm buttons appear on frontend
*       Ensure buttons call a function
*       Ensure ship positions aren't hard coded if set to hard

# Second User Story - Easy/Hard Mode Firing - Liv
***

**Card:** As a player, I want the CPU to fire more accurately in hard mode to increase the difficulty.

**Conversation:**
*      Easy mode CPU has to fire in a pattern that can eventually win
*      Hard mode CPU has to fire "intelligently" by shooting near confirmed hits until the ship is sunk.

**Confirmation:**

*      Confirm easy mode CPU can eventually win
*      Confirm hard mode CPU fires in tighter groupings (nearer to intended target)
*      Ensure hard mode CPU cycles to a new target when previous target destroyed
*      Ensure hard mode CPU fires randomly when not firing on an active target

# Third User Story - Player Additional Turns - Max
***

**Card:** As a player, I want to be able to take another turn if I successfully hit a computer's ship.

**Conversation:**
*      Continues until game ends or the player misses
*      Game continues on after player misses as normal

**Confirmation:**

*      Confirm if player hits, CPU does not go
*      Confirm if player hits, they get to fire again
*      Confirm if player misses, the CPU gets to go
*      Confirm if player misses, the player does not get to go until after the CPU does
