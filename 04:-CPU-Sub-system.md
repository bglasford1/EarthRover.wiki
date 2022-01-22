Since 2005 there has been a boom in CPU development.  The best general purpose small scale CPU by far is the Raspberry Pi.  It solves many of the issues out of the box that had to be engineered by the older technology.  The one thing it is not good at is handling hardware interrupts and real time control.  For this the best solution is the Arduino. 
 
The functions for the Raspberry Pi CPU include:

* Camera Interface
* Web Communications
* Higher Level thought (sunlight map)

The functions for the Arduino CPU include:

* Motor Control
* Obstacle Avoidance
* Orientation
* Distance Detection
* Pan & Tilt Control
* Light Detection

An example project can be found at https://www.instructables.com/id/Mobile-Station-Prototype-for-Environmental-Data-Ca/ 

**1. Connections**

The connections are limited on both the Raspberry Pi and Arduino.  The Arduino Uno pinout with definitions can be found at https://www.circuito.io/blog/arduino-uno-pinout/.  The following is a list of connected devices for each CPU and the method of connection.

Raspberry Pi:

Device | Connection | Pin Assignment
----|----|----
Camera | Dedicated Port | Dedicated Port
Arduino | Serial | USB
LCD | I2C - addr 1 | Pin 27 -  SDA0, Pin 28 - SCL0

Arduino:

Device | Connection | Pin Assignment
----|----|----
Motor Controllers | Serial | Pin PD11 - S1(TX), Pin PD10 - S2(RX)
Sonar Sensors (2) | 4 - data pins | Pins PD4, PD5, PD6, PD7
Pan & Tilts (2) | I2C | Pin A4 - SDA, Pin A5 - SCL
Lidar | I2C | Pin A4 - SDA, Pin A5 - SCL
Orientation Sensor | I2C | Pin A4 - SDA, Pin A5 - SCL
LCD | I2C | Pin A4 - SDA, Pin A5 - SCL
Raspberry Pi | Serial | USB

