### How is that example a Model of a chessboard?
In chess the board is laid out like a grid, each square is assigned plotted points. This two-dimensional array of strings creates a grid-like structure in which each position or index acts as a plotted point.
* What are the representations of the pieces?
The pieces are represented as strings. Each string is an item in the array.
* What attributes of the pieces are represented?
the pieces are represented by the item value 
* What attributes of the board are represented?
the board is repped by the arrays as a whole

### How are moves recorded on the board?
moves are recorded by assigning the current location of the piece ([6,4]) to where you want the piece to move ([4,4]). The board is read top top to bottom (6) and left to right (4).

### What should happen when a piece is captured?
when a piece is captured it should be replaces with the item that captured it.


https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Array#Creating_a_two-dimensional_array