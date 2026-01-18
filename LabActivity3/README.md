# Laboratory Activity #3: Working with Sensors

**Description**
A fire detection simulation using temperature and light sensors. When both temperature and brightness exceed thresholds, an alert LED/buzzer activates with rapid blinking.
Hardware Requirements

**Arduino board**
Thermistor (temperature sensor)
Photoresistor (light sensor)
LED and/or buzzer
10kΩ pull-up resistor
Breadboard and jumper wires

**Pin Configuration**

Thermistor: A0
Photoresistor: A2
Alert (LED/Buzzer): Pin 12

**Thresholds**

Temperature: ≥50°C
Brightness: ≥220

**Operation**

Continuously monitors temperature and light levels
Displays readings on Serial Monitor
Activates rapid alert blinking (50ms on/off) when both thresholds exceeded
Uses Steinhart-Hart equation for accurate temperature calculation


