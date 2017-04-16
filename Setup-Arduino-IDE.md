This short section will guide you through the basic process of setting up the Arduino IDE so that you can start writing code for Sir Henry!<br>

**Step 1 - Download and install Arduino IDE:**<br>
- Visit the [Official Arduino Website](https://www.arduino.cc/en/Main/Software), and download the software.<br>
- Install the software. If you have any issues, visit the [Installation Guide](https://www.arduino.cc/en/Guide/Windows) provided by Arduino.
- We will be using the Windows operating system, but fear not if you are running Linux or Mac OS. Arduino has [step-by-step instructions](https://www.arduino.cc/en/Guide/HomePage) for these operating systems as well.

**Step 2 - Download required libraries:**<br>
- Download the [Sir Henry](https://github.com/SirkitsDev/SirHenry) library (click on the green “Clone or download” button, and select “Download ZIP”). 
- Download the [NewPing V1.8](https://bitbucket.org/teckel12/arduino-new-ping/downloads/) library.

**Step 3 - Add the libraries to Arduino IDE:**<br>
- In Arduino IDE, navigate to 'Sketch->Include Library->Add .ZIP library', and select the “SirHenry-master.zip” file you downloaded earlier.
- Now do the same for the "NewPing_v1.8.zip" file.

**Step 4 - Test and verify the installation:**<br>
- The default install directory of Arduino libraries is "Documents\Arduino\libraries". Go to that directory on your computer, and open the "SirHenry" folder.
- In the "examples" folder, open "example1.ino". This should open the sketch in Arduino IDE.
- Click on the 'check mark' in the upper-left corner of Arduino IDE to verify (compile) the sketch. The message "Done compiling" should show up in the console at the bottom of the screen.

**Step 5 - Flash code onto Sir Henry:**<br>
- If you are not yet aware, Sir Henry is built on an Arduino Uno. Connect the Arduino to the computer with the supplied USB cable.
- In the Windows search bar, type “Device Manager” and click on “Device Manager”.  Click on “Ports” to see which COM port your Arduino is using. If you are struggling to find the Device Manager, click [here](https://www.lifewire.com/how-to-open-device-manager-2626075) for further assistance.
- In Arduino IDE, navigate to 'Tools->Board' and select “Arduino/Genuino Uno”. 
- Now navigate to 'Tools->Port' and select the correct COM port as identified earlier in Device Manager.
- Click the “Upload” (green arrow) button in the upper-left corner of the IDE, and the code should be flashed to the Arduino.
- Open the Serial Monitor (magnifying glass in the upper-right corner of the IDE) and be sure to select a 115200 baud rate.
- If you receive a Welcome message in the Serial Monitor, congrats! <br><br>

**Something not working correctly?**<br>
Our Support forums will be up and running soon.
- If at any time you get stuck and simply cannot figure out what is causing the problem, read the supplied information again to make sure you did not accidentally miss or miss-read something. 
- Google is your best friend, and the open-source community is happy to help anyone with a problem. Who knows, someone else might have had the same problem as you - and the answer to your problem may already be posted on some kind of forum or web page.