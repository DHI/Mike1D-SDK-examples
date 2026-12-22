# Structure scripts
Scripts for structures and their control. See [ScriptsGeneral](../ScriptsGeneral/Readme.md) for how to enable a script.

* StructureScripts.cs: sets coefficients on underflow gates, and the solver for energy loss structures.
* HonmaWeirCoefficient.cs: updates the Honma weir coefficient every time step from a table of depth over the crest.
* PowerPlantEnergyOutput.cs: calculates power and energy for power plant structures and adds them to the HD results.
* ControlFunctionTable2D.cs: adds a `Table2D('tableId', x, y)` function to control rules, a lookup in a 2D table.
