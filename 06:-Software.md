The rover shall be programmed with commands similar to the Mars rovers in that a command is given and the rover carries out the command.  The command may be to travel ten feet then stop.  During a command such as this, the rover needs to perform life saving maneuvers such as obstacle avoidance.  

**1. Commands**

Various commands are available at two different levels; the operator to the big brain and the big brain to the small brain.  The operator sends higher level functions to the big brain which then may require multiple lower level functions to be sent to the small brain.
 
**2. Higher Level Commands**

The higher level commands consist of actions to perform such as movement commands. These commands would mimic the interactions used with a Mars rover.  Commands can be stacked up and sent as a block.  A typical command might be to rotate right, move forward 3 feet and then scan forward.  The commands are simple two letter ASCII followed by data.  The list is comma separated.  The following table lists the commands.

Command | Mnemonic | Data | Return Data
----|----|----|----
Move Forward | MF | Distance “, speed % | None
Move Backward | MB | Distance ", speed % | None
Rotate Right | RR | Degrees | None
Rotate Left | RL | Degrees | None
Read Lidar Map | LM | None | Lidar Map
Center Camera | CC | None | None
Capture Image | CI | None | None (image in “static”)
Rotate Camera Right | CR | Degrees | None
Rotate Camera Left | CL | Degrees | None
Tilt Camera Up | CU | Degrees | None
Tilt Camera Down | CD | Degrees | None
Situational Awareness | SA | None | Compass, Tilt, Drop-off, Power, Temperature Data
Situational Imaging | SI | None | Lidar Map, Camera Image
Read Compass | OD | None | Degrees (0-360)
Read Tilt Data | TD | None | X/Y/Z data
Read Drop-off Data | DD | None | Front/Rear Distance
Read Power Data | PD | None | Solar/Power/Logic Voltages
Read Temperatures | TE | None | Orient/Robo-A/Robo-B
