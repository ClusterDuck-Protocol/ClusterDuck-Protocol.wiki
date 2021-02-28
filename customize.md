#### Full API documentation can be found [here](https://call-for-code.github.io/ClusterDuck-Protocol/html/class_duck.html#a65753b7b6eb80c4639f6bf165b8db9a6)


## MamaDuck

The default Mama Example has a class `duck.setupwithdefaults()` that sets up the minimum classed needed to use a MamaDuck, is sets up the following methods.

`setupRadio();`
`setupWifi();`
`setupDns();`
`setupWebServer();`
`setupOTA();`
  

You can customize your Mamaduck by using the [Custom Mama Example](https://github.com/Call-for-Code/ClusterDuck-Protocol/tree/master/examples/2.Custom-Mama-Example/Custom-Mama-Example), Pass in the correct values to the methods as shown below.

### Change Captive Portal name

You can change the SSID of the duck by passing in a new SSID in the setup. 

```
#include <MamaDuck.h>

// create a MamaDuck Instance
MamaDuck duck = MamaDuck();

void setup(){

  duck.setupWifi(const char * ap = "DUCK CUSTOM PORTAL");

}
```




### Change the Serial BaudRate 

Chnage the baud rate, baudRate default: 115200

`duck.setupRadio(int baudRate = 115200)`

### Change the Lora Radio Configuration
All of our supported development boards are defined in the [CDPCFG.h](https://github.com/Call-for-Code/ClusterDuck-Protocol/blob/master/src/include/cdpcfg.h)if you want to add another LoRa configuration to the setup us the following method:

`setupRadio	(	float 	band = CDPCFG_RF_LORA_FREQ,
int 	ss = CDPCFG_PIN_LORA_CS,
int 	rst = CDPCFG_PIN_LORA_RST,
int 	di0 = CDPCFG_PIN_LORA_DIO0,
int 	di1 = CDPCFG_PIN_LORA_DIO1,
int 	txPower = CDPCFG_RF_LORA_TXPOW 
)	`






