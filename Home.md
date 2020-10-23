# Documentation

## Abstract
The game of life is a mathematical game created by Jhon Horton Conway (check the [Wikipedia](https://en.wikipedia.org/wiki/Conway%27s_Game_of_Life)). In this game, there is no player, and the only interaction the user has with the game is selecting the initial state<br/>
This consists of a simulation of the behavior of some *cells* that in some conditions imposed by the __rules__ they revive or die.

### The rules
1. If an alive cell has 2 or 3 alive cells around it stays alive. Unlike it has less than 2, the cell dies due to the loneliness, and it has more than 3 it dies due to the overpopulation.<br/>

2. If a dead cell has exactly 3 alive cells around it revives otherwise, it still dead.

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

This contains only 2 public methods: 
1. void Kill(): it changes the state of the cell to "dead".
2. void Revive(): it changes the state of the cell to "alive".

### Player
The only action this class does is when the user clicks on a cell to change its state.<br/>

The properties are: 
* layer, LayerMask: Layer that the raycast will point to. 
* raycastHelper, RaycastHelper: A custom class that contains raycasting actions.<br/>
 
