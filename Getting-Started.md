# Getting Started
## Building a Simple ClusterDuck Network
Here we will go over step-by-step on how to build a simple ClusterDuck Network (CDN). A simple CDN consists of only a MamaDuck and a PapaDuck. With these two Ducks, we can generate a small mesh network, send data and collect it. 


1. [Acquire ESP32 LoRa Development Boards](https://github.com/Code-and-Response/ClusterDuck-Protocol/wiki/hardware)
1. [Install Arduino IDE or PlatformIO](https://github.com/Code-and-Response/ClusterDuck-Protocol/wiki/software)
1. [Install the ClusterDuck Protocol and Its required Libraries](https://github.com/Code-and-Response/ClusterDuck-Protocol/wiki/firmware)
1. [Upload the Firmware to the Development Boards](https://github.com/Code-and-Response/ClusterDuck-Protocol/wiki/firmware)
1. Deploy the ClusterDuck Network  

## Read the ClusterDuck Protocol
[Read the ClusterDuck Protocol (CDP)] to get an understanding on what it does and how it achieves it.

## Get the Hardware.
* [List of the hardware we recommend]. These are the minimum hardware we used for a simple CDN and it works.
* For a simple CDN, we need two Ducks (LoRa boards). (If you want to create a bigger network, you need to have more boards.)

## Get the Software
We need a compiler to compile and upload code to each of the Ducks. We recommend Arduino IDE and PlatformIO.
* [Arduino IDE]
* [PlatformIO]

## Get the Code from ClusterDuck Protocol
1. Clone CDP from Github [LINK]
2. Add the Basic Libraries for the CDP

## Setting up the PapaDuck
1. [Read about the PapaDuck]
2. Setting up the PapaDuck requires an additional step compared to the other Ducks. Since PapaDuck communicates with the internet, it needs a cloud platform to connect to. We recommend IBM Watson IoT Platform. 
   - [Create IBM Watson IoT Platform]
3. Open PapaDuck example code
4. Add your IBM Watson IoT credentials to the PapaDuck code.
   * Navigate to ClusterDuck-Protocol-examples -> PapaDuckExample -> PapaDuckExample.ino
   * Enter IBM Watson IoT Platform credentials inside the quotes. [Provide IMAGE]
5. Using a data cable connect a LoRa board to the computer and upload the code into the board

## Setting up the MamaDuck
1. [Read about the MamaDuck]
2. Open MamaDuck example code
   -Navigate to ClusterDuck-Protocol-examples -> MamaDuckExample -> MamaDuckExample.ino

<!--Links-->
[Read the ClusterDuck Protocol (CDP)]: <https://github.com/Code-and-Response/ClusterDuck-Protocol/wiki>
[List of the hardware we recommend]: <https://github.com/Code-and-Response/ClusterDuck-Protocol/wiki/hardware>
[Arduino IDE]: <https://github.com/Code-and-Response/ClusterDuck-Protocol/wiki/software#arduino-ide>
[PlatformIO]: <https://github.com/Code-and-Response/ClusterDuck-Protocol/wiki/software#platformio>
[Read about the PapaDuck]: <https://github.com/Code-and-Response/ClusterDuck-Protocol/wiki/ducks#papaduck>
[Create IBM Watson IoT Platform]: <https://github.com/Code-and-Response/ClusterDuck-Protocol/wiki/IoT#setting-up-the-ibm-watson-iot-platform>