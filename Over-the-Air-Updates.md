With a ESP32 based board or a WiFi-capable development board we can use WiFi to update a duck's firmware (as long as WiFi is enabled in the ducks).

To flash a duck over-the-air (OTA), all we have to do is compile firmware as a binary in Arduino and send it to the ducks over WiFi. 
### 1. Compile the firmware into binary 

Open the Arduino IDE and the example or firmware you want to send to the Duck. 

Go to _Sketch_ -> _Export compiled Binary_. The Exported Binary will be saved in the same folder as your `.INO` file

![binary](https://i.imgur.com/ZsQScgE.png)


### 2. Connect to a duck's WiFi 

![Wifi ap](https://i.imgur.com/VNWIgdP.png)

_On the left the PapaDuck on the right a Mamaduck or DuckLink_

### 3. Go to 192.168.1.1/update

Connect to a duck's WiFi (e.g. PapaDuck Setup, or MamaDck), open a browser and go to `http://192.168.1.1/update.` It will ask for your username and password.

Default:

* Username: username
* Password: password 

You will need to change the default username and password at line number [line number 307 and 308 of CDPCFG.h](https://github.com/Call-for-Code/ClusterDuck-Protocol/blob/9c0a58a67ec825d8268fba0186ec1bc3ca11c272/src/include/cdpcfg.h#L307)

![update](https://imgur.com/GZ7i2lW.png)

### 4. Upload the compiled binary

Upload the compiled binary once you are in the update page.

Click on Choose File and select the .bin folder from your computer.
![upload bin](https://i.imgur.com/ak8SDlI.png)
_Note: Every duck needs to have a different DuckID, So every duck needs a different compiled binary._