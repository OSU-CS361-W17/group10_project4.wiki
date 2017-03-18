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