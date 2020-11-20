![](https://i.imgur.com/zAiusvz.jpg)

# Welcome to the ClusterDuck Protocol (CDP)!
The CDP is a firmware for Internet-of-Things electronics devices that utilizes LoRa (Long Range radio), Bluetooth, WiFi, and a variety of sensor integrations.  This customizable technology gives you the ability to set up ad-hoc sensor and communications networks in areas where connectivity may be challenging, hard to work with, or nonexistent.

You might be here looking for information on some key concepts:
* I want to make my first Duck!  [Get Started](https://github.com/Call-for-Code/ClusterDuck-Protocol/wiki/getting-started)
* I want to watch some tutorial videos!  [CDP Video Tutorials](https://github.com/Call-for-Code/ClusterDuck-Protocol/wiki/videos)
* There are types of Ducks?  What is the difference between each?  [The Duck Family](https://github.com/Call-for-Code/ClusterDuck-Protocol/wiki/The-Duck-Family)
* Ok so with this a Duck family what kind of projects are being built?  [Active Duck Projects](https://github.com/Call-for-Code/ClusterDuck-Protocol/wiki/duck-projects)
* I am fairly experienced, and I want to understand CDP data structures.  [Message Handling](https://github.com/Call-for-Code/ClusterDuck-Protocol/wiki/MessageHandling)
* Just give me the API stuff. [CDP API Documentation](https://call-for-code.github.io/ClusterDuck-Protocol/html/index.html)

![wiki-section-border](https://i.imgur.com/YXloe0R.jpg)

## Why did we make the ClusterDuck Protocol?
![Hurricane Maria 2017](https://i.imgur.com/q5PAIbj.jpg)
In 2017 Hurricane Maria, a category-5 hurricane, hit Puerto Rico and wreaked havoc on the island. Not only did it destroy people’s homes but also people’s ways of communicating. Cell towers and generators were destroyed leaving people not able to communicate with anybody. Communication is very crucial during a crisis. Without communications civilians cannot reach out for help nor can responders reach out to civilians for critical, life-saving information.

The [ClusterDuck Protocol] (CDP) was created by [Project OWL] to solve this problem. When all infrastructure is down, it restores that 1% of communication that people need to save lives. Civilians can send short messages providing their locations, emergencies, and other information to people who can help them. And local governments and responders can reach out to the public to provide critical information.

Since its creation, the vision for the CDP has grown beyond just servicing people in need after a hurricane to other natural disasters such as earthquakes, wildfires, cellular congestion (large events), sensor networks, and more. Project OWL open-sourced this project in March 2020 so that the CDP can reach the communities that need it as fast as possible and continue to explore new implementations.

## How does it work?
![overview](https://www.project-owl.com/assets/wiki/cdp-explain-gif.gif)
To provide communication, the CDP generates an ad-hoc mesh network by deploying IoT devices. We call these devices Ducks and a network of them is called ClusterDuck Network (CDN). There are 3 basic types of Ducks at the heart of CDN: [DuckLink], [MamaDuck], and [PapaDuck]. 

Civilians connect with DuckLinks (without the need to have specific hardware or pre-downloaded software) to submit their emergency message. The DuckLinks communicates that message with the MamaDucks. And the MamaDucks communicate that message with the PapaDuck. The PapaDuck can push the message up to the cloud or store it locally.
In the CDN, there are two methods of communication being utilized, WiFi and LoRa. Civilians use WiFi to communicate with the DuckLinks and the Ducks communicate with each other using LoRa technology. 

The DuckLinks serve as edge nodes that only transmit data. These function as remote sensors or as additional access points to a [Captive Portal]. MamaDucks inherit the same functionality of the DuckLinks, but also receive messages. MamaDucks repeat messages from DuckLinks and other MamaDucks until the message reaches a PapaDuck. PapaDucks are the endpoint of the network where all of the data is collected and can be stored or pushed up to the cloud.


[Project OWL]: <https://www.project-owl.com/>
[ClusterDuck Protocol]: <https://clusterduckprotocol.org/>
[Slack Workspace]: <https://www.project-owl.com/slack>
[Captive Portal]: <https://github.com/Code-and-Response/ClusterDuck-Protocol/wiki/Captive-Portal>
[DuckLink]: <https://github.com/Code-and-Response/ClusterDuck-Protocol/wiki/ducks#ducklink>
[MamaDuck]: <https://github.com/Code-and-Response/ClusterDuck-Protocol/wiki/ducks#mamaduck>
[PapaDuck]: <https://github.com/Code-and-Response/ClusterDuck-Protocol/wiki/ducks#papaduck>
