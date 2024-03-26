PlatformIO has its own IDE but what we use is the extension. This allows us to use our own favorite code editor to write firmware which is great! We don't have to download an IDE for each new tech hobby we have.


### Installing ClusterDuck-Protocol global

1. From the [PIO Home](https://docs.platformio.org/en/latest/integration/ide/vscode.html#setting-up-the-project) tab select `Libraries`
1. Search for `ClusterDuck Protocol` and install it

### Installing ClusterDuck-Protocol for project only

1. Create a `New Project` from the [PIO Home](https://docs.platformio.org/en/latest/integration/ide/vscode.html#setting-up-the-project) tab
1. Choose a name, select the `Heltec Wifi LoRa 32 (V2) (Heltec Automation)` as board and `Arduino` as framework
1. Open the `platformio.ini` within your newly created project and add `lib_deps = ClusterDuck Protocol` at the end.

### Manual Install 

1. Clone the CDP Repository to your local Machine
2. Go to PIO Home and click on Open project 
![Imgur](https://i.imgur.com/nLvanUW.png)

3. Navigate to your local repository and open an example File (You will need 1 MamaDuck and 1 Papaduck for a simple network)
![Imgur](https://i.imgur.com/HvY1JCj.png)
4. Edit your Platformio.ini on line number 23 to your local repository path.
  **Remove ClusterDuck Protocol on line 22**
![Imgur](https://i.imgur.com/XFAdBeC.png)
5. click on the Check Icon to compile the Example 
![Imgur](https://i.imgur.com/xHeneMx.png)


##  Configure Your First ClusterDuck Network on PlatformIO using VSCode
### Step 0: Install PlatformIO’s Extension
If you do not have VSCode, install it [here](https://code.visualstudio.com/download).

1. Go to VSCode’s extension manager and search for the ‘PlatformIO IDE’ extension.

![Imgur](https://i.imgur.com/cIpFXwm.png)

### Step 1: Clone the CDP Repository

1. In terminal, navigate to your desired folder. (usually in Documents folder)

2. Clone the CDP repository: `git clone https://github.com/ClusterDuck-Protocol/ClusterDuck-Protocol.git`

3. Navigate to the CDP repository: `cd ClusterDuck Protocol`

![Imgur](https://i.imgur.com/2SllGvO.png)

### Step 2: Configure MamaDuck

1. Click on the PlatformIO icon on the sidebar.

2. Click on Pick a Folder and open ClusterDuck-Protocol/examples/1.Ducks/MamaDuck when prompted.

![Imgur](https://i.imgur.com/PPq8Hqo.png)

3. In the MamaDuck.ino file, set your MamaDuck ID on line 33: `std::string deviceId("MAMA0001");` Make sure the final ID is 8 characters long.
You can use the default. Each device is required to have a unique identifier to operate properly in the network.

![Imgur](https://i.imgur.com/rOH81y6.png)

4. In the platformio.ini file, the configurations to build your MamaDuck is in there. All you have to do is select the environment you are using. In my case, I'm using a Heltec Wifi Lora 32 V2, so I can select its environment as the default by commenting it out in this file. 
_Note that I’m selecting the production environment because I want to use the released CDP instead of a local copy. If you clone the CDP repo, modify some files, and want to build one of the examples to reflect your changes, you should select the local environment instead._

5. After setting your MamaDuck ID and board environment, click the upload icon on the taskbar. 

![Imgur](https://i.imgur.com/LjkQBR7.png)

6. If the upload was successful, click on the serial monitor icon on the taskbar and check that your MamaDuck was configured correctly. Once the setup is completed, you should see a `[MAMA]: Setup OK!` message in the serial

![Imgur](https://i.imgur.com/ao7U5p9.png)


### Step 3: Configure PapaDuck-Basic
_There are two PapaDuck examples listed in ClusterDuck-Protocol/examples/1.Ducks: PapaDuck and PapaDuck-Basic. 
The PapaDuck example forwards all messages (except pings) to the cloud, while the PapaDuck-Basic doesn’t send to the cloud. We’ll be using the PapaDuck-Basic to communicate with our MamaDuck and output messages to the serial monitor in JSON format._
1. Disconnect your MamaDuck from the computer and get another development board.
2. On a new window (or by clicking Open in the PlatformIO extension on the same window –shown with an asterisk), open the ClusterDuck-Protocol/examples/1.Ducks/PapaDuck-Basic as a PlatformIO project.
![Imgur](https://i.imgur.com/ETsMFd4.png)
3. In the platformio.ini file choose your board development. In my case, I used the TTGO T-Beam (with a SX127x LoRa module). 
4. Click the upload icon on the taskbar.
![Imgur](https://i.imgur.com/d7qDRoL.png)
5. If the upload was successful, click on the serial monitor icon on the taskbar and check that your PapaDuck-Basic was configured correctly. Once the setup is completed, you should see a `[PAPA]: Setup OK!` message in the serial.
![Imgur](https://i.imgur.com/JqE5PpI.png)

### Step 4: Test the Network
1. With your PapaDuck-Basic still connected to your computer and its serial monitor open, plug your MamaDuck into any power source. Make sure both boards have their antennas attached.
2. Look in the serial monitor for any incoming messages from the MamaDuck. If messages start showing up, your network is working! 

![imgur](https://i.imgur.com/jTg04PQ.png)






[PlatformIO]: <https://marketplace.visualstudio.com/items?itemName=platformio.platformio-ide>
[Arduino IDE]: <https://www.arduino.cc/en/Main/Software>
[USB to UART Bridge VCP Driver]: <https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers>
[ClusterDuck Protocol Repository]: <https://github.com/Code-and-Response/ClusterDuck-Protocol>