In this lab, we utilized the Cisco Packet Tracer application to configure RIP routing for a small LAN network. At first, there were issues with getting the pings to work successfully, but once the next hop address information was re-configured the pings worked successfully. Otherwise, no other problems were encountered and no other troubleshooting was required.

**How to Configure RIPv2**

To configure RIPv2 on Cisco Packet Tracer, follow these steps:
* Left-click on a router
* Left-click on the **CLI** tab
* Press the **Enter** key in the interface
* Type **enable** if the router name does not have a number sign next to it
* Type **configure terminal**
* Type **router rip**
* Type **version 2**
* Type the default gateway (network address) of the network connected to the router (ex. **network 192.168.30.0**)
* Type the network address that is outbound from the other router that the first router is connected to (ex. **network 10.10.20.0**)
* Type **exit** until you leave the command line interface

**Note:** Whenever you want to display the IP route table in the interface, make sure you are not in **config** mode and just type **show ip route**.