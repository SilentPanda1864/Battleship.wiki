List of files:
* DeploymentController.vb  
  - This controls the players actions when they are initially deploying the battleships. It handles the user input for the deployment phase (Selecting ships, deploying ships, changing the direction of ships). If the user clicks on the screen, it checks to see if it is within the deployment grid and if so it deploys the currently selected ship. It draws the deployment screen showing the field and the ships the player can deploy. Identifies the ship that the user is hovering over and selects it.
* DiscoveryController.vb  
  - This controls the battle phase of the program. It handles input during battle phase. Adds the use of ESC key to open menu and Left Click to attack. Selects the grid square that the mouse is over and if clicked attacks that square. It draws the game during the attack phase. 
* EndingGameController.vb  
  - This manages the interactions during the end phase of the game. It draws the end of game screen, and shows the win/lose state. Handles the input during end phase, if the user interacts with the program it will show the high score page.  
* GameController.vb  
  - This is responsible for controlling the game, managing the user input, displaying the current state of the game (which screen is currently being used), returing the human and computer player, starts the game, creates an AI player, stops listening to the previous game when new game is started, listens to the game grids and updates them when they change, listens for attacks to be completed. I completes the deployment phase and switches to battle phase. Gets the player to attack the indicated row and column. Checks the attack result when attack is completed. Gets the AI to attack, and checks the result. Checks the result of last attack and if it returns game over, switches to the end phase. Reads the user SwinGame. Draws the current state of game to the screen. Control the states of the game.     
* GameLogic.vb  
  - Creates the game window, loads the resources and plays the SwinGame music. Has a loop that ends when the screen is closed. 
* GameResources.vb  
  - This contains all the resources that are used in the game, fonts, images and audio files. 
* GameState.vb  
  - This represents the current state of the game. The states include, Main Menu, Game Menu, High Scores, Game Settings, Deployment Screen, Game Grid, End Screen, Exit State.
* HighScoreController.vb  
  - This controls the diplaying and collecting of the high scores data. The data is saved to a file. Score structure is used to keep name and score of top players together. Compares scores to sort them. Loads the high scores from a text file. Saves scores back to text file. Draws the high scores to the screen. Handles user input during top scores screen. Reads the users name for their score.  
* MenuController.vb  
  - This handles the drawing and user interactions in the menus in the game. This includes the main, game and settings menus. It handles the processing of user input while the menus are showing. 
* UtilityFunctions.vb  
  - This includes a number of utility methods for drawing and interacting with the mouse. Checks whether the mouse is in a given rectangle in the 10x10 grid. It also draws the grid, the players ships, the locations of attacks made and where the player has hit enemy ships. Draws the background, displays messages to the screen.  

In the Model folder:
* AIHardPlayer.vb  
  - This is the Hard difficulty player. This player knows the directions of ships when it has found two ship tiles and will try to destroy that ship. If that ship is not destroyed it will shoot the other way. If the ship is still not destroyed it will know that it has hit multiple ships. It will then try to destroy all surrounding tiles. 
* AIMediumPlayer.vb  
  - This is the Medium difficulty player. This player will try to destroy ships if it has found one. It has two states, searching and targeting a ship it has found. 
* AIOption.vb  
  - This contains the different AI levels, Easy, Medium, Hard.
* AIPlayer.vb  
  - This is the players opponent. It randomly deploys ships and generates coordinates to fire at tiles. 
* AttackResult.vb  
  - This gives information about the last attack made. 
* BattleShipsGame.vb  
   - This controls a big part of the game. It will add the two players to the game and make sure that both players ships are all deployed before starting the game. It also allows players to shoot and swap turns between player. It will also check if players are destroyed.
* Direction.vb  
  - This controls the direction the ship can be orientated during the deployment phase.
* ISeaGrid.vb  
  - This defines the read only interface of a Grid. This allows each player to see and attack their opponents grid.
* Player.vb
     - Sets the grid of the enemy player, sets the enemies ships as hidden and the players ships as visible, makes sure all ships are deployed, checks if all ships are destroyed, records the number of shots made, shot hit and shots missed and the overall score. Allows the computer to fire, randomised x and y, randomised placement of ships.
* ResultOfAttack.vb
     - Gives a list off the result of an attack on a tile, Hit, Miss, Destroyed, Already shot and game over.
* SeaGrid.vb
     - Sets the width and the height of the grid, redraws the grid if ISeaGrid.changed, Finds the number of ships destroyed, checks for all ships to be deployed, shows the coordinates of the tile, Makes an array with empty tiles, allows ships to be placed and moved within the grid and puts information in the array, ADDship adds a ship into the grid, HITtile handles what happens when that tile is selected and then the result(hit, miss, sunk, shotalready).
* SeaGridAdapter.vb
     - Redraws the gird after a change in the ship location, changing it from a ship tile to a sea tile.
* Ship.vb
     - Holds all the information about the ship including the ship name, size of the ship, number of hits taken, its location and if the ship has been deployed of destroyed.
* ShipName.vb
     - Shows the ship names and the number of tiles associated with it.
* Tile.vb
     - Knows the tiles location on the grid and can check if a ship is on that tile and if a tile has been shot at before, then shows an error if the same tile has been shot twice.
* TileView.vb
     - Outlines the different types of tiles that can be displayed, hit, miss, sea and ship.