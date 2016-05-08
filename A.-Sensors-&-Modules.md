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
asdf

### H-bridge ($3.95)
The H-bridge is used 
![H-bridge](http://cdn1.bigcommerce.com/server800/a8995/products/205/images/412/L298StepperController__79861.1342485907.1280.1280.jpg?c=2)

#Total Cost
 *   **Item**      *  **Quantity**  *  **Cost/part**  *  **Total Cost** *
 * Arduino Uno *     2      *    $22.95   *    $45.90   *  
 *  Joystick   *     1      *    $8.14    *    $8.14    *
 *  Bluefruit  *