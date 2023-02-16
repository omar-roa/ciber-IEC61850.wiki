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

```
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
```

We can also use the `.show()` method which, if we previously captured several packets besides what `.summary()` shows us, we can visualize the numbering of the captured packets.

`capture.show()`

```
0000 Ether / IP / TCP 192.168.56.1:19566 > 192.168.56.104:ssh PA / Raw
0001 Ether / IP / TCP 192.168.56.104:ssh > 192.168.56.1:19566 A / Padding
0002 Ether / IP / TCP 192.168.56.104:ssh > 192.168.56.1:19566 PA / Raw
0003 Ether / IP / TCP 192.168.56.1:19566 > 192.168.56.104:ssh PA / Raw
0004 Ether / IP / TCP 192.168.56.104:ssh > 192.168.56.1:19566 A / Padding
0005 Ether / IP / TCP 192.168.56.1:19566 > 192.168.56.104:ssh PA / Raw
0006 Ether / IP / TCP 192.168.56.104:ssh > 192.168.56.1:19566 A / Padding
0007 Ether / IP / TCP 192.168.56.104:ssh > 192.168.56.1:19566 PA / Raw
0008 Ether / IP / TCP 192.168.56.1:19566 > 192.168.56.104:ssh A
0009 00:a0:f4:08:2f:77 > 01:a0:f4:08:2f:77 (0x88b8) / Raw
```

At the same time, with `.show()` we can see the captured packets in more detail by simply treating the variable in which we store the capture as a list and defining the index of the packet of interest as shown below:

`capture[9].show()`

```
###[ Ethernet ]### 
  dst       = 01:a0:f4:08:2f:77
  src       = 00:a0:f4:08:2f:77
  type      = 0x88b8
###[ Raw ]### 
     load      = '\x00\x01\x00\\x91\x00\x00\x00\x00a\\x81\\x86\\x80\x1aGEDeviceF650/LLN0$GO$gcb01\\x81\x03\x00\\x9c@\\x82\x18GEDeviceF650/LLN0$GOOSE1\\x83\x0bF650_GOOSE1\\x84\x088n\\xbb\\xf3B\x17(\n\\x85\x01\x01\\x86\x01\x0b\\x87\x01\x00\\x88\x01\x01\\x89\x01\x00\\x8a\x01\x08\\xab \\x83\x01\x00\\x84\x03\x03\x00\x00\\x83\x01\x00\\x84\x03\x03\x00\x00\\x83\x01\x00\\x84\x03\x03\x00\x00\\x83\x01\x00\\x84\x03\x03\x00\x00'
```

Now we can customize much more the filters that we want to use in the capture and what we will do with those packets that pass these filters, for instance in the following code we can see that every time a packet is captured (according to our interest in GOOSE specifically) its details are shown.

```
def sniffed(packet):
    if(packet.type==35000):
        packet.show()

scapy.sniff(iface='VirtualBox Host-Only Ethernet Adapter', prn=sniffed, count=10)
```

```
###[ Ethernet ]### 
  dst       = 01:a0:f4:08:2f:77
  src       = 00:a0:f4:08:2f:77
  type      = 0x88b8
###[ Raw ]### 
     load      = '\x00\x01\x00\\x90\x00\x00\x00\x00a\\x81\\x85\\x80\x1aGEDeviceF650/LLN0$GO$gcb01\\x81\x02\x03\\xe8\\x82\x18GEDeviceF650/LLN0$GOOSE1\\x83\x0bF650_GOOSE1\\x84\x088n\\xbcA\\xedv\\xec\n\\x85\x01\x01\\x86\x01\x01\\x87\x01\x00\\x88\x01\x01\\x89\x01\x00\\x8a\x01\x08\\xab \\x83\x01\x00\\x84\x03\x03\x00\x00\\x83\x01\x00\\x84\x03\x03\x00\x00\\x83\x01\x00\\x84\x03\x03\x00\x00\\x83\x01\x00\\x84\x03\x03\x00\x00'

###[ Ethernet ]### 
  dst       = 01:a0:f4:08:2f:77
  src       = 00:a0:f4:08:2f:77
  type      = 0x88b8
###[ Raw ]### 
     load      = '\x00\x01\x00\\x90\x00\x00\x00\x00a\\x81\\x85\\x80\x1aGEDeviceF650/LLN0$GO$gcb01\\x81\x02\x03\\xe8\\x82\x18GEDeviceF650/LLN0$GOOSE1\\x83\x0bF650_GOOSE1\\x84\x088n\\xbcA\\xedv\\xec\n\\x85\x01\x01\\x86\x01\x02\\x87\x01\x00\\x88\x01\x01\\x89\x01\x00\\x8a\x01\x08\\xab \\x83\x01\x00\\x84\x03\x03\x00\x00\\x83\x01\x00\\x84\x03\x03\x00\x00\\x83\x01\x00\\x84\x03\x03\x00\x00\\x83\x01\x00\\x84\x03\x03\x00\x00'


<Sniffed: TCP:8 UDP:0 ICMP:0 Other:2>
```

