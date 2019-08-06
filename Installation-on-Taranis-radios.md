### Steps for a proper installation
* flash your radio to the latest OpenTX release, (2.2.3 at the time of this writing)
* enable both lua and luac support by checking the relevant options prior to flashing your radio with Companion

![luac_option](https://user-images.githubusercontent.com/30294218/59287407-e30d3f00-8c71-11e9-8e4a-f47b5cbc3ac7.png)

* copy the contents of the [SD folder](https://github.com/yaapu/FrskyTelemetryScript/tree/master/TARANIS/SD) to your radio SD card
* go to the telemetry page on your radio and assign yaapu9 or yaapu7 to a telemetry screen of type "script", more info [here](http://ardupilot.org/copter/docs/common-frsky-telemetry.html#assigning-a-display-script-to-a-screen)

![image](https://user-images.githubusercontent.com/30294218/59289326-1225af80-8c76-11e9-9c39-cbb99ebec9c3.png)

### Which files to use
* For X9D/X9D+ and X9E radios use the yaapu9 script
* For QX7 radios use the yaapu7 script
* For X-Lite radios use the yaapu7

The script is already compiled and only needs to be copied to your radio SD card. 

The correct folder structure for X9 series is

- /MODELS/yaapu/modelname.cfg
- /MODELS/yaapu/modelname_sensors.lua (optional)
- /SCRIPTS/TELEMETRY/yaapu9.lua
- /SCRIPTS/TELEMETRY/yaapu9.luac
- /SCRIPTS/TELEMETRY/yaapu/alt9_view.luac
- /SCRIPTS/TELEMETRY/yaapu/draw9.luac
- /SCRIPTS/TELEMETRY/yaapu/hud9.luac
- /SCRIPTS/TELEMETRY/yaapu/left9.luac
- /SCRIPTS/TELEMETRY/yaapu/left9_m2f.luac
- /SCRIPTS/TELEMETRY/yaapu/menu9.luac 
- /SCRIPTS/TELEMETRY/yaapu/right9.luac 
- /SCRIPTS/TELEMETRY/yaapu/copter.luac
- /SCRIPTS/TELEMETRY/yaapu/copter_px4.luac
- /SCRIPTS/TELEMETRY/yaapu/plane.luac
- /SCRIPTS/TELEMETRY/yaapu/plane_px4.luac
- /SCRIPTS/TELEMETRY/yaapu/rover.luac
- /SOUNDS/yaapu0/en
- /SOUNDS/yaapu0/it
- /SOUNDS/yaapu0/fr
- /SOUNDS/yaapu0/de
 
For QX7 and X-Lite radios the correct folder structure is

- /MODELS/yaapu/modelname.cfg
- /MODELS/yaapu/modelname_sensors.lua (optional)
- /SCRIPTS/TELEMETRY/yaapu7.lua
- /SCRIPTS/TELEMETRY/yaapu7.luac
- /SCRIPTS/TELEMETRY/yaapu/alt7_view.luac
- /SCRIPTS/TELEMETRY/yaapu/draw7.luac
- /SCRIPTS/TELEMETRY/yaapu/hud7.luac
- /SCRIPTS/TELEMETRY/yaapu/left7.luac
- /SCRIPTS/TELEMETRY/yaapu/left7_m2f.luac
- /SCRIPTS/TELEMETRY/yaapu/menu7.luac 
- /SCRIPTS/TELEMETRY/yaapu/right7.luac 
- /SCRIPTS/TELEMETRY/yaapu/copter.luac
- /SCRIPTS/TELEMETRY/yaapu/copter_px4.luac
- /SCRIPTS/TELEMETRY/yaapu/plane.luac
- /SCRIPTS/TELEMETRY/yaapu/plane_px4.luac
- /SCRIPTS/TELEMETRY/yaapu/rover.luac
- /SOUNDS/yaapu0/en
- /SOUNDS/yaapu0/it
- /SOUNDS/yaapu0/fr
- /SOUNDS/yaapu0/de

### Add GPS coordinates to a dedicated telemetry screen

As a last step you might want to add GPS coordinates to a dedicated telemetry screen, follow this [guide](https://github.com/yaapu/FrskyTelemetryScript/wiki/How-to-enable-OpenTX-logging-for-GPS-and-Yaapu-Exported-Sensors) to set it up.

Logging of GPS to your SD card is possible by using the built in OpenTX logging facilitiy, check this [guide](https://github.com/yaapu/FrskyTelemetryScript/wiki/How-to-enable-OpenTX-logging-for-GPS-and-Yaapu-Exported-Sensors) to setup your system. 