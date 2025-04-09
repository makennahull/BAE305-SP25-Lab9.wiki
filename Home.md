# Laboratory Report for Lab 9 of BAE305 Spring 2024
# Lab 9 –Take Control: The PID Feedback Controller
* By: Makenna Hull and Kynady Thomas
* Date Submitted: April 9th, 2025

# Summary
For this lab, we modified the code from lab 6 to set up a PID feedback controller. This control system keeps the robot a specified distance away from the wall. The ultrasonic distance module is the sensor in this setup, and the two motors used in the car are the actuators. 

# Materials
- Computer running Arduino IDE 
- RedBoard
- Ultrasonic sensor
- Two motors
- Motor driver
- Battery Pack


# Assembly/Test Procedures
**Part 1-PID Use**
1. Open Arduino IDE and install the PID_v2 Library. 
   a. Open the Library Manager by selecting Tools>Manage Libraries. Search for PID_v2 and install the latest library by Brett Beauregard (PID_v2 2.0.1).
2. Open the robot sketch from Lab 6 and modify it to include the following:
   a. the library
   b. define the setpoint, measurement, output, Kp, Ki, and Kd variables as type double.
   c. create the PID instance
   d. initialize the PID
   e. Run the PID within the loop function after obtaining the distance. This computes the output of the PID according to the tuning and inputs and write the output to its pointer.
   f. write the setpoint, measurement, and output values to the serial port to verify the operation
   g. verify the code and debug accordingly. The complete code can be found at the end of this section.

**Part 2-Keep Your Distance**
1. Create a function that tells the robot to move forward or backward depending on the distance from an object. 
   a. Include a function that obtains this output and moves forward or backward at a fast or slow speed depending on the distance from an object.
2. Tune the code by modifying Kp, Ki, and Kd. Finally, test the robot with Dr. Jarro.

**Part 3-Wall Follower**
This part of the lab was not completed.

# Test Equipment
* Black Clipboard

# Test Results
We used the following modified code used to control the robot:

`#include <PID_v2.h> `
`double setpoint = 20;`
`double measurement;`
`double output;`
`double Kp = 4.0;`
`double Ki = 0.5;`
`double Kd = 0;                     //lines 1-7 were added`

`//the right motor will be controlled by the motor A pins on the motor driver`
`const int AIN1 = 13;           //control pin 1 on the motor driver for the right motor`
`const int AIN2 = 12;            //control pin 2 on the motor driver for the right motor`
`const int PWMA = 11;            //speed control pin on the motor driver for the right motor`

`//the left motor will be controlled by the motor B pins on the motor driver`
`const int PWMB = 10;           //speed control pin on the motor driver for the left motor`
`const int BIN2 = 9;           //control pin 2 on the motor driver for the left motor`
`const int BIN1 = 8;           //control pin 1 on the motor driver for the left motor`

`int switchPin = 7;             //switch to turn the robot on and off`

`const int turnTime = 8;        //this is the number of milliseconds that it takes to turn the robot 1 degree` 

`String botDirection;           //the direction that the robot will drive in (this change which direction the two motors spin in)`
`String Strspeed;               //the speed to travel at in each direction`
`int Intspeed;`

`const int trigPin = 6;`
`const int echoPin = 7;`

`float duration, distance;`

`PID myPID(&measurement, &output, &setpoint, Kp, Ki, Kd, DIRECT);           //added   `
`/********************************************************************************/`
`void setup()`
`{`

`myPID.SetTunings(Kp, Ki, Kd);             //lines 46 and 47 were added`
`myPID.SetMode(AUTOMATIC);`

   `pinMode(trigPin, OUTPUT);`
  `pinMode(echoPin, INPUT);`
  `Serial.begin(9600);`

  `pinMode(switchPin, INPUT_PULLUP);   //set this as a pullup to sense whether the switch is flipped`

  `//set the motor control pins as outputs`
  `pinMode(AIN1, OUTPUT);`
  `pinMode(AIN2, OUTPUT);`
  `pinMode(PWMA, OUTPUT);`
  `pinMode(BIN1, OUTPUT);`
  `pinMode(BIN2, OUTPUT);`
  `pinMode(PWMB, OUTPUT);`

  `Serial.begin(9600);           //begin serial communication with the computer`
