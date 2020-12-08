
 By following the steps below you can get a macOS Dev environment up and running in no time"

## 1) Install the IDE

1. Download and install the [Arduino IDE](https://www.arduino.cc/en/software) and make sure to select MacOS
  
1. Install the Silicon Labs USB to UART Bridge VCP Driver From [Downloads Page](http://www.silabs.com/Support%20Documents/Software/Mac_OSX_VCP_Driver_10_6.zip). 

**Note: Make sure Silicon Labs has the necessary security preferences. (go to System Preferences -> Security and Privacy -> General and allow Silicon Labs).**

3. Install the ESP32 core Library by opening the Arduino IDE and go to [Preferences]. In [Additional Boards Manager URLs] add the following string:
 
`https://dl.espressif.com/dl/package_esp32_index.json,https://adafruit.github.io/arduino-board-index/package_adafruit_index.json` 

If there is already a URL inside this box go to the end add a comma and then this URL

4. Next, you will need to load the  ESP32 Boards to your Arduino IDE
   
    From  Arduino IDE menu, select [Tools] > [Board] > [Boards Manager]
    Search for "esp32". You should see the "esp32 by Espressif Systems" library. Install this library.


![Board ESP32](https://i.imgur.com/PrQthSA.png)

## 2) Install the neccesarry libraries

#### Script install (If GitHub SSH enabled)
    
Download the CDP libraries install script here.

To run the script open a terminal and cd  into the folder where you stored the script and  type the following:

    `./cdp-install-osx.sh <github_username>`

#### Manual Install

1. Open up a terminal or a git command prompt
1. `git clone --recursive https://github.com/Call-for-Code/ClusterDuck-Protocol.git`
1. Copy the `ClusterDuck-Protocol`folder into your local Arduino Libraries folder 
* **MacOs** _/Users/USER/Documents/Arduino/libraries_. 
* **windows** _C:/Users/USER/Documents/Arduino/libraries._
4. Navigate into the `ClusterDuck-Protocol` folder and open the `Libraries` folder
5. Copy all the libraries form the ClusterDuck-Protocol `Libraries` folder and
Paste it into your local Arduino IDE Libraries folder 
* **MacOs** _/Users/USER/Documents/Arduino/libraries_.  
* **windows** _C:/Users/USER/Documents/Arduino/libraries._
6. Open Arduino IDE
7. You should now be able to see the examples by going to File -> Examples -> ClusterDuck Protocol


You should be able to pull new commits directly to this folder in your Arduino library.

## 3) Setup the board

Now follow [these steps](https://github.com/Call-for-Code/ClusterDuck-Protocol/wiki/firmware) to get started inside the Arduino IDE



