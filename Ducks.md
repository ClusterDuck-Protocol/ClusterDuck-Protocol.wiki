## DuckLink
These are the basic Ducks of the ClusterDuck Network (CDN). The DuckLinks create a WiFi access point where users can connect to it. It generates a Captive Portal where people can submit their emergencies. The DuckLinks collect that data and transmits it to the MamaDuck using LoRa (915 MHz in the United States, 868Mhz in Europe and 433 MHz in Asia). Anyone with a working WiFi device such as a smartphone or laptop can connect to a DuckLink.

***

## MamaDuck
MamaDucks act as central hubs to the DuckLink. The MamaDuck is able to receive data over LoRa from DuckLinks and transmit that data further into the network. This transmission can occur through other MamaDucks on the way towards the PapaDuck (once again using LoRa). The MamaDuck has most of the same properties as a DuckLink, though small changes in the device firmware help to optimize the architecture of the network.

***

## PapaDuck
PapaDuck is the final Duck in the CDN. It acts like a gateway that collects data from MamaDucks and pushes the data to the the OWL Data Management System (DMS). PapDucks communicate with other Ducks using LoRa as well and communicates with the DMS using the internet. 