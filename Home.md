![](https://i.imgur.com/zAiusvz.jpg)

# Welcome to the ClusterDuck Protocol (CDP)!
The CDP is a firmware for Internet-of-Things electronics devices that utilizes LoRa (Long Range radio), Bluetooth, WiFi, and a variety of sensor integrations.  This customizable technology gives you the ability to set up ad-hoc sensor and communications networks in areas where connectivity may be degraded, hard to work with, or nonexistent.

You might be here looking for information on some key concepts:
* I want to make my first Duck!  [Getting Started](https://github.com/Call-for-Code/ClusterDuck-Protocol/wiki/getting-started)
* I want to watch some tutorial videos!  [CDP Video Tutorials](https://github.com/Call-for-Code/ClusterDuck-Protocol/wiki/videos)
* There are types of Ducks?  What is the difference between each?  [The Duck Family](https://github.com/Call-for-Code/ClusterDuck-Protocol/wiki/The-Duck-Family)
* What kind of projects are being built with the Duck family?  [Active Duck Projects](https://github.com/Call-for-Code/ClusterDuck-Protocol/wiki/duck-projects)
* I am fairly experienced, and I want to understand CDP data structures.  [Message Handling](https://github.com/Call-for-Code/ClusterDuck-Protocol/wiki/MessageHandling)
* Just give me the API stuff. [CDP API Documentation](https://call-for-code.github.io/ClusterDuck-Protocol/html/index.html)

![wiki-section-border](https://i.imgur.com/YXloe0R.jpg)

## Why did we make the ClusterDuck Protocol?
![Hurricane Florence](https://i.imgur.com/Qwg908E.jpg)
In 2017 [Hurricane Maria](https://en.wikipedia.org/wiki/Hurricane_Maria), a category-5 hurricane, brought unprecedented death and destruction to Puerto Rico.  This followed just days after similarly catastrophic [Hurricane Harvey](https://en.wikipedia.org/wiki/Hurricane_Harvey) in Texas and [Hurricane Irma](https://en.wikipedia.org/wiki/Hurricane_Irma) in the Caribbean, and then a year later [Hurricane Florence](https://en.wikipedia.org/wiki/Hurricane_Florence) in the Carolinas.  In a 12 month window, these four Atlantic hurricanes combined to inflict an estimated 3000+ fatalities and $318 billion in economic damage.

Maria destroyed everything including our infrastructure for electricity and communications. Communications is a cornerstone of disaster response and without it, we have no means to reach out to loved ones, friends, or first responders.  Without modern networks, our ability to organize and coordinate an effective response is dramatically impaired.

The [ClusterDuck Protocol](https://www.clusterduckprotocol.org) (CDP) was created by [Project OWL](https://www.project-owl.com) to solve this problem. When infrastructure is down, the CDP can help restore that 1% of critical communication that people need to find loved ones and first responders.

Applications of the CDP have grown beyond Hurricane response to adapt for other natural disasters (such as earthquakes, wildfires), cellular congestion (large events, festivals, sports), sensor networks (farmland, offshore industrials), and more. Working with the Linux Foundation, Project OWL [open-sourced the CDP in March 2020](https://www.linuxfoundation.org/press-release/2020/03/the-linux-foundation-open-sources-hardware-of-disaster-relief-project-that-won-first-call-for-code-global-challenge-led-by-ibm/) to supercharge development and more rapidly put this in the hands of the people and communities who need it most.

![wiki-section-border](https://i.imgur.com/YXloe0R.jpg)

## How does it work?
![Overview](https://i.imgur.com/G3jKXii.gif)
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
