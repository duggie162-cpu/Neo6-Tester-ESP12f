GPS OLED Tester 

A simple GPS testing sketch that displays real-time GPS data on a 128×64 OLED display. 
Designed for use with a NEO-6M GPS module and an Arduino-compatible board (ESP8266 / ESP32 with SoftwareSerial support).

Features
- Custom boot logo bitmap displayed on startup
- OLED status message (“Warming Up…”) after boot
- Live GPS diagnostics:
- Satellite count
- Fix status
- Latitude & longitude
- Altitude (meters)
- Speed (km/h)
- Serial output for debugging
- Updates display once per second

- Hardware Requirements
Microcontroller (ESP8266, ESP32*, or Arduino-compatible)
NEO-6M GPS module
128×64 I2C OLED display (SSD1306, address 0x3C)
Jumper wires
* Note: ESP32 users may need to replace SoftwareSerial with a hardware serial port.

* Wiring
OLED Display (I2C)
OLED Pin	Board Pin
VCC	3.3V / 5V
GND	GND
SDA	SDA (D2 on ESP8266)
SCL	SCL (D1 on ESP8266)

GPS Module (NEO-6M)
GPS Pin	Board Pin
VCC	3.3V / 5V
GND	GND
TX	GPIO 12
RX	GPIO 13

Libraries Required
- Install the following libraries via the Arduino Library Manager:
- Adafruit GFX Library
- Adafruit SSD1306
- TinyGPS++
- SoftwareSerial (included by default on most platforms)

Display Output
Label	Description
- Sputniks = Number of satellites in view
- See Me?	= GPS fix status
- Lat	= Latitude (6 decimal places)
- Lon	= Longitude (6 decimal places)
- Alt	= Altitude in meters
- Spd	= Speed in km/h

Notes & Tips
First GPS fix may take several minutes set on window sil 
Antenna placement greatly affects performance
No fix indoors is normal
OLED address assumed to be 0x3C
