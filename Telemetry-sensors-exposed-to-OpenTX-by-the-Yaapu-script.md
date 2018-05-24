The script exposes to OpenTX the following variables via the [setTelemetryValue()](https://opentx.gitbooks.io/opentx-2-2-lua-reference-guide/general/setTelemetryValue.html) function

|Parameter|Description|Type|ID|Instance|Unit of Measure|Precision
 |---|---|---|---|---|---|---|
 |Alt|Altitude [m]|Custom|0100|1|Meters (m)|1|
 |VSpd|Vertical speed [m/s]|Custom|0110|1|Speed (m/s)|2|
 |Curr|Current [A]|Custom|0200|3|Current (A)|1|
 |VFAS|Voltage [V]|Custom|0210|3|Voltage (V)|2|
 |GAlt|GPS Altitude [m]|Custom|0820|4|Meters (m)|1|
 |GSpd|Ground Speed [m/s]|Custom|0830|4|Speed (m/s)|1|
 |Hdg|Compass heading [deg]|Custom|0840|4|Heading (°)|1|
 |Tmp1|Flight mode|Custom|0410|5|DegC|0|
 |Tmp2|GPS status = sats*10 + fixtype|Custom|0400|5|DegC|0|
 |Fuel|Remaining batt %|Custom|0600|0|Raw|0|

These variables need to be discovered by running "discover new sensors" in the model telemetry page.

On the Horus the procedure is different: you start sensor discovery in the model telemetry page, leave it running and run the Yaapu Script as usual. Close the script and go back to the telemetry page where discovery should still be running and all sensors should have been discovered. If this does not work sensors can still be created manually in the model telemetry page.

Note: The A2 sensor (analog input port) will only be discovered on X4R and X6R receivers.

 ![X10 sensors](https://github.com/yaapu/FrskyTelemetryScript/raw/master/HORUS/IMAGES/x10sensors.png)
 