# Rainfall runoff scripts
Scripts for catchments and rainfall runoff (RR). See [ScriptsGeneral](../ScriptsGeneral/Readme.md) for how to enable a script.

* RainfallRunoffScripts.cs: several small scripts: catchment discharge time step, a catchment summing all others, LID reporting, snow melt and snow plowing.
* RRSumTotalRunoff.cs: adds a catchment summing the runoff of all others, and writes it to a csv file.
* CatchmentMyModel.cs: a user written catchment model, compared to Kinematic Wave catchments.
* SWMM5IntFile.cs: reads SWMM5 interface files as catchment runoff input.
* MU-RRScripts.mu.cs: a MIKE+ / MIKE URBAN database script that adds a Model A catchment for the impervious part of RDI catchments. It needs a MIKE+ installation and is not built with this project.
