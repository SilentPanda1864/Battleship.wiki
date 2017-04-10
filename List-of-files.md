List of files:
* DeploymentController.vb  
  - This controls the players actions when they are initially deploying the battleships. It handles the user input for the deployment phase (Selecting ships, deploying ships, changing the direction of ships). If the user clicks on the screen, it checks to see if it is within the deployment grid and if so it deploys the currently selected ship. It draws the deployment screen showing the field and the ships the player can deploy. Identifies the ship that the user is hovering over and selects it.
* DiscoveryController.vb
* EndingGameController.vb
* GameController.vb
* GameLogic.vb
* GameResources.vb
* GameState.vb
* HighScoreController.vb
* MenuController.vb
* UtilityFunctions.vb

In the Model folder:
* AIHardPlayer.vb
* AIMediumPlayer.vb
* AIOption.vb
* AIPlayer.vb
* AttackResult.vb
* BattleShipsGame.vb
* Direction.vb
* ISeaGrid.vb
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