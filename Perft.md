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
|     1 |                 4 |    Yes     |       4ms |            1.0 |
|     2 |                96 |    Yes     |      14ms |            6.9 |
|     3 |             1,440 |    Yes     |       1ms |        1,440.0 |
|     4 |            21,600 |     No     |       5ms |        4,320.0 |
|     5 |           516,240 |     No     |     114ms |        4,528.4 |
|     6 |        12,219,480 |     No     |   2,310ms |        5,289.8 |
|     7 |       181,641,900 |     No     |       55s |        3,316.1 |
|     8 |     2,657,392,800 |     No     |    14m23s |        3,078.7 |
|     9 |    99,375,893,436 |     No     |     7h22m |        3,743.6 |

*: Confirmed means the number of nodes have been independently calculated without Mzinga.

**: Calculated with Mzinga v0.9.18044.0429 on an AMD Ryzen 7 1700X (8 cores @ 3.40GHz) with 32GB RAM.

### External References: ###

* <http://chessprogramming.wikispaces.com/Perft>
* <http://www.aartbik.com/MISC/checkers.html>
