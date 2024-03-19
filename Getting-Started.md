![Building some Ducks](https://i.imgur.com/smbjro1.jpg)
## Let's Build Some Ducks!
In this section we will go over step-by-step how to acquire the needed hardware and software, upload the ClusterDuck Protocol firmware to a device, and ultimately how to assemble several Ducks into a simple ClusterDuck Network (CDN). A simple CDN consists of a MamaDuck and a PapaDuck ([Read about the Duck Family](https://github.com/Call-for-Code/ClusterDuck-Protocol/wiki/The-Duck-Family)). With these two Ducks, we can generate a small network, connect to it with our phones, send data, and collect it. 

To get a basic setup of CDP running on some electronics, we first need to do a few things:
1. Get some hardware electronics where we will upload CDP! (options listed below)
2. Get the CDP firmware downloaded, and a compiler to run it on (such as Arduino IDE).
3. Load up your Ducks and start quacking.

![wiki-section-border](https://i.imgur.com/ZFCnUPL.png)

<!--

1. [Acquire ESP32 LoRa Development Boards](https://github.com/Code-and-Response/ClusterDuck-Protocol/wiki/hardware)
1. [Install Arduino IDE or PlatformIO](https://github.com/Code-and-Response/ClusterDuck-Protocol/wiki/software)
1. [Install the ClusterDuck Protocol and Its required Libraries](https://github.com/Code-and-Response/ClusterDuck-Protocol/wiki/install)
1. [Upload the Firmware to the Development Boards](https://github.com/Code-and-Response/ClusterDuck-Protocol/wiki/install)
1. Deploy the ClusterDuck Network  
-->

## 1. Get the Hardware
The minimal hardware to create a Duck is a microcontroller with a LoRa board, a power source, a data transfer cable, and an enclosure (optional). There are many combinations of electronics, batteries, and enclosures that can be used. We also open source few 3D print files for enclosures. Coming Soon!

Here are the boards currently supported by CDP:

* [Heltec LoRa ESP32 v2](https://heltec.org/project/wifi-lora-32/)

* [Heltec LoRa ESP32 v3](https://www.amazon.com/HiLetgo-Display-Development-Bluetooth-Unsoldered/dp/B07WHRS2XG)

* [TTGO T-Beam SX127x](https://www.lilygo.cc/products/t-beam-softrf?variant=43170139865269)

* [TTGO T-Beam SX126x](https://www.lilygo.cc/products/t-beam-softrf?variant=43170139734197)

* [CubeCell ASR6501 (SX1262x)](https://heltec.org/project/htcc-ab01-v2/)

* [CubeCell GPS (SX1262x)](https://heltec.org/project/htcc-ab02s/)
 
* For a simple ClusterDuck Network, you will want to make at least two Ducks. 
  * If you want to create a bigger network, you need to have more boards.

## 2. Get the Software
We need a compiler to compile and upload code to each of the Ducks. We recommend Arduino IDE, but some community members have used PlatformIO.
* I want to use Arduino IDE (most common)
   - [Install Arduino IDE and CDP on Windows](https://github.com/Code-and-Response/ClusterDuck-Protocol/wiki/windows)
   - [Install Arduino IDE and CDP on Linux](https://github.com/Code-and-Response/ClusterDuck-Protocol/wiki/Linux-CDP-Dev-Setup/)
   - [Install Arduino IDE and CDP on MacOs](https://github.com/Code-and-Response/ClusterDuck-Protocol/wiki/MacOS)
* I want to use PlatformIO

## 3. Setup the network 
Follow these steps after you set up a IDE on your computer.
[Installation manual](https://github.com/Code-and-Response/ClusterDuck-Protocol/wiki/install)



<!--Links-->
[Read the ClusterDuck Protocol (CDP)]: <https://github.com/Code-and-Response/ClusterDuck-Protocol/wiki>
[List of the hardware we recommend]: <https://github.com/Code-and-Response/ClusterDuck-Protocol/wiki/hardware>
[Arduino IDE]: <https://github.com/Call-for-Code/ClusterDuck-Protocol/wiki/software#arduino-ide>
[PlatformIO]: <https://github.com/Code-and-Response/ClusterDuck-Protocol/wiki/software#platformio>
[Get CDP from Github]: <https://github.com/Code-and-Response/ClusterDuck-Protocol>
[Read about the PapaDuck]: <https://github.com/Code-and-Response/ClusterDuck-Protocol/wiki/ducks#papaduck>
[Create IBM Watson IoT Platform]: <https://github.com/Code-and-Response/ClusterDuck-Protocol/wiki/IoT#setting-up-the-ibm-watson-iot-platform>
[Read about the MamaDuck]: <https://github.com/Code-and-Response/ClusterDuck-Protocol/wiki/ducks#mamaduck>