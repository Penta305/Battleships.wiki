This page holds our team design for a game of Battleships - where we made initial design documentation for our project.

# 1. Team and Title Details

<header><h1>Welcome to the Battleships wiki!</h1></header>
<body>

<section>
This wiki is going to outline what we plan to do with our Battleship game
</section>

<section>
<h3>Team members:</h3>
<ul>
<li>Dylan Janky 101604005</li>
<li>Elijah Lausberg 100596826</li>
<li>Tuan Tran 101373703</li>
<li>Edward Featherston 101672002</li>
</ul>
</section>

</body>

***

# 2. Overview of gameplay

<h2>Overview </h2>
This game is designed for students who get tired of their lecture and need to get a bit of entertainment without raising attention. You can play with computer or with one of your friends.
<h2>Design</h2>
The game features a retro design (pixel design) and chiptune music so that the game could be fun but also easy for the team to design and fix bugs.
<h2>Gameplay</h2>
If you choose to play with computer, you can decide level of computer player: easy, medium and hard. In this game, you and your opponent will be given two grids and a fleet of different ships with different sizes. One grid will be used for your ship deployment and one grid will be the representation of your opponent’s grid.


The fleet of ships includes:
* Tug: 1
* Submarine: 2
* Destroyer: 3
* Battleship: 4
* Aircraft Carrier: 5

Your mission is to deploy your fleet and try to sink each ship of your opponent. 

You deploy your fleet by putting all of your ship on the given grid. You may not beginning the game when either you or your opponent has not finished deploying all given ships. Ships can be placed vertically or horizontally. Depending on their sizes, different ships occupies different number of tiles. Ships cannot overlap each other. If you get stuck in deploying ships, a “random deployment” help you deploying the ship randomly

Once everyone finish deploying ship, the game may begin. In the beginning of the game, you will be given the first turn to shoot. If you shoot on the tile that has no ship ( a “missed”), the title you shoot will turn blue and the turn will be given to other people. If you shoot on the tile that is occupied by a ship (a “shoot”), that title you shoot will turn red and you can continue shooting until you make “a missed”. As different ships have different sizes, some ships may take multiple hits to be destroyed. 

Once you manage to destroy the whole fleet of your opponent, you win. Otherwise, you lose.

After finishing your game, you can see your score and compare your score to your previous attempts
  
In further updates, you will have some special ability such as special weapons that can do multiple hits at once, a radar to scan a part of the grid and creating decoys to make the game more exciting!
<h2>Support platform</h2>
The game will be available first on Windows and Mac. Support for iOS and Android will come later





***

# 3. Game Screens & Flow

"Show the basic screens of the game and how a player can get between each. For example, show the intro/splash screen, main menu, options, in-game, high-score, closing credits, etc."

The game screens are as shown below:

# Splash Screen
![](https://i.imgur.com/72BU9OK.png)

### The splash screen will display momentarily - there are no buttons to direct the flow of the game.

***

# Main Menu Screen
![](https://i.imgur.com/rWVAo5K.png)

### The main menu screen displays indefinitely until an action is taken.

***

# In-Game Screen
![](https://i.imgur.com/MNTF3Eu.png)

### The game will play until an end condition is met - including quitting.

***

# Victory Screen
![](https://i.imgur.com/LTGfG3h.png)


### The game will display a victory screen upon a win condition - users can then select how to proceed.

***

# High-Score Screen
![](https://i.imgur.com/2NvAFYu.png)

### The game will indefinitely display the high-scores until an action is taken.

***

# Credits Screen
![](https://i.imgur.com/jiJQGlY.png)

### The game will scroll through credits until finished, or if prompted to skip, and return to the menu.

***

# 4. User Interface

<head>
<h1>User Interface</h1>
</head>

<body>
<p> This page Describes in detail the elements of the screens outlined in the Game Screens and Flow page, specifically the user interactions the user does within the screens </p>

<h2>Start-up Screen</h2>
<p>The Start-Up Screen has no user interaction whatsoever as it only displays momentarily before the game automatically cycles to the main menu Screen. However as far as other functions are concerned the Startup screen needs to be capable of potentially playing sound files and an animated graphic. </p>

<h2> Main Menu Screen </h2>
<p> The Main Menu Screen serves as the central hub of the game as it is from here that the player begins the game, checks the high scores, can view the help or credits screens or exit the game. This screen needs to be simple to navigate and understand as to not confuse the user and have multiple buttons to perform the following functions:
<ul>
<li>Mute/Unmute the game music</li>
<li>Begin the Standard Battleship game mode</li>
<li>Begin the Turbo Battleship game mode</li>
<li>Open the High Scores Screen</li>
<li>Open the Help screen</li>
<li>Open the Credits Screen</li>
<li>Exit the Game, closing the window</li>
</ul>
</p>

<h2>In-Game Screen</h2>
<p> The In-game Screen is the main screen that will be displayed within the game and as such it must be easy for the player to understand what is going on. The Screen must be able to visibly display the players ship placement, the players hits and misses as well as the hits and misses of the Computer controlled opponent. The player must be able to select where they wish to fire by clicking on the grid that displays their hits and misses. This Screen must also display the Players statistics, which are: The number of Shots fired, The number of hits/misses and the number of ships sunk by the player in this game. This page must also have buttons to take the player back to the main menu or to close the game window if they wish to stop playing. </p>

<h2>Victory Screen</h2>
<p> The victory Screen is displayed when the player wins the game and must display the statistics of both the player and the computer. 
The Following Statistics need to be displayed for both the player and the computer:
<ul>
<li>Number of shots fired</li>
<li>Number of hits</li>
<li>Number of misses</li>
<li>Number of ships sunk</li>
<li>Number of this players ships remaining</li>
</ul>

This screen must also have buttons to take the player back to the main menu or to close the game window if they wish to stop playing.</p>

<h2>High Score Screen</h2>
<p>The high score screen must display the recorded player high scores and the game must save these scores so that they are not lost when the game closes. This Screen must have 2 buttons, one of which will return the player to the main menu, the other resets the high scores, deleting all saved player data.</p>

<h2>Credits Screen</h2>
<p> this screen scrolls automatically through the game credits and upon completing this will automatically take the player back to the main menu, however there is also a back button on this screen that can take the player back to the main menu should they not want to view the credits. </p>

***

# 5. Gameplay

<header><h1>Gameplay and Rules</h1></header>

<body>
<section>

Battleships is a game where 2 players each take turns at trying to destroy all of the opponents battleships. Each player will place their 5 Battleships on a 10x10 grid in either horizontal or vertical lines at the start of the game (cannot be diagonal) and will then take turns at choosing grid coordinates to fire on, and the program will tell you whether your shot has hit or missed. This will then trigger the turn to change, and the other player will proceed to do the same thing. Once you hit every square the Battleship has been placed on, the Battleship is then sunk. Sinking all 5 of the opponents Battleships grants you a win.
</section>
</body>

***

# 6. Assets

<header><h1>Assets</h1></header

<body>
<section>

<h3>Sprites for each different kind of ship:</h3>
<ul>
<li>Patrol boat</li>
<li>Submarine</li>
<li>Destroyer</li>
<li>Carrier</li>
<li>Cruiser</li>
</ul>

<h3>Audio files for:</h3>
<ul>
<li>Background music (menu)</li>
<li>Background music (game)</li>
<li>Hit sound effect</li>
<li>Miss sound effect</li>
<li>Sink sound effect</li>
<li>Game end chime</li>
<li>Confirm sound effect</li>
</ul>
</section>
</body>

***