As you can see, the capture had a total of 10 packets but only 2 were shown due to the custom filter we applied and its action.

Since we are only interested in GOOSE packets, the following code has its stop condition when we have captured 5 GOOSE packets. 

```
import scapy.all as scapy

counter = 0
def sniffed(packet):
    global counter
    if(counter>=5):
        raise KeyboardInterrupt
    if(packet.type==35000):
        packet.show()
        counter += 1
        print(f'Packet number = {counter}')
        
captures=scapy.sniff(iface='VirtualBox Host-Only Ethernet Adapter', prn=sniffed)
```

```
###[ Ethernet ]### 
  dst       = 01:a0:f4:08:2f:77
  src       = 00:a0:f4:08:2f:77
  type      = 0x88b8
###[ Raw ]### 
     load      = '\x00\x01\x00\\x90\x00\x00\x00\x00a\\x81\\x85\\x80\x1aGEDeviceF650/LLN0$GO$gcb01\\x81\x02\x03\\xe8\\x82\x18GEDeviceF650/LLN0$GOOSE1\\x83\x0bF650_GOOSE1\\x84\x088n\\xbcA\\xedv\\xec\n\\x85\x01\x01\\x86\x01\x01\\x87\x01\x00\\x88\x01\x01\\x89\x01\x00\\x8a\x01\x08\\xab \\x83\x01\x00\\x84\x03\x03\x00\x00\\x83\x01\x00\\x84\x03\x03\x00\x00\\x83\x01\x00\\x84\x03\x03\x00\x00\\x83\x01\x00\\x84\x03\x03\x00\x00'

Packet number = 1
###[ Ethernet ]### 
  dst       = 01:a0:f4:08:2f:77
  src       = 00:a0:f4:08:2f:77
  type      = 0x88b8
###[ Raw ]### 
     load      = '\x00\x01\x00\\x90\x00\x00\x00\x00a\\x81\\x85\\x80\x1aGEDeviceF650/LLN0$GO$gcb01\\x81\x02\x03\\xe8\\x82\x18GEDeviceF650/LLN0$GOOSE1\\x83\x0bF650_GOOSE1\\x84\x088n\\xbcA\\xedv\\xec\n\\x85\x01\x01\\x86\x01\x02\\x87\x01\x00\\x88\x01\x01\\x89\x01\x00\\x8a\x01\x08\\xab \\x83\x01\x00\\x84\x03\x03\x00\x00\\x83\x01\x00\\x84\x03\x03\x00\x00\\x83\x01\x00\\x84\x03\x03\x00\x00\\x83\x01\x00\\x84\x03\x03\x00\x00'

Packet number = 2
###[ Ethernet ]### 
  dst       = 01:a0:f4:08:2f:77
  src       = 00:a0:f4:08:2f:77
  type      = 0x88b8
###[ Raw ]### 
     load      = '\x00\x01\x00\\x90\x00\x00\x00\x00a\\x81\\x85\\x80\x1aGEDeviceF650/LLN0$GO$gcb01\\x81\x02\x03\\xe8\\x82\x18GEDeviceF650/LLN0$GOOSE1\\x83\x0bF650_GOOSE1\\x84\x088n\\xbcA\\xedv\\xec\n\\x85\x01\x01\\x86\x01\x03\\x87\x01\x00\\x88\x01\x01\\x89\x01\x00\\x8a\x01\x08\\xab \\x83\x01\x00\\x84\x03\x03\x00\x00\\x83\x01\x00\\x84\x03\x03\x00\x00\\x83\x01\x00\\x84\x03\x03\x00\x00\\x83\x01\x00\\x84\x03\x03\x00\x00'

Packet number = 3
###[ Ethernet ]### 
  dst       = 01:a0:f4:08:2f:77
  src       = 00:a0:f4:08:2f:77
  type      = 0x88b8
###[ Raw ]### 
     load      = '\x00\x01\x00\\x90\x00\x00\x00\x00a\\x81\\x85\\x80\x1aGEDeviceF650/LLN0$GO$gcb01\\x81\x02\x07Ђ\x18GEDeviceF650/LLN0$GOOSE1\\x83\x0bF650_GOOSE1\\x84\x088n\\xbcA\\xedv\\xec\n\\x85\x01\x01\\x86\x01\x04\\x87\x01\x00\\x88\x01\x01\\x89\x01\x00\\x8a\x01\x08\\xab \\x83\x01\x00\\x84\x03\x03\x00\x00\\x83\x01\x00\\x84\x03\x03\x00\x00\\x83\x01\x00\\x84\x03\x03\x00\x00\\x83\x01\x00\\x84\x03\x03\x00\x00'

Packet number = 4
###[ Ethernet ]### 
  dst       = 01:a0:f4:08:2f:77
  src       = 00:a0:f4:08:2f:77
  type      = 0x88b8
###[ Raw ]### 
     load      = '\x00\x01\x00\\x91\x00\x00\x00\x00a\\x81\\x86\\x80\x1aGEDeviceF650/LLN0$GO$gcb01\\x81\x03\x00\\x9c@\\x82\x18GEDeviceF650/LLN0$GOOSE1\\x83\x0bF650_GOOSE1\\x84\x088n\\xbcA\\xedv\\xec\n\\x85\x01\x01\\x86\x01\x05\\x87\x01\x00\\x88\x01\x01\\x89\x01\x00\\x8a\x01\x08\\xab \\x83\x01\x00\\x84\x03\x03\x00\x00\\x83\x01\x00\\x84\x03\x03\x00\x00\\x83\x01\x00\\x84\x03\x03\x00\x00\\x83\x01\x00\\x84\x03\x03\x00\x00'

Packet number = 5
```

