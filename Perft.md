Perft is a heuristic for testing a game engine's valid move generator, developed by chess programmers, by calculating how many possible board positions exist a certain number of turns in the future.

To calculate the "perft result" one walks (plays) the tree of every possible legal move to a certain ply (turn) depth and counts the number of leaf nodes (final positions). The results can then be compared against a pre-computed table to validate that the engine is generating the correct number of legal moves at each board position.

## Initial Position Example ##

By definition, perft(0) = 1, since if you don't play any moves, you only have the same board position you started with.

Now, following the rules of Hive as implemented by Mzinga (see notes below), for a new game with no expansion pieces at the initial position, White has four options (place either a Beetle, a Grasshopper, a Spider, or an Ant).

Therefore with four possible board positions after one turn, perft(1) = 4.

After that first turn, Black can also respond with either a Beetle, a Grasshopper, a Spider, or an Ant, and can place their bug on any of the six available sides of White's first bug. So Black has (6 x 4) = 24 possible responses to White's first play. If we multiply the number of plays White could have played times the number of play Black could respond with, you get (4 x 24) = 96 possible board positions after two turns. Therefore perft(2) = 96.

After the first two turns, as Queens can come into play and pieces can not only be placed but also moved, calculating perft by hand becomes much more difficult.

## Perft Results (Initial Position) ##

All of these numbers were calculated using [MzingaPerft](MzingaPerft) v0.10.7 following the [notes](#mzinga-perft-notes) below.

| Depth |       Base Nodes |            Base+M |            Base+L |            Base+P |             Base+ML |             Base+MP |             Base+LP |             Base+MLP |
|------:|-----------------:|------------------:|------------------:|------------------:|--------------------:|--------------------:|--------------------:|---------------------:|
|     0 |                1 |                 1 |                 1 |                 1 |                   1 |                   1 |                   1 |                    1 |
|     1 |                4 |                 5 |                 5 |                 5 |                   6 |                   6 |                   6 |                    7 |
|     2 |               96 |               150 |               150 |               150 |                 216 |                 216 |                 216 |                  294 |
|     3 |            1,440 |           _2,610_ |           _2,610_ |           _2,610_ |             _4,320_ |             _4,320_ |             _4,320_ |              _6,678_ |
|     4 |         _21,600_ |          _45,414_ |          _45,414_ |          _45,414_ |            _86,400_ |            _86,400_ |            _86,400_ |            _151,686_ |
|     5 |        _516,240_ |       _1,252,800_ |       _1,252,800_ |       _1,255,932_ |         _2,725,920_ |         _2,730,888_ |         _2,730,240_ |          _5,427,108_ |
|     6 |     _12,219,480_ |      _34,233,432_ |      _34,233,672_ |      _34,395,984_ |        _85,201,200_ |        _85,492,248_ |        _85,457,136_ |        _192,353,904_ |
|     7 |    _181,641,900_ |     _527,164,524_ |     _529,630,188_ |     _532,753,872_ |     _1,357,078,404_ |     _1,363,837,116_ |     _1,366,372,440_ |      _3,151,035,948_ |
|     8 |  _2,657,392,800_ |   _8,000,790,798_ |   _8,072,006,754_ |   _8,134,286,034_ |    _21,314,716,308_ |    _21,467,457,180_ |    _21,547,245,672_ |     _50,945,151,390_ |
|     9 | _99,376,027,356_ | _341,738,424,810_ | _345,842,146,422_ | _346,017,781,674_ | _1,063,739,513,856_ | _1,038,414,757,560_ | _1,043,459,509,212_ |                      |

Note: Numbers in italics have not been independently verified.

## Performance Comparisons ##

Another important use for perft is to determine how quickly an engine can calculate the number of valid moves at any position. By timing how long it takes to calculate a perft result, one can do engine-to-engine performance comparisons, which is usually reported in thousands of nodes visited per second (KN/s), i.e. # of nodes / the time in milliseconds.

### Mzinga Perft Performance (Initial Position) ###

Results from [MzingaPerft](MzingaPerft) v0.10.7 on an AMD Ryzen 7 1700X (8 cores @ 3.40GHz) with 32GB RAM.

| Depth |           Nodes |        Time | Speed (KN/s) |
|------:|----------------:|------------:|-------------:|
|     0 |               1 |         2ms |          0.5 |
|     1 |               4 |         2ms |          2.0 |
|     2 |              96 |         6ms |         16.0 |
|     3 |           1,440 |         0ms |      &infin; |
|     4 |          21,600 |         4ms |      5,400.0 |
|     5 |         516,240 |        77ms |      6,704.4 |
|     6 |      12,219,480 |     1,061ms |     11,516.9 |
|     7 |     181,641,900 |         37s |      4,911.9 |
|     8 |   2,657,392,800 |      9m 58s |      4,441.3 |
|     9 |  99,376,027,356 |  6h 05m 56s |      4,526.1 |

## Mzinga Perft Notes ##

Mzinga follows these rules when generating moves:
1. The Queen Bee cannot be played on a player's first turn.
2. If a player has multiple bugs of the same type in their hand, then only one is used to calculate the number of valid placements. I.e. if you have two ants in your hand, and five open positions to place a bug, you have five valid moves, not ten.
3. A player can only Pass if there are no other legal moves, and then that Pass counts as one move for the purposes of calculating perft.
4. When the game is over (one or both Queen Bees are surrounded), then the move generator should return 0 moves.

## External References: ##

* <http://chessprogramming.wikispaces.com/Perft>
* <http://www.aartbik.com/MISC/checkers.html>
