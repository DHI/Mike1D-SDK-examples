# Results scripts
Scripts that change or add results, statistics and the HTML summary. See [ScriptsGeneral](../ScriptsGeneral/Readme.md) for how to enable a script.

* AdditionalOutput.cs: adds water depth to the HD results, interpolates results in time, removes RR result files, and adds a user defined AD result file.
* SimpleStatistics.cs: adds accumulated discharge, and a statistics result file (max, min, average).
* LongTermStatisticsControllerRemover.cs: calculates long term statistics in a normal HD run.
* HTMLSummaryScripts.cs: adds a reach length column to the HTML summary.
* HtmlSummaryBasinVolume.cs: adds a basin volume table to the HTML summary. Needs user defined network data "CriticalLevel".
* WaterVolumeChangeDA.cs: outputs the water volume added or removed by data assimilation.
