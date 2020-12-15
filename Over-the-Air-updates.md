If you have a ESP32 based board or a WiFi-capable development board you can use WiFi to update the duck's firmware. If you did not turn off WiFi on the duck OTA updating should always be available with the default examples.

We will flash the new ducks by sending a compiled binary Duck Firmware over WiFi to the duck. The first step would be to compile the Binary in the Arduino IDE and then send it to the Duck.

### 1. Compile the firmware into binary 

Open the Arduino IDE and the example or firmware you want to send to the Duck. 

Go to Sketch -> Export compiled Binary. The Exported Binary will be saved in the same folder as your `.INO` file

![binary](https://i.imgur.com/ZsQScgE.png)


### 2. Connect to the duck's WiFi 

![Wifi ap](https://i.imgur.com/VNWIgdP.png)

_On the left the PapaDuck on the right a Mamaduck or DuckLink_

### 3. Go to 192.168.1.1/update

You will need to open a browser and go to `http://192.168.1.1/update` and it will ask for your username and password.

Default:

* Username: username
* Password: password 

You will need to change the default username and password at line number [line number 307 and 308 of CDPCFG.h](https://github.com/Call-for-Code/ClusterDuck-Protocol/blob/9c0a58a67ec825d8268fba0186ec1bc3ca11c272/src/include/cdpcfg.h#L307)

![update](https://imgur.com/GZ7i2lW.png)

### 4. Upload the compiled binary

Once you are on the update page you can upload the compiled binary you want on your duck.

Click on Choose File and select the .bin folder from your computer.
![upload bin](https://i.imgur.com/ak8SDlI.png)
_Note: Every duck needs to have a different DuckID, So every duck needs a different compiled binary._