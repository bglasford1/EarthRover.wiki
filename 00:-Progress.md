The build sequence needs to be taken one step at a time.  Start with the basic platform and add capability in a sequence that makes sense.  The system should start with the chassis and add sensors and sub-systems until a complete rover is completed.  The following list is the sequence of hardware and capabilities that should be added in the order specified.

**Basic Rover Chassis** - This includes the basic platform kit plus motors, motor controllers and Arduino.  The tests involve implementing basic motor control commands and distance traveled.

1. Assemble Rover along with new rear motors —> Complete
2. Install Power battery. —> Complete
3. Install Logic battery. —> Complete
4. Install Power Regulator. —> Complete
5. Install switch and charge posts. —> Complete
6. Install power and ground panel.  —> Complete
7. Implement Arduino command: 18 —> Complete
8. Install Roboclaws —> Complete
9. Install Arduino —> Complete
10. Implement Roboclaw Arduino commands: 5-8, 16, 25-26 —> Complete

**Arduino LCD** - This includes an LCD backpack and Arduino jumpers.  This allows the ability for the Arduino to provide internal status while operating.

1. Install Arduino LCD. —> Complete
2. Implement Arduino output to LCD —> Complete

**Collision Avoidance** - This includes one of the pan and tilt masts plus all the sonar sensors.  New capabilities include drop off sensing and obstacle sensing.

1. Install drop-off sonar sensors. —> Complete
2. Implement sensor Arduino commands: 19-20 —> Complete

**Orientation** - This includes the orientation/compass sensor.  New capabilities include compass heading and rover orientation.

1. Install orientation/compass sensor. —> Complete
2. Implement orientation/compass Arduino commands: 9, 21-24 —> Complete

**Lidar** - Generate distance map.

1. Install pan mast —> Complete
2. Implement pan Arduino command: 13-14 —> Complete
3. Install pan and tilt mast —> Complete
4. Install PWM Board. —> Complete
5. Install Lidar sensor —> Complete
6. Implement Read Lidar Arduino Command: 15 —> Complete
7. Implement map generation on Raspberry Pi —> Complete

**Raspberry Pi** - This includes that Raspberry Pi plus LCD output display.  Develop the interface between Raspberry Pi and Arduino.

1. Install Raspberry Pi —> 
2. Install Raspberry Pi LCD —> Complete
3. Implement Raspberry Pi LCD interface —> Complete
4. Implement Raspberry Pi commands: MF, MB, RR, RL, RO, RS, TD, RD, RP —> Complete
5. Implement initial Web Interface to send commands —> Complete
6. Implement ability to chain commands —> Complete
7. Implement status page as main page —> Complete

**Camera** - This includes the camera and pan/tilt mast.  This allows the ability to provide video display. 
 
1. Install pan and tilt mast —> Complete
2. Implement pan and tilt Arduino commands: 10-12 —> Complete
3. Install Camera. —> Complete
4. Implement Raspberry Pi commands: CC, CR, CL, CU, CD —> Complete

**Full Power Sub-System** - This includes the solar panel which doubles as a light sensor.  New capabilities include sensing sunlight and solar charging behavior.

1. Connect logic voltage to Arduino pin —> Complete
2. Implement Arduino command: 17 —> Complete
3. Install Solar panel ->
4. Implement Arduino command: 18 -> 
