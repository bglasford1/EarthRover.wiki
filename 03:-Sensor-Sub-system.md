The rover shall be able to sense its surroundings.  The surroundings include fixed physical objects and drop-offs.  The surroundings also include the amount of available light to aid recharging, orientation and video feed to aid in navigation.  BTW, to neatly organize wire bundles, wrap them in dental floss.
  
![Sensor Mast](SensorMast.jpeg)

**1. Sonar**

The more complex object detection is detection from a distance.  The detection need only occur in the forward direction.  The distance to the detected object need not be measured for the specific required functionality of this rover.  

There are cheap sonar sensors available.  The measurement angle is 15 degrees.  The range is 2 cm to 4 meters with an accuracy of 3mm.  Given the angle of measurement, this sensor should be on a pan and tilt mast. 

Upon a trigger signal, the sensor sends out eight pulses.  The pulses travel at the speed of sound or 340 m/second which is also 0.034 cm/micro-second.  The time it take a pulse to travel say 20 cm is 20 / 0.034 = 588 micro-seconds.  This time would have to be divided by two since the echo travels out and back.

To start recording, the trigger pin must be low for at least 2 micro-seconds then raised high for at least 10 micro-seconds.  The pulseIn() function is used on the echo pin to check for the pulse to go high then time how long it takes for it to go low.  

Upon testing, it turns out that these sensors do not return stable results.  For the main mast sensor, another technology is required.

**2. Lidar**

A better alternative, although more expensive solution, is Lidar.  Lidar uses a laser or light pulse instead of sound.  Garmin makes two Lidar units, the Lidar-Lite v3 and Lidar-Lite v3HP.  The cost difference is minimal.  The main difference is that the HP version uses less power and is therefore the option of choice.  The cheaper one uses 105mA at idle and 130mA during acquisition.  The HP version uses 65mA at idle and 85mA during acquisition.

The range of the v3HP is 131 feet max with a resolution of 1 cm.  The accuracy is ~2.5 cm at less than 5m and ~10cm for greater than 5m.  The spread of the beam is ~1/2 a degree.  This makes the mapping function very accurate, more accurate than the sonar sensors.  

The units communicate via I2C as well as PWM.  The I2C address by default is 0x62.  There is a 6-wire plug that contains 5v, ground, SDA, SCL, power enable and mode.  The power enable and mode pins are used for PWM, which would not be used in this case.  There should be a 1000uF electrolytic capacitor across the power and ground pins.  The I2C supports 400kHz Fast Mode and operates internally at 3.3v, however it contains an internal level shifter and can run at 5v.   

There is an Arduino library called LIDARLite that makes interfacing easy.  A tutorial can be found at https://learn.sparkfun.com/tutorials/lidar-lite-v3-hookup-guide?_ga=2.191783016.374479072.1587138247-2089817138.1586905452.
 
The basic sensor’s dimensions are 0.8” x 1.9” x 1.6” long.  The mounting holes are 1.08” x 1.15”.  

**3. Pan and Tilt**

The pan and tilt mechanism consists of two micro-servos.  These are connected to the Arduino using a PWM pin.  Pan and tilt mechanisms are used for the camera.  The distance detector uses only the pan servo.  A total of 3 PWM pins are required for both mechanisms.  

Due to the fact that each servo (4 so far) requires two digital pins (4 pins) and the limitations of the Arduino digital pins (14 total, 6 PWM pins), it has been decided to use a PWM driver board.  This board uses I2C so there is no additional pin usage.  The board is addressed by soldering up to 6 solder address bits.  This board comes with a library for ease of coding.  An example of how to use the board is found here: https://learn.adafruit.com/16-channel-pwm-servo-driver.

Given that the Lidar will create a narrow beam map of what is in front of the rover, a tilt servo is being dropped from the design.  The Lidar will only pan right and left.

**4. Drop-off Detection**

To avoid falling down stairs, the rover shall be able to avoid drop-offs.  The detection mechanism is dependent on the speed of the rover.  After a certain speed, a touch sensor will not detect the precipice fast enough.  In this case, a distance sensor must be employed.   

A drop-off sensor is required on each end of the rover.  Upon a drop-off detection, the rover shall immediately stop, cancel any subsequent commands in the command string and report back the situation.  The remainder of the commands in the command sequence are discarded.

The drop-off detectors are run while the rover is moving, looking for a change if distance greater than about 5 cm.
  
**5. Camera**

The camera is the best human environmental awareness tool.  The Raspberry Pi provides a dedicated camera interface as well as software to capture video and still images and send them to the web.  The camera shall be mounted on a pan and tilt mast so the camera can survey the surroundings from a stationary position.  

**6. Light Detection**

The rover shall be able to sense light.  This allows certain behaviors such as light seeking or shadow seeking.  Light seeking behavior allows the rover to effectively recharge the batteries.  Light detection involves tracking the light to the strongest source.  The stronger the sunlight found, the better the ability to charge the batteries.  The light strength is measured via the solar panel voltage.  The light strength is directly related to the solar panel output.  

**7. Time of Day**

The rover shall be able to determine the time of day so it can create a solar map of when and were strong sunlight can be found.  The date/time is maintained by the Raspberry Pi.  

**8. Distance Traveled**

The rover shall be able to determine the distance it has traveled.  This capability is obtained from the wheel encoding contained on the Roboclaw boards.  

**9. WiFi Signal Strength**

WiFi signal strength is determined on the Raspberry Pi.  This is required to override commands that may take the robot beyond control signal range.  To get the WiFi signal strength use the command:

iwconfig wlan0 | grep -i signal

The output would be something like “Link Quality=41/70 Signal level=-69 dBm”

**10. Orientation**

The rover shall be able to determine its absolute orientation.  This is an X-Y-Z orientation determined via an electronic compass.  Orientation is useful for mapping the surrounding.  A 9 degrees of freedom sensor can detect orientation and act as a compass.  The sensor LSM9DS1 was considered, however the algorithms are mind numbingly difficult to get right. The more sensible solution is the more intelligent BNO055 device that produces absolute readings.  This device interfaces using an I2C interface. Arduino libraries of code are available along with a tutorial at Adafruit https://learn.adafruit.com/adafruit-bno055-absolute-orientation-sensor/overview. 

There are many items to be read from the sensor; absolute orientation(Euler vector), absolute orientation(Quaterion), angular velocity vector, acceleration vector, magnetic field strength vector, linear acceleration vector, gravity vector and temperature.  
The device needs to be calibrated.  There is a calibration section on the Adafruit website.  All three sensors need to be calibrated; gyroscope, magnetometer and accelerometer.  A very detailed magnetometer calibration can be found at https://thecavepearlproject.org/2015/05/22/calibrating-any-compass-or-accelerometer-for-arduino/. 
