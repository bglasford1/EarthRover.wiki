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

![Brains](TheBrains.jpeg)

An example project can be found at https://www.instructables.com/id/Mobile-Station-Prototype-for-Environmental-Data-Ca/ 

**1. Connections**

The connections are limited on both the Raspberry Pi and Arduino.  The Arduino Uno pinout with definitions can be found at https://www.circuito.io/blog/arduino-uno-pinout/.  The following is a list of connected devices for each CPU and the method of connection.

Raspberry Pi:

Device | Connection | Pin Assignment
----|----|----
Camera | Dedicated Port | Dedicated Port
Arduino | Serial | USB
LCD | I2C - addr 1 | Pin 27 -  SDA0, Pin 28 - SCL0
Power | GPIO Pins | Pin 2 - 5V, Pin 6 - Ground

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
Power | Pins | VIN, GND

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

The initial testing was performed with an old Raspberry Pi 3.  Due to pandemic limitations and a bit of common sense, the configuration has been modified to use a Raspberry Pi Zero.  The Zero is less than half the size, but has the required interfaces; the camera I/F, the 40-pin GPIO I/F, a USB port and WIFI.  The on-board RAM for a Raspberry Pi Zero W is 0.5 GB.  The on-board disk space is dependent on the size of the Micro SD card installed.  

**3.1 Battery**

The Raspberry Pi requires a 5V DC power supply, 3A via a USB port or the GPIO pins or via wall wart.  The maximum power draw is 580 mA with a max of 1.2 A.  For the rover, the battery pack should be attached to pins 2 (+5V) and 6 (GND).  For the modern Pi you would need at least 6 AA batteries.  The better solution is to get a lithium ion battery Pi HAT to power the Pi and another rechargeable battery for the rest of the robot.  The Pi HAT power supply will act as an uninterruptible power supply to perform an orderly shutdown if the main battery fails.  Possible battery solutions include: MakerFocus Battery pack and UPS, PiJuice HAT, Kuman Lithium Battery Pack, etal.  Initially a backup battery for the Raspberry Pi will not be utilized.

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

**5. Sensor Communication**

There are two built-in communications mechanisms to consider; SPI and I2C (Inter-Integrated Circuits).  SPI is faster but limited to two connected slaves.  I2C can have any number of slaves as long as they have a unique address.  I2C also has a two wire hook-up versus the SPI which is very connection intensive.  I2C is a short distance protocol which is the case for this project.  I2C will be employed in the internals of the rover.  

The two I2C wires require pull-up resistors.  Use 2K resistors for the fast speed setting, about 400kbps and 10K resistors for the slow speed setting of 10kbps.  The slower speed should be used as it is probably more reliable and not much data is being passed.  All the devices must use the same voltage. 

Each I2C slave requires a unique address.  The following table lists the I2C devices connected to the Arduino and their assigned addresses.

Device | Address | Notes
----|----|----
Lidar | 0x62 | Device will not respond to all call.
Servo Driver | 0x40 | 6 additional address pins if chaining these together.
Orientation Sensor | 0x28 | If ADR pin connected to 3v, address is 0x29.
LCD | 0x70 | 3 additional address pins if using multiple LCDs.

I2C is a synchronous protocol that has a clock signal line and a data line.  One device is the master and one is a slave.  There can be many slaves.  In this case the Arduino should be the master because it communicates with all the sensors as well as the Raspberry Pi.  The master generates the clock and initiates communications with the slaves.  The protocol is a multi-master bus, however the Wire library does not support this.  The protocol involves the sending of bytes.  The first byte is the slave address followed by a data byte.  Most of this is abstracted by the Wire library. 

Wire.begin(address) initializes the Wire library.  The master does not provide an address.  Each transaction of data starts with Wire.beginTransmission(address) and ends with Wire.endTransmission().  Within this transaction you use Wire.write(data) Wire.read() and Wire.requestFrom(address, # of bytes).  Wire.read() is used to read a byte of data.  Wire.write() is used to write data.  A slave writes data when the master performs a requestFrom() call.  A master writes data to the slave between beginTransmission and endTransmission calls.  Data can be written as a string, a number or a series of bytes.  Wire.onRequest() is used by a slave to set up a function to be called when a master requests data via the Wire.requestFrom() call.  The Wire.onReceive() is used by the master to set up a function to be called when the slave sends data.  

If I2C is used as the protocol between the Raspberry Pi and the Arduino  then the Pi can only be a master and this will not work.  For this interface, a simple serial connection will be used.  

**6. Raspberry Pi to Arduino Communication**

A simple serial communications mechanism is used to communicate between the two computers.  One option is to connect the Arduino UART, the Tx and Rx pins 0 and 1 with the Raspberry Pi UART, pins 8 and 10.  A level converter should be used for safety.  This turned out to be unreliable.  Instead a simple USB to USB connection is used.  

A good tutorial is https://roboticsbackend.com/raspberry-pi-arduino-serial-communication/. 

Software wise the Arduino is read to go.  To configure the Raspberry Pi, first load the pyserial library using > pip install pyserial.  The Pi needs to know what the device name is.  It should be /dev/ttyACM0 set to a baud rate of 9600.  
Arduino code is simple.  Setup using the command Serial.begin(9600).  Then send something using the command Serial.println(“Hello”).  
