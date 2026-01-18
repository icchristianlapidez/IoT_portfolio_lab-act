# Laboratory Activity #7 

**Description**
Web-based LED control system using FastAPI. Provides RESTful API endpoints for controlling LEDs and monitoring button presses remotely.
Hardware Requirements

**Arduino board**
3 LEDs (Red, Green, Blue)
3 push buttons (optional)
3 LED resistors (220Ω)
Breadboard and jumper wires

**Pin Configuration**
LEDs:

Red: Pin 7
Green: Pin 6
Blue: Pin 5

Buttons (optional):

Red: Pin 12
Green: Pin 11
Blue: Pin 10

**API Endpoints**
Turn all LEDs ON:
GET http://localhost:8000/led/on
Turn all LEDs OFF:
GET http://localhost:8000/led/off
Toggle specific LED:
GET http://localhost:8000/led/red
GET http://localhost:8000/led/green
GET http://localhost:8000/led/blue
Check button status:
GET http://localhost:8000/button/status
Setup

Install required packages:

    pip install fastapi uvicorn pyserial

Update COM port in lab_act7.py
Upload Arduino sketch
Run FastAPI server:

    uvicorn lab_act7:app --reload



