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

***

## PlatformIO
PlatformIO has its own IDE but what we use is the extension. This allows us to use our own favorite code editor to write firmware which is great! We don't have to download an IDE for each new tech hobby we have.


[PlatformIO]: <https://marketplace.visualstudio.com/items?itemName=platformio.platformio-ide>
[Arduino IDE]: <https://www.arduino.cc/en/Main/Software>
[USB to UART Bridge VCP Driver]: <https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers>