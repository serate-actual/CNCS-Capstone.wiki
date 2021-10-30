# What hardware are we using?
* This guide is for any Digispark/Digispark knockoff. As official Digisparks have stopped being produced, your best bet is to use a "knockoff." I purchased [these](https://www.amazon.com/dp/B08HCR1CKX) Digisparks, which are about $12 for 5. 
# Install Arduino Studio 
* Download Arduino Studio [here](https://www.arduino.cc/en/main/software)
* Open Arduino Studio and go to File > Preferences
* Paste this text into the "Additional Boards Manager URLs" and hit ok, closing out the preferences window
  - ```http://digistump.com/package_digistump_index.json```
* In the main window, go to Tools > Board: > Boards Manager
* In the dropdown box labeled Type, select contributed
* Select the Digistump AVR Boards and install them
* Go back to the main window and select Tools > Board > Digistump AVR board > Digispark (Default - 16.5 mhz)
# Install Digispark drivers 
* These drivers are needed to program the boards via USB
* Download the drivers [here](https://github.com/digistump/DigistumpArduino/releases/download/1.6.7/Digistump.Drivers.zip)
* Unzip the folder and run the file named Install Drivers
* It is possible at this point that the Digispark works. However, it did not work for me, and I had to flash a new bootloader. 
# Flash bootloader to the digispark
* Install Zadig, which can be downloaded [here](http://zadig.akeo.ie/)
* Open Zadig. It will be blank, even if you have your device plugged in. This is normal.
* Go to Options > List all Devices
* From the dropdown list, select Digispark Bootloader
* Click the up and down buttons on the selection box to select the libusb-win32 driver. Select Reinstall Driver. Unplug and replug the USB.
* Download the micronucleus command line program [here](https://github.com/micronucleus/micronucleus/blob/v2.01/commandline/builds/Windows/micronucleus.exe)
* Download the latest micronucleus version (micronucleus-1.11-upgrade.hex) located [here](https://github.com/micronucleus/micronucleus/tree/v1.11/upgrade/releases)
* Navigate to where you downloaded the micronucleus files and open a command prompt
* Plug in your USB and run this command
  - ```micronucleus --run micronucleus-1.11-upgrade.hex```
* Your bootloader is now updated and you should be ready to go! 
# Testing Arduino Studio 
* Download and open the [Functionality Test](https://github.com/SirSertile/CNCS-Capstone/tree/main/Design%20Files/Rubber%20Ducky/Functionalitytest) in Arduino Studio
* Alternatively, copy and paste this into Arduino Studio in the setup() function
```
    DigiKeyboard.sendKeyStroke(KEY_R,MOD_GUI_LEFT);
    DigiKeyboard.delay(500);
    DigiKeyboard.println("notepad.exe");
    DigiKeyboard.delay(500);
    DigiKeyboard.sendKeyStroke(0,KEY_ENTER);
```
# References
* [Setup of Arduino Studio](https://medium.com/hackernoon/low-cost-usb-rubber-ducky-pen-test-tool-for-3-using-digispark-and-duck2spark-5d59afc1910)
* [Flashing Bootloader](https://www.iot-experiments.com/micronucleus-bootloader-upgrade/)