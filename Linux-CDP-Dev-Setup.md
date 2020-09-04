## This guide will help you successfully get a Linux dev environment up and running:

### Preferred method of setup (Script Install): 
  1. First please get [Arduino IDE](https://www.arduino.cc/en/main/software) Installed. Once you have it successfully installed please open and run it just one time and close it out, This populates some folders and required pieces.

  1. Now you have the IDE installed, you will now need to install Python 3 and make it your default Python on your machine. You can do this by running the following in your terminal: 
      `sudo apt-get install python3 python3-pip python3-setuptools` | Now make Python 3 the default interpreter is possible by running:`sudo update-alternatives --install /usr/bin/python python /usr/bin/python3 10>` **Note:You must logout of your account and back in for this to take effect**

  1. Great now we have Python 3 and Arduino IDE installed we are getting closer to completing the environment setup. You will need to install PySerial a dependency for CDP. Install it by running this in a terminal: `pip3 install pyserial`

 1. Now please go and get the [ClusterDuck_Automator_for_Linux](https://github.com/dmandala/ClusterDuck_Automator_for_Linux). If the .sh is not executable yet you can solve this by running `chmod u+x check_ClusterDuck_dependancies.sh` | Once you have done that run the script by `./check_ClusterDuck_dependancies.sh` it will tell you if you have a clean environment and all the necessary pieces in place. If it does not give you any errors you can now proceed to the install. 

 1. To finish up this install run the script again but with install behind it like this: `./check_ClusterDuck_dependancies.sh install` | you should then see that it will clone the latest CDP down and set up all necessary libraries. Once that has completed you are now ready to use the Clusterduck Protocol and flash some ducks. 

***

##  Manual Install for Linux DEV setup:
**This section is to do a manual install in case the preferred method above failed**

### Dependency Setup: 

 1.  First please get [Arduino IDE](https://www.arduino.cc/en/main/software) Installed. Once you have it successfully installed please open and run it just one time and close it out, This populates some folders and required pieces.

 1. Now you have the IDE installed, you will now need to install Python 3 and make it your default Python on your machine. You can do this by running the following in your terminal: 
      `sudo apt-get install python3 python3-pip python3-setuptools` | Now make Python 3 the default interpreter is possible by running:`sudo update-alternatives --install /usr/bin/python python /usr/bin/python3 10>` **Note: You must logout of your account and back in for this to take effect**

 1. Great now we have Python 3 and Arduino IDE installed we are getting closer to completing the environment setup. You will need to install PySerial a dependency for CDP. Install it by running this in a terminal: `pip3 install pyserial`

 1. Now in order to get ESP32 Boards populated please goto your Arduino IDE and go to Preferences. *Install Board Manager URLs: if you already have a URL in there go to the end, add a comma and then add your URL.
If nothing is in the box and it is empty “Additional Boards Manager URLs” please add the following string: https://dl.espressif.com/dl/package_esp32_index.json,https://adafruit.github.io/arduino-board-index/package_adafruit_index.json

 1. Once you have done that you need to select Tools > Board > Boards Manager, and in the pop-up window type “esp32” into the search field. You should see the “esp32 by Espressif Systems” library. Install this library.

### Github Setup: 
 1. Open up a terminal or a git command prompt and make sure your are in the Arduino IDE libraries folder.  
  
 1. Clone the ClusterDuck Protocol onto your local machine `git clone https://github.com/Code-and-Response/ClusterDuck-Protocol.git`
 
 1. Next CD into the ClusterDuck-Protocol directory or open it manually

 1. All the library folders in CDP libraries are empty. In order to populate them you need to run the following command `git submodule update --init --recursive`

 1. Once you have that done and the libraries are populated you need to take them all and copy them one directory back to the Arduino libraries folder.

Now Enjoy and Go Flash Ducks!  

***

# FAQS: 
1.  ser_open(): can't open device "/dev/ttyACM0": Permission denied error. In order to solve this issue, you must give permissions to use the serial ports. You can do that with the following commands:
`sudo usermod -a -G dialout $USER` or `sudo chmod a+rw /dev/tty*` replace * with your USB Port. Logout and re-login may be required to apply this change.

1.  How do I know what version of Python is defaulting on my machine? 
  Run `which python` if you get Python2* whatever version that is no good you need python3 so follow the instructions above