`}`
`/********************************************************************************/`
`void loop()`
`{`
    `digitalWrite(trigPin, LOW);`
  `delayMicroseconds(2);`
  `digitalWrite(trigPin, HIGH);`
  `delayMicroseconds(10);`
  `digitalWrite(trigPin, LOW);`
  `delayMicroseconds(20);`
  
  `duration = pulseIn(echoPin, HIGH);`
  `delay(10);`
  `distance = (duration*.0343)/2;`

  `measurement = distance;`

 `if (distance > 10)`
  `{                                                     //if the switch is in the ON position`
    `if (Serial.available() > 0)                         //if the user has sent a command to the RedBoard`
    `{`
      `botDirection = Serial.readStringUntil(' ');       //read the characters in the command until you reach the first space`
      `Strspeed = Serial.readStringUntil(' ');            // changed to speed ADDED          // changed to speed ADDED`
  `//read the characters in the command until you reach the second space`

      `//print the command that was just received in the serial monitor`
      `Serial.print(botDirection);`
      `Serial.print(" ");`
      `(Strspeed.toInt());`
      `Intspeed = Strspeed.toInt();`

      `if (botDirection == "f")                         //if the entered direction is forward`
      `{`
        `rightMotor(Intspeed);                                //drive the right wheel forward`
        `leftMotor(Intspeed);  `
                              `//drive the left wheel forward`
                                      `//turn the left motor off`
      `}`
      `else if (botDirection == "b")                    //if the entered direction is backward`
      `{`
        `rightMotor(-Intspeed);                               //drive the right wheel forward`
        `leftMotor(-Intspeed); `
                                   `//drive the left wheel forward`
                   `//drive the motors long enough travel the entered distance`
      `}`
      `else if (botDirection == "r")                     //if the entered direction is right`
      `{`
        `rightMotor(-Intspeed);                               //drive the right wheel forward`
        `leftMotor(255);    `
                               `//drive the left wheel forward`
                   `//drive the motors long enough turn the entered distance`
                                `//turn the left motor off`
      `}`
      `else if (botDirection == "l")                   //if the entered direction is left`
      `{`
        `rightMotor(255);                                //drive the right wheel forward`
        `leftMotor(-Intspeed); `
                                      `//drive the left wheel forward`
                  `//drive the motors long enough turn the entered distance`
        `//rightMotor(0);                                  //turn the right motor off`
        `//leftMotor(0);                                   //turn the left motor off`
      `}`
    `}`
  `}`
  `else`
  `{`
    `rightMotor(0);                                  //turn the right motor off`
    `leftMotor(0);                                   //turn the left motor off`
  `}`


  `myPID.Compute();        //added (computes the output of the PID)`
  `Intspeed = map(output, 0, 255, -255, 255);`
  `rightMotor(-Intspeed);`
  `leftMotor(-Intspeed);`
  `Serial.print("Distance: ");`
  `Serial.println(distance);`
  `Serial.print(" | PID Output: ");      //added for part 2`

  `Serial.print(" Setpoint:");`
  `Serial.print(setpoint);   //added to print setpoint`
  `Serial.print("| Measurement:");`
  `Serial.print(measurement);  //added to print measurement`
  `Serial.print("| Output:");`
  `Serial.println(output);      //added to print output`

  `delay(100);`
`}`

`/********************************************************************************/`
`// Function to measure distance using HC-SR04`
`float getDistance() {`
    `digitalWrite(trigPin, LOW);`
    `delayMicroseconds(2);`
    `digitalWrite(trigPin, HIGH);`
    `delayMicroseconds(10);`
    `digitalWrite(trigPin, LOW);`

    `long duration = pulseIn(echoPin, HIGH);`
    `return duration * 0.034 / 2;  // Convert to cm`
`}`

`void rightMotor(int motorSpeed)                       //function for driving the right motor`
`{`
  `if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed)`
  `{`
    `digitalWrite(AIN1, HIGH);                         //set pin 1 to high`
    `digitalWrite(AIN2, LOW);                          //set pin 2 to low`
  `}`
  `else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed)`
  `{`
    `digitalWrite(AIN1, LOW);                          //set pin 1 to low`
    `digitalWrite(AIN2, HIGH);                         //set pin 2 to high`
  `}`
  `else                                                //if the motor should stop`
  `{`
    `digitalWrite(AIN1, LOW);                          //set pin 1 to low`
    `digitalWrite(AIN2, LOW);                          //set pin 2 to low`
  `}`
  `analogWrite(PWMA, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed`

`}`

`/********************************************************************************/`
`void leftMotor(int motorSpeed)                        //function for driving the left motor`
`{`
  `if (motorSpeed > 0)                                 //if the motor should drive forward (positive speed)`
  `{`
    `digitalWrite(BIN1, HIGH);                         //set pin 1 to high`
    `digitalWrite(BIN2, LOW);                          //set pin 2 to low`
  `}`
  `else if (motorSpeed < 0)                            //if the motor should drive backward (negative speed)`
  `{`
    `digitalWrite(BIN1, LOW);                          //set pin 1 to low`
    `digitalWrite(BIN2, HIGH);                         //set pin 2 to high`
  `}`
  `else                                                //if the motor should stop`
  `{`
    `digitalWrite(BIN1, LOW);                          //set pin 1 to low`
    `digitalWrite(BIN2, LOW);                          //set pin 2 to low`
  `}`
  `analogWrite(PWMB, abs(motorSpeed));                 //now that the motor direction is set, drive it at the entered speed`
`}`

The code we wrote had several bugs but with some help we made it work. We found that Kp, Ki, and Kd values of 4.0, 0.5, and 0, respectively, worked best. In addition, the values displayed for the sensor measurement were 23.86cm for a physical distance of 24.00cm.

# Discussion
For this lab, we kept our previous robot intact, which made for a relatively easy setup of the circuit. To set up the PID, as stated in part 1, we ran into some issues. We did not initially have Kp, Ki, and Kd to set values. This caused our output function to be incorrectly stuck at zero. We also had the output, measurement, and setpoint appearing on different lines, making the information difficult to read. After multiple trials and some help from Dr. Jarro, we were able to fix that output as well. In Part 2, we had to write a function to indicate the robot to move forward or backward depending on the distance that was measured. We originally had our Kp value too high, and the speed of our motors was high as well. This made it difficult to get the car to move accurately. Once we set the Kp, Ki, and Kd values to be more reasonable, this system worked better. In the end, it was not totally right, as the speed of the car would decrease to where the wheels were barely moving, making it difficult for the car to maintain the desired distance. We were unable to work on part 3 in this lab. 

# Conclusion

In summary, we took the code from lab 6 and altered it to allow for the car to move until it reaches a set distance from the wall. Setting up the function that indicated for the robot to move forward or backward was finniky, requiring quite a bit of debugging. The initial setup of the PID was time-consuming as well. In the end, we did not have enough time to work on Part 3- Wall follower for this lab. 
