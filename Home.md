**Note: OpenTX 2.3.5 on X9D/X9D+ has a bug in handling the exit key press events: it will always quit the telemetry script!**

This is the home of the Yaapu Telemetry Script project, a [LUA](https://www.lua.org/about.html) telemetry script for the Frsky Horus and Taranis radios using the ArduPilot frsky passthru telemetry protocol.

**Note: the latest pre-release versions are downloadable from the [releases](https://github.com/yaapu/FrskyTelemetryScript/releases) section** 

![X10](https://github.com/yaapu/FrskyTelemetryScript/raw/master/HORUS/IMAGES/x10.png)

![X9D](https://github.com/yaapu/FrskyTelemetryScript/raw/master/TARANIS/IMAGES/x9d.png)

![X7](https://github.com/yaapu/FrskyTelemetryScript/raw/master/TARANIS/IMAGES/x7.png)


The supported radios are:
- Taranis X9D(+) and QX7 on OpenTX 2.2.2 or greater
- X-Lite on OpenTX 2.2.2 or greater (by using the QX7 version)
- Horus X10 and X12 on OpenTX 2.2.2 or greater
- Jumper T16 on JumperTX 2.2.3 or greater (by using the Horus version)

Here you'll find
- a **Telemetry** script for the Taranis radios: X9D,QX7 and X-Lite ([changelog](https://github.com/yaapu/FrskyTelemetryScript/raw/master/taranis-changelog.txt))
- a **Widget** for the Frsky Horus radios: X10/S and X12 and for Jumper T16 ([changelog](https://github.com/yaapu/FrskyTelemetryScript/raw/master/horus-changelog.txt))


both support all of the telemetry DIY 0x5000 packets sent by ardupilot’s [frsky passthrough protocol library](https://github.com/ArduPilot/ardupilot/tree/master/libraries/AP_Frsky_Telem)

The script is also compatible with the excellent [MavlinkToPassthru](https://github.com/zs6buj/MavlinkToPassthru) converter firmware by Eric Stockenstrom

Requires [OpenTX 2.2.x](http://www.open-tx.org/) and a recent release of [ArduPilot](http://ardupilot.org/ardupilot/index.html).
## Index
 - [display layout](https://github.com/yaapu/FrskyTelemetryScript#display-layout)
 - [features](https://github.com/yaapu/FrskyTelemetryScript#features)
 - [advanced features](https://github.com/yaapu/FrskyTelemetryScript#advanced-features)
 - [sensor discovery](https://github.com/yaapu/FrskyTelemetryScript/wiki/Telemetry-sensors-discovery)
 - [supported flight modes](https://github.com/yaapu/FrskyTelemetryScript#supported-flight-modes)
 - [voltage sources](https://github.com/yaapu/FrskyTelemetryScript#voltage-sources)
 - [supported battery configurations](https://github.com/yaapu/FrskyTelemetryScript/wiki/Supported-battery-configurations)
 - [cell count detection](https://github.com/yaapu/FrskyTelemetryScript#cell-count-detection)
 - [airspeed vs groundspeed](https://github.com/yaapu/FrskyTelemetryScript#airspeed-vs-groundspeed)
 - [alerts](https://github.com/yaapu/FrskyTelemetryScript#alerts)
 - [telemetry reset](https://github.com/yaapu/FrskyTelemetryScript#telemetry-reset)
 - [script timing and update rates](https://github.com/yaapu/FrskyTelemetryScript#script-timing-and-update-rates)
 - [configuration](https://github.com/yaapu/FrskyTelemetryScript#configuration)
 - [ardupilot configuration](https://github.com/yaapu/FrskyTelemetryScript#ardupilot-configuration)
 - [installation on Taranis](https://github.com/yaapu/FrskyTelemetryScript/wiki/Installation-on-Taranis-radios)
 - [installation on Horus](https://github.com/yaapu/FrskyTelemetryScript#installation-on-horus)
 - [sound files customization](https://github.com/yaapu/FrskyTelemetryScript#sound-files-customization)
 - [compilation](https://github.com/yaapu/FrskyTelemetryScript#compilation)
 - [hardware requirements](https://github.com/yaapu/FrskyTelemetryScript#hardware-requirements)
 - [support and troubleshooting](https://github.com/yaapu/FrskyTelemetryScript#support-and-troubleshooting)
 - [credits](https://github.com/yaapu/FrskyTelemetryScript#credits)
 