A simple initial change that we can make is to modify eiher the source (src) or destination (dst) MAC addresses by accessing them in a specific packet as shown in the following code in which the new source address is a combination of the source address and the destination address of the original packet.

```
import scapy.all as scapy

counter = 0
def sniffed(packet):
    global counter
    if(counter>=1):
        raise KeyboardInterrupt
    if(packet.type==35000):
        print(f'Initial packet')
        packet.show()
        src = packet.src[:7]+packet.dst[7:] #modify of the source MAC
        packet.src = src
        print(f'Modified packet')
        packet.show()
        counter += 1

captures=scapy.sniff(iface='VirtualBox Host-Only Ethernet Adapter', prn=sniffed)
```

```
Initial packet
###[ Ethernet ]### 
  dst       = 01:0c:cd:01:01:04
  src       = 00:21:c1:24:90:a0
  type      = 0x88b8
###[ Raw ]### 
     load      = '\x005\x00\\x8e\x00\x00\x00\x00a\\x81\\x83\\x80\x1cAA1J1Q01A4LD0/LLN0$GO$gtest1\\x81\x02*\\xf8\\x82\x18AA1J1Q01A4LD0/LLN0$test1\\x83\x19AA1J1Q01A2LD0/LLN0.gtest1\\x84\x08>\\x9e\\xf6 \\xddȘ\x13\\x85\x01\x07\\x86\x02\x01P\\x87\x01\x00\\x88\x02\x01,\\x89\x01\x00\\x8a\x01\x04\\xab\x0c\\x83\x01\x00\\x83\x01\x00\\x83\x01\x00\\x83\x01\x00\\xc2_\\xa0\\x94\\x88\\xfb'

Modified packet
###[ Ethernet ]### 
  dst       = 01:0c:cd:01:01:04
  src       = 00:21:cd:01:01:04
  type      = 0x88b8
###[ Raw ]### 
     load      = '\x005\x00\\x8e\x00\x00\x00\x00a\\x81\\x83\\x80\x1cAA1J1Q01A4LD0/LLN0$GO$gtest1\\x81\x02*\\xf8\\x82\x18AA1J1Q01A4LD0/LLN0$test1\\x83\x19AA1J1Q01A2LD0/LLN0.gtest1\\x84\x08>\\x9e\\xf6 \\xddȘ\x13\\x85\x01\x07\\x86\x02\x01P\\x87\x01\x00\\x88\x02\x01,\\x89\x01\x00\\x8a\x01\x04\\xab\x0c\\x83\x01\x00\\x83\x01\x00\\x83\x01\x00\\x83\x01\x00\\xc2_\\xa0\\x94\\x88\\xfb'
```

