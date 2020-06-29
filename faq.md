
## General

#### How many ducks do I need to set-up to test if it works?

If you only want to test if it works, you need at least two ducks, a papa duck and mama duck. You can have a point to point network with the protocol with just 2 ducks. Adding more ducks will extend the network.

### Errors when compiling

#### fatal error: PubSubClient.h: No such file or directory

The cause of this error because the library is missing. To install the library, go to Sketch -> Include Library -> Manage Libraries. In the search box, type PubSub. Find and install PubSubClient by Nick O'Leary. 

#### Multiple libraries were found for "WiFi.h"

This issue occurred because when the program tried to compile, it came across two “Wifi.h” files and was not sure which one to choose. The Wifi.h that is needed is 

#### Linux issue with permission denied to port 
* ser_open(): can't open device "/dev/ttyACM0": Permission denied
* To fix this run the following commands via terminal 
$ sudo usermod -a -G dialout <username>
$ sudo chmod a+rw /dev/ttyACM0
* Replace username with your devices name & Replace /dev/ttyACM0 with your USB Port
* That can be found inside Arduino IDE via TOOLS > Port 
    
### Setup Issues

#### Board not displaying in Port

Make sure that the LoRa board is connected to the computer using a DATA TRANSFER CABLE. Not all cables are created equal. One of the cables transfer data from computer to computer. The other cable just charges devices but cannot transfer/receive data. Make sure you are using a data transfer cable.

### Cloud Errors

#### Data not uploading to the internet

Double check to see if the credentials (network and password) for WiFi are correctly inputted in the credentials.h file. 


## API Reference And Quickstart ClusterDuck Protocol

![The ClusterDuck Protocol](./assets/images/cdp.png "The ClusterDuck Protocol")


**[Github](https://github.com/Code-and-Response/ClusterDuck-Protocol)** 