The body of the remote control car was exponentially harder than the controller circuit.  Not only were there more modules, but I had to expand the data to take care of several different things in the circuit.  As shown previously, the individual circuits were somewhat simple.  Combining them in the physical circuit was not that difficult.  Since I had never used an H-Bridge before, that was the only real challenge besides cable management.

![RC body circuit](http://i.imgur.com/03piekn.png)

For this circuit, the input will obviously be the Bluefruit EZ-Link.  Following the tutorial listed on the References page, I was able to confirm a connection between my computer and the module when it was powered up.  This simple test was merely a formality, and I encountered several problems trying to read/decipher the data sent by the controller later in my project.

Some of the outputs for this circuit include two distinct LEDs using pins 4 and 7 on the Arduino Uno.  The other outputs are the 6 and 11 PWM pins for controlling the two DC motors via the H-bridge.  Despite having 4 outputs, the Bluefruit EZ-Link only had to receive one byte of information to control the circuit.  An int called driveState (like the controller code) was read by the Bluetooth via the Serial port. Whether or not this number was greater than 10 determined if the joystick had been clicked and the ledState variable needed to be changed.  From there, method calls for both the LEDs and motors outputted the correct information.

    //Read bluetooth values
    driveState = (int)Serial.read();
  
    if(driveState >= 10)
      ledState = !ledState;
  
    outputLEDs(ledState);
    outputMotors(driveState%10);

This snippet of code was written and revised by me to make it as efficient as possible.  At first, I had a while loop cycling continuously until a byte was sent that indicated the start of a packet being sent to the Bluetooth module.  Finally, I got this down to one byte being sent/read, eliminating need for packet control and delays in reading values. 

The LEDs were one of the easiest part of this project to get working.  Using a boolean value for the ledState, the LEDs would be switched on/off.  This method only took a minimum amount of time (~30 mins) debugging to work properly.  The entire LED output method is below:

    void outputLEDs(bool s) {
      if(s) {
        digitalWrite(led1, HIGH);
        digitalWrite(led2, HIGH);
      }
      else {
        digitalWrite(led1, LOW);
        digitalWrite(led2, LOW);
      } 
    }

The motors on the other hand were much more difficult.  These values weren't boolean on/off. Instead, once the values were being read and being sent to the motors, a lot of fine-tuning and debugging was spent to make the motors move how I actually wanted.  The motors were not moving exactly how I wanted at first, but at least were moving. Many hours were spent modifying the code and the car so that the motors would output consistently and at the correct speed/direction.  Finally, the completed code for the motor output was finished.

    void outputMotors(int s) {
      if(s == 0) {                // No movement
        analogWrite(lmotor, 0);
        analogWrite(rmotor, 0);
      } else if(s == 1) {         // Turn left
        analogWrite(lmotor, 75);
        analogWrite(rmotor, 255);
      } else if(s == 2) {         // Move forward
        analogWrite(lmotor, 255);
        analogWrite(rmotor, 255);
      } else if(s == 3) {         // Turn right
        analogWrite(lmotor, 255);
        analogWrite(rmotor, 75);
      } else {
        analogWrite(lmotor, 0);
        analogWrite(rmotor, 0);
      }
    }

The finished circuit and body of the RC car is shown below:

*Picture of finished circuit here?*

The entire code for the RC body circuit can be found [here](https://github.com/mccarts3/RemoteControlCar/blob/master/RCbody/RCbody.ino).

###[Next Page](https://github.com/mccarts3/RemoteControlCar/wiki/D.-Results-&-Issues)