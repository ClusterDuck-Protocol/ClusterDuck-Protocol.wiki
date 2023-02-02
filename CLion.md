# So You Want to Upload CDP using Platformio in CLion? <br>
by: [Brenton Poke](https://github.com/BrentonPoke)

The first thing you have to do is make sure Platformio is installed using pip install platformio. After that, open up CLion and install the Platformio plugin. When you do this, you'll have to restart, and then you want to create a new project. A Platformio option will appear in the new project dialog, and you'll get options for dozens of boards. It will look like this:

![](https://camo.githubusercontent.com/fc2ccbbfb016b54259acdd4873645bcd61a4f9708f00a1cbdef9b3e453c6ddb7/68747470733a2f2f696d6775722e636f6d2f636868674f46392e706e67)

Select the board you need, and choose "arduino" as the framework. The platformio.ini file you get will look something like this:

```
src_dir = .

[env:heltec_wifi_lora_32_V2]
platform = espressif32
board = heltec_wifi_lora_32_V2
framework = arduino
```

To prepare to compile, you want to change the `src_dir` to where your own code resides. I want to point mine to main.cpp, which is currently in this directory structure:

![](https://camo.githubusercontent.com/2b934950ffa5d0957e887c5d553375e349222c12fc745870f20ae99a140d8490/68747470733a2f2f696d6775722e636f6d2f713278437135312e706e67)

The platformio.ini should look like this:
```
[platformio]
src_dir = src

[env:heltec_wifi_lora_32_V2]
platform = espressif32
board = heltec_wifi_lora_32_V2
framework = arduino
monitor_speed = 115200
monitor_filters = time
```

As you can see, I also set the monitor_speed and monitor_filters for the board. But now comes the part we're waiting for. The dependencies can be listed line-by-line like so, using either Platformio identifiers or github links!

```
lib_deps =
    Update
    ArduinoOTA
    jgromes/RadioLib@^5.0.0
    contrem/arduino-timer @ ^2.3.0
    bblanchon/ArduinoJson@^6.19.4
    https://github.com/Call-for-Code/ClusterDuck-Protocol.git

; uncomment for OTA update
; upload_port = duck.local
```

This can go right under the rest of the platformio.ini. Here, the CDP is linked, which will take care of all the other libraries except for RadioLib. That is included with PlatformIO's own identifier for the library.

## Notes on "Includes"
* PlatformIO's plugin does not keep CLion from sounding the alarm on missing libraries immediately. So a portion of the `main.cpp` for this project will look like this:
![](https://camo.githubusercontent.com/d9872076e3c6b6958d58bef9b25041d0ec0e5c91c8b65ae9e7a225a457f79a44/68747470733a2f2f696d6775722e636f6d2f684f6d304631462e706e67)

![](https://camo.githubusercontent.com/2e13b4538ec5ea9a3e439c85203d2680de4a6c12a655fc2f00b7b5d9790aed29/68747470733a2f2f696d6775722e636f6d2f614161554131642e706e67)

But there is a fix! Run platformio init --ide clion to re-init the project, then restart the IDE. This was gleaned from [here](https://github.com/platformio/platformio-core/issues/1674).

Even if you don't do this, the code will still compile, given other conditions of C++ files are met. There is a way around this: editing the CMakeLists file to explicitly declare include directors. This could look something like below:

```
include_directories(lib/pubsubclient/src/ lib/arduino-timer/src)
```

The lib folder is in the top of your directory tree, and the libraries are right below, with typical C++ project structure. If you want to include directories from CMakeLists, then you will have to have all those libraries locally somewhere. But, you will have code completion working.

One of those other conditions is typical C++ formatting helper functions. I noticed that .ino files from the Arduino IDE allow you to define helper functions in any order, meaning the parser will look first, compile later. CLion follows standard rules in that all helpers have to be defined before they're used, so many of the sketch files will have to be re-arranged.

Thank you @[Brenton](https://github.com/BrentonPoke) for spear heading how to deploy CDP using CLion!
