## Problem Statement

Design and implement a PLC-controlled conveyor system using CODESYS and Factory I/O.

The system should start the conveyor when the Start push button is pressed and count the number of boxes passing through a detection sensor. Once five boxes have been detected, the PLC must automatically stop the conveyor and turn ON the Carton Full light.

The system should remain stopped after reaching the required count. A Reset push button must then be used to clear the counter and prepare the system for a new operating cycle. After the reset is completed, the conveyor should be able to start again when the Start push button is pressed.

## Objectives

The objectives of this exercise are to:

* Configure and map digital inputs and outputs between Factory I/O driver and the PLC program.
* Control a conveyor using Start and Reset push buttons.
* Detect moving objects using a sensor in Factory I/O.
* Use a PLC counter to count boxes passing through the sensor.
* Automatically stop the conveyor when the required box count is reached.
* Reset the counter and restart the process for a new production cycle.
