### Steps for a proper installation
* flash your radio to the latest OpenTX release, (2.3.5 at the time of this writing)
* enable lua support by checking the relevant options prior to flashing your radio with Companion

![luac_option](https://user-images.githubusercontent.com/30294218/59287407-e30d3f00-8c71-11e9-8e4a-f47b5cbc3ac7.png)

* Copy the contents of the [SD folder](https://github.com/yaapu/HorusMappingWidget/tree/master/HORUS/SD) to your radio SD Card.

* Make sure you have the SCRIPTS/YAAPU/CFG, SCRIPTS/YAAPU/LIB, SCRIPTS/YAAPU/IMAGES and WIDGETS/YaapuMaps folders.

**Note: Power cycle the radio to clear widget caches!**

* Follow this [guide](https://github.com/yaapu/FrskyTelemetryScript/wiki/How-to-run-the-Yaapu-script-on-X10-and-X12-as-a-Widget) to setup the script as an OpenTX full screen widget, at step 6 of "Mandatory steps" select "YaapuMaps" and you should be presented with the Yaapu Mapping widget main screen.

* Follow this [guide](https://github.com/yaapu/FrskyTelemetryScript/wiki/How-to-configure-the-Mapping-Widget) to download and setup the maps

The script is already compiled and only needs to be copied to the radio SD card. 

#### Enable OpenTX sensor logging to SD card (optional)

Logging of sensor data (GPS for instance) to your SD card is possible by using the built in OpenTX logging facilitiy, check this [guide](https://github.com/yaapu/FrskyTelemetryScript/wiki/How-to-enable-OpenTX-logging-for-GPS-and-Yaapu-Exported-Sensors) to setup your system. 