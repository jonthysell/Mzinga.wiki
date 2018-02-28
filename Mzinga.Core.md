Mzinga.Core.dll is the main code library containing all of the logical components necessary to represent and play [Hive](Hive), as well as the all of the algorithms for Mzinga's AI.

[Mzinga.Engine](Mzinga.Engine) depends on the code in Mzinga.Core to actually create games and play moves.

[Mzinga.Viewer](Mzinga.Viewer) depends on the code in Mzinga.Core to interpret the output from Mzinga.Engine (or any [UHP](UniversalHiveProtocol)-compatible engine) and draw everything correctly on screen.