# Hydrodynamics scripts
Scripts that change the hydrodynamic (HD) setup or the HD engine. See [ScriptsGeneral](../ScriptsGeneral/Readme.md) for how to enable a script.

* SetupParameters.cs: sets HD solver parameters, and limits the number of grid points per reach.
* AdditionalParameter.cs: switches on an extra engine option (`AllowPMMultipleTailNodes`).
* ControllerScripts.cs: sets the maximum number of threads to 1.
* BasinConeAreaInterpolation.cs: interpolates basin areas as a cone (on cone radii).
* SetBasinCoverStartLevel.cs: sets the start level of basin covers to 0.25 m below ground level.
* InitialWaterLevel.cs: sets initial water levels and depths in nodes and reaches.
* StateRunExample.cs: writes state (hot start) files, and starts from one.
* BedResistanceToolbox.cs: changes the bed resistance during the run from a formula or a table. See [BedResistanceToolbox.md](BedResistanceToolbox.md).
