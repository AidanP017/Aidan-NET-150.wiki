In this lab, we utilized the command prompt/terminal and Wireshark application within a virtual machine to observe Address Resolution Protocol (ARP) operations and conclude how IP and MAC addresses operate within the system. No problems were encountered and no troubleshooting was required.

* **arp -d** --- clears an arp cache within a command prompt/terminal.
* **netsh interface ip delete arpcache** --- a non-administrative version of the **arp -d** command that performs the same function.

**How to Dump Arp Cache in Linux**

After you run a capture in the Wireshark application, the arp cache can be dumped in Linux by opening up a terminal and typing in one of the following commands: **arp -d** (which will usually ask for administrative permission) or **netsh interface ip delete arpcache**. Both commands were really helpful when it came to running captures in Wireshark so that way the cache from both captures would not intertwine and create a lot of confusion.