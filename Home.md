Welcome to the olympus-quail wiki!

## How to get Started PC
### Step 1: Download this Stuff:

* Visual Studio Code: https://code.visualstudio.com/ 
   * Also install the PlatformIO IDE extension for it.
   * In the PIO Home Tab go to platforms and install "Atmel SAM"

* Download the "coldflow-config" branch 
   * Copy the feather_m0 folder from olympus-quail\other 
   * replace the feather_m0 folder found in "C:\Users\USRNAME\.platformio\packages\framework-arduinosam\variants"

You should be able to connect to the board, program it, and see the Serial Monitor at this point.
* For live plotting of the data and sending commands through a GUI I used SerialPlot (https://hackaday.io/project/5334-serialplot-realtime-plotting-software)

## Software Install For Quail Mac
​
1. Install visual studio code for mac [here](https://code.visualstudio.com/Download)
2. Install the platformio plugin for visual studio code [here](https://platformio.org/platformio-ide)
3. Clone the quial repo from [here](https://github.com/stanford-ssi/olympus-quail). Currently we are using the coldflow_config branch
4. Replace the variant files that are in `~.platformio/packages/framework-arduinosam/variants/feather_m0/variant.*` with the `olympus_quail/other/feather_m0/variant.cpp` and `olympus_quail/other/feather_m0/variant.h` files that are in the repo.
5. Open the root of olympus_quail as a project in visual studio code