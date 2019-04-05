| Location      | File Name               | Description                                                                                                  |
|---------------|-------------------------|--------------------------------------------------------------------------------------------------------------|
| Root          | Assets                  | File to add all asset references                                                                             |
| Root          | readme                  | Modifiable readme file as is common practise                                                                 |
| battleshipsVB | .gitignore              | File for ignoring certain aspects of git commit                                                              |
|               | README.md               | Has basic instructions for getting started                                                                   |
|               | Build.sh                | Compiler file                                                                                                |
|               | Clean.sh                | Cleans all temporary storage used by game                                                                    |
|               | Contributors.txt        | Text file of all contributors                                                                                |
|               | Run.sh                  | File that runs the compiled game                                                                             |
| /resources    |                         | All usable resources for SwinGame                                                                            |
|               | SwinGame.icns           | SwinGame source code                                                                                         |
|               | SwinGame.ico            | SwinGame source code                                                                                         |
|               | highscores.txt          | Contains all the set highscores                                                                              |
| /animations   | Splash.txt              | Contains references to splash and explosion animations                                                       |
|               | startup.txt             | Contains references to SwinGame Splash screen animations                                                     |
| /bundles      | FileDialog.txt          | Contains protocols for error screen                                                                          |
|               | splash.txt              | Loads all of the resources used by splash screen                                                             |
| /fonts        | arial.ttf               | Font File                                                                                                    |
|               | cour.ttf                | Font File                                                                                                    |
|               | ffaccess.ttf            | Font File                                                                                                    |
|               | maven_pro_regular.ttf   | Font File                                                                                                    |
| /images       |                         | Contains all the images used in the complied game                                                            |
| /panels       | FileDialog.txt          | Loads bitmaps for all panels                                                                                 |
| /sounds       |                         | Contains all sounds used by compiled game                                                                    |
| /Lib          | cygpath                 | path modifer file                                                                                            |
|               | SwinGame.dll            | SwinGame source code                                                                                         |
|               | SwinGame.dll.mdb        | SwinGame source code                                                                                         |
| /godly        | libSGSDK.dylib          | SwinGame source code                                                                                         |
| /mac          | libSGSDK.dylib          | SwinGame source code                                                                                         |
| /sdl13        | libSGSDK.dylib          | SwinGame source code                                                                                         |
| /win          |                         | Contains SwinGame .dll files                                                                                 |
| /src          |                         | Contains all source files (All VB code)                                                                      |
|               | DeployMentController.vb | Controls the players actions during the deployment phase                                                     |
|               | DiscoveryController.vb  | Controls the battle phase inputs                                                                             |
|               | EndingGameController.vb | Manages the interactions at the end of a game                                                                |
|               | GameController.vb       | Manages user input and displays the current state of the game                                                |
|               | GameLogic.vb            | Opens the game screen and calls all initialisation code to run the game                                      |
|               | GameResources.vb        | Loads all of the resources used in the game (eg fonts, images)                                               |
|               | GameState.vb            | Handles the representation of the state of game play, controls the actions and views displayed to the player |
|               | HighScoreController.vb  | Handles the collection and display of highscore data                                                         |
|               | MenuController.vb       | Handles the display and interaction of menus within the game                                                 |
|               | UtilityFunctions.vb     | Handles interactions with the mouse                                                                          |
| /model        | AIHardPlayer.vb         | Hard Ai, Knows ship directions and number of hit ships                                                       |
|               | AIMediumPlayer.vb       | Medium AI, Will try and destroy ship if it hits                                                              |
|               | AIOption.vb             | Contains different AI levels                                                                                 |
|               | AIPlayer.vb             | Basic Code for deploying ships and generating coordinates to attack                                          |
|               | AttachResult.vb         | Calculates if a shot is a hit or a miss                                                                      |
|               | BattleShipsGame.vb      | Checks if game is over, Adds both players to game and checks if all ships are deployed prior to start        |
|               | Direction.vb            | Allows the ship to be oriented left/right/up/down                                                            |
|               | ISeaGrid.vb             | Defines read only interface of the grid                                                                      |
|               | Player.vb               | Initialses player and enemy grids and checks all ships are deployed/destroyed                                |
|               | ResultOfAttack.vb       | Calculates the shot of an attack                                                                             |
|               | SeaGrid.vb              | Holds information on where ships are placed                                                                  |
|               | SeaGridAdapter.vb       | Allows change from sea tile to ship tile and visa versa                                                      |
|               | Ship.vb                 | Holds data about the ship, eg location, number of hits taken                                                 |
|               | ShipName.vb             | Enum function file that gives each ship a name                                                               |
|               | Tile.vb                 | Tells each tile its location and if its been hit before                                                      |
|               | TileView.vb             | Tells each tile what it is (hit,miss,sea or ship)                                                            |