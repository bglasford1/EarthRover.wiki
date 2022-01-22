The rover shall be autonomous in that it must be self-contained.  The rover must be untethered, therefore it must have its own power supply.  It is desirable to have the rover recharge itself such that it can run for months and simulate the capabilities of the Mars rovers.  

**1. Power Requirements**

There are many varying power requirements in terms of voltage and amperage.  The following table lists each device and its voltage and amperage requirement.

Device | # | Volts | Amps | Total Amps | Notes
----|----|----|----|----|-----
Raspberry Pi 3 | 1 | 5v | 600mA | 600mA | Up to 1A
Arduino Uno | 1 | 5v | 50mA | 50mA | Must be regulated 5v
Roboclaw logic | 2 | 5v | 30mA | 60mA | 
Roboclaw power | 2 | 6-35v |  |  | 
Sonar | 2 | 5v | 15mA | 19mA | <2mA idle, only one active
Lidar | 1 | 5v | 85mA | 85mA | 65mA idle
PWM Driver | 1 | "3-5v logic |  |  | 
5-6v power" | 10mA | 10mA | 5v max for logic, 5-6V power to drive servos (see servos)
Servos | 4 | 5-6V | 120mA | 138mA | 6mA idle, only one active
9-DOF Sensor | 1 | 5v | 60mA | 60mA | 
Camera | 1 | 5v	200mA | 200mA | Can surge to 250mA
LCD | 2 | 5v | 1mA | 2mA | 
LCD Backpack | 2 | 5v |  |  | 
Motors - No load | 4 | 6-12v | 0.5A | "2A | 	
Motors - Stall | 4 | 6-12v | 20A | 80A	 | 