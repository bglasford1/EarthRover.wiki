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

**2. External Communications**

The rover must be able to communicate with and be controlled by a human.  The main interface will be via web pages.  Physical human interaction is required to load programs, debug programs and start, stop and reset the CPUs.
  
**2.1. Serial Port**

Loading programs involves communicating between a desktop computer and the rover’s CPUs.  This is typically a USB interface.  For the Raspberry Pi this is achieved via SSH wirelessly.  For initial setup, a keyboard/mouse/display was used.  For the Arduino this is achieved via a USB connection.  To avoid taking the rover apart every time a software update is required, USB extension cables are required.  For the Raspberry Pi, a USB hub is used to connect the keyboard, mouse and USB thumb drive simultaneously.  

**2.2. Debugging**

Initial debugging for the Arduino is performed using the serial USB connector and Arduino IDE freeware software.  This type of debugging is useful in the early stages of development.  This interface is also used to load a new program.  

Once the rover is ready to start exploring on its own, a different type of debugging is required.  This debugging is best accomplished via information written to an on-board LCD along with data written to the web pages.

**2.3. LCD**

The best LCD is a serial LCD.  The interface to these LCDs is via data lines that accept commands and data.  For both the Arduino and Raspberry Pi, there are HATs that are daughter boards that snap to the top of the CPU board.  Since the boards are contained within the robot core, an extension cable is required to locate the two LCD screens outside the core.

An LCD board has too many data lines required to drive the display.  As a result there is a way to use the I2C protocol to drive the display with a backpack board.  This setup is described at https://learn.adafruit.com/i2c-spi-lcd-backpack/overview. This configuration can be used by both the Arduino and the Raspberry Pi.  There are libraries that make this easy to code.  

The Arduino will have multiple I2C devices and the LCD will have to be jumped to provide an address other than zero.  The Raspberry Pi will use address zero.  The address is changed by physically jumpering the board.  To give the LCD an address of 1, solder the A0 jumper.  The code then needs the following line of code: LiquidCrystal lcd(1);

**3. Raspberry Pi**

The Raspberry Pi can be thought of as the big brain.  It solves the following problems out of the box: serial interface, bluetooth, USB interface, WiFi, disk space, timers, memory plus many more.  It provides a very small footprint.  

The on-board RAM for a Raspberry Pi 4 is either 1, 2 or 4 GB.  The on-board disk space is dependent on the size of the Micro SD card installed.  A dedicated attached camera can be installed.  

Initially the old Raspberry Pi 3 that was used as a weather station will be repurposed for use on the rover.  

**3.1 Battery**

The Raspberry Pi requires a 5V DC power supply, 3A via a USB port or the GPIO pins or via wall wart.  The typical bare-board power draw is 600 mA with a max of 1.2 A.  For the rover, the battery pack should be attached to pins 2 (+5V) and 6.  For the modern Pi you would need at least 6 AA batteries.  The better solution is to get a lithium ion battery Pi HAT to power the Pi and another rechargeable battery for the rest of the robot.  The Pi HAT power supply will act as an uninterruptible power supply to perform an orderly shutdown if the main battery fails.  Possible battery solutions include: MakerFocus Battery pack and UPS, PiJuice HAT, Kuman Lithium Battery Pack, etal.  Initially a backup battery for the Raspberry Pi will not be utilized.

**3.2 Camera**

The camera to use is the one that is compatible with the Raspberry Pi and plugs directly into its own port.  There is a loadable software package that controls it, no software to write.  It has been decided to use a camera with Infra-Red technology so pictures can be captured in the dark.   

**3.3 Web Communications**

Web communications is accomplished via the WiFi interface and a web page.  The details of this design is defined in the Software section.  

**4. Arduino**

The Arduino can be thought of as the small brain providing lower level connections to the sensors without much thought or planning involved. The Arduino is an open source real time micro controller complete with A-to-D and D-to-A converters, built in RAM, serial port, external interrupts, PWM, plus timers.  The Uno has 14 digital I/O pins, 6 analog inputs, one USB connection, and an ICSP header.  Version 3 of the Uno has 2KB of SRAM and 1KB of EEPROM.  

**4.1 Battery**

The Arduino is a low power CPU that is very flexible.  The minimum requirements is 5V and a nominal current of 50mA.  A full power draw depends on how many sensors are being powered.

**4.2 Data Capture**

It is best to have to Arduino drive the sensors and capture data because the Arduino has built in ADC capabilities.  The captured data should then be transferred to the Raspberry Pi for consideration and transmission.  
