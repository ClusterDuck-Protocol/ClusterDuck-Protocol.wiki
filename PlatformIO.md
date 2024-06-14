# VSCode IDE

Prerequisites: We need [VSCode](https://code.visualstudio.com/download).

### Step 1: Install PlatformIO’s Extension

1. Go to VSCode’s extension manager and search for the ‘PlatformIO IDE’ extension.

   ![Imgur](https://i.imgur.com/cIpFXwm.png)

### Step 2: Clone the CDP Repository

1. In terminal, navigate to your desired folder. (usually in Documents folder)

2. Clone the CDP repository: 
   
   ```
   git clone https://github.com/ClusterDuck-Protocol/ClusterDuck-Protocol.git
   ```

3. Navigate to the CDP repository: 
   ``` cd ClusterDuck Protocol```

   ![Imgur](https://i.imgur.com/2SllGvO.png)

### Step 3: Configure MamaDuck

1. Click on the PlatformIO icon on the sidebar.

2. Click on Pick a Folder and open `ClusterDuck-Protocol/examples/1.Ducks/MamaDuck` when prompted.

   ![Imgur](https://i.imgur.com/PPq8Hqo.png)

3. In the `MamaDuck.ino` file, set your MamaDuck ID on line 33: `std::string deviceId("MAMA0001");` **Make sure the final ID is 8 characters long.**
You can use the default. Each device is required to have a unique identifier to operate properly in the network.

   ![Imgur](https://i.imgur.com/rOH81y6.png)

4. In the `platformio.ini` file, select the environment from the list configurations to build your MamaDuck. 
   * In my case, I'm using a `Heltec Wifi Lora 32 V2`, so I can select its environment as the default by commenting it out in this file. 
      * _Note that I’m selecting the production environment because I want to use the released CDP instead of a local copy. If you clone the CDP repo, modify some files, and want to build one of the examples to reflect your changes, you should select the local environment instead._

5. After setting your MamaDuck ID and board environment, click the upload icon on the taskbar. 

   ![Imgur](https://i.imgur.com/LjkQBR7.png)

6. If the upload was successful, click on the serial monitor icon  on the taskbar and check that your MamaDuck was configured correctly. Once the setup is completed, you should see a `[MAMA]: Setup OK!` message in the serial monitor.

   ![Imgur](https://i.imgur.com/Jcluzn9.png)


### Step 4: Configure PapaDuck-Basic
_There are two PapaDuck examples listed in `ClusterDuck-Protocol/examples/1.Ducks`: `PapaDuck` and `PapaDuck-Basic`. 
The PapaDuck example forwards all messages (except pings) to the cloud, while the PapaDuck-Basic example doesn’t send to the cloud. We’ll be using the PapaDuck-Basic to communicate with our MamaDuck and output messages to the serial monitor in JSON format._
1. Disconnect your MamaDuck from the computer and get another development board.
2. On a new window (or by clicking Open in the PlatformIO extension on the same window –shown with an asterisk), open the ClusterDuck-Protocol/examples/1.Ducks/PapaDuck-Basic as a PlatformIO project.

   ![Imgur](https://i.imgur.com/ETsMFd4.png)

3. In the `platformio.ini` file choose your board development. In my case, I used the TTGO T-Beam (with a SX127x LoRa module). 
4. Click the upload icon on the taskbar.

   ![Imgur](https://i.imgur.com/d7qDRoL.png)

5. If the upload was successful, click on the serial monitor icon on the taskbar and check that your PapaDuck-Basic was configured correctly. Once the setup is completed, you should see a `[PAPA]: Setup OK!` message in the serial monitor.

   ![Imgur](https://i.imgur.com/jBkTTNW.png)

### Step 5: Test the Network
1. With your PapaDuck-Basic still connected to your computer and its serial monitor open, plug your MamaDuck into any power source. Make sure both boards have their antennas attached.
2. Look in the serial monitor for any incoming messages from the MamaDuck. If messages start showing up, your network is working! 

   ![imgur](https://i.imgur.com/jTg04PQ.png)


# Using CLI
1. Install [PlatformIO CLI](https://platformio.org/install/cli)
2. Clone the ClusterDuck Protocol repository

   ```
   git clone https://github.com/ClusterDuck-Protocol/ClusterDuck-Protocol.git
   ``` 

3. Navigate to the example you want to upload. For this example, we will go to DuckLink.

   ```
   cd ClusterDuckProtocol/examples/1.Ducks/DuckLink
   ```

4. Connect the your board and select the environment in the `platform.ini` file and save it. Remember to uncomment out the environment that you will be using (remove the ';' in the beginning of the line). This case we are using `heltec_wifi_lora_32_V3`.
   ```
   [platformio]

   default_envs = heltec_wifi_lora_32_V3
   ;  default_envs = ttgo_t_beam
   ;  default_envs = zeroUSB
   ;  default_envs = cubecell_gps
   ;  default_envs = cubecell_board_v2
   ;  default_envs = test_heltec_wifi_lora_32_V3
   ;  default_envs = test_cubecell_board_v2
   ```

5. Upload the firmware using the following command:
   ```
   platformio run -e local_heltec_wifi_lora_32_V3 -t upload
   ```
   The `-e` command selects the environment. The `-t` targets the board

   _NOTE: These are the default boards that CDP supports. These boards start with `local_` and `prod_`. `local_` means you want to use your local CDP repository. `prod_` means you are using the CDP repo from Github as is._
    ```
    prod_heltec_wifi_lora_32_V2
    local_heltec_wifi_lora_32_V2

    prod_heltec_wifi_lora_32_V3
    local_heltec_wifi_lora_32_V3

    prod_ttgo_lora32_v1
    local_ttgo_lora32_v1

    prod_lilygo_t_beam_sx1262
    local_lilygo_t_beam_sx1262

    prod_cubecell_board_v2
    local_cubecell_board_v2

    release_cdp 
    local_cdp
    esp32
    ```

6. Open the serial monitor to see the data flow through with this command:
   ```
   platformio device monitor
   ```

7. You are done. The build and upload should be successful and you are ready to create your own CDP network!


[PlatformIO]: <https://marketplace.visualstudio.com/items?itemName=platformio.platformio-ide>
[Arduino IDE]: <https://www.arduino.cc/en/Main/Software>
[USB to UART Bridge VCP Driver]: <https://www.silabs.com/products/development-tools/software/usb-to-uart-bridge-vcp-drivers>
[ClusterDuck Protocol Repository]: <https://github.com/Code-and-Response/ClusterDuck-Protocol>