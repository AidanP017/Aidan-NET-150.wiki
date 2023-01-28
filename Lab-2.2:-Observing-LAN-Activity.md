In this lab, we utilized a Windows or Linux virtual machine to observe traffic in a local area network (LAN) device. No problems were encountered and no troubleshooting was required.

* **ip route show** --- the Linux version of **ipconfig /all**, used to view the IP addresses of devices listed.
* Note that running a ping in a Windows command prompt will stop on its own, but a ping in a Linux terminal will not stop until the user does so by typing ctrl-c.

**What is a MAC address and what are its components?**

The MAC address is a string of 48 1s and 0s with 6 bytes (48 bits) in length and displayed as 12 hexadecimal characters. It provides Layer 2 processing as well as information that allows data to reach its destination inside of a LAN. The first 6 codes in the hexadecimal form indicate the vendor of the network interface, while the last 6 codes are assigned by the vendor.

**How do you get a MAC address?**

MAC addresses can be obtained by typing **ipconfig** or **ipconfig /all** in a Windows command prompt or by typing **ip route show** in a Linux terminal. In Wireshark, you can obtain MAC addresses by selecting a packet and viewing its properties.

**What is Wireshark and how do you use it?**

Wireshark is an application for operating systems that allows users to capture the traffic of interfaces in a LAN device. It can be used by opening the application, starting a new capture, and specifying what interface you would like to capture. In this case, we captured an Ethernet interface and the interface of a website, which we stopped once the ping was complete in either our command prompt (Windows) or terminal (Linux).

**How do you find a protocol in Wireshark?**

You can find a protocol in Wireshark by right-clicking on a packet and identifying its name, which could be represented as an TCP. The protocol can be found in the "details" part of the selected packet.