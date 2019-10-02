### Steps for a proper installation
* flash your radio to the latest OpenTX release, (2.2.4 at the time of this writing)
* enable both lua and luac support by checking the relevant options prior to flashing your radio with Companion

![luac_option](https://user-images.githubusercontent.com/30294218/59287407-e30d3f00-8c71-11e9-8e4a-f47b5cbc3ac7.png)

* Copy the contents of the [SD folder](https://github.com/yaapu/FrskyTelemetryScript/tree/master/HORUS/SD) to your radio SD Card.

* Make sure you have the /SOUNDS/yaapu0, SCRIPTS/YAAPU/CFG, SCRIPTS/YAAPU/LIB, SCRIPTS/YAAPU/IMAGES and WIDGETS/Yaapu folders.

**Note: Power cycle the radio to clear widget caches!**

* Follow this [guide](https://github.com/yaapu/FrskyTelemetryScript/wiki/How-to-run-the-Yaapu-script-on-X10-and-X12-as-a-Widget) to setup the script as an OpenTX full screen widget.

* For the script to control the lcd panel backlight a few extra steps are required, please follow this [guide](https://github.com/yaapu/FrskyTelemetryScript/wiki/How-to-enable-lcd-panel-backlight-support-on-X10-and-X12)

* Version 1.8.1 introduces the offline GPS maps functionality, follow this [guide](https://github.com/yaapu/FrskyTelemetryScript/wiki/How-to-configure-the-Mapping-Widget) to download and setup the maps

The script is already compiled and only needs to be copied to the radio SD card. 

The correct folder structure is

- /SCRIPTS/YAAPU/CFG
- /SCRIPTS/YAAPU/IMAGES
- /SCRIPTS/YAAPU/menu.lua
- /SCRIPTS/YAAPU/menu.luac
- /SCRIPTS/YAAPU/LIB/draw.luac
- /SCRIPTS/YAAPU/LIB/reset.luac
- /SCRIPTS/YAAPU/LIB/layout_1.luac
- /SCRIPTS/YAAPU/LIB/hud_1.luac
- /SCRIPTS/YAAPU/LIB/right_1.luac
- /SCRIPTS/YAAPU/LIB/left_1.luac
- /SCRIPTS/YAAPU/LIB/left_m2f_1.luac
- /SCRIPTS/YAAPU/LIB/layout_2.luac
- /SCRIPTS/YAAPU/LIB/hud_2.luac
- /SCRIPTS/YAAPU/LIB/hud_small_2.luac
- /SCRIPTS/YAAPU/LIB/hud_russian_2.luac
- /SCRIPTS/YAAPU/LIB/right_2.luac
- /SCRIPTS/YAAPU/LIB/right_custom_2.luac
- /SCRIPTS/YAAPU/LIB/left_2.luac
- /SCRIPTS/YAAPU/LIB/left_m2f_2.luac
- /SCRIPTS/YAAPU/LIB/copter.luac
- /SCRIPTS/YAAPU/LIB/plane.luac
- /SCRIPTS/YAAPU/LIB/rover.luac
- /SCRIPTS/YAAPU/LIB/copter_px4.luac
- /SCRIPTS/YAAPU/LIB/plane_px4.luac
- /SOUNDS/yaapu0/en
- /SOUNDS/yaapu0/it
- /SOUNDS/yaapu0/fr
- /SOUNDS/yaapu0/de
- /WIDGETS/Yaapu/main.lua
- /WIDGETS/Yaapu/main.luac 


#### Enable OpenTX sensor logging to SD card (optional)

Logging of sensor data (GPS for instance) to your SD card is possible by using the built in OpenTX logging facilitiy, check this [guide](https://github.com/yaapu/FrskyTelemetryScript/wiki/How-to-enable-OpenTX-logging-for-GPS-and-Yaapu-Exported-Sensors) to setup your system. 