List of currently available topics:

``` 
 status // generic message (e.g non emergency messages)
 sensor // sensor captured data
 alert // an alert message that should be given immediate attention
 health // Device health status
 gps //gps
 mq7 // MQ7 Gas Sensor
 gp2y // GP2Y Dust Sensor
 bmp280 //bmp280 Barometric Pressure Sensor
 dht11  // DHT11 Temperature and Humidity Sensor
 pir //Infrared Sensor
```

To add your own topics, add them to `src/CdpPacket.h` and flash with the `local_` device environment in PIO.