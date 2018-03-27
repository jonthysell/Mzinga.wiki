*Draft Proposal*

## Introduction ##

## Definitions ##

### Pieces ###

### Positioning ###

## Engine Structure ##

## String Definitions ##

### Board Strings ###

A BoardString describes the complete state of the board minus the history of played moves. It is composed of various other strings joined by semi-colons. It should start as follows:

    GameTypeString;BoardStateString;TurnString

After that, if there are pieces in play (not in the player's reserve), there should be a semi-colon followed by a semi-colon separated list of PieceStrings for every piece in play. Order of the PieceStrings does not matter.

    GameTypeString;BoardStateString;TurnString;PieceString1;PieceString2;PieceStringN

Note that there should be no trailing semi-colon at the end of the BoardString.

**Examples:**

    Base;NotStarted;White[1]
    Base;InProgress;Black[1];WS1[0,0,0]
    Base;InProgress;White[2];WS1[0,0,0];BS1[1,-1,0]

### GameTypeString ###

A GameTypeString identifies the expansion pieces (if any) available in the current game. All GameTypeStrings start with `Base`, and if there are any expansion pieces, a single `+` and any combination of: `M` for Mosquito, `L` for Ladybug, `P` for Pillbug.

**Examples:**

    Base
    Base+M
    Base+L
    Base+P
    Base+ML
    Base+MP
    Base+LP
    Base+MLP

### BoardStateString ###

A BoardStateString represents whether the game is in progress or not, and can be any of the following values:

| BoardStateString | Description |
|:-|:-|
|`NotStarted`|The game has not started, no moves have been made board.|
|`InProgress`|The game is in progress, at least one move has been made.|
|`Draw`|The game is over, the result is a draw.|
|`WhiteWins`|The game is over, the white side has won.|
|`BlackWins`|The game is over, the black side has won.|

### TurnString ###

A TurnString represents which side's turn it is, as well as the turn number. The string starts with the color of the current side's turn, `White` or `Black`. After that is the turn number inside of square brackets `[` and `]`.

**Examples in order of moves:**

    `White[1]`
    `Black[1]`
    `White[2]`
    `Black[2]`

Note that the turn number starts at 1, and that each side gets to play a move before the turn number increments.

### PieceString ###

A PieceString represents the position of a piece on the board. The string starts with the piece's short name, followed by the piece's current position (in axial + stack coordinates) inside of square brackets `[` and `]`.

A piece in the reserve will just have empty square brackets `[]`.

**Examples:**

    WS1[0,0,0]
    BB1[-1,1,0]
    WB1[0,0,0,1]
    BQ[]

### MoveString ###

A MoveString represents a piece to be moved and the destination position on the board where the piece should be moved to. The string starts with the piece's short name, followed by the destination position (in axial + stack coordinates) inside of square brackets `[` and `]`.

A passing move (made because a side has no other moves) is simply `PASS`.

**Examples:**

    WS1[0,0,0]
    BB1[-1,1,0]
    WB1[0,0,0,1]
    PASS

## Commands ##

### info ###

    info

The `info` command asks the engine to return its identifier string.

*Example:*

    info
    id Mzinga.Engine 1.0.0.0
    ok

### newgame ###

    newgame [GameTypeString]

The `newgame` command asks the engine to start a new game should return a BoardString. The GameTypeString parameter is optional, and if it's omitted, the engine should default to a base game with no expansion pieces.

*Example without GameTypeString:*

    newgame
    Base;NotStarted;White[1]
    ok

*Example with GameTypeString:*

    newgame Base+MLP
    Base+MLP;NotStarted;White[1]
    ok

### play ###

    play MoveString

The `play` command asks to engine to play the specified MoveString and should return the updated BoardString if successful.

*Example:*

    newgame
    Base;NotStarted;White[1]
    ok
    play WS1[0,0,0]
    Base;InProgress;Black[1];WS1[0,0,0]
    ok

### pass ###

    pass

The `pass` command asks the engine to play a pass move and should return the updated BoardString if successful. It is the equivalent of `play PASS`.

### validmoves ###

    validmoves

The `validmoves` command asks the engine for every valid move for the current board, returned as a semi-colon separated list of MoveStrings.

*Example:*

    newgame
    Base;NotStarted;White[1]
    ok
    validmoves
    WS1[0,0,0];WB1[0,0,0];WG1[0,0,0];WA1[0,0,0]
    ok

### bestmove ###

    bestmove time MaxTime
    bestmove depth MaxDepth

The `bestmove` command asks the engine's AI for the best move on the current board with the specified depth or time limit, and returns the MoveString for that move. The engine may optionally return moves incrementally as it thinks, as long as each MoveString is presented on its own line.

When using `bestmove time`, `MaxTime` is the engine's time limit to think, and it should be in the format `hh:mm:ss`.

*Example with a 5 second time limit:*

    newgame
    Base;NotStarted;White[1]
    ok
    bestmove time 00:00:05
    WS1[0,0,0]
    ok

When using `bestmove depth`, `MaxDepth` is the number of plies (moves or turns) to look ahead, and should be a non-negative integer value.

*Example with a two ply limit:*

    newgame
    Base;NotStarted;White[1]
    ok
    bestmove depth 2
    WS1[0,0,0]
    ok

### undo ###

    undo [MovesToUndo]

The `undo` command asks the engine to undo one or more previous moves and should return the updated BoardString if successful.

*Example without MovesToUndo:*

    newgame
    Base;NotStarted;White[1]
    ok
    play WS1[0,0,0]
    Base;InProgress;Black[1];WS1[0,0,0]
    ok
    undo
    Base;NotStarted;White[1]
    ok

*Example with MovesToUndo:*

    newgame
    Base;NotStarted;White[1]
    ok
    play WS1[0,0,0]
    Base;InProgress;Black[1];WS1[0,0,0]
    ok
    undo 1
    Base;NotStarted;White[1]
    ok

### history ###

    history

The `history` command asks the engine to list the history of the moves played so far (with the piece's original position before the move), returned as a semi-colon separated list of strings in the format `PieceString > MoveString`.

If there's no history, simply return a blank line.

*Example with no history:*

    newgame Base
    Base;NotStarted;White[1]
    ok
    history

    ok

*Example with history:*

    newgame Base
    Base;NotStarted;White[1]
    ok
    play WS1[0,0,0]
    Base;InProgress;Black[1];WS1[0,0,0]
    ok
    history
    WS1[] > WS1[0,0,0]
    ok
    play BS1[1,-1,0]
    Base;InProgress;White[2];WS1[0,0,0];BS1[1,-1,0]
    ok
    history
    WS1[] > WS1[0,0,0];BS1[] > BS1[1,-1,0]
    ok
