Perft is a heuristic for testing a game engine's valid move generator, developed by chess programmers, by calculating how many possible board positions exist a certain number of turns in the future.

To calculate the "perft result" one walks (plays) the tree of every possible legal move to a certain ply (turn) depth and counts the number of leaf nodes (final positions). The results can then be compared against a pre-computed table to validate that the engine is generating the correct number of legal moves at each board position.

## Initial Position Example ##

By definition, perft(0) = 1, since if you don't play any moves, you only have the same board position you started with.

Now, following the rules of Hive as implemented by Mzinga (see notes below), for a new game with no expansion pieces at the initial position, White has four options (place either a Beetle, a Grasshopper, a Spider, or an Ant).

Therefore with four possible board positions after one turn, perft(1) = 4.

After that first turn, Black can also respond with either a Beetle, a Grasshopper, a Spider, or an Ant, and can place their bug on any of the six available sides of White's first bug. So Black has (6 x 4) = 24 possible responses to White's first play. If we multiply the number of plays White could have played times the number of play Black could respond with, you get (4 x 24) = 96 possible board positions after two turns. Therefore perft(2) = 96.

After the first two turns, as Queens can come into play and pieces can not only be placed but also moved, calculating perft by hand becomes much more difficult.

## Perft Results (Initial Position) ##

