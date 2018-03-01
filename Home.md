|Parameter|Description|Type|ID|Instance|Unit of Measure|Precision|Ratio|Offset|
 |---|---|---|---|---|---|---|---|---|
 |Alt|Altitude from baro. [m]|Custom|0100|1|Meters (m)|1|-|0.0|
 |VSpd|Vertical speed [m/s]|Custom|0110|1|Speed (m/s)|2|-|0.00|
 |Curr|Current as reported by the current sensor [A]|Custom|0200|3|Current (A)|1|-|0.0|
 |VFAS|Voltage from LiPo - either from Mavlink or FAS sensor [V]|Custom|0210|3|Voltage (V)|2|-|0.00|
 |GAlt|Altitude from GPS [m]|Custom|0820|4|Meters (m)|1|-|0.0|
 |GSpd|Ground Speed [m/s]|Custom|0830|4|Speed (kts) - leave as kts|1|-|0.0|
 |Hdg|Compass heading [deg]|Custom|0840|4|Heading (°)|1|-|0|
 |Tmp1|GPS status = ap_sat_visible*10) + ap_fixtype|Custom|0400|5|DegC|0|-|0|
 |Tmp2|Armed Status and Mavlink Messages :- 16 bit value: bit 1: armed - bit 2-5: severity +1 (0 means no message - bit 6-15: number representing a specific text|Custom|0410|5|DegC|0|-|0|
 |Fuel|Current Flight Mode reported by Mavlink|Custom|0600|8|Raw|0|-|0|

