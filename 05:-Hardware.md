The rover has a central box cavity to contain the sensitive equipment such as electronic boards.  Everything that is not absolutely required to be outside will be located inside the central box.

**1. Wiring**

The wiring diagram is shown below.  It is simple in that most sensors can use the I2C protocol.  The Roboclaw controllers use a serial interface.  The two CPUs connect via a USB wire.  The camera has a dedicated port on the Raspberry Pi.  

![Wiring Diagram](WiringDiagram.jpeg)
 
**1. Inside**

The central box measures 8” x 3.68” x 2.64” high. Underneath the central box is a main beam that the wheel bars are attached to.  This is unusable space.  On either side of the main beam are void spaces that are protected by plating.  These spaces will hold the motor controllers.  The wires from the motors to the motor controllers should be as short as possible.  The two battery packs should be mounted as low as possible.  They are too large to mount in the lower void spaces, therefore they should be mounted on the floor of the central box.  The two remaining large components are the two CPU boards.  They will be mounted on the ceiling of the central box.  Other various boards such as the 9 degree of freedom compass/tilt board will mount within the central box.  

The diagram below shows the approximate location of items.  The metal parts are black.  The components are blue.

![Inside HW](InsideHW.png)

![Inside View](InsideView.jpeg)

![Inside View2](InsideView2.jpeg)

**2. Outside**

The items that mount on the outside of the rover are the items that absolutely require outside mounting.  These include drop-off detectors, sonar mast, camera mast, solar panels and LCD panels.

There are three u-shaped rails mounted to the top, front and back of the central box.  These rails are 1.5” x 1.5” and run the width of the central box.  The drop-off detectors will mount on the front and rear rails looking downward.  The sonar and camera pan and tilt mechanisms will mount on the top rail, one on each side.  The solar panel will mount on the back half of the top of the central box.  The two LCD panels will mount on the front half of the top of the central box.  

The diagram below shows the approximate location of items.  The metal parts are black.  The components are blue.

![Outside HW](OutsideHW.png)

![Outside View](FrontView2.jpeg)

![Side View](SideView.jpeg)
