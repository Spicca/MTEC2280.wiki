**Story:**

Myth has it that there is a maze in a park that if you stay there until midnight you'll be trapped forever.
John tries to see if the myth is true, so one day he goes into that parks maze, and stood there until midnight,
only to find it to be true. John tries to get out as soon as he can only to fall in vain.
John finds himself trapped in a maze, he try to get out by following a path and a door is locked blocking his path, 
only to open to whoever could solve its puzzles, can you solve all the puzzles, and escape?

**Summary:**

For our final project, James and I decided to recreate our game. Initially, we made a dungeon crawling game where users would input commands and travel through levels, having to fight enemies on the way and collect items that may help or harm the player. We found that our game was completely based in Python with no physical or tangible elements in real life for the user to interact with. For our new game we have decided to take a new approach involving both arduino and python, with more emphasis on the tangible Arduino side. This game is minigame based, giving the users commands within the terminal to carry-out by completing tasks on the Arduino. Once a task is complete, a serial signal is sent to the python side of the game to allow the user to move forward through the "levels" and issue the next commands. So far, we have been able to implement 4 levels with four distinct hardware used to complete them. Once the 4th minigame is complete, the game is reset and the player may choose to restart. 

**Types of Minigames:**
* Light sensor manipulation
* Temperture sensor manipulation
* Button input
* Distance sensor manipulation

**Components Used:**
* 1 Light sensor
* 1 Temperture sensor
* 1 Button 
* 1 Echo/Distance sensor
* 1 RGB LED for user feedback
* 1 Piezo buzzer

**Issues:**

One of the major issues with our project came with the sending and receiving of serial messages. Many of the components of the minigame would send messages without a user manipulation, which would throw off the level progression of the player. Another issue is that with multiple components, more wiring was needed than anticipated. This cluttered the breadboard and also the Arduino. The cluttered board was still usable, but not user friendly as it was hard to reach certain components.

**Future Expansion/Improvement:**

Something we hope to see with this type of game in the future would be a dedicated breadboard with soldered attachments and fixed components. Having soldered attachments might help with the cluttered board and fix the position of each component as to not have complications with detached or moving parts. We would also hope to implement a casing for the whole Arduino with components visible. One approach could be to attach a battery and screen to allow for the game to be mobile rather than relying on the use of the computer. 

**Arduino Code:**

https://github.com/Spicca/MTEC2280/blob/master/ArduinoMinigameCode.txt

**Python Code:**

https://github.com/Spicca/MTEC2280/blob/master/Minigame.txt

**Pictures:**

https://github.com/Spicca/MTEC2280/blob/master/20160524_232330.jpg

https://github.com/Spicca/MTEC2280/blob/master/20160524_232341.jpg

https://github.com/Spicca/MTEC2280/blob/master/20160524_232354.jpg