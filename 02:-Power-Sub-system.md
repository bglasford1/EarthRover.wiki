The rover shall be autonomous in that it must be self-contained.  The rover must be untethered, therefore it must have its own power supply.  It is desirable to have the rover recharge itself such that it can run for months and simulate the capabilities of the Mars rovers.  

**1. Power Requirements**

There are many varying power requirements in terms of voltage and amperage.  The following table lists each device and its voltage and amperage requirement.

Device | # | Volts | Amps | Total Amps | Notes
----|----|----|----|----|-----
Raspberry Pi Zero | 1 | 5v | 580mA | 600mA | Up to 1A
Arduino Uno | 1 | 5v | 50mA | 50mA | Must be regulated 5v
Roboclaw logic | 2 | 5v | 30mA | 60mA | 
Roboclaw power | 2 | 6-35v |  |  | 
Sonar | 2 | 5v | 15mA | 19mA | <2mA idle, only one active
Lidar | 1 | 5v | 85mA | 85mA | 65mA idle
PWM Driver | 1 | 3-5v logic, 5-6v power | 10mA | 10mA | 5v max for logic, 5-6V power to drive servos (see servos)
Servos | 4 | 5-6V | 120mA | 138mA | 6mA idle, only one active
9-DOF Sensor | 1 | 5v | 60mA | 60mA | 
Camera | 1 | 5v | 200mA | 200mA | Can surge to 250mA
LCD | 2 | 5v | 1mA | 2mA | 
LCD Backpack | 2 | 5v |  |  | 
Motors - No load | 4 | 6-12v | 0.5A | 2A | 	
Motors - Stall | 4 | 6-12v | 20A | 80A	 | 

The motors require their own source and should be combined with the servos.  These both have larger amperage requirements that spike during startup and stall conditions as motors typically do.  Everything else is logic based and should run off a different battery.  The total idle amperage for the logic circuits is ~1A with a surge amperage of 1.4A.  

The power requirements that would be placed on 5v regulator would occur during Raspberry Pi startup.  The total amperage would be approximately 1.2 amps.  This is well within the 2 amp rating of the selected voltage regulator.  Note that the PWM servo driver connects directly to the 6 volt battery pack and not through the regulator.  The regulator is dedicated to electronic components that are more susceptible to power fluctuations.

The actual drive motors are connected directly to the 12v battery pack.  Both power supplies are connected through the on/charge switch. 
 
**2. Batteries**

Untethered operation is best accomplished with batteries.  The batteries should be rechargeable.  The batteries shall be sized such that the robot has plenty of run time yet does not have to spend a large amount of time recharging.  The battery voltage must supply the power to both the motors and the CPUs.  

The motors are isolated from the batteries by two Roboclaw motor controllers which have both power and logic battery needs.  The motor voltage must be isolated from the CPU power to avoid power spikes created by the motors.  The power battery needs a minimum of 6v and maximum of 34v.  The current draw of each Roboclaw controller on the logic battery is 30mA for a total of 60mA. 
 
The servos should also be run off a separate battery as they are motor based.  They require a 5 to 6v source.  The servos run off the logic battery directly.  Only one servo will run at a time.  

All the logic devices require a 5v power source.  The voltage supply must be such that as the voltage drops, the converter can supply a constant 5 volts to the CPUs.  Once the power supply falls to some point below 5 volts, the rover must find a way to recharge the batteries and prepare for an orderly shutdown.  A 5v power regulator will be used.  This will supply 5v even if the voltage drops below 5v.  The voltage level of the battery must be measured on the battery side of the regulator.  

The Arduino can be powered via the Vin pin and requires 9v - 12v.  This means the two battery packs should be 12v.  This is the same requirement as the wall wart adapter.  For now the Arduino should be connected to the Power battery.  

The Raspberry Pi can be powered via a GPIO pin, however unlike the Arduino the voltage must be exactly 5V.  This requires a 5V voltage regulator.  It is best to run the Raspberry Pi off its own battery to reduce voltage spikes.  This battery can be 6V.  Eventually it would be best to convert this battery to a 12V pack and run both the Raspberry Pi and Arduino off the same battery.  

