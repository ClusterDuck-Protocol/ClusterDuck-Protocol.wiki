# Quick Start

Open new sketch in Arduino IDE and include the ClusterDuck library


```c
#include "ClusterDuck.h"
```

Create ClusterDuck object

```c
ClusterDuck duck;
```

Initializes the ClusterDuck class object

**In setup()**

```c
duck.begin(baudRate);
```

Initializes the baud rate for serial printing and messaging. You can adjust to your desired baud rate.

* int baudRate -- Default is 115000

Set device ID and captive portal form length.

```c
duck.setDeviceId(String deviceId, const int formLength);

```

* String deviceId -- input the device ID used to identify your registered device on the web -- do not leave null or empty string
* const int formLength -- (optional) define the number of captive portal form fields -- Default is 10 to match our default captive portal template

Setup DuckLink

```c
duck.setupDuckLink();
```
 or

```c
duck.setupMamaDuck
```

can also be used here to setup a MamaDuck, however you cannot use both in the same sketch.


**In loop()**

Add corresponding Duck run code. Must be of the same device type as used in `setup()`. (e.g. if `duck.setupMamaDuck()` is used in `setup()` use `duck.runMamaDuck()`)


```c
duck.runDuckLink();
```

Your sketch should look something like this:

```c
#include "ClusterDuck.h"
ClusterDuck duck;

void setup() {
// put your setup code here, to run once:
    duck.begin();
    duck.setDeviceId("Z", 10);
    duck.setupDuckLink();
}

void loop() {
// put your main code here, to run repeatedly:
    duck.runDuckLink();
}
```

Now compile and upload to your device. If using a Heltec LoRa ESP32 board you should see a Duck Online message on the LED screen. You can now open your phone or laptop's wifi preferences and connect to the `SOS DuckLink Network`!


### API

```c
setDeviceId(String deviceId, const int formLength)
```

* Set device ID and captive portal form length. Do not leave deviceId _null_ or as an empty string. formLength defaults to 10. Use in `setup()`.

```c
void begin(int baudRate)
```

* Initialize baud rate for serial. Use in `setup()`.

```c
void setupDisplay(String deviceType)
```

* Initializes LED screen on Heltec LoRa ESP32 and configures it to show status, device ID, and the device type. Use in `setup()`.

```c
void setupLoRa(long BAND, int SS, int RST, int DI0, int TxPower)
```

* Initializes LoRa radio. If using Heltec LoRa ESP32 set SS to , RST to and DIO to . TxPower corresponds to the the transmit power of the radio (max value: 20). Use in `setup()`.

```c
void setupPortal(const char *AP)

```

* Initializes the captive portal code. \*AP is the value that will be displayed when accessing the wifi settings of devices such as smartphones and laptops. Use in `setup()`.

```c
bool runCaptivePortal()
```

* Processes requests coming through the captive portal. Returns `true` if there is a new submission. Use this in your `loop()` function to run continuously.

```c
void setupDuckLink()
```

* Template for setting up a DuckLink device. Use in `setup()`

```c
void runDuckLink()
```

* Template for running core functionality of a DuckLink. Use in `loop()`.

```c
void setupMamaDuck()
```

* Template for setting up a MamaDuck device. Use in `setup()`.

```c
void runMamaDuck()
```

* Template for running core functionality of a MamaDuck. Use in `loop()`.

```c
String * getPortalDataArray()
```

* Returns webserver arguments based on formLength as an array of `Strings`.

```c
String getPortalDataString()
```

* Returns webserver arguments based on formLength as a single String with arguments separated by *

```c
void sendPayloadMessage(String msg)
```

* Packages msg into a LoRa packet and sends over LoRa. Will automatically set the current device's ID as the sender ID and create a UUID for the message.

```c
void sendPayloadStandard(String msg, String senderId = "", String messageId = "", String path = "")
```

* Similar to and might replace `sendPayloadMessage()`. senderId is the ID of the originator of the message. messageId is the UUID of the message. ms is the message payload to be sent. path is the recorded pathway of the message and is used as a check to prevent the device from sending multiple of the same message.

```c
void couple(byte byteCode, String outgoing)
```

* Writes data to LoRa packet. outgoing is the payload data to be sent. byteCode is paired with the outgoing so it can be used to identify data on an individual level. Reference `setDeviceId()` for byte codes. In addition it writes the outgoing length to the LoRa packet.
* Use between a `LoRa.beginPacket()` and `LoRa.endPacket()` (note: `LoRa.endPacket()` will send the LoRa packet)

```c
String readMessages(byte mLength)
```

* Returns a String. Used after `LoRa.read()` to convert LoRa packet into a String.

```c
bool checkPath(String path)
```

* Checks if the path contains deviceId. Returns bool.

```c
String * getPacketData(int pSize)
```

* Called to iterate through received LoRa packet and return data as an array of Strings.
* Note: if using standard byte codes it will store senderId, messageId, payload, and path in a Packet object. This can be accessed using `getLastPacket()`


```c
void restartDuck()
```

* If using the ESP32 architecture, calling this function will reboot the device.

```c
void reboot(void *)

```

* Used to call `restartDuck()` when using a timer

```c
void imAlive(void *)
```

* Used to send a '1' over LoRa on a timer to signify the device is still on and functional.

```c
String duckMac(boolean format)
```

* Returns the MAC address of the device. Using `true` as an argument will return the MAC address formatted using ':'

```c
String uuidCreator()
```

* Returns as String of 8 random characters and numbers

```c
String getDeviceId()
```

* Returns the device ID

```c
Packet getLastPacket()
```

* Returns a Packet object containing senderId, messageId, payload, and path of last packet received.
* Note: values are updated after running `getPacketData()`
