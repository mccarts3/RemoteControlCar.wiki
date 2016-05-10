My final project included a circuit for the RC car controller and the actual RC car body.  Because of this, two Arduino Unos were necessary to complete this, with varying sensors and modules accompanying each Arduino circuit.  On the controller, only a joystick module was needed.  On the body of the RC car, a Bluefruit EZ-link module was used to receive data from the controller, an H-bridge and two DC motors were used to control the movement of the car, and LEDs were added as an extra feature to be headlights.

#Controller
#### Joystick Module ($8.14)
The joystick module was actually included in a starter kit that I received, and was one of the first Arduino modules I learned to use.  The joystick is just a simple one similar to that of a Playstation/Xbox controller.  The joystick can measure direction/magnitude in the X and Y direction, as well as detect a click using a pushbutton built into its frame.

![Joystick](http://ecx.images-amazon.com/images/I/51BZVs8DwEL._SY300_.jpg)

As seen above, the joystick runs off 5V power from the Arduino.  Other pins the module uses is a GND pin, a digital pin for the click of the joystick, and two analog pins for X/Y input.  Because this is the only module on the controller, the completed circuit with the Arduino Uno will be shown on the following wiki page.

#Body
#### Bluefruit EZ-Link ($22.50)
The Bluefruit EZ-Link is the core of the body of the RC car.  This bluetooth tool is used to both transmit and receive data using the serial port, and has been built to be as easy-to-use as possible.  The baud rate of this device is configured on the fly depending on the baud rate of whatever is transmitting to it.  

![Bluefruit EZ-Link](https://cdn-learn.adafruit.com/assets/assets/000/019/397/medium800/adafruit_products_1588-00.jpg?1409766208)

This module is capable of both receiving information from another bluetooth device, or transmitting data to another device.  For the purpose of my RC car, I only used it to receive data from the computer based off the joystick module above. The circuit for such a device is easy to set up, but must be set up correctly in order to work.

![Bluefruit Circuit](https://cdn-learn.adafruit.com/assets/assets/000/012/314/medium800/adafruit_products_1588arduino_LRG.jpg?1384803485)

Because of the importance of the Bluefruit EZ-Link, this is the first aspect of the project I completed.  Since this was my first time using Bluetooth in a project, the process to get it working took several hours.  The help page for this module was very effective in teaching how the module works and how to initially test to see that the Bluetooth is working.  The help page can be found under "References" in this wiki.

### DC Motors ($2.95 each)
The DC motors used for the RC car were simple 5V toy DC motors.  These motors were glued to wheels as they were hard to find other ways to connect.  The wires needed to connect the motor to the project were a simple 5V input and a GND wire. 

![DC Motor](https://cdn-shop.adafruit.com/1200x900/711-06.jpg)

Initially, the plan was to use these motors with PWM so that I could output one motor more than the other, thus turning the opposite direction.  After thinking about it, I realized that the motors would be turning conflicting directions since one would be flipped for the other wheel. To combat this issue, I learned of an H-bridge allowing DC motors to move bi-directionally.  

### H-bridge ($3.95)
An H-bridge like the one shown below is used as a motor driver that gives DC motors the ability to move both forward and backward.  On either side of the H-bridge are two output ports that are used to output the actual direction/magnitude of voltage to the DC motor.

![H-bridge](http://www.fut-electronics.com/wp-content/uploads/2015/11/L298N_Motor_Driver_Connections.jpg)

Also included near the front is power input including +5V, +12V, and GND.  To the right of that is where the H-bridge connects to the Arduino. This connection will be outputted in the Arduino code, to the h-bridge, and subsequently the DC motors.  

For my final demo, I removed the H-Bridge because of complications making it work.  I plan on including this feature in my future work with this project.

### Miscellaneous (~$1.00)
My project also included several miscellaneous items that are commonly found or are very cheap.  For instance, the body of my car included two yellow LEDs that acted as headlights.  LEDs allow current in one direction, from the anode to the cathode.  To use the LED safely, I had to use two 270 Ohm Resistors that cost several cents total to produce. This limited the current to the LED so it would not burn out.  Finally, assorted wires were used to connect the entire circuit together. The cost of these wires were also very minimal.

#Total Cost
![](http://i.imgur.com/ckNXGTo.png)

###[Next Page](https://github.com/mccarts3/RemoteControlCar/wiki/B.-The-Controller)