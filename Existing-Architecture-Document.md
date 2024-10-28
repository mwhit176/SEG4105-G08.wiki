Feel free to add or edit this document as you see fit!

Classes:
- Chess:
  - **Cell** extends JPanel implements Cloneable
  - **Main** extends JFrame implements MouseListener
  - **Player** implements Serializable
  - **Time**
- Pieces:
  - **Bishop** extends Piece
  - **King** extends Piece
  - **Knight** extends Piece
  - **Pawn** extends Piece
  - **Piece** implements Cloneable (abstract)
  - **Queen** extends Piece
  - **Rook** extends Piece

**Pieces**

Each piece has a concrete implementation of the Piece class.
Piece is an abstract class, with concrete implementations of the following attributes:
- int **color** (white = 0, black = 1)
- String **id** (effectively unused, probably for debugging)
- String **path** (path to the image file for the piece)
- ArrayList<Cell> **possiblemoves** (list of possible resultant positions)
There is one function (besides the getters and setters) - an abstract method move.
The move method takes in a 2D array of Cells, and an x and y value of the piece, and is responsible for populating the possiblemoves based on the gamestate.

Each unique piece type implements the move method. It does not detect possible checks - this is done later by a different method. The implementations are relatively standard.
The King is a special case: the position of the King is kept at all times, and there is an additional method called isindanger(), which just checks for attacks from all other piece types from the game state.

**Chess**

Cell is a class representing a single cell on the chess board. It changes its border and background based on whether or not the cell can be moved to (ispossibledestination) or is in check.

**Main**

This contains pretty much all of the game logic, GUI, and game state.
Player
This class effectively just includes information about player data, as well as methods to update those statistics and write them to a file. There is also a static method to retrieve all player data from chessgamedata.dat.

**Time**

Contains everything related to the game timer, including the Swing component for the timer and methods for starting and resetting the timer.
