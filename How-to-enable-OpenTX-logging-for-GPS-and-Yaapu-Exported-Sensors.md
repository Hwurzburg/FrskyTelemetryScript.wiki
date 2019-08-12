By using the yaapu telemetry script or widget a number of sensors can be [discovered](https://github.com/yaapu/FrskyTelemetryScript/wiki/Telemetry-sensors-discovery) by OpenTX.

Even if the sensors are created by the yaapu script/widget they are treated by OpenTX as regular sensors and therefore can be logged to the SD card.

Logging has to be enabled for each sensor, the easiest way is to use companion

![image](https://user-images.githubusercontent.com/30294218/62578527-a5a7e500-b8a1-11e9-8513-a03960293c0d.png)

After configuring the sensors, logging has to be enabled in OpenTX as well:

* Go to Special Function page
* Set a switch to start the log
* Select function “SD Logs”
* Choose how often you want to log the data. (1 or 2 seconds is usually enough)

![screenshot_x9d+_19-08-06_23-31-57](https://user-images.githubusercontent.com/30294218/62578848-7776d500-b8a2-11e9-9ceb-898e56ac104d.png)

or in companion

![image](https://user-images.githubusercontent.com/30294218/62578953-befd6100-b8a2-11e9-871d-0b89dce42095.png)

The log file will be created in the LOGS folder with a name like 'model'-'date'.csv

Log files can be "replayed" in companion by using the log viewer

![image](https://user-images.githubusercontent.com/30294218/62579203-6f6b6500-b8a3-11e9-8f6d-e15ca1c01785.png)
