Mzinga.Engine.exe is Mzinga's engine, a command-line application through which you can play a game of Hive. It accepts input commands and outputs results according to the specifications of the [Universal Hive Protocol](UniversalHiveProtocol).

By itself it is a relatively thin application, as it relies heavily on [Mzinga.Core](Mzinga.Core) to handle the actual game logic.

Mzinga.Engine is the reference Engine for the Universal Hive Protocol, and any questions about how a UHP Engine should should behave can be answered by copying Mzinga.Engine's behavior.