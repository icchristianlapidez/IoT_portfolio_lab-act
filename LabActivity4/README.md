# Laboratory Activity #5: Receiving serial connection using Arduino from Python

**Description**
Advanced temperature monitoring system with non-blocking LED control and serial command interface. Features user-controlled alert stopping via serial input.
Hardware Requirements

**Arduino board**
Thermistor
LED
10kΩ pull-up resistor
Breadboard and jumper wires

**Pin Configuration**

Thermistor: A0
LED: Pin 8

**Operation**

Monitors temperature continuously
When temperature exceeds 50°C, LED starts blinking
User can type "stop" in Serial Monitor to halt blinking
Uses millis() for non-blocking timing