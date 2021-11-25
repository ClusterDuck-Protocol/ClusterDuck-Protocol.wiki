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
* [List of hardware we have used and tested.](https://github.com/Call-for-Code/ClusterDuck-Protocol/wiki/hardware) There are several electronics boards we have used and tested.  While there are many we have tested and can confirm work, there may be many others that work we have not yet tried.  Some examples of hardware you can use to create a Duck:
    * [Heltec LoRa ESP32](https://www.amazon.com/MakerFocus-Development-Bluetooth-0-96inch-Display/dp/B076MSLFC9/ref=sr_1_5)
    * [TTGO T-Beam ESP32](https://www.amazon.com/TTGO-T-Beam-915Mhz-Wireless-Bluetooth/dp/B07PP7FTCZ/ref=sxts_sxwds-bia-wc-p13n1_0)
* For a simple CDN, you will want to make at least two Ducks. (If you want to create a bigger network, you need to have more boards.)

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