## This guide will help you successfully get a Linux dev environment up and running:

### Preferred method of setup (Script Install): 
  1. First please get [Arduino IDE](https://www.arduino.cc/en/main/software) Installed. Once you have it successfully installed please open and run it just one time and close it out, This populates some folders and required pieces.

  1. Now you have the IDE installed, you will now need to install Python 3 and make it your default Python on your machine. You can do this by running the following in your terminal: 
      `sudo apt-get install python3 python3-pip python3-setuptools` | Now make Python 3 the default interpreter is possible by running:`sudo update-alternatives --install /usr/bin/python python /usr/bin/python3 10>`

  1. Great now we have Python 3 and Arduino IDE installed we are getting closer to completing the environment setup. You will need to install PySerial a dependency for CDP. Install it by running this in a terminal: `pip3 install pyserial`

 1. Now please go and get the ClusterDuck_Automator_for_Linux script. If the .sh is not executable yet you can solve this by running `chmod u+x check_ClusterDuck_dependancies.sh` | Once you have done that run the script by `./check_ClusterDuck_dependancies.sh` it will tell you if you have a clean environment and all the necessary pieces in place. If it does not give you any errors you can now proceed to the install. 

 1. To finish up this install run the script again but with install behind it like this: `./check_ClusterDuck_dependancies.sh install` | you should then see that it will clone the latest CDP down and set up all necessary libraries. Once that has completed you are now ready to use the Clusterduck Protocol and flash some ducks. 
























##  Ubuntu and Debian:
Some older versions Ubuntu and Debian are still providing Python 2.7 as the default interpreter but Python version 2 is now obsolete so we need to install Python 3 and it's support packages.  If you already have Python3 installed this will not hurt anything if you don't it will install it. Python 3 is recommended and can be installed as follows:
***
```
  Sudo apt-get install git wget flex bison gperf python3 python3-pip python3-setuptools cmake ninja-build ccache libffi-dev libssl-dev dfu-util
  pip3 install pyserial
```
***
##  Making Python 3 the default interpreter is possible, this is a system-wide change and can be done by:
 ```sudo update-alternatives --install /usr/bin/python python /usr/bin/python3 10
 
CentOS 7: sudo yum install git wget python3 flex bison gperf cmake ninja-build ccache dfu-util
Arch: sudo pacman -S --needed gcc git make flex bison gperf python-pip cmake ninja ccache dfu-util
```
***
### ESP32 Permission Troubleshooting: 

Most of the ESP32 boards use /dev/ttyUSB* for their serial ports.  You will
need to have permissions to use the serial ports, on most Linux
distributions you can enable this by: Adding user to dialout on Linux
The currently logged user should have read and write access the serial port
over USB. 

**On most Linux distributions, this is done by adding the user to**
**dialout group with the following commands:**
```
sudo usermod -a -G dialout $USER
```
**Arch Linux this is done slightly differently by adding the user to uucp**
**group with the following command:**
```
sudo usermod -a -G uucp $USER
```


***
Next install the board support package for the ESP32 boards
and then install the ClusterDuck-Protocol libraries by following the
directions below.
Make sure you log out and re-login to enable read and write permissions for
the serial port to take effect.  If you do not log out and log back in, you
will not have access to the serial ports until you do.
***
# Arduino & Github Setup:

## Step 1: Arduino IDE
* Download the Arduino [IDE](https://www.arduino.cc/en/Main/Software) to get started.

* Once it has installed you will need to open Arduino IDE and go to Preferences. *Install Board Manager URLs: if you already have a URL in there go to the end, add a comma and then add your URL.

* If nothing is in the box and it is empty “Additional Boards Manager URLs” please add the following string: https://dl.espressif.com/dl/package_esp32_index.json,https://adafruit.github.io/arduino-board-index/package_adafruit_index.json
**this will Load the Heltec ESP32 Board to your Arduino IDE.**

* In the Arduino IDE, select Tools > Board > Boards Manager, and in the pop-up window type “esp32” into the search field. You should see the “esp32 by Espressif Systems” library. Install this library.
Add the necessary libraries

## Step 2: Clone ClusterDuck Protocol

* Clone the ClusterDuck Protocol onto your local machine via git: git clone https://github.com/Code-and-Response/ClusterDuck-Protocol.git

* Next CD into the ClusterDuck-Protocol directory or open it manually

* Next you will need to pull all the Library submodules needed for the Arduino IDE. git submodule update --init --recursive 

* Copy the ClusterDuck-Protocol folder into your local Arduino Libraries folder /Arduino/libraries. 

* Copy all the libraries form the ClusterDuck-Protocol Libraries folder* 
Paste it into your local Arduino IDE Libraries folder /Arduino/libraries. 
### 
Open Arduino IDE
You should now be able to see the examples by going to File -> Examples -> ClusterDuck
You should be able to pull new commits directly to this folder in your Arduino library. You should be able to now go into Arduino IDE open examples -> ClustDuck  and then whatever example you want to build and upload to your boards. 
***
