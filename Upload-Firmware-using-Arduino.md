### 1. Install ClusterDUck Porotl


### 2. Open sketch 
To navigate different Ducks included in the ClusterDuck Protocol. We recommend starting with a MamaDuck, Go to File -> Examples -> ClusterDuck -> Ducks -> MamaDuck

![Using Cluster Duck examples](https://i.imgur.com/Zinhiiv.png)


### 3. Setting Up a MamaDuck

In the MamaDuck.ino file, set your MamaDuck ID on line 33: std::string deviceId("MAMA0001"); Make sure the final ID is 8 characters long. You can use the default. Each device is required to have a unique identifier to operate properly in the network.


![Install](https://i.imgur.com/JyoCXZD.png)

### 4. Setting Up a PapaDuck

The second Duck you need to set up is the PapaDuck, Disconnect your Mama from the computer and get another development board. You need to connect the Papa to your local WiFi network. Go to File -> Examples -> ClusterDuck -> Ducks -> PapaDuck and open the PapaDuck example.

For this duck you need to provide your local WiFi credentials for the WiFi network you want to connect to. Setup your SSID and Password between the “” in the code.

If you want to set up your own IoT cloud solution follow [these](https://github.com/Call-for-Code/ClusterDuck-Protocol/wiki/IoT#setting-up-the-ibm-watson-iot-platform) steps. If you want to use Project OWL's DMS (Data Management System) reach out to us [here](https:www.project-owl.com/slack). For both you will need to provide your Credentials in the PapaDuck Example as shown below. 




        #define SSID        ""
        #define PASSWORD    ""

        #define ORG         ""          
        #define DEVICE_ID   ""
        #define DEVICE_TYPE "PAPA"
        #define TOKEN       ""

     


After you put in your credentials press upload, follow the same steps as the MamaDuck. After the upload is complete open the serial monitor and look for `PapaDuck setup complete` (You might need to restart the board to see the boot information in the serial monitor).

If you see a lot of `..........` in the Serial monitor make sure your Wifi and IoT credentials are correct.

Note: You will need to be connected to both WiFi and MQTT before receiving any messages.

### 5. Test the Ducks

Now you have setup two Ducks you can test the network. Follow these steps to make sure they both work.

1. Connect The antennas to the development boards
2. Plug the MamaDuck into any power source and the PapaDuck into your computer
3. Open the Serial Monitor for the PapaDuck and wait for Setup Complete
4. Take out your phone or laptop and got to your wifi settings, Connect to **DUCK EMERGENCY PORTAL**
5. After you connected wait for the Captive Portal to show up (If it doesn't show up go to 192.168.1.1)
6. Fill in the captive portal and press submit
7. Look in the Serial Monitor from the PapaDuck and see if any messages came in or look in the DMS for any new data

  


