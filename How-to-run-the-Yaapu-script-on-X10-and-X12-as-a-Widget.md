When running the Yaapu script as a widget you need to configure up to 4 full screen telemetry pages, each page will have the Yaapu Widget configured to show different information.
You configure the widget by changing the page option in the widget settings.

Widget valid page options are
1. main screen for single or aggregate view (mandatory)
1. mavlink message history screen  (mandatory)
1. min/max screen for single or aggregate view (optional)
1. main screen for dual battery view (optional)

### Steps

First select the blue theme by following 
[this guide](https://github.com/yaapu/FrskyTelemetryScript/wiki/How-to-setup-the-blue-theme-on-the-X10-and-X12)

from the model page

![X10](https://github.com/yaapu/FrskyTelemetryScript/raw/master/HORUS/IMAGES/horus_wstep1.PNG)

long press [TELE] to enter telemetry page setup

![X10](https://github.com/yaapu/FrskyTelemetryScript/raw/master/HORUS/IMAGES/horus_wstep2.PNG)

short press [ENTER] and use the encoder to change the "Layout" to full screen, confirm with [ENCODER] and press [RTN] to exit from the "Layout" setup

![X10](https://github.com/yaapu/FrskyTelemetryScript/raw/master/HORUS/IMAGES/horus_wstep3.PNG)

uncheck "Top Bar" and "Sliders+Trims"

![X10](https://github.com/yaapu/FrskyTelemetryScript/raw/master/HORUS/IMAGES/horus_wstep4.PNG)

select "Setup widgets" and press [ENCODER], you'll be presented with a full screen empy widget layout

![X10](https://github.com/yaapu/FrskyTelemetryScript/raw/master/HORUS/IMAGES/horus_wstep5.PNG)

short press [ENCODER] to assign a widget to the layout, the first available widget will be shown, "Gauge" in this example

![X10](https://github.com/yaapu/FrskyTelemetryScript/raw/master/HORUS/IMAGES/horus_wstep6.PNG)




then from the model page long press [MDL]

![X10](https://github.com/yaapu/FrskyTelemetryScript/raw/master/HORUS/IMAGES/horus_step1.PNG)

press [PAGE] to select the telemetry page

![X10](https://github.com/yaapu/FrskyTelemetryScript/raw/master/HORUS/IMAGES/horus_step1b.PNG)

run sensor discovery to get the GPS sensor, press [RTN] to go back to model page
