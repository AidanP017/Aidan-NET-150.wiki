In this lab, we utilized the Cisco Packet Tracer application to observe and troubleshoot constructed networks.

**Challenge #1**

Here, there are two laptops connected to two switches and conjoined by a router. However, the laptops are not able to ping each other. The first thing I did to troubleshoot the problem was observe that the laptops displayed the correct IP configuration. I found that while the Foster laptop was assigned the correct information, the Skiff laptop did not have a default gateway assigned to it. Given that it was noted in the interface above that 192.168.1.1 was the default gateway of the side of the network including the Skiff laptop, I typed in the default gateway and was now able to ping successfully between both laptops. In this challenge, I primarily used the spot-the-differences approach.

**Challenge 2**

Here, the network has a similar construction to that of Challenge 1 and both laptops are once again unable to ping each other, but this time it is for a different reason. Given these details, I deduced that the problem was unrelated to the IP configurations for the laptops but rather had something to do with the route itself. This is when I found that one of the FastEthernet ports for the router was disabled and did not have an IP address and subnet mask matching the default gateway of the Skiff laptop. Once I enabled this port and assigned the appropriate IP address and subnet mask, I pinged between the two laptops and it worked successfully. In this challenge, I also primarily used the spot-the-differences approach but also considered the follow-the-path approach as I monitored the traffic path.

**Challenge 3**

