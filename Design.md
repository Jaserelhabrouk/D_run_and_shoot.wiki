### Menu Flow Chart

![Capture](https://user-images.githubusercontent.com/72503071/102123994-f13aad80-3e5c-11eb-8267-e309efbec055.JPG)


The above shown diagram explains the flow of our program since execution starts until it finishes. Initially, we print a menu for the game. There are multiple choices on the game menu and user can go through each of them and press enter to select one. So, program is waiting for the user to press a key. The user can see the colors of the options changing and be informed on its selection. Next step decides what to do based on the user’s choice. As we seen in the flowchart, we may go on six different scenarios: user manual, single player, multiplayer, options, credit and end game which will be explained in detail in the coming sections. In the following there are functions we used for main menu.

* function 1: description
* function 2: description

.

.

* function n: description

### Single Player Flowchart

![image](https://user-images.githubusercontent.com/72503071/102124584-b84f0880-3e5d-11eb-8228-055ca2dde061.png)

This flow chart explains all the steps happening on single player mode. In the first step, we load a map from a text file. Next, we do some setups for single player game based on the map. In these setups we define a map with position of the player, the goal, the barriers and the arrows. We should then read the input keyboard buffer and wait for input. The reading process is done within a limited time and there exist a timeout which expires if no input is provided within that time. Then the program checks the input to see what key has entered. If pause button is entered, program goes to pause game state. If escape button is pressed, program goes to menu. If no keys has entered, program updates the position of barriers and arrows as they are moving
objects. If entered keys are movement keys, program first check if the player’s move is permitted or not (checks map walls and barriers); if yes, then program updates the player position, barriers and arrows locations, and checks if the player is hit. If player can not move, program only updates barriers and arrows and does not change player’s location. 

If player is hit by an arrow, it loses one heart and immediately checks if there is any heart left for the player. If the player loses all of its hearts, player loses the game. If the player has still a heart, program check if the player reaches the goal. Player wins the game if it reach the goal, otherwise program generate a view to display any updates on the map. Then wait for input key and it will continue until the player wins or loses the game. If there exist any graphic related procedures it is done in generate view process, and logic of
the game does not need to worry about graphics.

### Multi Player Flowchart

![image](https://user-images.githubusercontent.com/72503071/102125405-e54feb00-3e5e-11eb-865d-ebc698635a08.png)

This flowchart shows a Multi Player mode of the game. It basically looks like single player with some additional functions which are provided bellow. The new functions and steps are shown in different color in the flowchart for better visualization.

* function 1: description
* function 2: description

.

.

* function n: description


