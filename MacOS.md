![CDP and Apple](https://i.imgur.com/EJJ037w.jpg)

This page documents the steps to install Arduino IDE on macOS, set up your Dev environment, and prepare to upload the CDP on your electronics.  This page will go through:
* **Part One:** Install Arduino IDE on MacOS
* **Part Two:** Install Libraries and Dependencies
* **Part Three:** Upload CDP to electronics.

Some helpful links:
* **MacOS installation [video](https://www.youtube.com/watch?v=7jzA2RQVLWU&t=43s)**

* **Mac OS Big Sur IDE compilation bug fix available [here](#Big_Sur)**

* **TTGO CH9102 driver fix [here](https://github.com/Xinyuan-LilyGO/LilyGo-T-Call-SIM800/files/7037260/CH9102_Mac_Driver.zip)**


**Mac OS Big Sur Fix** If your IDE does not compile because of an ESPtool.py problem run the following commands in order and then restart Arduino IDE:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;1. `mkdir -p ~/Documents/Arduino/hardware/espressif && \` \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;2. `cd ~/Documents/Arduino/hardware/espressif && \` \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;3. `git clone https://github.com/espressif/arduino-esp32.git esp32 --depth 1 && \` \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;4. `cd esp32 && \` \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;5. `git submodule update --init --recursive --depth 1 && \` \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;6. `cd tools && \` \
&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;7. `python get.py `

![wiki-section-border](https://i.imgur.com/ZFCnUPL.png)

## Part One: Install the Arduino IDE on MacOS

1. Download and install the [Arduino IDE](https://www.arduino.cc/en/software) and make sure to select MacOS
  
1. Install the Silicon Labs USB to UART Bridge VCP Driver From [Downloads Page](https://www.silabs.com/documents/public/software/Mac_OSX_VCP_Driver.zip). **Note: Make sure Silicon Labs has the necessary security preferences (go to System Preferences -> Security and Privacy -> General and allow Silicon Labs).**

3. Install the ESP32 core Library by opening the Arduino IDE menu and go to [File] > [Preferences]. In [Additional Boards Manager URLs] add the following string:  `https://dl.espressif.com/dl/package_esp32_index.json,https://adafruit.github.io/arduino-board-index/package_adafruit_index.json` - if there is already a URL here, add a comma at the end and then add this URL.

4. Next, you will need to load the  ESP32 Boards to your Arduino IDE.  From  Arduino IDE menu, select [Tools] > [Board] > [Boards Manager], Search for "esp32". You should see the "esp32" by Espressif Systems" library. Install this library.


![Board ESP32](https://i.imgur.com/PrQthSA.png)

![wiki-section-border](https://i.imgur.com/ZFCnUPL.png)

## Part Two: Install Libraries and Dependencies

There are 3 optional methods you can use to install libraries and dependencies on your machine. If you have SSH enabled on your GitHub, we recommend method A: Script installation as it will be the fastest and easiest.  Method B: Manual Install, or Method C: Zip Install will also work if you prefer either of those.

#### Method A. Script Installation

1. Make sure SSH is enabled on your laptop with your GitHub Account, if not instructions to setup [here](https://docs.github.com/en/free-pro-team@latest/github/authenticating-to-github/adding-a-new-ssh-key-to-your-github-account)
2. Fork the [ClusterDuck Protocol source code](https://github.com/Call-for-Code/ClusterDuck-Protocol) (This repository)
3. Copy and run the following command in your terminal and change it to your github username `curl -s https://clusterduckprotocol.org/assets/Wiki_Script/MacOs.sh | bash -s <YOUR GITHUB USERNAME>`
4. Done!

***

#### Method B. Manual Install 

1. Open up a terminal or a git command prompt
2. `git clone --recursive https://github.com/Call-for-Code/ClusterDuck-Protocol.git`
3. Run inside the copied 'ClusterDuck-Protocol' the following `git submodule update --init --recursive`
4. Copy the `ClusterDuck-Protocol`folder into your local Arduino Libraries folder 
 _/Users/USER/Documents/Arduino/libraries_. 
5. Navigate into the `ClusterDuck-Protocol` folder and open the `Libraries` folder
6. Copy all the libraries form the ClusterDuck-Protocol `Libraries` folder and Paste it into your local Arduino IDE Libraries folder `_/Users/USER/Documents/Arduino/libraries_`.
7. Open Arduino IDE
8. You should now be able to see the examples by going to File -> Examples -> ClusterDuck Protocol

You should be able to pull new commits directly to this folder in your Arduino library.

***

#### Method C. Zip Install

To add Libraries by zip files. Go to _Sketch > include Library > add .zip Library…_

Go to the following websites and download the Libraries:

* [adafruit/Adafruit-BMP085-Library: A powerful but easy to use BMP085/BMP180 Library](https://github.com/adafruit/Adafruit-BMP085-Library)
* [adafruit/Adafruit_BMP280_Library: Arduino Library for BMP280 sensors](https://github.com/adafruit/Adafruit_BMP280_Library)
* [https://arduinojson.org/v6/doc/installation/](https://arduinojson.org/v6/doc/installation/) 
* [me-no-dev/AsyncTCP: Async TCP Library for ESP32](https://github.com/me-no-dev/AsyncTCP)
* [adafruit/DHT-sensor-library: Arduino library for DHT11, DHT22, etc Temperature & Humidity Sensors](https://github.com/adafruit/DHT-sensor-library)
* [https://github.com/ThingPulse/esp8266-oled-ssd1306](https://github.com/ThingPulse/esp8266-oled-ssd1306)
* [https://github.com/me-no-dev/ESPAsyncWebServer](https://github.com/me-no-dev/ESPAsyncWebServer)
* [https://github.com/FastLED/FastLED](https://github.com/FastLED/FastLED)
* [https://github.com/sandeepmistry/arduino-LoRa](https://github.com/jgromes/RadioLib)
* [https://github.com/swatish17/MQ7-Library](https://github.com/swatish17/MQ7-Library)
* [https://github.com/knolleary/pubsubclient](https://github.com/knolleary/pubsubclient)
* [https://github.com/olikraus/u8g2](https://github.com/olikraus/u8g2)
* [https://github.com/mkarawacki/wavesharesharpdustsensor](https://github.com/mkarawacki/wavesharesharpdustsensor)
* [adafruit/Adafruit_Sensor: Common sensor library](https://github.com/adafruit/Adafruit_Sensor)
* [Arduino-timer](https://www.arduinolibraries.info/libraries/arduino-timer)
* [espressif/arduino-esp32: Arduino core for the ESP32](https://github.com/espressif/arduino-esp32)
* [ESPAscyncWebServer](https://github.com/me-no-dev/ESPAsyncWebServer)

![wiki-section-border](https://i.imgur.com/ZFCnUPL.png)

## Part Three: Upload CDP to Electronics

Now follow [these steps](https://github.com/Call-for-Code/ClusterDuck-Protocol/wiki/install) to get started inside the Arduino IDE






