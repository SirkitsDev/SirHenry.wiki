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