Given the various power requirements; 6V for the Raspberry Pi and 12V for the motors and the Arduino.  This means two battery systems are required.   

**3. Roboclaw Requirements**

For safety reasons, certain precautions are required for the power battery as the motors can act as generators and produce power that can be fed back into the system.  A main power cut-off switch is required from the 12v battery and the Roboclaw controller.  This should be a DPDT switch that also controls the logic power battery.  

A pre-charge resister is required across the power side of the switch to reduce high in-rush current.  This resistor needs to be a 1K resistor.  A diode needs to be placed across the fuse to create a return path for the regenerative voltages.  The logic battery does not need the resistor or diode, but it does require a switch and fuse.  

The other side of the DPDT switch will put the rover in charge mode where an external charger can be attached to charging posts.  The three positions of the switch are then charge/off/run.  

**4. Voltage Regulation**

The selected step up/down voltage regulator from servocity.com can accept voltage inputs from 3V to 30V.  It provides a fixed 5V output +/- 4%.  There is protection against reverse voltage, over-current protection and over-temperature protection.  The current draw should be less than 2 A.  The Raspberry Pi Zero W uses 260mA at idle and 580 mA when stressed.  There will be no USB items attached.   This power is supplied using the 5V and GND pins of the GPIO (pins 2/4 and 6).

 
**5. Recharging**

The rover must be able to recharge itself.  This can either be accomplished via solar cells or a recharging station.  By using solar cells, the rover must be able to sense sunlight.  By using a recharging station, the rover must be able to find its home base and plug into a power outlet.  Recharging stations typically have a beacon that the rover can sense.   

This rover design will utilize a solar cell recharging method.  The solar cells capacity depends on the capacity of the batteries.  The voltage supplied by the solar cells must be more than the voltage supplied by the batteries.  

During initial assembly and check-out the capability exists to charge the rover from a wall wart charger.  There is a switch on the side that toggles the rover between charge and run.  If the switch is in the position towards the LED then it is in the run mode.  To charge there are three screw posts on the other side of the on switch.  The middle one is ground.  The top one is used to charge the small battery pack and the lower one charges the larger battery pack. 

![Side View](SideControl.jpeg)

**6. Sensing Battery Voltage**

Battery voltage of the power battery can be read from the Roboclaw controllers.  Given that the logic feed is regulated, the voltage of the logic battery will be read via an A to D converter on the Arduino.  

The Arduino can only measure from 0 to 5 volts.  To measure the 6 volt battery voltage, two resistors are required to create a voltage divider.  The voltage is measured against a reference voltage.  This is measured at the Arduino 5v pin.  The divider percentage is the voltage across both resistors divided by the voltage across the smaller resistor.  There is a good tutorial at https://startingelectronics.org/articles/arduino/measuring-voltage-with-arduino/. 

**7. Solar Cells**

The solar cells must be able to provide enough charge to charge the rechargeable batteries.  The solar cells should be able to provide some amount of charge in an enclosed house, without direct sunlight.  This is a good area where the robot can learn by exploring and remembering where the solar hot spots are and return to those spots when the power is low.  This is a function of time.  Direct sunlight appears throughout the house for brief periods throughout the day. 
 
Note: The 6v battery may have to be swapped out with a 12v battery so both batteries are 12v to accommodate solar cell charging.  That or two solar panels with different voltages are required.  

Here is an article about solar charging.  https://blog.voltaicsystems.com/solar-charger-tutorial-part-3/ 

**8. Alternative Power Supply**

During the development phase of the project, battery power is not needed to power the rover.  During this time, a 6 volt power converter can be used.  Once a CPU is mounted in the rover, the battery should be utilized and the battery can be recharged with a wall wart.  This simple circuit requires a diode for circuit protection and a switch to switch between external power and battery power.  The input voltage of the alternate power supply should be 0.5 volts higher than the battery voltage due to the power drop across the diode.  
