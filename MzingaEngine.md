_MzingaEngine_ is Mzinga's engine, a command-line application through which you can play a game of Hive. It accepts input commands and outputs results according to the specifications of the [Universal Hive Protocol](UniversalHiveProtocol).

MzingaEngine is the reference Engine for the Universal Hive Protocol, and any questions about how a UHP Engine should behave can often be answered by mimicking its behavior.

## Options

MzingaEngine has the following options to affect its operation. The defaults are set to provide a decent balance of AI strength and CPU/memory usage. Changing these values may affect AI strength, but may also affect the program's strain on your computer's resources.

| Option | Type | Default | Possible Values | Description |
|-|-|-|-|-|
| Max Branching Factor | int | 500 | 1 - 500 | The maximum number of moves for the AI to evaluate on each turn. Reducing this number can allow the AI to search more moves the future at the risk of potentially skipping good moves in any given board position. |
| Max Helper Threads | enum | `Auto` | `None`, `1` , ... | The number of extra CPU threads the AI should use to search the board position for the best move, in parallel with the primary search. `Auto` uses the highest number possible (approximately one less than the number of cores on the machine). |
| Ponder During Idle | enum | `SingleThreaded` | `Disabled`, `SingleThreaded`, `MultiThreaded` | Whether the AI should "ponder", i.e. keep idly searching for best moves in the background when nothing else is happening. `SingleThreaded` means the pondering occurs with no helper threads, while `MultiThreaded` means enabling pondering _with_ helper threads. |
| Transposition Table Size MB | int | 32 | 1 - 1024 | The fixed size of the transposition table, which represents the AI's memory of the best moves at each board position. More results can be stored by increasing this number, but typically provides diminishing returns as the AI wastes memory remembering board positions that the game will never return to. |
| Report Intermediate Best Moves | bool | `False` | `True`, `False` | When actively searching for the best move (not pondering), whether or not the AI should report the best move it has found so far, before returning the final result. This can allow a Viewer (and the player) to "see" what the AI is thinking. |