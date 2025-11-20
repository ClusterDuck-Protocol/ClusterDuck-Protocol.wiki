![Duck Family](https://i.imgur.com/r6wx2TG.jpg)

## Overview
The **ClusterDuck Protocol** is built on top of LoRa radio and offers a lightweight routing solution and packet structure to allow for highly customizable **true mesh networks** with minimal congestion. It’s primarily built for IoT sensor networks, but has also been used for frequent text communications, rebuilding small configuration files over multiple packets, and more.

**Ducks** are nodes running firmware specifically built to work with the CDP. They offer a user-friendly way to interact with sensors and hardware to send data across the mesh and store it locally or in the cloud. 

There are 3 main Duck types, PapaDuck, MamaDuck, and DuckLink.
![wiki-section-border](https://i.imgur.com/ZFCnUPL.png)

## PapaDuck
The PapaDuck is the sink node/backhaul, it offers both relay functionality as well as MQTT integration to help store incoming packet data locally through something like InfluxDB, or in the cloud via OWL DMS or AWS solutions.

## MamaDuck
MamaDuck is the core mesh node. It offers relay and routing capabilities like the Papa, but conserves resources by not needing MQTT or Wifi capabilities by default. 

## Ducklink 
DuckLinks are a leaf node and offer no relay ability, having minimal routing. Their intention is as pure sensor nodes you can put at the edges of your network where data only needs to flow toward the backhaul. You can create a true mesh by only using Mama and Papa ducks, but have the option to add DuckLinks to create a **hybrid mesh**.


