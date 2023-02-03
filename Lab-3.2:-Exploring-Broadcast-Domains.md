In this lab, we utilized the Wireshark application and terminal in a Linux virtual machine to observe and understand broadcast domains on a layer 2 LAN. No problems were encountered and no troubleshooting was required.

* ARP Broadcasts send a message from one workstation to the rest of the system for a specific response.
* ARP Caches store the MAC address of recently resolved IP addresses for future reference.
* ARP Requests are necessary when a system tries to connect to a system on a different network.

Packets can be captured by:
* Opening the Wireshark application.
* Starting a capture.
* Performing a ping where needed.
* Stopping the ping and the capture a few seconds later.

Network traffic can be observed by:
* Filtering through the packets.
* Clicking on the packet that you would like to observe.
* Double-clicking on the packet to view additional information regarding it.