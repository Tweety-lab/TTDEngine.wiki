# BP_TopDownChar
The main TTDEngine character Blueprint. Controls movement, camera controls, animation, etc.

* **Advanced Movement**

   If set to true, Player will be able to move 8 directions instead of the normal 4. This variable is found inside BP_TopDownChar in Content->Character.

# BP_LevelTransition
Used to transition the player between levels. Can be used as an entrance, exit or both. 

* **Direction**

   Determines if the LevelTransition can be used as an entrance, an exit or both to a secondary level.

* **Transition**

   When set to the "Entrance" Direction, On Player entering the LevelTransition it will play a loading animation depending on what is selected.

* **Target Level**

   When set to the "Entrance" Direction, Sends the Player to a level with the inputted name.

* **Target Exit**

   When set to the "Entrance" Direction, It will set the Players location to the Exit with the inputted "Exit ID".

* **Exit ID**

   When set to the "Exit" Direction, Determines the ID required to be inputted in an entrances "Target Exit".

### When I try to change a variable, it resets!

Some variables are not compatible with certain Directions and will be reset unless on a compatible Direction. This includes "Exit ID" not being compatible with the "Entrance" Direction, "Target Level" not being compatible with the "Exit" Direction and "Target Exit" also not being compatible with the "Exit" Direction.

### When the Player enters the LevelTransition it fades in, but not out!

For Transitions to work between Level change, your level needs to derive from the "TTD_Level" Level template located in Content->Core->Templates->TTDLevel, The template can just be duplicated and moved to the desired location. If for whatever reason you can not derive from TTD_Level you can add the following to your Level Blueprint.

![Unreal Level Blueprint](https://github.com/Tweety-lab/TTDEngine/blob/main/wiki/media/UnrealGitSmall.png?raw=true)

# BP_Interactable

Handles an objects interactions. As of writing only supports displaying Text when the player interacts with it. Place over the Tile on a Tilemap you wish to become interactable.

* **Interact Text**

   The text that gets displayed when the Player interacts with the Actor.

* **Collision**

   Determines how the interactable handles Player collision.