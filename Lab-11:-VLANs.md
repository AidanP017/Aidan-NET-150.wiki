In this lab, we utilized the Cisco Packet Tracer application to implement VLANs as well as configure switches to establish a network. No problems were encountered and no troubleshooting was required.

**Router On A Stick**

Router on a Stick defines a technique for a one-armed type of router that has a single physical or logical connection and involves connecting said router to a switch via an individual cable. This process enables IP routing between VLANs through the use of multiple sub-interfaces as well as involves the configuration of Trunk ports to ensure proper routing.

**How to Create VLANs on a Switch**

To create VLANs on a switch, click on the Switch and navigate to the **VLAN Database** in the **Config** tab. Then, assign a number and a name for the VLAN that is not one of the defaults and click **Add**. Once that is done, a VLAN can be assigned to an interface by clicking on an interface in the **Config** tab and selecting the VLAN from the drop-down menu.

**Note:** An interface that is configured as an Access port will only have a single VLAN assigned to it, but an interface that is configured as a Trunk port will assign all of the VLANs that are available in the range. Trunk ports will automatically assign VLANs, but Access ports will have to have VLANs manually assigned by the user.