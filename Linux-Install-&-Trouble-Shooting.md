# Linux Install Guide 

**Step 1: ## Arduino IDE**
* Download the Arduino [IDE](https://www.arduino.cc/en/Main/Software) to get started.

* Once it has installed you will need to open Arduino IDE and go to Preferences. *Install Board Manager URLs: if you already have a URL in there go to the end, add a comma and then add your URL.

* If nothing is in the box and it is empty “Additional Boards Manager URLs” please add the following string: https://dl.espressif.com/dl/package_esp32_index.json,https://adafruit.github.io/arduino-board-index/package_adafruit_index.json
**this will Load the Heltec ESP32 Board to your Arduino IDE.**

* In the Arduino IDE, select Tools > Board > Boards Manager, and in the pop-up window type “esp32” into the search field. You should see the “esp32 by Espressif Systems” library. Install this library.
Add the necessary libraries

**Step 2: ## Clone ClusterDuck Protocol**

* Clone the ClusterDuck Protocol onto your local machine via git: git clone https://github.com/Code-and-Response/ClusterDuck-Protocol.git

* Next CD into the ClusterDuck-Protocol directory or open it manually

* Next you will need to pull all the Library submodules needed for the Arduino IDE. git submodule update --init --recursive 

* Copy the ClusterDuck-Protocol folder into your local Arduino Libraries folder /Arduino/libraries. 

* Copy all the libraries form the ClusterDuck-Protocol Libraries folder* 
Paste it into your local Arduino IDE Libraries folder /Arduino/libraries. 
### 
Open Arduino IDE
You should now be able to see the examples by going to File -> Examples -> ClusterDuck
You should be able to pull new commits directly to this folder in your Arduino library.

**# Troubleshooting: **