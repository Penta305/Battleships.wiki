This is the full list of all files and what they do

 | File name | Function |
 | --------- | -------- |
 | Deployment controller | Responsible for deployment of ships at the beginning of a game |
 | Discovery Controller | Responsible for battle phase of the game, contains functions for pausing the game. |
 | EndingGameController | Responsible for the looks an functions of the end game screen. |
 | GameController | Responsible for controlling the flow of the game as well as some user input. |
 | GameLogic | Responsible for opening and closing the battleships game |
 | GameResource | Loading game resources such as fonts, images, sounds, loading screen, intro screen and free game resources |
 | GameState | Contains an enumeration relating to the state of the game (state meaning what the game is currently doing, e.g: viewing high scores) |
 | HighScoreController | Managing the “highscore.txt” and displaying the high score |
 | UltilityFunctions | Responsible for drawing game menu and controlling the user interaction with game menu |
 | AIHardPlayer | Controls the logic for the Hard difficulty AI player, determines how the Ai player will behave in the game and respond to the events of the game. The Hard AI player has the functionality to determine ship locations and facing based off of hits and misses. |
 | AIMediumPlayer | Controls the logic for the medium difficulty AI player, determines how the Ai player will behave in the game and respond to the events of the game. The Hard AI player has the functionality to determine ship locations based off of hits and misses. |
 | AIOption | Contains an enumeration of the AI difficulty levels (Easy, Medium, and Hard) |
 | AIPlayer | Controls the logic for the Easy AI player, determines how the Ai player will behave in the game and respond to the events of the game. |
 | AttackResult | Specify the result after an attack is made (both hits and misses) |
 | BattleShipsGame | Add two players to the game, ensure the deployment of ships of both players, allow shooting ships and swapping turn and check whether players are destroyed |
 | Direction | allows the orientation of ships to change from vertical to horizontal during the deployment phase of the game. |
 | ISeaGrid | Defines the grid that allows player to  attack opponent |
 | Player | Allow players to have their own _playerGrid and see _EnemyGrid. Check for ship deployment and destruction. Allow player to attack  |
 | ResultOfAttack | An Enumeration containing all possible outcomes of an attack in game.  |
 | SeaGrid | Responsible for creating grid for ship deployment  |
 | SeaGridAdapter | Allow changes to sea grid view |
 | Ship | defines the characteristics of the in game ships |
 | ShipName | An enumeration containing the names and sizes of the 5 in game ships ships  |
 | Tile | Controlling tile, allows tile to know if there is a ship on it and whether it has been shooted or not |
 | TileView | Controlling how the tile looks |








