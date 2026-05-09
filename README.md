IoT Motion Detector with Email Alerts

Overview
This project is an IoT-based Motion Detection System that uses a PIR (Passive Infrared) sensor to detect human movement and send instant email alerts to the user. The system is built using NodeMCU ESP8266/ESP32 and is mainly used for home security and smart surveillance applications.

Features
Detects human motion using PIR sensor
Sends instant email alerts
Real-time monitoring system
Wireless communication through Wi-Fi
Low-cost and easy-to-build project
Useful for smart security systems

Components Required
NodeMCU ESP8266 / ESP32
PIR Motion Sensor
Breadboard
Jumper Wires
USB Cable
Wi-Fi Connection
LED/Buzzer (optional)

Software Used
Arduino IDE
ESP8266 Board Package
SMTP Mail Client Library
Embedded C Programming

Working Principle
The PIR sensor continuously monitors nearby movement. When motion is detected, the sensor sends a signal to the NodeMCU. The microcontroller processes the signal and connects to the internet through Wi-Fi. An automatic email alert is then sent to the user indicating that motion has been detected.

Circuit Connections
PIR Sensor Pin
NodeMCU Connection
VCC
3.3V / 5V
GND
GND
OUT
D2

Arduino IDE Setup
Open Arduino IDE.
Install ESP8266 board package.
Install required SMTP Mail Client library.
Select NodeMCU ESP8266 board.
Connect the NodeMCU to the computer.
Upload the program code.

Email Alert Setup
Create a sender email account.
Enable app password/security settings.
Add Wi-Fi SSID and password in the code.
Enter sender and receiver email addresses.
Upload the code to NodeMCU.

Output
Detects motion in real time
Sends automatic email notifications
Can activate LED or buzzer alerts

## Project Video

[Click here to watch video](https://drive.google.com/file/d/1q7KO5FIuB1eSm_kUTLKRI_r6D_qowrWM/view?usp=drivesdk)
