## DuckLink
These are the basic Ducks of the ClusterDuck Network (CDN). The DuckLinks create a WiFi access point where users can connect to it. It generates a Captive Portal where people can submit their emergencies. The DuckLinks collect that data and transmits it to the MamaDuck using LoRa (915 MHz in the United States, 433 MHz in Europe and Asia). Anyone with a working WiFi device such as a smartphone or laptop can connect to a DuckLink.

## MamaDuck
MamaDucks act as central hubs to the DuckLink. The MamaDuck is able to receive data over LoRa from DuckLinks and transmit that data further into the network. This transmission can occur through other MamaDucks on the way towards the PapaDuck (once again using LoRa). The MamaDuck has most of the same properties as a DuckLink, though small changes in the device firmware help to optimize the architecture of the network.

## PapaDuck
PapaDuck is the final Duck in the CDN. It acts like a gateway that collects data from MamaDucks and pushes the data to the the OWL Data Management System (DMS). PapDucks communicate with other Ducks using LoRa as well and communicates with the DMS using the internet. 

## DetectorDuck
When the CDN is up and running, how would you know if you are in range of the network? The solution is the DetectorDuck. A DetectorDuck can detect other Ducks close by. It uses an innate feature of a Duck that calculates a value called the Received Signal Strength Indicator (RSSI). The RSSI value tells how strong a signal is being received. If the RSSI is low, then the signal is weak and if it is high, then the signal is strong. Based on the RSSI value, a DetectorDuck can turn green (great signal), purple (good signal), red (fair signal), and blue (no signal). 

![DETECTRO DUCK](https://www.project-owl.com/assets/detector_vector.gif) 

There are a lot of benefits of the DetectorDuck. One of them is when setting up the CDN. it can be difficult to figure out where to deploy a Duck in the field. When deploying a Duck, we need to make sure it is connected fairly well with nearby Ducks. That is where the DetectorDuck comes in and makes sure that Ducks receive adequate signal from other nearby Ducks. It works by broadcasting a ping every 3 seconds and calculates the RSSI value of the pong of the nearest Duck device. 
