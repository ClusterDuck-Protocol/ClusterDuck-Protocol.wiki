![Duck Family](https://i.imgur.com/r6wx2TG.jpg)
![duck border](https://i.imgur.com/Qk8gces.jpg)
## Meet The Duck Family
When the ClusterDuck Protocol was first developed there existed three types of ducks:  MamaDucks, PapaDucks, and DuckLinks. However, in most networks we've seen only two types of Ducks are primarily utilized (MamaDucks and PapaDucks) with a specialized third type (DuckLinks) for extreme low power use and edge sensors.

**PapaDuck** is a network gateway that forwards activity and data on any ClusterDuck Network up to the cloud.

**MamaDuck** acts as a network node, repeater, and in some cases a sensor device. The MamaDucks are the core elements that hold together ClusterDuck networks as they grow in size and activity.

**DuckLink** is an edge network node, typically smaller, lower power, and typically used for occasional sensor readings.

**All Ducks can be built from of a variety of electronics.  See [list of hardware](https://github.com/Call-for-Code/ClusterDuck-Protocol/wiki/hardware) for more information.**

![duck border](https://i.imgur.com/Qk8gces.jpg)

## The PapaDuck
The PapaDuck is the network gateway or uplink to the world wide web. When the PapaDuck receives a message from any other Duck, it will upload those transmission out of the network either to the internet, to a local area network server, or to a blind serial port using MQTT Server uplinks or TCP/IP protocols. The recipient server (MQTT or other) can be in the cloud, on a local PC, it doesn't really matter. This network gateway capacity is the primary function.  A PapaDuck could have sensors or a GPS, but it does not relay data throughout the ClusterDuck network (like a MamaDuck does).  

## The MamaDuck
Mama Duck functions on the mesh
The MamaDuck can serve multiple functions and often operates as the core nodes that form a ClusterDuck network. The first primary function is a network repeater or relay, that is to say the MamaDuck receives messages from the network and if it has not already seen the message it will forward it onward.  If a MamaDuck has already forwarded a particular message, the device will drop the message and does not forward it further.  

A secondary function of the mama duck is to provide a captive web portal over WiFi connections.  When connecting to a MamaDuck via WiFi on a consumer device (a phone or laptop), a web page appears (much like when you join a Starbucks wifi network).  This page may contain text fields for you to fill out and submit, potentially for disaster response operations or other communications needs. Once submitted, the MamaDuck will package (or compress) the data, create a message and send it out into the network where it will permeate and eventually find the PapaDuck and uplink out to the world wide web.

Other possible functions of the MamaDuck include acting as a variety of sensor foundations for almost any type of application from location (GPS), to temperature, humidity, moisture, air quality, movement, etc.  The Duck can read the sensors and create a message from the data, and again send it out to the network to eventually uplink out of the mesh.

## PapaDuck
A papa duck is the end of the cluster duck mesh network and uploads the data into either an MQTT server or a local PC via serial port blind data dump. The MQTT server can be in the cloud, on a local PC, it doesn't really matter.  You must have at least 1 papa duck for the Cluster Duck Protocol to function and have data uploaded out of the Cluster Duck mesh. Papa ducks receive data from Mama ducks or ducklings, it is immediately uploaded out of the mesh network. The connection to the real world can be hardwired Ethernet, WiFi, or serial port depending on type of hardware. Papa ducks are the up-link from the mesh network to the rest of the world.
If you have more than one papa duck in the mesh it is quite possible that you will get duplicate messages because of how the mesh works so be prepared to have to de-duplicate your database or serial data stores.
Known Papa Duck Types: 
MQTT Server uplinks, or mesh to TCP/IP networks
Papa Duck – mesh to TCP/IP Network/Internet.
There is a Papi variant that does mesh to local lan, the code bases should be merged, there is very little difference in the code bases.
 	
**Iridium Duck** – mesh to satellite data to the Internet. Also known as the “Dish Duck”.
 	
**Cell Duck** – mesh to TCP/IP network via GSM or LTE or LTE/IoT data. 	
### Serial uplinks
**Papi Duck** – mesh to blind serial out to local PC.


The mesh is currently LoRa only but this may change.  There are many variants of the primary types of duck (papa, mama). Any duck type can have GPS, Real Time Clock or sensors installed, though in most cases the mama gets sensors captive portal, etc. Any duck type can use mains power, battery power, solar, wind or a mix of power sources. Some ducks are optimized for battery or solar operations as they are expected to be in the field when mains power is out and they may be downgraded to a duckling to reduce power comsumption. Any duck can be placed in a waterproof container and made to float, or may be tethered in trees when infrastructure is missing from emergency events. The types are described below.

## MamaDuck
A mama duck is the mesh hub of the cluster duck protocol and moves data eventually towards a papa duck, data may hop between several mama ducks before finally getting to a papa duck. Mama ducks are cluster points for ducklings if used (ducklings are never relays) and Mama ducks can have a WiFi radio and serve web pages via it’s captive web portal and can have a wide range of sensors installed.  They send the submitted data into the mesh,  also they relay data further into the mesh to eventually to the papa duck to uplink out of the mesh.
Known Mama Duck Types:
Mama Duck – mesh to mesh network relay, may have a WiFi radio for captive portal but can be turned off to conserve power.


**DiscoDuck** – optimized to be used where cellular and WiFi is saturated. Provides two way communication using an Android chat app.
 	
**Porta Duck** – heavily optimized for handheld battery operations.
 	
**ClusterFlock** – Ducklings attached to a drone for aerial deployment.
 	
**DuckDuck** – Ducklings optimized to be in the air (drone) and/or dropped in water.
 	
**GPS** – Duckling optimized for location servers with GPS.
 	
**Space Duck** – Optimized with sensors, may not have a WiFi captive portal.
 	
**HopsLink** – DuckLinks with sensors optimized for beer delivery.
 	
**BluDuck** – optimized to use Bluetooth instead of WiFi for captive portal.



## Ducklink 
Link ducks or Ducklinks are a source of data at the edge of the Cluster Duck protocol. They are not normally used anymore, they may have captive portals, sensors of many kinds, including sensors to detect distance to the nearest mama duck or papa duck. Ducklinks connect to mama ducks and pass data to them, or if within range of a papa duck pass data directly to the papa duck.  They do not cross connect to any other Ducklinks.  They are normally used when it is important to conserve power.



**Ducklink** – Has onboard WiFi captive portal, relays data from captive portal to nearest mama duck.  Can have any kind of sensor installed but is normally used when extreme low power consumption is needed, the duck may be put to sleep when not reading sensors to conserve power. 
Detector Duck – Designed to detect LoRa signal to assist deploying more mama ducks to expand the mesh.  Will only detect mama and papa ducks, not other ducklings. This duck does not normally send data into the mesh, it is used by humans to determine where to deploy more mama ducks to increase the mesh.

