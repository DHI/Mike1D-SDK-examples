# API examples
C# examples of using the MIKE 1D API from your own program. Unlike scripts, they are not loaded by the engine:
they call `MikeImport.Setup` to find the installed MIKE software. They are run as NUnit tests from
[ExampleBase.cs](../ExampleBase.cs), using the models in the data folder.

* CrossSectionExamples.cs: find, loop over, add and modify cross sections, and save them to an xns11 file.
* CrossSectionImExportSimple.cs: export cross sections from an xns11 file to a text file, and import them again.
* ResultDataExamples.cs: read a result file and step through its content, and modify result values.
* RunExamples.cs: run a simulation, with the simulation worker or with the MIKE 1D controller.
* UserDataExamples.cs: store your own data on the network, save it to file and read it again.
