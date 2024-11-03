# Week One

## 8-27-24
* Introduction to the course & networking
* Created a tech journal through the Github repository wiki feature

***

## 8-29-24
OSI Model

* Open Systems Interconnection OSI is a network protocol framework that uses 7 layers
* The 7 layers define the different stages that data must go through to travel from one device to another over a network
   1. Physical
   2. Data Link
   3. Network
   4. Transport
   5. Session
   6. Presentation
   7. Application
   * "**P**eople **Do**n't **N**eed **T**hose **S**tupid **P**ackets **A**nyways"

OSI Model - Letter Analogy

* Application (Layer 7)
   * Network: The data that the computer is sending/receiving
   * Letter: The body of the letter
* Presentation (Layer 6)
   * Network: Compression, encryption, other encoding
   * Letter: Is it in code, abbreviated (texting)
* Session (Layer 5)
   * Network: Session set up and teardown
   * Letter: Tracking number
* Transport (Layer 4)
   * Network: Port numbers tell the receiver what application the data is for
   * Letter: Internal routing info on an envelope
* Network (Layer 3)
   * Network: IP addresses of sender and receiver
   * Letter: Street addresses and zip code of sender and receiver
* Data Link (Layer 2)
   * Network: Defines how the packets get onto the media
   * Letter: How do you get it to the postal service
* Physical (Layer 1)
   * Network: Physically send the bits over media
   * Letter: What service to use

Why OSI Matters

* Gives a visual description of what is going on with a particular networking system
* Helps narrow down problems
* Computer programming
* Tech vendors selling new products

OSI & Network Protocols

* You will cover OSI and relevant protocols in depth in NET-215
* Why use a layered model?
* One universal "protocol" for al data transmissions is inefficient
* Network developers realized the need to develop modular protocols that focus on one aspect of communication at a time
* Why use layered model like OSI?
* Dividing protocols into layers helps:
   * Both protocol designers and implementers manage the complexity
   * To concentrate on one aspect of communication at a given time

Benefits of OSI Model

* Using a layer model:
  * Assists in protocol design, because protocols that operate at a specific layer have defined information that they act upon and a defined interface to the layers above and below.
   * Fosters competition because products from different vendors can work together.
   * Prevents technology or capability changes in one layer from affecting other layers above and below.
   * Provides a common language to describe networking functions and capabilities.

OSI & "Packets"

* When we consider OSI and modern networking:
* Protocol information is appended or prepended to the data we send
* Devices inspect, and may change, the relevant "header" for that protocol/layer
* This process is known as "encapsulation"
* For Example:
   * "What time is it" might be the Data
   * Layer 3 would have the IP addresses of sender and receiver
   * Layer 2 would have the MAC addresses of the current (source) and next hop (destination)
   * We can see this "decoded" in Wireshark

### Labs
* [Class Lab 1-1](https://github.com/K-Trujillo/Cyber-Tech-Journal/wiki/Class-Lab-1%E2%80%901)