**Technical information about the project:**

basic info about the project:
* version of Java: 13
* Build tool: Maven
* Graphics tool: JavaFX 11
* Gson library for Json parsing
* architecture based on MVC pattern.
* JUnit 5 for testing

Architecture is mostly MVC based but some Model properties actually made it to the controller so things got little bit messy here but the main idea of MVC is still mostly preserved.

**MODEL:**

The game model is divided into several classes, description can be viewed below:
* Game
* Move
* Board
* Box
* Player
* Piece

+Enums, Tests

Class description:
* **Game:** 
The main control class which manages whos turn currently is, takes input from **Player** (or create one if AI), evaluates game stages. Has a **Board**.
* **Move:** 
Stores positions both FROM and TO, game status in which the move results in and additional information about type of piece which current possibly promotes to.
* **Board:**
Class which holds the data of spatial properties - board itself (as a 2D array of **Boxes**). It allows **Game** manipulate the board via methods like makeChange().
* **Box:**
Simply stores the data about particular place on board. HAS a **Piece**.
* **Piece:**
An abstract class which defines methods which share all particular pieces. Stores it's current position and boolean value isWhite. Has an important method getPossibleMoves() which returns its possible moves in current board situation. Specific pieces Override these methods their own way.
* **Player:**
An abstract class that holds the data about color, player nature (AI/REAL) and it's original set of pieces (which are distinguished via dead/alive notation)


**VIEW:**

The BoardView class is a basic drawing class which which sets up the canvas and draws on it according to the current board.

**CONTROLLER:**

Actual GUI thread class which evaluates the user input nad controls the flow of the game. It modifies/interacts with **BoardView** and **GAME** model class.

