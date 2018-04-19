> "6. Need to find and list functional issues. What works the way it should and what does not?
>
> Every team member is responsible for doing this and adding to the list on wiki"

# Known Issues
This page contains information about known issues regarding the Battle-Ship game project.

# List of Known Issues
* Placement of ships is not set to the same position as the mouse
* Can only start a game when the top ship is selected, otherwise the selected ship is removed
* High scores aren't saved
* High score only allows 2 letters
* Sound file siren.wav is missing or not working
* Ship movement buttons are unclickable
* Exiting Game Doesn't quit but remains a white-screen
* SwinGame Animation doesn't show loading bar at beginning


## Game
* Clicking on an already shot tile increments shot counter but do not actually shoot

# Known Code Issues from Documentation
 | Filename | TODO | BUG | FIXME |
 | --- | --- | --- | --- |
 | Deployment controller| Draw text for the up/down and left/right button | Deployment of ship | Deployment of ship |
 | |  Draw the ship and draw the text | | |
 | |  Draw the play button |  |  |
 | Discovery Controller |  |  |  |
 | EndingGameController |  |The win/lose state doesn't show up|  |
 | GameController | Add and remove handler | Clicking on an already shot tile increments shot counter  |  |
 | GameLogic |  |  |  |
 | GameResource | DrawBitmapPart |  |  |
 |  | DrawTextLine  |  |  |
 | HighScoreController | Clear the screen to Black and draw white text “Main Menu” | High scores aren't saved |  |
 |  | Clear the screen to Black and draw white text “Pause” | High score only allows 2 letters  |  |
 |  | Clear the screen to Black and draw white text “setting” |  |  |
 |  | Draw the white background for all menu |  |  |
 | MenuController | Clear the Game menu screen to black |  | Draw the menu button |
 | UtilityController |  | Ship movement buttons are unclickable |  |
## Evaluation of the usefulness of comments in code
Generally speaking, comments for the code proved to be useful as  they explain a lot behaviours of functions. However, there are some sections that need to be more clarified 
 
 | File Name | Issue with comments |
 | --- | --- |
 | Deployment controller | There should be comments about buttons being created in the Module "DeploymentController"   |
 | Discovery Controller |  No issue |
 | EndingGameController |  Comment on Public Sub "EndingGameController" about what is draw and what text is printed |
 | GameController | More detail on how the sub "PlayHitSequence" and "PlayMisseSequence" work |
 |  | Specify more what happen to the game when different value of "ResultOfAtact" is set in Sub "Attack complete"|
 | GameLogic | Explanation on the sequence of game|
 | GameResource | More detail on what kind of resource is loaded in the Public Module "GameResource" |
 |  | More detail on what type of content that each dictionary is going to stored |
 |  | How the loading screen, the introduction of the game and the ending of the loading screen are loaded needs more explanation |
 | GameState | No Issue|
 | HighScoreController	 | No Issue |
 | MenuController | The creation of menu and buttons need more explanation |
 | UtilityController | There should be marks on which items are created |
 | All files in "Model" folder | No Issue |
 