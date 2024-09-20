# Class Lab 4-3
## Lab Description:
In this lab, we went through Cisco Packet Tracer again to observe a simple network with two networks.

## Useful Commands:
* ``ping``: Ping another network
* ``ip address``: In the console for the switches, entering the command ``ip address`` followed by the desired IP address and subnet mask allows the user to apply those configurations to that switch if successful.

## Issues Encountered:
While trying to connect the switches to the routers, the wires weren't connecting properly to the router. After some online research, I had realized that the router had not enabled the ports for the switches to connect to it. After enabling the ports, the switches were connected and worked fine. As well, I encountered an issue attempting to give the switches their IP addresses. In the console, I was unable to enter in the IP address as it would not recognize the command or said that the address was not valid. I ended up not adding the addresses, and the lab still functioned without it.

## Lab Questions
### Things to consider:
Document the use of "Simulation Mode"
* Upon clicking the button on the bottom right corner, simulation mode will be activated. In simulation mode, you can edit which packets will appear during the simulation. After selecting the packets, perform the task in which you want to capture traffic for (for this lab, it was HTTP packets). After starting the task (accessing the website), press the ``>|`` button in the simulation mode window until the process is completed. Afterwards, you can examine the packets that were captured during the simulation.

Document how to save configurations on routers
* To save configurations for a router, click on the router and click on the tab titled ``config``. In that tab, click on ``Settings``, which should open the interface for the router settings. Where it says ``NVRAM``, to the right next to ``Erase`` is an option called ``Save``. Clicking on ``Save`` will save your configurations for that router.

Enter useful Packet Tracer Tips/Tricks you pick up
* A useful trick I learned for Packet Tracer is to use the ``Capture Forward`` button in the bottom left of the screen. In real time, it allows the user to go "forward" in time, which can be helpful for quickly setting up connections between devices. As well, clicking on any of the devices in the bottom left section while pressing ``ctrl`` allows the user to place multiple devices down without having to click and drag repeatedly. Lastly, in the simulation tab, clicking on ``Edit Filters`` can help filter which packets are shown during a simulation, which avoids having to go through every packet to find the one you're looking for.

***