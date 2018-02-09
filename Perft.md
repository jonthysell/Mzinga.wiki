Perft is a heuristic for testing a game engine's valid move generator, developed by chess programmers, by calculating how many possible board positions exist a certain number of turns in the future.

To calculate the "perft result" one walks (plays) the tree of every possible legal move to a certain ply (turn) depth and counts the number of leaf nodes (final positions). The results can then be compared against a pre-computed table to validate that the engine is generating the correct number of legal moves at each board position.

## Example ##

By definition, perft(0) = 1, since if you don't play any moves, you only have the same board position you started with.

Now, following the rules of Hive as implemented by Mzinga (see below), for a new game with no expansion pieces at the "initial position", White has four options (place either a Beetle, a Grasshopper, a Spider, or an Ant).

Therefore with four possible board positions after one turn, perft(1) = 4.

After that first turn, Black can also respond with either a Beetle, a Grasshopper, a Spider, or an Ant, and can place their bug on any of the six available sides of White's first bug. So Black has (6 x 4) = 24 possible responses to White's first play. If we multiply the number of plays White could have played times the number of play Black could respond with, you get (4 x 24) = 96 possible board positions after two turns. Therefore perft(2) = 96.

After the first two turns, as Queens can come into play and pieces can not only be placed but also moved, calculating perft by hand becomes much more difficult.

## Performance Comparisons ##

Another important use for perft is to determine how quickly an engine can calculate the number of valid moves at any position. By timing how long it takes to calculate a perft result, one can do engine-to-engine performance comparisons, which is usually reported in thousands of nodes visited per second (KN/s).

## Mzinga Perft Results ##

Mzinga follows these rules when generating moves:
1. The Queen Bee cannot be played on a player's first turn.
2. If a player has multiple bugs of the same type in their hand, then only one is used to calculate the number of valid placements. Ie. if you have two ants in your hand, and five open positions to place a bug, you have five valid moves, not ten.
3. A player can only Pass if there are no other legal moves, and then that Pass counts as one move for the purposes of calculating perft.

### Initial Position (no expansions) ###

| Depth |             Nodes | Confirmed* |    Time** | Speed (KN/s)** |
|------:|------------------:|:----------:|----------:|---------------:|
|     0 |                 1 |    Yes     |       0ms |        &infin; |
|     1 |                 4 |    Yes     |       5ms |            0.8 |
|     2 |                96 |    Yes     |      12ms |            8.0 |
|     3 |             1,440 |    Yes     |       4ms |          360.0 |
|     4 |            21,600 |     No     |       9ms |        2,400.0 |
|     5 |           516,240 |     No     |      77ms |        6,704.4 |
|     6 |        12,219,480 |     No     |   1,409ms |        8,672.4 |
|     7 |       181,464,200 |     No     |       36s |        5,047.3 |
|     8 |     2,651,558,410 |     No     |     9m57s |        4,442.5 |
|     9 |    98,813,813,835 |     No     |     4h53m |        5,617.9 |
|    10 | 3,631,333,115,387 |     No     |  7d19h57m |        5,366.8 |

*: Confirmed means the number of nodes have been independently calculated without Mzinga.

**: Calculated with Mzinga 0.9.18030.1801 on an Intel Xenon E5-1650 v3 (6 cores @ 3.50GHz) with 32GB RAM

### External References: ###

* <http://chessprogramming.wikispaces.com/Perft>
* <http://www.aartbik.com/MISC/checkers.html>
