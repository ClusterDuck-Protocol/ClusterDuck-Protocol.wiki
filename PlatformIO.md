# VSCode IDE

Prerequisites: [VSCode](https://code.visualstudio.com/download).

### Step 1: Install PlatformIO’s Extension

1. Go to VSCode’s extension manager and search for the ‘PlatformIO IDE’ extension.

   ![Imgur](https://i.imgur.com/cIpFXwm.png)

### Step 2: Get the latest ClusterDuck Protocol Release

1. In your web browser, navigate to [https://github.com/ClusterDuck-Protocol/ClusterDuck-Protocol/releases](https://github.com/ClusterDuck-Protocol/ClusterDuck-Protocol/releases)

2. Scroll to the bottom of the release that is tagged as latest and download the source file appropriate for you operating system.

(insert image)

3. Unzip the downloaded file into your desired working directory


### Step 3: Configure MamaDuck

1. Click on the PlatformIO icon on the sidebar.

2. Click on `Pick a Folder` and open the path where you unzipped your ClusterDuck-Protocol library.

   ![Imgur](https://i.imgur.com/PPq8Hqo.png)

3. In the `examples/Basic-Ducks/MamaDuck.ino` file, set your MamaDuck ID on line 33: `std::string deviceId("MAMA0001");` **Make sure the final ID is 8 characters long.**
You can use the default. Each device is required to have a unique identifier to operate properly in the network.

   ![Imgur](https://i.imgur.com/rOH81y6.png)

### Step 4: Upload Option One -- VSCode GUI

4. In the `platformio.ini` file, select the environment that matches the board you wish to upload to from the listed configurations. 
   * In my case, I'm using a `Heltec Wifi Lora 32 V2`, so I can select its environment as the default by making sure it is un-commented. You can only have one board un-commented at a time, so make sure all other boards have a `;` before them. 
      * _Note that I’m selecting the production environment because I want to use the released CDP instead of a local copy. If you modify source files and want to build one of the examples to reflect your changes, you should select the local environment instead._

5. After setting your MamaDuck ID and board environment, click the upload icon on the taskbar. 

   ![Imgur](https://i.imgur.com/LjkQBR7.png)

6. If the upload was successful, click on the serial monitor icon  on the taskbar and check that your MamaDuck was configured correctly. Once the setup is completed, you should see a `[MAMA]: Setup OK!` message in the serial monitor.

   ![Imgur](https://i.imgur.com/Jcluzn9.png)

## Upload Option Two -- PlatformIO CLI
_Make sure you have installed [PlatformIO CLI](https://platformio.org/install/cli) for this step.
1. Open your terminal or command line interface and navigate to your root project directory

2. Upload the example firmware using the following command template:
   ```
   EXAMPLE_DIR=[RELATIVE_EXAMPLE_PATH] platformio run -e [BOARD_ENVIRONMENT] -t upload
   ```
   The `-e` flag allows you to pass the desired board environment. The `-t` flag is to pass in the task to execute, in this case `upload` (default is `build`)

   Relative Paths for the Examples Included in the CDP:
   ```
   Basic-Ducks/DuckLink
   Basic-Ducks/MamaDuck
   Basic-Ducks/PapaDuck
   Basic-Ducks/DetectorDuck
   Custom-Mama-Examples/Custom-Mama-Detect
   Custom-Mama-Examples/Custom-Mama-Example
   Custom-Papa-Examples/AWS-PapaDuck
   ```
   If you don't supple an `EXAMPLE_DIR=` argument, it will default to `Basic-Ducks/MamaDuck`
        
    Officially Supported Board Environments for the CDP:<br />
    _Board names prefixed with `local_` will use your local version of the ClusterDuck Protocol. If you **do not** need to make any changes to the protocol, you should be using `prod_` ._ 
    ```
    prod_heltec_wifi_lora_32_V2
    local_heltec_wifi_lora_32_V2

    prod_heltec_wifi_lora_32_V3
    local_heltec_wifi_lora_32_V3

    prod_lilygo_t_beam_sx1276
    local_lilygo_t_beam_sx1276

    prod_lilygo_t_beam_sx1262
    local_lilygo_t_beam_sx1262

    prod_ttgo_lora32_v1_3
    test_ttgo_lora32_v1_3
    
    ```

   
   For example, if you want to run the example DuckLink firmware using a Lilygo T-Beam with the sx1276 LoRa chip and production CDP, you would run this command:
   ```
   EXAMPLE_DIR=Basic-Ducks/DuckLink platformio run -e prod_lilygo_t_beam_sx1276 -t upload
   ```


6. If the upload was successful, click on the serial monitor icon  on the taskbar and check that your MamaDuck was configured correctly. Once the setup is completed, you should see a `[MAMA]: Setup OK!` message in the serial monitor. Alternatively, you can run `platformio device monitor` in your terminal or command line.

   ![Imgur](https://i.imgur.com/Jcluzn9.png)