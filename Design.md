# Overview

Here interested developers can find the architecture of the game which is separated to 4 different section.

* Menu
* Single player
* Multi player
* Options

In each section you will see the flow diagram of the main function and different blocks which execute smaller functionalities. Also the name of functions which is used in each section is mentioned. You can find a more complete documentation showing flow charts, structures, and functions prototypes in [deliverable2](https://github.com/Jaserelhabrouk/D_run_and_shoot/blob/main/doc/deliverable2/deliverable2.pdf).

### Menu Flow Char

![Capture](https://user-images.githubusercontent.com/72503071/102123994-f13aad80-3e5c-11eb-8267-e309efbec055.JPG)

The above shown diagram explains the flow of our program since execution starts until it finishes. Initially, we print a menu for the game. There are multiple choices on the game menu and user can go through each of them and press enter to select one. So, program is waiting for the user to press up/down/enter key. Showing the menu items is handle in a graphic library (SDL). Next step decides what to do based on the user’s choice. As we’ve seen in the flowchart, we may go on six different scenarios: user manual, single player, multiplayer, options, credit and end game/exit which will be
explained in detail in the coming sections. In the following there are functions we used for main menu.

* **single_player**: This is the main function which handle single player mode. Different functions are called here: first a map file is loaded and then according to the input key different entities is updated and a view will be generated. A timer is initialized to update every thing in each TIMER_INTERVAL seconds.

* **multi_player**: This is the main function which handle multi player mode. Different functions are called here: first a map file is loaded and then according to the input key different entities is updated and a view will be generated. A timer is initialized to update every thing in each TIMER_INTERVAL seconds.

* **options**: This function show you different level of difficulty and let user to choose between difficulty levels using return/enter key.

* **credit**: Prints Credits Information on the input window.

* **print_menu**: Prints the game start up menu on an input SDL window.

### Single Player Flowchart

![image](https://user-images.githubusercontent.com/72503071/102124584-b84f0880-3e5d-11eb-8228-055ca2dde061.png)

This flow chart explains all the steps happening on single player mode. In the first step, we load a map from a text file. Next, we do some setups for single player game based on the map. In these setups we define a map with position of the player, the goal, the barriers and the arrows. We should then read the input keyboard buffer and wait for input. The reading process is done within a limited time and there exist a timeout which expires if no input is provided within that time. Then the program checks the input to see what key has entered. If pause button is entered, program goes to pause game state. If escape button is pressed, program goes to menu. If no keys has entered, program updates the position of barriers and arrows as they are moving
objects. If entered keys are movement keys, program first check if the player’s move is permitted or not (checks map walls and barriers); if yes, then program updates the player position, barriers and arrows locations, and checks if the player is hit. If player can not move, program only updates barriers and arrows and does not change player’s location. 

If player is hit by an arrow, it loses one heart and immediately checks if there is any heart left for the player. If the player loses all of its hearts, player loses the game. If the player has still a heart, program check if the player reaches the goal. Player wins the game if it reach the goal, otherwise program generate a view to display any updates on the map. Then wait for input key and it will continue until the player wins or loses the game. If there exist any graphic related procedures it is done in generate view process, and logic of the game does not need to worry about graphics. A key functions used here are:

* **load_map**: This function parses the map file and initializes the map structure using input file.

* **get_object_texture**: creates object texture. (There are associated function for each of the objects on the map. e.g. player, goal, barrier and so on).

* **game_over**: This function clears the renderer and shows a texture (game over) on the window.

* **win_game**: This function clears the renderer and shows a texture (win game) on the window.

* **is_player_hit**: This function checks if a player is hit by arrows.

* **is_barrier_hit**: This function get player's position and checks if it hits any of the barriers/borders.

* **update_player_pos**: This function gets the direction in which the player wants to move as well as the player itself and updates the player's position based on the direction.

* **generate_view**: This function is to generate a graphic map using updated information.

* **is_reach_goal**: Checks if the player reached the goal.

* **update_barrier**: This function is to update barrier position in the map.

* **update_arrow**: This function is to update arrow position in the map.

* **take_heart**: This function is to take a heart from the player.


### Multi Player Flowchart

![image](https://user-images.githubusercontent.com/72503071/102125405-e54feb00-3e5e-11eb-865d-ebc698635a08.png)

This flowchart shows a Multi Player mode of the game. It basically looks like single player with some additional functions which are provided bellow. The new functions and steps are shown in different color in the flowchart for better visualization.

* **generate_view_multi**: This function is to generate a graphic map using updated information.

* **shoot**: This function generates a bullet in the player's current position and initialize the speed and direction.

* **update_bullet**: This function shoot a bullet in a direction in which an opponent exists.

* **is_bullet_hit**: This function checks if the player is hit by opponent's bullet.

### Option Flowchart

![image](https://user-images.githubusercontent.com/72503071/102513041-f5a2d880-409f-11eb-821d-6c0f05ba3e32.png)

This flow chart explains all the steps happening on the options block. Initially, options items which are game difficulties are printed for the user. Next, according to the user input key the program goes to one of the following states: Enter key, Choose one difficulty level between easy, intermediate, and hard items and go back to menu. Up/down key, go up and down between option’s items. The selected difficulty is used to do the single-player and multi-player setup later.

* **print_options**: Prints the game different difficulty options on an SDL window.


