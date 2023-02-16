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

`Ether / IP / TCP 192.168.56.1:19566 > 192.168.56.104:ssh PA / Raw
Ether / IP / TCP 192.168.56.104:ssh > 192.168.56.1:19566 A / Padding
Ether / IP / TCP 192.168.56.104:ssh > 192.168.56.1:19566 PA / Raw
Ether / IP / TCP 192.168.56.1:19566 > 192.168.56.104:ssh PA / Raw
Ether / IP / TCP 192.168.56.104:ssh > 192.168.56.1:19566 A / Padding
Ether / IP / TCP 192.168.56.1:19566 > 192.168.56.104:ssh PA / Raw
Ether / IP / TCP 192.168.56.104:ssh > 192.168.56.1:19566 A / Padding
Ether / IP / TCP 192.168.56.104:ssh > 192.168.56.1:19566 PA / Raw
Ether / IP / TCP 192.168.56.1:19566 > 192.168.56.104:ssh A
00:a0:f4:08:2f:77 > 01:a0:f4:08:2f:77 (0x88b8) / Raw`

We can also use the `.show()` method which, if we previously captured several packets besides what `.summary()` shows us, we can visualize the numbering of the captured packets.

`capture.show()`

`0000 Ether / IP / TCP 192.168.56.1:19566 > 192.168.56.104:ssh PA / Raw
0001 Ether / IP / TCP 192.168.56.104:ssh > 192.168.56.1:19566 A / Padding
0002 Ether / IP / TCP 192.168.56.104:ssh > 192.168.56.1:19566 PA / Raw
0003 Ether / IP / TCP 192.168.56.1:19566 > 192.168.56.104:ssh PA / Raw
0004 Ether / IP / TCP 192.168.56.104:ssh > 192.168.56.1:19566 A / Padding
0005 Ether / IP / TCP 192.168.56.1:19566 > 192.168.56.104:ssh PA / Raw
0006 Ether / IP / TCP 192.168.56.104:ssh > 192.168.56.1:19566 A / Padding
0007 Ether / IP / TCP 192.168.56.104:ssh > 192.168.56.1:19566 PA / Raw
0008 Ether / IP / TCP 192.168.56.1:19566 > 192.168.56.104:ssh A
0009 00:a0:f4:08:2f:77 > 01:a0:f4:08:2f:77 (0x88b8) / Raw`

At the same time, with `.show()` we can see the captured packets in more detail by simply treating the variable in which we store the capture as a list and defining the index of the packet of interest as shown below:

`capture[9].show()`

`###[ Ethernet ]### 
  dst       = 01:a0:f4:08:2f:77
  src       = 00:a0:f4:08:2f:77
  type      = 0x88b8
###[ Raw ]### 
     load      = '\x00\x01\x00\\x91\x00\x00\x00\x00a\\x81\\x86\\x80\x1aGEDeviceF650/LLN0$GO$gcb01\\x81\x03\x00\\x9c@\\x82\x18GEDeviceF650/LLN0$GOOSE1\\x83\x0bF650_GOOSE1\\x84\x088n\\xbb\\xf3B\x17(\n\\x85\x01\x01\\x86\x01\x0b\\x87\x01\x00\\x88\x01\x01\\x89\x01\x00\\x8a\x01\x08\\xab \\x83\x01\x00\\x84\x03\x03\x00\x00\\x83\x01\x00\\x84\x03\x03\x00\x00\\x83\x01\x00\\x84\x03\x03\x00\x00\\x83\x01\x00\\x84\x03\x03\x00\x00'
`