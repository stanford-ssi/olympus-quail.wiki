Welcome to the olympus-quail wiki!

## How to get Started
### Step 1: Download this Stuff:

* Visual Studio Code: https://code.visualstudio.com/ 
   * Also install the PlatformIO IDE extension for it.
   * In the PIO Home Tab go to platforms and install "Atmel SAM"

* Download the "coldflow-config" branch 
   * Copy the feather_m0 folder from olympus-quail\other 
   * replace the feather_m0 folder found in "C:\Users\USRNAME\.platformio\packages\framework-arduinosam\variants"

You should be able to connect to the board, program it, and see the Serial Monitor at this point.
* For live plotting of the data and sending commands through a GUI I used SerialPlot (https://hackaday.io/project/5334-serialplot-realtime-plotting-software)