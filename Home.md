# Documentation

## Abstract
The game of life is a mathematical game created by Jhon Horton Conway (check the [Wikipedia](https://en.wikipedia.org/wiki/Conway%27s_Game_of_Life)). In this game, there is no player, and the only interaction the user has with the game is selecting the initial state<br/>
This consists of a simulation of the behavior of some *cells* that in some conditions imposed by the __rules__ they live or die.

### The rules
1. If an alive cell has 2 or 3 alive cells around it stays alive. Unlike it has less than 2, the cell dies due to the loneliness, and it has more than 3 it dies due to the overpopulation.<br/>

2. If a dead cell has exactly 3 alive cells around, it revives otherwise, it remains dead.

## Code design
This section will discuss the important classes that use the project.

### Classes

#### Cell
The properties are: 
* isAlive, bool: It checks if the cell is alive or not.<br/>
* nextState, bool: It checks if, in the next instance of the game, the cell dies, revive or maintain its state. 
* deadColor, Color: The color of the cell when is dead.
* aliveColor, Color: The color of the cell when is alive.
* int row, int col: Position in the matrix, only used for debug purpose.<br/>

The public methods are: 
1. void Kill(): it changes the state of the cell to "dead".
2. void Revive(): it changes the state of the cell to "alive".

#### Player
The only action this class does is when the user clicks on a cell to change its state.<br/>

The properties are: 
* layer, LayerMask: Layer that the raycast will point to. 
* raycastHelper, RaycastHelper: A custom class that contains raycasting actions.<br/>

#### GameManager
This class has the main methods that manage the functionality of the game.<br/>

The properties are: 
* counter, int: Helps to count the alive cells around one cell.
* waitTime, float: It determines the refresh rate of the game. 
* size, int: Size of the cell 2D array.
* xInit, float: X position where the spawner will start.
* yInit, float: Y position where the spawner will start.
* automatic, bool: If the user wants to refresh the game automatically or not.
* spawnPos, Transform Position of the cell that is going to be instantiated. 
* spawner, Spawner: A custom class that contains the spawn methods. <br/>

The public methods are: 

1. void NextFrame(): Update the game state.
2. void Clear(): Kills all the cells.
3. void SetAutomatic(): Toggles the automatic variable. 
4. void SetWaitTime(float): Set the refresh rate

\* __Note__: This code does not automatically set (yet) the scale of the cells in order to fit in the space, by now<br/>
has to be changed manually in code.

## The UI
![](https://github.com/juamarCas/GameOfLife/blob/main/Assets/Images/UI.jpeg?raw=true) <br/>

* Automatic: set if the user wanta an automatic refresh of the game.
* Refresh rate: Set the time in seconds of the refresh.
* Update: Update the waitTime variable with the value that has the input field for the refresh rate.
* Clear: Kills all the cells.
* Next: Manually refresh the game. <br/>



 

 
