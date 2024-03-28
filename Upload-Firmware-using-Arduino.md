### 1. Install ClusterDuck Protocol and Dependencies
Search the library manager for "ClusterDuck Protocol" and install the latest release. You will be prompted in the bottom right corner of the IDE to install the library dependencies, click install.


### 2. Open sketch 
To navigate different the different Duck examples included in the ClusterDuck Protocol. We recommend starting with a MamaDuck, Go to File -> Examples -> ClusterDuck Protocol -> 1. Ducks -> MamaDuck

![Using Cluster Duck examples](https://i.imgur.com/Zinhiiv.png)



### 3. Setting Up a MamaDuck

Each device is required to have a unique identifier to operate properly in the network. In the MamaDuck.ino sketch, you can set the device ID on line 33: std::string deviceId("MAMA0001"); Make sure the final ID is 8 characters long. For our tutorial, we will use the default deviceID "MAMA0001". 

Compile and upload the sketch to your device, and check the serial monitor to make sure it's working. The monitor baud rate must be set to `115200`

![Install](https://i.imgur.com/JyoCXZD.png)

### 4. Setting Up a PapaDuck

The second Duck you need to set up is the PapaDuck, Disconnect your Mama from the computer and get another development board. Go to File -> Examples -> ClusterDuck-Protocol/examples/1.Ducks/PapaDuck-Basic and open the PapaDuck example.



With your PapaDuck-Basic still connected to your computer and its serial monitor open, plug your MamaDuck into any power source. Make sure both boards have their antennas attached.

Look in the serial monitor for any incoming messages from the MamaDuck. If messages start showing up, your network is working!

