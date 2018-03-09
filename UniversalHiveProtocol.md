*Draft Proposal*

## Introduction ##

## Definitions ##

## Engine Structure ##

### Components ###

### Board Strings ###

## Commands ##

### info ###

The `info` command returns the engine's identifier string.

*Example:*

    info
    id Mzinga.Engine 1.0.0.0
    ok

### newgame ###

    newgame [GameType]

The `newgame` command starts a new game should return a board string.

*Example without GameType:*

    newgame
    Base;NotStarted;White[1]
    ok

*Example with GameType:*

    newgame Base+MLP
    Base+MLP;NotStarted;White[1]
    ok

### play ###

### pass ###

### validmoves ###

### bestmove ###

### undo ###

### history ###
