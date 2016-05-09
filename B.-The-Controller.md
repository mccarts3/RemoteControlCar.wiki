The controller was the easiest part of my project to build.  There is only one joystick module that can be connected directly to the Arduino Uno using 5 wires.  A quick search online gave me the diagram needed to start reading data from the two analog and one digital pin.

![Circuit for the controller](http://i.imgur.com/d74OaUy.png)

I had actually messed around with this module previously, and had worked on using the X/Y data to determine direction states.  Initially, I had the idea of actually using this joystick to make my own game controller.  The player in the game would move in the direction the joystick was pointing, and this was directly applicable to my final project.  Now, the RC car would move based off the direction the joystick was pointing. 

The easiest way to do this I thought was to determine states based off the X/Y direction of the joystick.  The car could not move, which I determined to be State 0.  The car could also move forward or backward, and could do so while turning left or right.  This was accomplished by the following block of code:

    x = analogRead(JSx);
    y = analogRead(JSy);

    bool left = x < 450;
    bool right = x > 520;
    bool forward = y > 520;
    bool back = y < 450;
    bool clicked = !digitalRead(JSClick);

With these boolean values, we knew which direction in the X plane the joystick was, as well as the Y plane.  These tests did not contradict each other, but could both be false. This meant that the RC car was not moving.  Now, I simply had to determine the exact state, and then send that state via the Serial port to the bluetooth on the RC car.  I wrote a method that accomplished all those tasks, and then some.  

    //Serial write for motor state
    writeMotorState(forward, back, left, right, clicked);

writeMotorState() did this, while also accounting for whether or not the joystick was clicked.  Once the direction of the car was determined and stored in a variable driveState, the code checked to see if the joystick was clicked.  If it was, driveState was increased by 10.  This was done because math with modulus (%) 10 is very simple, and so the data could be sent to the car via a single byte.  The code to do so is shown below:

    void writeMotorState(bool forward, bool back, bool left, bool right, bool clicked) {
      int driveState = 0;
  
      if(!left && !right && !forward && !back)
        driveState = 0;
      else if(left && !forward && !back)
        driveState = 1;
      else if(right && !forward && !back)
        driveState = 3;
      else if(left && forward)
        driveState = 1;
      else if(right && forward)
        driveState = 3;
      else if(forward && !left && !right)
        driveState = 2;
      else if(back && !left && !right)
        driveState = 5;
      else if(back && left)
        driveState = 4;
      else
        driveState = 6;

      if(clicked)
        driveState += 10;

      Serial.write(driveState);
    }

With the code done, I just had to focus on debugging the controller.  There didn't seem to be any issues with the controller, but I encountered problems when trying to send data to the RC body.  I could tell the correct data was being written to the Serial port (assuming Serial.write() actually sent the data), and so solving this issue took quite a bit of time.  For added benefit though, the completed controller circuit is shown below.  It is plugged directly into the computer via USB so that it could use the computer's Bluetooth capabilities.

![Physical circuit](http://i.imgur.com/SLoLSxH.jpg)

The complete code for the RC controller can be found [here](https://github.com/mccarts3/RemoteControlCar/blob/master/RCcontroller/RCcontroller.ino).

###[Next Page](https://github.com/mccarts3/RemoteControlCar/wiki/C.-The-RC-Body)