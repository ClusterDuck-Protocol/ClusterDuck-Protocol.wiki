![Building some Ducks](https://i.imgur.com/iK2V3rQ.jpg)
## Let's Build Some Ducks!
In this section we will go over step-by-step how to acquire the needed hardware and software, upload the ClusterDuck Protocol firmware to a device, and ultimately how to assemble several Ducks into a simple ClusterDuck Network (CDN). A simple CDN consists of a MamaDuck and a PapaDuck ([Read about the Duck Family](https://github.com/Call-for-Code/ClusterDuck-Protocol/wiki/The-Duck-Family)). With these two Ducks, we can generate a small network, connect to it with our phones, send data, and collect it. 
<!--

1. [Acquire ESP32 LoRa Development Boards](https://github.com/Code-and-Response/ClusterDuck-Protocol/wiki/hardware)
1. [Install Arduino IDE or PlatformIO](https://github.com/Code-and-Response/ClusterDuck-Protocol/wiki/software)
1. [Install the ClusterDuck Protocol and Its required Libraries](https://github.com/Code-and-Response/ClusterDuck-Protocol/wiki/firmware)
1. [Upload the Firmware to the Development Boards](https://github.com/Code-and-Response/ClusterDuck-Protocol/wiki/firmware)
1. Deploy the ClusterDuck Network  
-->

![https://i.imgur.com/Qk8gces.jpg](duck border)

## Get the Hardware
* [List of hardware we have used and tested.](https://github.com/Call-for-Code/ClusterDuck-Protocol/wiki/hardware). There are several electronics boards we have used and tested.  While there are many we have tested and can confirm work, there may be many others that work we have not yet tried.  Some examples of hardware you can use to create a Duck:
    * [Heltec LoRa ESP32](https://www.amazon.com/MakerFocus-Development-Bluetooth-0-96inch-Display/dp/B076MSLFC9/ref=sr_1_5)
    * [TTGO T-Beam ESP32](https://www.amazon.com/TTGO-T-Beam-915Mhz-Wireless-Bluetooth/dp/B07PP7FTCZ/ref=sxts_sxwds-bia-wc-p13n1_0)
* For a simple CDN, we need two Ducks (LoRa boards). (If you want to create a bigger network, you need to have more boards.)

## Get the Software
We need a compiler to compile and upload code to each of the Ducks. We recommend Arduino IDE and PlatformIO.
* [Arduino IDE]
* [PlatformIO]

## Install 
#### Arduino IDE
After you installed the Arduino IDE follow these steps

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


## Setting up the PapaDuck
1. [Read about the PapaDuck]
2. Setting up the PapaDuck requires an additional step compared to the other Ducks. Since PapaDuck communicates with the internet, it needs a cloud platform to connect to. We recommend IBM Watson IoT Platform. 
   - [Create IBM Watson IoT Platform]
3. Open PapaDuck example code
* Open the Arduino IDE and go to File -> Examples -> ClusterDuck Protocol -> 1.Ducks -> PapaDuckExample
4. Add your IBM Watson IoT credentials to the PapaDuck code.
   * Navigate to ClusterDuck-Protocol-examples -> PapaDuckExample -> PapaDuckExample.ino
   * Enter IBM Watson IoT Platform credentials inside the quotes. [Provide IMAGE]
5. Using a data cable connect a LoRa board to the computer and upload the code into the board
6. Compile the code into the board.
That is it. Now you have a PapaDuck connected to the internet. Next is building a MamaDuck to complete the simple CDN.

## Setting up the MamaDuck
1. [Read about the MamaDuck]
2. Open MamaDuck example code
* Open the Arduino IDE and go to File -> Examples -> ClusterDuck Protocol -> 1.Ducks -> MamaDuckExample
3. Using a data cable connect a LoRa board to the computer and upload the code into the board
4. Compile the code into the board.

#### And that is it! You should have a working ClusterDuck Network. Once again we went through how to build a simple CDN. If you would like to expand that, then you can add more MamaDucks (or DuckLinks) by getting more boards and repeating "Setting up the MamaDuck".


<!--Links-->
[Read the ClusterDuck Protocol (CDP)]: <https://github.com/Code-and-Response/ClusterDuck-Protocol/wiki>
[List of the hardware we recommend]: <https://github.com/Code-and-Response/ClusterDuck-Protocol/wiki/hardware>
[Arduino IDE]: <https://github.com/Call-for-Code/ClusterDuck-Protocol/wiki/software#arduino-ide>
[PlatformIO]: <https://github.com/Code-and-Response/ClusterDuck-Protocol/wiki/software#platformio>
[Get CDP from Github]: <https://github.com/Code-and-Response/ClusterDuck-Protocol>
[Read about the PapaDuck]: <https://github.com/Code-and-Response/ClusterDuck-Protocol/wiki/ducks#papaduck>
[Create IBM Watson IoT Platform]: <https://github.com/Code-and-Response/ClusterDuck-Protocol/wiki/IoT#setting-up-the-ibm-watson-iot-platform>
[Read about the MamaDuck]: <https://github.com/Code-and-Response/ClusterDuck-Protocol/wiki/ducks#mamaduck>