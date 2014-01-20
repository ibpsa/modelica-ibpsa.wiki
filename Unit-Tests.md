# Unit Tests

For each model of the ```Annex60``` library, there is an example model that illustrates its use and that is used for running automatic unit test. It is recommended to run the unit tests frequently when modifying the library to make sure no model breaks as changes are being made.

Example models that can be used for unit tests are stored in the directory ```Annex60/[package name]/Examples```, where ```[package name]``` is the name of the package that contains the model that is to be tested. The scripts that run these examples are stored in the directory ```Annex60/Resources/Scripts/[simulator name]/[package name]/Examples```. For now, the only simulator that is supported is Dymola, but we plan to add support for other simulation environments when they support ```Modelica.Fluid``` and ```Modelica.Media```.

The next sections describe how to run the unit tests.


## Software requirements

The scripts require Python 2.6 or 2.7. Python 3.x is not yet supported.
In addition to ```buildingspy```, the Python packages http://matplotlib.sourceforge.net/ and http://numpy.scipy.org/ are required. Furthermore, the package http://tidy.sourceforge.net/ seems necessary.


## Executing the unit tests

Prior to executing the unit tests, the ```PYTHONPATH``` must point to
the directory that contains the ```buildingspy``` package as its subdirectory.

On Linux, if the directory structure is

    |-- BuildingsPy
    |   |-- buildingspy
    |   `-- ...
    |-- modelica-annex60
    |   |-- bin
    |   |-- Annex60
    |   `-- ...

then type
```bash
cd [path_to_your_library]/Annex60
export PYTHONPATH=${PYTHONPATH}:`pwd`/../../BuildingsPy
../bin/runUnitTests.py [-b]
```
The optional flag ```-b``` runs the script in a batch mode. In this mode, no user input is required if the unit test results changed. No changes in the test results will be stored, but warning messages will be written to the console.

On Windows, set the ```PYTHONPATH``` system variable to the directory ```BuildingsPy```. Execute from a dos prompt 
```dos
cd [path_to_your_library]\Annex60
..\bin\runUnitTests.py [-b]
```
The script ```runUnitTests.py``` calls a python script that 

1. creates temporary directories for each processors, 
1. copies the directory ```Annex60``` into these temporary directories,
1. creates run scripts that run all unit tests,
1. runs these unit tests,
1. compares all variables that are plotted by an ```*.mos``` script to reference results that are stored in ```Annex60/Resources/ReferenceResults/[simulator name]/```.
  1. If the results changed by more than 1E-3 absolute or relative error, a warning is written to the console and a plot with the reference results and the new results is shown to the user. Unless the script is run with the ```-b``` flag, the user is asked whether to accept the changes.
  1. If the results are the same, no message will be written to the console.
1. collects the dymola log files from each process,
1. writes the combined log file ```unitTests.log``` in the current directory, and exits with the message 'Unit tests completed successfully.' or with an error message.

If no errors occurred during the unit tests, then the script returns 0. Otherwise, it returns a non-zero exit value.

# How to include models as part of the unit tests

To enable an automatic unit test, a model developer needs to do the following:

1. Provide a Modelica model in the ```Examples``` package.
1. Provide a Modelica script in ```Annex60/Resources/Scripts/Dymola/.../Examples```. This script needs to run the model and it needs to plot results. 
1. Commit to git the new reference results that are generated in ```Annex60/Resources/ReferenceResults/Dymola``` when running the unit tests.

The Modelica script must be in such a way that it can be run from the top-level directory of the _Annex60_ library. See any of the example files that are in the directories ```Examples``` of the library.

Each example model must have an entry of the form
```modelica
model ConservationEquation
  annotation(Diagram, 
    experiment(StopTime=3600.0),
    __Dymola_Commands(file="modelica://Annex60/Resources/Scripts/Dymola/Fluid/Interfaces/Examples/ConservationEquation.mos"
      "Simulate and plot"));
```
The `StopTime` annotation will add the model to the unit tests of OpenModelica.
The `__Dymola_Commands` annotation will add an item to Dymola's pull-down menu. 
The Modelica script needs to contain a plot command that plots model results. Only plotted results will be included in when comparing the new results with reference results. For example, the script to run the unit test for the model ```ConservationEquation``` is as follows:
```
simulateModel("Annex60.Fluid.Interfaces.Examples.ConservationEquation", stopTime=3600, method="dassl", resultFile="ConservationEquation");
createPlot(id = 1,
 position = {15, 10, 709, 467},
 y = {"dyn.Q_flow"},
 range = {0.0, 3600.0, -200.0, 1200.0},
 autoscale = true,
 autoerase = true,
 autoreplot = true,
 description = false,
 grid = true,
 color = true,
 online = false,
 filename = "ConservationEquation.mat",
 leftTitleType = 1,
 bottomTitleType = 1,
 colors = {{0,0,255}});
createPlot(id = 1,
 position = {15, 10, 709, 230},
 y = {"dyn.medium.T", "ste.sta_b.T"},
 range = {0.0, 3600.0, 10.0, 70.0},
 autoscale = true,
 autoerase = true,
 autoreplot = true,
 description = false,
 grid = true,
 color = true,
 online = false,
 subPlot = 2,
 leftTitleType = 1,
 bottomTitleType = 1,
 colors = {{0,0,255}, {255,0,0}});
```
The scripts need to be stored in the sub-directories of ```Annex60/Resources/Scripts/Dymola``` that mirror the library package hierarchy.
For example, for the above script is stored as ```Annex60/Resources/Scripts/Dymola/Fluid/Interfaces/Examples/ConservationEquation.mos``` 

When running the unit tests, all variables and parameters that appear in a plot command as the ```y``` variable will be compared to reference results that are stored in the directory ```Annex60/Resources/ReferenceResults/[simulator name]/```. If a unit test has no reference results, then the user is asked whether reference results should be stored. Also, if the simulation results are different from the reference results, the user is asked whether the new results should become the reference results. If the user accepts the new results, then they will be written to the directory ```Annex60/Resources/ReferenceResults/[simulator name]/```. 

For example, in the above script ```ConservationEquation.mos```, the lines
```
 y = {"dyn.Q_flow"},
...
 y = {"dyn.medium.T", "ste.sta_b.T"},
```
causes the trajectories of these three variables to be compared to values that are stored in ```Annex60/Resources/ReferenceResults/Dymola/Annex60_Fluid_Interfaces_Examples_ConservationEquation.txt```.

Finally, a model developer needs to commit the new reference results to git. This can be done using the command
```bash
   git add Annex60_Fluid_Interfaces_Examples_ConservationEquation.txt
   git commit -m "Added new reference results." Annex60_Fluid_Interfaces_Examples_ConservationEquation.txt
   git push
```
Note that if other reference result files changed because of the new contribution, then these other changes must only be committed if they are intentional and if the reason for the change can be explained. 

_To avoid introducing bugs in the library, do not commit changes that you cannot explain._

