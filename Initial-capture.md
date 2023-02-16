## Scapy Capture

Note: This tutorial was developed in Visual Studio Code with Python version 3.10.6

This file shows the necessary process for capturing packages using the Scapy library, remember that we must install the respective Scapy library in our development environment, for this we can use the following command:

`pip install scapy`

Subsequently, to use its functions we import the library into our file:

`import scapy.all as scapy`

It is necessary to define a variable which we will use to store the capture.

Now we can capture the network traffic using the `sniff()` method, in which we must define the interface of interest to capture and the stop condition, in our case a packet capture limit which is defined with `count`:

`capture=scapy.sniff(iface='VirtualBox Host-Only Ethernet Adapter', count=10)`

After having performed the capture we can use the `summary()` method, which allows us to see roughly the capture that was developed:

`capture.summary()`

Ether / IP / TCP 192.168.56.1:19566 > 192.168.56.104:ssh PA / Raw
Ether / IP / TCP 192.168.56.104:ssh > 192.168.56.1:19566 A / Padding
Ether / IP / TCP 192.168.56.104:ssh > 192.168.56.1:19566 PA / Raw
Ether / IP / TCP 192.168.56.1:19566 > 192.168.56.104:ssh PA / Raw
Ether / IP / TCP 192.168.56.104:ssh > 192.168.56.1:19566 A / Padding
Ether / IP / TCP 192.168.56.1:19566 > 192.168.56.104:ssh PA / Raw
Ether / IP / TCP 192.168.56.104:ssh > 192.168.56.1:19566 A / Padding
Ether / IP / TCP 192.168.56.104:ssh > 192.168.56.1:19566 PA / Raw
Ether / IP / TCP 192.168.56.1:19566 > 192.168.56.104:ssh A
00:a0:f4:08:2f:77 > 01:a0:f4:08:2f:77 (0x88b8) / Raw
