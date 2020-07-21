The ClusterDuck Protocol is an Arduino Library developed for ESP32 development boards. To compile and upload the firmware to your arduino board you need a development environment.
We recommend using the Arduino IDE or the PlatformIO extension for your preferred editor.

## Arduino IDE
Arduino IDE is a great place to start. Download the Arduino IDE here and get started.

1. Download the [Arduino IDE].
   * **For MacOS**: You need to install the [USB to UART Bridge VCP Driver]to connect to your development board.
   Once installed, make sure Silicon Labs has the necessary security preferences. (go to System Preferences -> Security and Privacy -> General 
   and allow Silicon Labs).
2. Install the ESP32 core Library
   * Once installed open the Arduino IDE and go to Preferences.
   * In the empty box next to the “Additional Boards Manager URLs” please add the following string: `https://dl.espressif.com/dl/package_esp32_index.json,https://adafruit.github.io/arduino-board-index/package_adafruit_index.json`

3. Load the Heltec ESP32 Board to your Arduino IDE.
   * In the Arduino IDE, select Tools > Board > Boards Manager, and in the pop-up window type “esp32” into the search field. You should see the “esp32 by Espressif Systems” library. Install this library.

### Add the necessary libraries 
The next step will be installing the ClusterDuck Protocol and its required libraries. To do this you can clone the CDP onto your local machine or download the library as a .zip file and add it manually.

### Clone the ClusterDuck Protocol on your Local Machine.


1. Open up a terminal or a git command prompt
1. Clone the ClusterDuck Protocol onto your local machine `git clone https://github.com/Code-and-Response/ClusterDuck-Protocol.git`
1. Next CD into the ClusterDuck-Protocol directory or open it manual
1. Pull all the Library submodules needed for the Arduino IDE `git submodule update --init --recursive`
1. Copy the `ClusterDuck-Protocol`folder into your local Arduino Libraries folder **MacOs** _/Users/USER/Documents/Arduino/_. **windows** _C:/Users/USER/Documents/Arduino._
1. Navigate into the `ClusterDuck-Protocol` folder and open `Libraries` folder
1. Copy all the libraries form the `Libraries` folder
1. Paste it into your local Arduino Libraries folder **MacOs** _/Users/USER/Documents/Arduino/_.  **windows** _C:/Users/USER/Documents/Arduino._
1. Open Arduino IDE
1. You should now be able to see the examples by going to File -> Examples -> ClusterDuck

You should be able to pull new commits directly to this folder in your Arduino library.


### Importing as a .zip 

In the Arduino IDE, navigate to _Sketch > Include Library > Add .ZIP Library_. At the top of the drop down list, select the option to "Add .ZIP Library".

![Add library as zip](https://www.project-owl.com/assets/wiki/add_Library.png "add library to arduino")

Navigate to the downloaded ClusterDuck Protocol Folder and select.


Return to the _Sketch > Include Library menu._ menu. You should now see the library at the bottom of the drop-down menu. It is ready to be used in your sketch. The zip file will have been expanded in the _libraries_ folder in your Arduino sketches directory.


### Add required libraries

The required libraries to work with the ClusterDuck protocol can be installed in multiple ways. There is a folder in the source code that is called “Libraries” and contains all the submodules to work with the ClusterDuck Protocol. Or you can download all the libraries manual and import into Arduino by .zip. Some libraries are available in the Arduino Libraries manager. 

You should be able pull new commits directly to this folder in your Arduino library.




### Installing libraries by adding .Zip files

To add Libraries by zip files. Go to _Sketch > include Library > add .zip Library…_

Go to the following websites and download the Libraries:


* [https://arduinojson.org/v6/doc/installation/](https://arduinojson.org/v6/doc/installation/) Version 6
* [me-no-dev/AsyncTCP: Async TCP Library for ESP32](https://github.com/me-no-dev/AsyncTCP)
* [https://github.com/ThingPulse/esp8266-oled-ssd1306](https://github.com/ThingPulse/esp8266-oled-ssd1306)
* [https://github.com/me-no-dev/ESPAsyncWebServer](https://github.com/me-no-dev/ESPAsyncWebServer)
* [https://github.com/knolleary/pubsubclient](https://github.com/knolleary/pubsubclient)
* [https://github.com/olikraus/u8g2](https://github.com/olikraus/u8g2)
* [Arduino-timer](https://www.arduinolibraries.info/libraries/arduino-timer) Version 2.0.1
* [espressif/arduino-esp32: Arduino core for the ESP32](https://github.com/espressif/arduino-esp32)


### Load the Heltec ESP32 Board to your Arduino IDE:

In Arduino IDE, select _Tools > Board > Boards Manager_, and in the pop up window type “esp32” into the search field. You should see the “esp32 by Espressif Systems” library. Install this library.

Once the board library is installed, you are ready to use the Arduino IDE.

### DuckLink Hardware Assembly

1. Connect ESP32 board to your computer via USB data cable.

    ![Connected ESP32 board](https://www.project-owl.com/assets/wiki/esp32.jpg "Connected ESP32 board")

1. In Arduino IDE, select Tools > “board” to Heltec_WiFi_LoRa_32

    ![Select the correct board](https://www.project-owl.com/assets/wiki/arduino_heltec.png "Select the correct board")

1. In Arduino IDE, select Tools > “port” to <USB_PORT>

    ![Select the correct port](.https://www.project-owl.com/assets/wiki/arduino_port.png "Select the correct port")

You are almost there. So far you downloaded Arduino IDE and the necessary files to get CDP working. What is left is uploading the firmware to the Ducks.

***

## PlatformIO
PlatformIO has its own IDE but what we use is the extension. This allows us to use our own favorite code editor to write firmware which is great! We don't have to download an IDE for each new tech hobby we have.


### Installing ClusterDuck-Protocol global

1. From the [PIO Home](https://docs.platformio.org/en/latest/integration/ide/vscode.html#setting-up-the-project) tab select `Libraries`
1. Search for `ClusterDuck Protocol` and install it

### Installing ClusterDuck-Protocol for project only

1. Create a `New Project` from the [PIO Home](https://docs.platformio.org/en/latest/integration/ide/vscode.html#setting-up-the-project) tab
1. Choose a name, select the `Heltec Wifi LoRa 32 (V2) (Heltec Automation)` as board and `Arduino` as framework
1. Open the `platformio.ini` within your newly created project and add `lib_deps = ClusterDuck Protocol` at the end.


[PlatformIO]: <https://marketplace.visualstudio.com/items?itemName=platformio.platformio-ide>
[Arduino IDE]: <https://www.arduino.cc/en/Main/Software>
[USB to UART Bridge VCP Driver]: <https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers>
[ClusterDuck Protocol Repository]: <https://github.com/Code-and-Response/ClusterDuck-Protocol>