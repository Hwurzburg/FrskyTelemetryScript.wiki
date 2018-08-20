The script exposes to OpenTX the following variables via the [setTelemetryValue()](https://opentx.gitbooks.io/opentx-2-2-lua-reference-guide/general/setTelemetryValue.html) function

|Parameter|Description|Type|ID|Instance|Unit of Measure|Precision
 |---|---|---|---|---|---|---|
 |Alt|Altitude [m]|Custom|0100|1|Meters (m)|1|
 |VSpd|Vertical speed [m/s]|Custom|011F|0|Speed (m/s)|2|
 |Curr|Current [A]|Custom|020F|0|Current (A)|1|
 |VFAS|Voltage [V]|Custom|021F|0|Voltage (V)|2|
 |GAlt|GPS Altitude [m]|Custom|082F|0|Meters (m)|1|
 |GSpd|Ground Speed [m/s]|Custom|083F|0|Speed (m/s)|1|
 |Hdg|Compass heading [deg]|Custom|084F|0|Heading (°)|1|
 |Fuel|Remaining batt %|Custom|060F|0|Raw|0|
 |IMUt|IMU temperature °C|Custom|041F|0|(°C)|0|
 |ARM|Arming status 0|100|Custom|060F|1|Raw|0|

These variables need to be discovered by running "discover new sensors" in the model telemetry page.

On the Horus the procedure is different: you start sensor discovery in the model telemetry page, leave it running and run the Yaapu Script as usual. Close the script and go back to the telemetry page where discovery should still be running and all sensors should have been discovered. If this does not work sensors can still be created manually in the model telemetry page.

Note: The A2 sensor (analog input port) will only be discovered on X4R and X6R receivers. 