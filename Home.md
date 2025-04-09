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


# Assembly Procedures
Provide basic summary of steps performed in lab (**Do not copy and paste from lab assignment.**) The important part here is to provide detail that you had to develop in the lab which will be more important in later labs.
You must include Schematics, Engineering Drawings, and Programming if appropriate in this section.

1. What *YOU* did. How *YOU* did it.
2. We solder the resistors to a solder bread board.
- We set the temperature of the soldering iron to 700 &deg;C.
- We tinned the soldering iron.
- We made contact of the soldering iron, the component to be soldered, and some solder. Below is a picture.

![A test image](https://github.com/cjarro-uky/BAE305-SP24-Lab1/blob/main/Cable.jpg)
*Caption goes here*

Or perhaps a nicer smaller, centered image like this (using html):
<p align="center">
<img width=50% src="https://github.com/cjarro-uky/BAE305-Lab-Template/blob/main/LED.jpg">
</p>
<p align="center">
  <em>Caption goes here too</em>
</p>


# Test Equipment
*Clipboard

# Test Procedures
This section deals with the method for obtaining your results. Make sure to be clear and concise such that a student next year can replicate the laboratory. How did you test the system to get your results.
* To measure the equivalent resistance we placed the DMM in terminal X of R1 and terminal X on R3.
* To measure the capacitance of the capacitor we used the DMM in mode X.

If your lab requires code then this sections should be the one that describes the code. Like this:
```c++
void recvWithEndMarker() {
    static byte ndx = 0;
    char endMarker = '\n';
    char rc;

    while (mySerial.available() > 0 && newData == false) {
        rc = mySerial.read();

        if (rc != endMarker) {
            receivedChars[ndx] = rc;
            ndx++;
            if (ndx >= numChars) {
                ndx = numChars - 1;
            }
        }
        else {
            receivedChars[ndx] = '\0'; // terminate the string
            ndx = 0;
            newData = true;
        }
    }
}
```
# Test Results
The results obtained for step 1.1 of this lab are shown in the table below.

**Resistor Values Table**
|Expected Value (&Omega;)|Measured Value (&Omega;)|Within Tolerance|
|----------|----------|----------|
|100K|99.89K|Yes|
|21|45|No|

2. The results obtained for step 1.2 of this lab are shown in the table below.

**Capacitor Values Table**
|Expected Value (&mu;F)|Measured Value (&mu;F)|Within Tolerance|
|----------|----------|----------|
|1|1.05|Yes|
|0.0002|0.032|No|

3. The code we wrote had several bugs but with some help we made it work. The values displayed for the sensor measurement were XX.XX for a physical distance of XX.XX

# Discussion
For this lab, we kept our previous robot intact, which made for a relatively easy setup of the circuit. To set up the PID, as stated in part 1, we ran into some issues. We did not initially have Kp, Ki, and Kd to set values. This caused our output function to be incorrectly stuck at zero. We also had the output, measurement, and setpoint appearing on different lines, making the information difficult to read. After multiple trials and some help from Dr. Jarro, we were able to fix that output as well. In Part 2, we had to write a function to indicate the robot to move forward or backward depending on the distance that was measured. We originally had our Kp value too high, and the speed of our motors was high as well. This made it difficult to get the car to move accurately. Once we set the Kp, Ki, and Kd values to be more reasonable, this system worked better. In the end, it was not totally right, as the speed of the car would decrease to where the wheels were barely moving, making it difficult for the car to maintain the desired distance. We were unable to work on part 3 in this lab. 

# Conclusion

In summary, we took the code from lab 6 and altered it to allow for the car to move until it reaches a set distance from the wall. Setting up the function that indicated for the robot to move forward or backward was finniky, requiring quite a bit of debugging. The initial setup of the PID was time-consuming as well. In the end, we did not have enough time to work on Part 3- Wall follower for this lab. 
