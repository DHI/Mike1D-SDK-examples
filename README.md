# MIKE 1D SDK examples

This repository contains a number of examples of Plugins and [Scripts](#mike-1d-scripts) for MIKE 1D. 

Since MIKE 1D is an active code base, its API changes. The master branch contains 
example code for the most recent release of MIKE software. Code for older releases 
can be found in [here](https://github.com/DHI/Mike1D-SDK-examples/releases) and in sub-branches.

## Content
* DHI.Mike1D.Examples: Various C# examples of working with MIKE 1D, plugins and scripts.
  The [ApiExamples](DHI.Mike1D.Examples/ApiExamples) folder shows how to use the MIKE 1D API from your own program.
* data: A bit of test data to play around with. Used by the examples in DHI.Mike1D.Examples.
* m1daExamples: Examples of how to build up a MIKE 1D Additional parameter file, to automatically load and configure plugins.

# NuGet packages
The examples use the MIKE 1D API from these NuGet packages on nuget.org:

* [DHI.Mike1D](https://www.nuget.org/packages/DHI.Mike1D): the MIKE 1D engine and API.
* [DHI.MikeCore](https://www.nuget.org/packages/DHI.MikeCore): MIKE core libraries for reading DFS and PFS files, EUM units, projections and maps.
* [DHI.Mike.Install](https://www.nuget.org/packages/DHI.Mike.Install): finds the installed MIKE software and loads its assemblies at run time (`MikeImport.Setup`).

The first number of a package version is the MIKE release: 23 = 2025, 24 = 2026, 25 = 2027.
Use the release or branch of this repository that matches your MIKE version.
The number in `MikeImport.Setup(25, ...)` in the code selects which installed MIKE release is used, so it must match the package version too.

# MIKE 1D API
An introduction to the MIKE 1D API can be found on:

http://docs.mikepoweredbydhi.com/engine_libraries/mike1d/mike1d_api/

And an overview of the entire MIKE 1D engine and API can be found here:

https://manuals.mikepoweredbydhi.help/latest/General/Class_Library/DHI_MIKE1D/html/R_Project_DHI_Mike1D.htm

# MIKE 1D scripts
A script is a C# file that the MIKE 1D engine builds and runs when a simulation starts; no compiling is needed.
A plugin (in the Plugins and PluginStruc folders) does the same kind of job, but is compiled to a DLL first and loaded through a .m1da file.

A description of how to use a script with a MIKE+ installation can be found in this README:

[DHI.Mike1D.Examples/ScriptsGeneral/Readme.md](DHI.Mike1D.Examples/ScriptsGeneral/Readme.md)

The example scripts are sorted by topic, each folder with a short README:

* [ScriptsHydrodynamic](DHI.Mike1D.Examples/ScriptsHydrodynamic): solver settings, basins, initial conditions, state files and bed resistance.
* [ScriptsStructure](DHI.Mike1D.Examples/ScriptsStructure): structures and control rules.
* [ScriptsRainfallRunoff](DHI.Mike1D.Examples/ScriptsRainfallRunoff): catchments and rainfall runoff.
* [ScriptsResult](DHI.Mike1D.Examples/ScriptsResult): results, statistics and the HTML summary.

A specific introduction to calculating bed resistance with a script is provided here as a replacement of the Bed Resistance Toolbox available for MIKE 11 engine:

[DHI.Mike1D.Examples/ScriptsHydrodynamic/BedResistanceToolbox.md](DHI.Mike1D.Examples/ScriptsHydrodynamic/BedResistanceToolbox.md)

# MIKE 1D with Python
For interacting with MIKE 1D simulations and results using Python, we refer to the MIKE+Py and MIKE IO 1D Python packages.

MIKE+Py is a Python package for interacting with MIKE+ model files and automating simulation execution:

https://github.com/DHI/mikepluspy

To interact with input and output files in Python the MIKE IO 1D package can be found here:

https://github.com/DHI/mikeio1d
