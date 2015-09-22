The following creates a chess board as a two dimensional array of strings. The first move is made by copying the 'p' in (6,4) to (4,4). The old position (6,4) is made blank.

var board = [
 
  ['R','N','B','Q','K','B','N','R'],  

  ['P','P','P','P','P','P','P','P'],  

  [' ',' ',' ',' ',' ',' ',' ',' '],  

  [' ',' ',' ',' ',' ',' ',' ',' '],  

  [' ',' ',' ',' ',' ',' ',' ',' '],  

  [' ',' ',' ',' ',' ',' ',' ',' '],  

  ['p','p','p','p','p','p','p','p'],  

  ['r','n','b','q','k','b','n','r'] ];

console.log(board.join('\n') + '\n\n');

// Move King's Pawn forward 2  

board[4][4] = board[6][4];  

board[6][4] = ' ';  

console.log(board.join('\n'));  

Here is the output:

R,N,B,Q,K,B,N,R  

P,P,P,P,P,P,P,P  

 , , , , , , ,   

 , , , , , , ,   

 , , , , , , ,   

 , , , , , , ,   

p,p,p,p,p,p,p,p  

r,n,b,q,k,b,n,r

R,N,B,Q,K,B,N,R  

P,P,P,P,P,P,P,P  

 , , , , , , ,   

 , , , , , , ,   

 , , , ,p, , ,   

 , , , , , , ,   

p,p,p,p, ,p,p,p  

r,n,b,q,k,b,n,r

* How is that example a Model of a chessboard?
    It created an multi-dimensional array that assigns values (which represent chess pieces) to locations in the arrays (chessboard).
* What are the representations of the pieces?
    The values stored in the arrays represent the pieces.
* What attributes of the pieces are represented?
    The values stand for the first letter of the name of the chess pieces.
* What attributes of the board are represented?
    The board is mapped out by the number of spaces wide and tall via the different dimensions of the arrays.
* How are moves recorded on the board?
    Moves are created by reassigning the two place array location of the values.
* What should happen when a piece is captured?
    When a value (piece) is captured its value should be replaced by the capturing piece and not reassigned to another array location.