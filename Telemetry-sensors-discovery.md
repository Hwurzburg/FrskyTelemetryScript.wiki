**Note: Sensor discovery is optional, the script works fine without this extra step**

The script exposes to OpenTX the following variables via the [setTelemetryValue()](https://opentx.gitbooks.io/opentx-2-2-lua-reference-guide/general/setTelemetryValue.html) function, this lets end users use them as regular sensors in OpenTX scripts and functions.

**Note**

These sensors con be logged to the SD card, please check the relevant [section](https://github.com/yaapu/FrskyTelemetryScript/wiki/How-to-enable-OpenTX-logging-for-GPS-and-Yaapu-Exported-Sensors) of the wiki

|Parameter|Description|Type|ID|Instance|Unit of Measure|Precision
 |---|---|---|---|---|---|---|
 |Alt|Altitude [m]|Custom|010F|0|Meters (m)|1|
 |VSpd|Vertical speed [m/s]|Custom|011F|0|Speed (m/s)|2|
 |Curr|Current [A]|Custom|020F|0|Current (A)|1|
 |VFAS|Voltage [V]|Custom|021F|0|Voltage (V)|2|
 |GAlt|GPS Altitude [m]|Custom|082F|0|Meters (m)|1|
 |GSpd|Ground/Air Speed [m/s]|Custom|083F|0|Speed (m/s)|1|
 |Hdg|Compass heading [deg]|Custom|084F|0|Heading (°)|1|
 |Fuel|Remaining batt %|Custom|060F|0|Raw|0|
 |IMUt|IMU temp °C|Custom|041F|0|Temp (°C)|0|
 |ARM|Arming status|Custom|060F|1|Raw|0|

On the Taranis you need to run "discover new sensors" in your model telemetry page to use the sensors in OpenTX, the script has to be running for this to work.
 
On the Horus the procedure is different: you start sensor discovery in the model telemetry page, leave it running and run the Yaapu Script as one time script or as a Widget. Go back to the telemetry page where discovery should still be running and all sensors should have been discovered.
If this does not work sensors can still be created manually in the model telemetry page.

Notes
- the A2 sensor (analog input port) will only be discovered on X4R and X6R receivers.
- sensor values are passed to OpenTX only when the script receives valid telemetry from the rx!