We can also save our captures in a .pcap file with the `.wrpcap()` method, to which we must send in the file name, if in the destination file we want to save more than one package we must add the parameter `append = True`.

Both the original packet and the modified packet are saved in the code shown below:

```

import scapy.all as scapy

counter = 0
def sniffed(packet):
    global counter
    if(counter>=1):
        raise KeyboardInterrupt
    if(packet.type==35000):
        print(f'Initial packet')
        packet.show()
        scapy.wrpcap('goose_packets.pcap',packet,append = True) #save the captured packet
        src = packet.src[:7]+packet.dst[7:] #modify of the source MAC
        packet.src = src
        print(f'Modified packet')
        packet.show()
        scapy.wrpcap('goose_packets.pcap',packet,append = True) #save the captured packet
        counter += 1

captures=scapy.sniff(iface='VirtualBox Host-Only Ethernet Adapter', prn=sniffed)
```

```
Initial packet
###[ Ethernet ]### 
  dst       = 01:0c:cd:01:00:02
  src       = 00:21:c1:24:85:86
  type      = 0x88b8
###[ Raw ]### 
     load      = '\x00\x02\x00\\x9b\x00\x00\x00\x00a\\x81\\x90\\x80"AA1J1Q01A1LD0/LLN0$GO$gcbprueba620\\x81\x02*\\xf8\\x82\x1cAA1J1Q01A1LD0/LLN0$prueba620\\x83\x1fAA1J1Q01A1LD0/LLN0.gcbprueba620\\x84\x08c\\x88\\xb5\\xf4OnY?\\x85\x01\x03\\x86\x02\x01J\\x87\x01\x00\\x88\x02\x01,\\x89\x01\x00\\x8a\x01\x03\\xab\t\\x83\x01\x00\\x83\x01\x00\\x83\x01\x00'

Modified packet
###[ Ethernet ]### 
  dst       = 01:0c:cd:01:00:02
  src       = 00:21:cd:01:00:02
  type      = 0x88b8
###[ Raw ]### 
     load      = '\x00\x02\x00\\x9b\x00\x00\x00\x00a\\x81\\x90\\x80"AA1J1Q01A1LD0/LLN0$GO$gcbprueba620\\x81\x02*\\xf8\\x82\x1cAA1J1Q01A1LD0/LLN0$prueba620\\x83\x1fAA1J1Q01A1LD0/LLN0.gcbprueba620\\x84\x08c\\x88\\xb5\\xf4OnY?\\x85\x01\x03\\x86\x02\x01J\\x87\x01\x00\\x88\x02\x01,\\x89\x01\x00\\x8a\x01\x03\\xab\t\\x83\x01\x00\\x83\x01\x00\\x83\x01\x00'
```