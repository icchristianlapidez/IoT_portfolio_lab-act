# CS-ELECTIVE-3-ACTIVITIES-AND-PROJECTS COSC 111B - CS ELECTIVE 3 (INTERNET OF THINGS) (1st Sem 25-26) Laboratory Activity #6: Bidirectional Control Using Arduino and Python BSCS 4B

**Description**
Bidirectional communication system where physical buttons on Arduino send signals to Python, and Python sends toggle commands back to Arduino.
Hardware Requirements

**Arduino board**
3 LEDs (Red, Green, Blue)
3 push buttons
3 LED resistors (220Ω)
Breadboard and jumper wires

**Pin Configuration**
LEDs:

Red: Pin 7
Green: Pin 6
Blue: Pin 5

Buttons (INPUT_PULLUP):

Button 1 (Red): Pin 12
Button 2 (Green): Pin 11
Button 3 (Blue): Pin 10

**Operation**

Press physical button on Arduino
Arduino sends button event to Python ("R", "G", or "B")
Python receives event and displays it
Python sends toggle command back ("1", "2", or "3")
Arduino toggles corresponding LED

