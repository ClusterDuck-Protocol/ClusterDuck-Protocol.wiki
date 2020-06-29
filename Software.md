## Software
The code for the DuckLink is in this Github repository. But before we clone it, we need to make sure that we have a compiler. We recommend two compilers: [Arduino IDE] and [PlatformIO].

## Arduino IDE
Arduino IDE is a great place to start. To get set up with Arduino IDE, follow these steps:
1. Download the [Arduino IDE].
   * **For MacOS Users Only**: You need to also install the [USB to UART Bridge VCP Driver]. Once installed, make sure Silicon Labs is allowed (go to Mac System Preferences -> Security and Privacy -> General).
2. Install the necessary libraries for CDP to work
   * Open Arduino
   * Go to Preferences, and in the “Additional Boards Manager URLs” please add the following string :
https://dl.espressif.com/dl/package_esp32_index.json,https://adafruit.github.io/arduino-board-index/package_adafruit_index.json
![Add additional boards to Arduino](https://www.project-owl.com/assets/wiki/arduino_boards.png "Arduino Boards")

3. Load the Heltec ESP32 Board to your Arduino IDE.
   * In Arduino IDE, select Tools > Board > Boards Manager, and in the pop up window type “esp32” into the search field. You should see the “esp32 by Espressif Systems” library. Install this library.

You have completed the installation of the Arduino IDE compiler. Now its time to clone the [ClusterDuck Protocol Repository].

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