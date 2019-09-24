GPS coordinates are managed by OpenTX as a sensor discovered in the telemetry page.

![screenshot_x9d+_19-08-06_23-01-43](https://user-images.githubusercontent.com/30294218/62577009-4e544580-b89e-11e9-8f72-9ffca1f3dbbd.png)

**Note**

_The GPS sensor is sent by ardupilot and is not [created](https://github.com/yaapu/FrskyTelemetryScript/wiki/Telemetry-sensors-discovery) by the yaapu script, this implies that GPS coordinates are available even when the yaapu scripts are not running_ 

GPS coordinates can be shown in a dedicated telemetry screen while the yaapu script is running in another one.

By configuring the yaapu script to run on screen1 we can, for instance, select screen2 to display GPS coordinates

![screenshot_x9d+_19-08-06_22-58-36](https://user-images.githubusercontent.com/30294218/62577021-5318f980-b89e-11e9-9297-ce08d78bb3ff.png)

You can toggle from one screen to the others by short pressing the [PAGE] button

![screenshot_x9d+_19-08-06_22-57-40](https://user-images.githubusercontent.com/30294218/62577037-5b713480-b89e-11e9-9af7-b8b4b2552ba3.png)

GPS coordinated are usually shown in NMEA format

![screenshot_x9d+_19-08-06_23-09-50](https://user-images.githubusercontent.com/30294218/62577567-814b0900-b89f-11e9-8b59-a7e57619b3b2.png)

![screenshot_x9d+_19-08-06_23-10-45](https://user-images.githubusercontent.com/30294218/62577554-77c1a100-b89f-11e9-943d-6da15659e70d.png)

To have greater precision in the displayed coordinates choose the DMS format in the OpenTX radio config

![screenshot_x9d+_19-08-06_23-10-03](https://user-images.githubusercontent.com/30294218/62577558-7b552800-b89f-11e9-87da-a8e5b63b1af3.png)

![screenshot_x9d+_19-08-06_22-57-40](https://user-images.githubusercontent.com/30294218/62577037-5b713480-b89e-11e9-9af7-b8b4b2552ba3.png)

### Logginf GPS to the SD card

GPS coordinates can be logged to the SD card by leveraging [OpenTX logging system](https://github.com/yaapu/FrskyTelemetryScript/wiki/How-to-enable-OpenTX-logging-for-GPS-and-Yaapu-Exported-Sensors). Just remenber to enable logging for the GPS sensor.

![screenshot_x9d+_19-08-06_23-16-00](https://user-images.githubusercontent.com/30294218/62577898-3251a380-b8a0-11e9-9d49-923d8aa93ab5.png)

