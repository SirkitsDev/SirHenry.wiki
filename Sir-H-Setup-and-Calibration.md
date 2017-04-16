Correctly setting up and calibrating your Sir Henry is the key to achieve smooth movement and execution. Since each Sir H has its own unique characteristics and quirks, you have to tune yours accordingly. Sometimes Sir H may also need a re-calibration after tinkering or long periods of use.<br><br>

>This guide assumes that: 
- Your Arduino IDE is already correctly setup and functional, and you can successfully flash code to Sir H.<br>
- You have read the Sir H instruction manual.
- You understand how to build Sir H and connect all the components correctly according to the instruction manual.
>Visit the [Setup Arduino IDE](https://github.com/SirkitsDev/SirHenry/wiki/Setup-Arduino-IDE) if you require guidance on setting up the IDE and successfully connecting to Sir Henry.

<br>

A sketch called [basic_testing.ino](https://github.com/SirkitsDev/SirHenry/blob/master/testing/basic_testing/basic_testing.ino) is provided to setup, test, and calibrate the basic functionality of your Sir H.<br>
Flash this sketch onto Sir H, and open the Serial Monitor.<br><br>

## The _basic_testing.ino_ sketch:

- This sketch consists of a series of 'tests' to test the functionality of each component, as well as to perform basic 'calibration' of some components.
- Flash the sketch onto Sir H and follow the on-screen instructions to navigate to the desired tests - it is recommended that _all_ the tests are performed to validate the setup of the robot. 
- These tests can also be used to familiarize yourself with the robot. 
>Make sure to connect the charged power bank during these tests, otherwise components like the servo and motors will not operate correctly.

<br>

### 1.  Head alignment<br>
During this test, the servo moves to the position specified by the user via console (thus if you enter 25 into the console, the servo will rotate to 25 degrees). Keep in mind that the servo has a range of -85 to 85 degrees. Ideally the head should be in the straight, forward facing position when the servo is at 0 degrees. Command the servo to move to 0 degrees. Slightly loosen the head from the neck, and manually align the head to the straight, forward facing position without turning the servo.

Now that the head is aligned, the movement range of your servo can be tested (remember, the allowable range is -85 to 85 degrees). Each servo is different, and will have it’s own limitations that will most likely be slightly different than the standard -85 to 85 degrees. This information is useful to know, since you do not want to cause unnecessary damage your servo in the future. 

Enter the max condition (e.g. 85 degrees) into the console - if the servo moves to the desired position with ease and does not make ‘weird noises’, you can consider the max angle limit to be 85 degrees. But if the servo makes a ‘grindy’ or ‘stuttery’ sound, reduce the angle until the sound is not present (or as loud) anymore. The angle at which this sound stops would be your _upper movement range limit_. If the servo still makes the ‘grindy’ sound at a small angle (e.g. between 0 - 70  degrees), it could mean that insufficient power is supplied to the servo - check if the power bank is connected correctly and that it is charged. 

Now repeat this process again to find the _lower movement range limit_ (somewhere between -85 and 0 degrees). Eventually you would have your servo’s limits, for example -75 and 80 degrees. This information can then be passed to the constructor when constructing an instance of the SirHenry class, in order to make sure that the servo never moves past those limits.

This is why the preferred method to construct a SirHenry instance would be as follows:
```
SirHenry bot(maxAngle,minAngle);
```
Where _maxAngle_ is your upper movement range limit, and _minAngle_ is your lower movement range limit.<br><br>

### 2. Distance sensor test<br>
Position the robot in front of a large, flat surface (preferably a brick/concrete wall) and manually measure the distance from the distance sensor to the wall. 

>Make sure that the surface is not a sound absorbing material like foam or a curtain, otherwise the ultrasonic pulses will get absorbed and the distance sensor will give an output of 0 cm. Also, if other objects like a chair is in the field of view of the robot, the sensor may return the distance to the chair and not the wall. 

The maximum range for the sensor was set to be 3m, this can however be changed in the [SirHenry.cpp](https://github.com/SirkitsDev/SirHenry/blob/master/SirHenry.cpp) file if you so desire. Press ‘s’ to start the test. The distance that the sensor measures will be displayed in the console, as well as the average distance and deviation. The ideal result will be such that the min/max overshoot is 0 or very small and that the measured distance is pretty close to the distance that you manually measured. If the min/max overshoot is large, again make sure that there are no objects in the way that can interfere with the result, or move the robot closer to the wall. If the distance that the sensor measures is 0 cm, the sound waves are possibly being absorbed by a material with acoustic absorption properties.<br><br> 

### 3. Bumper switches test<br>
This test is fairly simple. Press the bumpers individually and the console should display the bumper that is being detected (e.g. ‘Front Bumper’ when the front switch is pressed). If there is no output when pressing the bumpers, make sure your wiring is correct. If the incorrect bumper name is displayed, check your wiring!<br><br>

### 4. LED test<br>
During this test, enter ‘c’ into the console to cycle through different colours. The LED should change colour as indicated by the console text. If the LED displays the incorrect colour or is simply not functioning, check that the wiring is correct.<br><br>

### 5. Movement test<br><br>
This test is to verify that the motors are connected correctly. Follow the on-screen instructions to make the robot move forwards, backwards, left and right. If the motors do not move at all, check that the power bank is connected and charged! If both motors are functional but the robot does not behave correctly (e.g. turns left when instructed to move forward), the polarity of the motor(s) simply need to be changed - this can be done by swapping a motor’s black and red wire connections. 

> Example: If the robot is instructed to move forward, but instead turns to the left, the left-side motor's polarity needs to be reversed as instructed earlier.

<br>

## Testing Bluetooth connectivity
To test Bluetooth connectivity, flash [example4.ino](https://github.com/SirkitsDev/SirHenry/tree/master/examples/example4) to Sir H. 

>For this step it is assumed that the user has access to a smartphone.

> Remember to disconnect the Bluetooth module before flashing code to the robot, since the Bluetooth module occupies the serial port. 

Reconnect it after the flashing is complete. Follow the instructions written inside example4.ino to setup the correct commands and to test Bluetooth connectivity.<br><br>

## A bit of Googling goes a long way!<br>
If at any time you get stuck and simply cannot figure out what is causing the problem, read the supplied information again to make sure you did not accidentally miss or miss-read something. Also double- and triple-check all the connections! Make use of a logical way of thinking and keep a calm mind, even though sometimes such projects can cause frustration. 

Remember that Google is your best friend, and the open-source community is happy to help anyone with a problem. Who knows, someone else might have had the same problem as you - and the answer to your problem may already be posted on some kind of forum or web page. Usually it is only a small thing that causes the problem - so do not lose hope! Take a break if you feel worn out or overly saturated, and come back to the problem later on. Good luck!