All of these numbers were calculated using [MzingaPerft](MzingaPerft) v0.12.8 following the [notes](#mzinga-perft-notes) below.

| Depth |             Base |            Base+M |            Base+L |            Base+P |
|------:|-----------------:|------------------:|------------------:|------------------:|
|     0 |                1 |                 1 |                 1 |                 1 |
|     1 |                4 |                 5 |                 5 |                 5 |
|     2 |               96 |               150 |               150 |               150 |
|     3 |            1,440 |           _2,610_ |           _2,610_ |           _2,610_ |
|     4 |         _21,600_ |          _45,414_ |          _45,414_ |          _45,414_ |
|     5 |        _516,240_ |       _1,252,800_ |       _1,252,800_ |       _1,255,932_ |
|     6 |     _12,219,480_ |      _34,233,432_ |      _34,233,672_ |      _34,395,984_ |
|     7 |    _181,641,900_ |     _527,164,524_ |     _529,630,188_ |     _532,753,872_ |
|     8 |  _2,657,392,800_ |   _8,000,790,798_ |   _8,072,006,754_ |   _8,134,286,034_ |
|     9 | _99,376,027,356_ | _341,738,424,810_ | _345,842,146,422_ | _346,017,781,674_ |

| Depth |             Base+ML |             Base+MP |             Base+LP |             Base+MLP |
|------:|--------------------:|--------------------:|--------------------:|---------------------:|
|     0 |                   1 |                   1 |                   1 |                    1 |
|     1 |                   6 |                   6 |                   6 |                    7 |
|     2 |                 216 |                 216 |                 216 |                  294 |
|     3 |             _4,320_ |             _4,320_ |             _4,320_ |              _6,678_ |
|     4 |            _86,400_ |            _86,400_ |            _86,400_ |            _151,686_ |
|     5 |         _2,725,920_ |         _2,730,888_ |         _2,730,240_ |          _5,427,108_ |
|     6 |        _85,201,200_ |        _85,492,248_ |        _85,457,136_ |        _192,353,904_ |
|     7 |     _1,357,078,404_ |     _1,364,201,460_ |     _1,366,372,440_ |      _3,151,582,332_ |
|     8 |    _21,314,716,308_ |    _21,478,779,300_ |    _21,547,245,672_ |     _50,962,603,542_ |
|     9 | _1,036,739,513,856_ | _1,039,589,460,528_ | _1,043,459,509,212_ |  _2,787,003,215,718_ |

Note: Numbers in italics have not been independently verified.

## Performance Comparisons ##

Another important use for perft is to determine how quickly an engine can calculate the number of valid moves at any position. By timing how long it takes to calculate a perft result, one can do engine-to-engine performance comparisons, which is usually reported in thousands of nodes visited per second (KN/s), i.e. # of nodes / the time in milliseconds.

### Mzinga Perft Performance (Initial Position) ###

Results from [MzingaPerft](MzingaPerft) v0.10.7 on an AMD Ryzen 7 1700X (8 cores @ 3.40GHz) with 32GB RAM.

|  Depth  |                        Base  |                      Base+M  |                      Base+L  |                      Base+P  |                     Base+ML  |                     Base+MP  |                     Base+LP  |                    Base+MLP  |
|--------:|-----------------------------:|-----------------------------:|-----------------------------:|-----------------------------:|-----------------------------:|-----------------------------:|-----------------------------:|-----------------------------:|
|       0 |      00:00:00.002 (0.5 KN/s) |      00:00:00.002 (0.5 KN/s) |      00:00:00.002 (0.5 KN/s) |      00:00:00.002 (0.5 KN/s) |      00:00:00.002 (0.5 KN/s) |      00:00:00.002 (0.5 KN/s) |      00:00:00.002 (0.5 KN/s) |      00:00:00.005 (0.2 KN/s) |
|       1 |      00:00:00.002 (2.0 KN/s) |      00:00:00.002 (2.5 KN/s) |      00:00:00.002 (2.5 KN/s) |      00:00:00.002 (2.5 KN/s) |      00:00:00.002 (3.0 KN/s) |      00:00:00.003 (2.0 KN/s) |      00:00:00.002 (3.0 KN/s) |      00:00:00.002 (3.5 KN/s) |
|       2 |     00:00:00.006 (16.0 KN/s) |     00:00:00.006 (25.0 KN/s) |     00:00:00.006 (25.0 KN/s) |     00:00:00.006 (25.0 KN/s) |     00:00:00.006 (36.0 KN/s) |     00:00:00.007 (30.9 KN/s) |     00:00:00.007 (30.9 KN/s) |     00:00:00.008 (36.8 KN/s) |
|       3 |        00:00:00.000 (∞ KN/s) |        00:00:00.000 (∞ KN/s) |  00:00:00.001 (2,610.0 KN/s) |  00:00:00.001 (2,610.0 KN/s) |  00:00:00.001 (4,320.0 KN/s) |  00:00:00.001 (4,320.0 KN/s) |  00:00:00.001 (4,320.0 KN/s) |  00:00:00.001 (6,678.0 KN/s) |
|       4 |  00:00:00.004 (5,400.0 KN/s) |  00:00:00.006 (7,569.0 KN/s) |  00:00:00.007 (6,487.7 KN/s) |  00:00:00.007 (6,487.7 KN/s) |  00:00:00.012 (7,200.0 KN/s) |  00:00:00.012 (7,200.0 KN/s) |  00:00:00.012 (7,200.0 KN/s) |  00:00:00.020 (7,584.3 KN/s) |
|       5 |  00:00:00.077 (6,704.4 KN/s) |  00:00:00.159 (7,879.2 KN/s) |  00:00:00.162 (7,733.3 KN/s) |  00:00:00.164 (7,658.1 KN/s) | 00:00:00.270 (10,096.0 KN/s) | 00:00:00.270 (10,114.4 KN/s) |  00:00:00.276 (9,892.2 KN/s) | 00:00:00.427 (12,709.9 KN/s) |
|       6 | 00:00:01.061 (11,516.9 KN/s) | 00:00:02.471 (13,854.1 KN/s) | 00:00:02.548 (13,435.5 KN/s) | 00:00:02.623 (13,113.2 KN/s) | 00:00:05.621 (15,157.7 KN/s) | 00:00:05.781 (14,788.5 KN/s) | 00:00:05.986 (14,276.2 KN/s) | 00:00:12.169 (15,806.9 KN/s) |
|       7 |  00:00:36.980 (4,911.9 KN/s) |  00:01:38.858 (5,332.5 KN/s) |  00:01:42.227 (5,180.9 KN/s) |  00:01:43.901 (5,127.5 KN/s) |  00:04:08.212 (5,467.4 KN/s) |  00:04:20.280 (5,239.9 KN/s) |  00:04:32.866 (5,007.5 KN/s) |  00:09:58.779 (5,262.4 KN/s) |
|       8 |  00:09:58.334 (4,441.3 KN/s) |  00:28:05.572 (4,746.6 KN/s) |  00:29:08.241 (4,617.2 KN/s) |  00:29:47.062 (4,551.8 KN/s) |  01:13:18.329 (4,846.1 KN/s) |  01:16:36.788 (4,670.1 KN/s) |  01:20:01.789 (4,487.3 KN/s) |  02:56:05.557 (4,821.8 KN/s) |
|       9 |  06:05:56.111 (4,526.1 KN/s) |  19:55:26.918 (4,764.4 KN/s) |  20:50:05.734 (4,610.9 KN/s) |  19:56:57.278 (4,818.0 KN/s) |  60:40:41.312 (4,746.1 KN/s) |  60:05:36.799 (4,800.0 KN/s) |  62:22:11.043 (4,647.3 KN/s) | 158:13:38.570 (4,888.9 KN/s) |

## Mzinga Perft Notes ##

Mzinga follows these rules when generating moves:
1. The Queen Bee cannot be played on a player's first turn.
2. If a player has multiple bugs of the same type in their hand, then only one is used to calculate the number of valid placements. I.e. if you have two ants in your hand, and five open positions to place a bug, you have five valid moves, not ten.
3. A player can only Pass if there are no other legal moves, and then that Pass counts as one move for the purposes of calculating perft.
4. When the game is over (one or both Queen Bees are surrounded), then the move generator should return 0 moves.

## External References: ##

* <http://chessprogramming.wikispaces.com/Perft>
* <http://www.aartbik.com/MISC/checkers.html>
