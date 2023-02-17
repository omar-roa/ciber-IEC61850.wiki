# CLI Scapy 

Scapy can be used in two ways, using the Scapy CLI (Command Line Interface) or as a library in a Python script. This document will show the process and the basic use of the CLI. 

To start the Scapy CLI, simply type Scapy in the console (Note: Additional permissions may be required, so it is recommended to use the console in administrator mode or sudo, depending on the case.) 

After the CLI starts we will see something similar to the following: 

![image](https://user-images.githubusercontent.com/75587152/203858377-cb02c9f5-c701-4ab8-b442-4afd7c4e4153.png)

To start capturing, it’s ideal that we know which interfaces the device we are using has and then we can define an interface as a target to be analyzed, for this we can use the following command: 

`conf.ifaces`


![image](https://user-images.githubusercontent.com/75587152/203858440-4428c022-47c1-488b-838a-81ea2d65c7c2.png)

The list of interfaces can also be consulted in the local configuration of the device.

It's necessary to declare a variable at the time of the capture in order to be able to access the captured values, now, to perform a sniffing we can execute: 

`capture = sniff()`

**Important:** If an interruption condition is not declared, Scapy will continue performing the sniffing uninterruptedly, which could lead to the collapse of the system. To perform the interruption, if we execute the previous command, we must use a combination key: **Crtl+c**. 

That's why it is recommended to use a counter inside the `sniff()` method as a parameter, so that the command would look similar to: 

`capture = sniff(count=5)`

Some care must be taken when executing the sniff method, due to the fact that if the target interface is not declared, it will select the default interface, which could cause it to remain in an infinite loop and it would never capture any package, this is because Scapy took by default an interface on which there is no traffic, this is easy to solve by passing the parameter `iface='<Target interface>'` to the sniff method. 

So a complete command for package capture would be: 

`capture = sniff(iface='Ethernet', count=5)`

After the capture, we can verify it by viewing a summary of the capture with the command: 

`capture.summary()`

![image](https://user-images.githubusercontent.com/75587152/203858739-ad74409f-5f7f-4078-9124-7f295ca96cd0.png)

If we want a more detailed version of the capture, we shall use the following command: 

`capture[<Number of the package to show>].show()`

![image](https://user-images.githubusercontent.com/75587152/203858766-0fb4500a-b630-4727-8a61-c6b42f5228c8.png)

If we don’t know the number of the package for which we want to know more details, we can execute the following command: 

`capture.show()`

![image](https://user-images.githubusercontent.com/75587152/203858793-8c93bab8-e351-4817-83d7-4ebfb9945be1.png)

Keeping in mind, that if we capture many packages the list would be considerably long, which might make difficult its analysis.

We can also use different types of filters in the sniff method, which facilitates package segmentation. An example of the use of the filter can be ICMP.  

![image](https://user-images.githubusercontent.com/75587152/203858818-3ce1b34d-34f6-4fab-9876-27bbf455e788.png)

We can also send the captured packages to a function through the prn parameter, this can be a function defined in a Python script (when importing the Scapy library) or as shown below, with a lambda function. It is necessary to clarify that it will be sent to the function package by package as soon as they are captured.

![image](https://user-images.githubusercontent.com/75587152/203858835-16d5e5f1-d46f-408d-9874-dd2c5210cf05.png)

As it can be seen in the previous image, the `.show()` function is executed on each package as soon as it is captured. 


# Initial Capture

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

# Package modification

We will make an initial capture of a GOOSE package in which we will identify the different GOOSE labels, it is recommended to read about how is the structure of the GOOSE messages, here we will start from the fact that we already have knowledge about it and also remember that in scapy bytes are being manipulated and that it may be necessary to make their respective translations.

```
import scapy.all as scapy

counter = 0
def sniffed(packet):
    global counter
    if(counter>=1):
        raise KeyboardInterrupt
    if(packet.type==35000):
        print(f'GOOSE packet')
        packet.show()
        counter += 1

captures=scapy.sniff(iface='VirtualBox Host-Only Ethernet Adapter', prn=sniffed)
```
```
GOOSE packet
###[ Ethernet ]### 
  dst       = 01:0c:cd:01:01:04
  src       = 00:21:c1:24:90:a0
  type      = 0x88b8
###[ Raw ]### 
     load      = '\x005\x00\\x8e\x00\x00\x00\x00a\\x81\\x83\\x80\x1cAA1J1Q01A4LD0/LLN0$GO$gtest1\\x81\x02*\\xf8\\x82\x18AA1J1Q01A4LD0/LLN0$test1\\x83\x19AA1J1Q01A2LD0/LLN0.gtest1\\x84\x08>\\x9e\\xf6 \\xddȘ\x13\\x85\x01\x07\\x86\x02\x01O\\x87\x01\x00\\x88\x02\x01,\\x89\x01\x00\\x8a\x01\x04\\xab\x0c\\x83\x01\x00\\x83\x01\x00\\x83\x01\x00\\x83\x01\x00\x08M\\xa0\\x94\\x88\\xfb'
```

As we can see in the previously captured package, the GOOSE messages have different labels in their structure, among which is the one refering to the date, which is represented with **\x84 **. It is important to note that these labels are accompanied by their size, hence a point of reference in these messages is the date as it always has the same size 8.

With the following code we can separate the message with what is before and after the date label.


```
import scapy.all as scapy

counter = 0
def sniffed(packet):
    global counter
    if(counter>=1):
        raise KeyboardInterrupt
    if(packet.type==35000):
        print(f'GOOSE packet')
        packet.show()
        tag_date = packet.load.index(b'\x84')# mark of the byte 84 corresponding to date
        previous = packet.load[:tag_date]
        after = packet.load[tag_date:]
        date_catched = False
        while(date_catched == False):
                if(packet.load[tag_date+1]==8):# ask if the date field have the expected length
                        if(packet.load[tag_date+10]==133):# verify the next tag is the expected (Status)
                                date_catched = True
                else:
                        tag_date += 1
                        previous = packet.load[:tag_date]
                        after = packet.load[tag_date:]
                        tag_date = after.index(b'\x84')+tag_date

        print(f'Load separation of date tag \nPrevious = {previous} \nAfter = {after}')
        counter += 1

captures=scapy.sniff(iface='VirtualBox Host-Only Ethernet Adapter', prn=sniffed)
```

```
GOOSE packet
###[ Ethernet ]### 
  dst       = 01:0c:cd:01:01:04
  src       = 00:21:c1:24:90:a0
  type      = 0x88b8
###[ Raw ]### 
     load      = '\x005\x00\\x8e\x00\x00\x00\x00a\\x81\\x83\\x80\x1cAA1J1Q01A4LD0/LLN0$GO$gtest1\\x81\x02*\\xf8\\x82\x18AA1J1Q01A4LD0/LLN0$test1\\x83\x19AA1J1Q01A2LD0/LLN0.gtest1\\x84\x08>\\x9e\\xf6 \\xddȘ\x13\\x85\x01\x07\\x86\x02\x01\\xb2\\x87\x01\x00\\x88\x02\x01,\\x89\x01\x00\\x8a\x01\x04\\xab\x0c\\x83\x01\x00\\x83\x01\x00\\x83\x01\x00\\x83\x01\x00\\xfd\\x84\\xa0\\x94\\x88\\xfb'

Load separation of date tag 
Previous = b'\x005\x00\x8e\x00\x00\x00\x00a\x81\x83\x80\x1cAA1J1Q01A4LD0/LLN0$GO$gtest1\x81\x02*\xf8\x82\x18AA1J1Q01A4LD0/LLN0$test1\x83\x19AA1J1Q01A2LD0/LLN0.gtest1' 
After = b'\x84\x08>\x9e\xf6 \xdd\xc8\x98\x13\x85\x01\x07\x86\x02\x01\xb2\x87\x01\x00\x88\x02\x01,\x89\x01\x00\x8a\x01\x04\xab\x0c\x83\x01\x00\x83\x01\x00\x83\x01\x00\x83\x01\x00\xfd\x84\xa0\x94\x88\xfb'
```

As we can see, we separated the GOOSE message into two parts, 'Previous' and 'After'. The latter part contains the label corresponding to the date of the GOOSE message that we use as a reference to separate the message.

Now, knowing how to separate the message, we can modify the structure of it in the fields that are of our interest, in this case we will modify the field referring to the status number, which is continuous to the date label, being the label of this represented by **\x85**.

```
import scapy.all as scapy
import datetime

counter = 0
def sniffed(packet):
    global counter
    if(counter>=1):
        raise KeyboardInterrupt
    if(packet.type==35000):
        print(f'\nOriginal GOOSE packet')
        packet.show()
        tag_date = packet.load.index(b'\x84')# mark of the byte 84 corresponding to date
        previous = packet.load[:tag_date]
        after = packet.load[tag_date:]
        date_catched = False
        while(date_catched == False):
                if(packet.load[tag_date+1]==8):# ask if the date field have the expected length
                        if(packet.load[tag_date+10]==133):# verify the next tag is the expected
                                date_catched = True
                else:
                        tag_date += 1
                        previous = packet.load[:tag_date]
                        after = packet.load[tag_date:]
                        tag_date = after.index(b'\x84')+tag_date

        print(f'Load separation of date tag \nPrevious = {previous} \nAfter = {after}')
        tag_status = after.index(b'\x85') # identify of status tag
        length_status = after[tag_status+1] # identify the length of status tag field
        aux_number = (int.from_bytes(after[tag_status+2:tag_status+2+length_status], byteorder="big"))+datetime.datetime.now().hour+1 #is necessary the conversion of bytes to int to manipulate the number
        new_status = aux_number.to_bytes(length_status, byteorder='big') #new status at the original we added the current hour plus 1
        
        print(f'\nModified GOOSE packet')
        packet.show()
        counter += 1

captures=scapy.sniff(iface='VirtualBox Host-Only Ethernet Adapter', prn=sniffed)
```

```
Original GOOSE packet
###[ Ethernet ]### 
  dst       = 01:0c:cd:01:01:04
  src       = 00:21:c1:24:90:a0
  type      = 0x88b8
###[ Raw ]### 
     load      = '\x005\x00\\x8e\x00\x00\x00\x00a\\x81\\x83\\x80\x1cAA1J1Q01A4LD0/LLN0$GO$gtest1\\x81\x02*\\xf8\\x82\x18AA1J1Q01A4LD0/LLN0$test1\\x83\x19AA1J1Q01A2LD0/LLN0.gtest1\\x84\x08>\\x9e\\xf6 \\xddȘ\x13\\x85\x01\x07\\x86\x02\x01\\x8b\\x87\x01\x00\\x88\x02\x01,\\x89\x01\x00\\x8a\x01\x04\\xab\x0c\\x83\x01\x00\\x83\x01\x00\\x83\x01\x00\\x83\x01\x00\\xa4\\xae\\xa0\\x94\\x88\\xfb'

Load separation of date tag 
Previous = b'\x005\x00\x8e\x00\x00\x00\x00a\x81\x83\x80\x1cAA1J1Q01A4LD0/LLN0$GO$gtest1\x81\x02*\xf8\x82\x18AA1J1Q01A4LD0/LLN0$test1\x83\x19AA1J1Q01A2LD0/LLN0.gtest1' 
After = b'\x84\x08>\x9e\xf6 \xdd\xc8\x98\x13\x85\x01\x07\x86\x02\x01\x8b\x87\x01\x00\x88\x02\x01,\x89\x01\x00\x8a\x01\x04\xab\x0c\x83\x01\x00\x83\x01\x00\x83\x01\x00\x83\x01\x00\xa4\xae\xa0\x94\x88\xfb'

Modified GOOSE packet
###[ Ethernet ]### 
  dst       = 01:0c:cd:01:01:04
  src       = 00:21:c1:24:90:a0
  type      = 0x88b8
###[ Raw ]### 
     load      = '\x005\x00\\x8e\x00\x00\x00\x00a\\x81\\x83\\x80\x1cAA1J1Q01A4LD0/LLN0$GO$gtest1\\x81\x02*\\xf8\\x82\x18AA1J1Q01A4LD0/LLN0$test1\\x83\x19AA1J1Q01A2LD0/LLN0.gtest1\\x84\x08>\\x9e\\xf6 \\xddȘ\x13\\x85\x01\x07\\x86\x02\x01\\x8b\\x87\x01\x00\\x88\x02\x01,\\x89\x01\x00\\x8a\x01\x04\\xab\x0c\\x83\x01\x00\\x83\x01\x00\\x83\x01\x00\\x83\x01\x00\\xa4\\xae\\xa0\\x94\\x88\\xfb'
```

As it can be seen in the previous code, in a similar way to how we identified the position of the date, we do it with the status number and at the same time we identify the size of the field, by having this data we can manipulate the bytes referring to the status number.

After making the changes, it is necessary to build a new load both with the data that we want to keep and with the modified data, which can be done by previously identifying the labels and knowing their positions in the lists.

```
import scapy.all as scapy
import datetime

counter = 0
def sniffed(packet):
    global counter
    if(counter>=1):
        raise KeyboardInterrupt
    if(packet.type==35000):
        print(f'\nOriginal GOOSE packet')
        packet.show()
        
        scapy.wrpcap('goose_modification.pcap',packet,append = True) #save the captured packet

        tag_date = packet.load.index(b'\x84')# mark of the byte 84 corresponding to date
        previous = packet.load[:tag_date]
        after = packet.load[tag_date:]
        date_catched = False
        while(date_catched == False):
                if(packet.load[tag_date+1]==8):# ask if the date field have the expected length
                        if(packet.load[tag_date+10]==133):# verify the next tag is the expected
                                date_catched = True
                else:
                        tag_date += 1
                        previous = packet.load[:tag_date]
                        after = packet.load[tag_date:]
                        tag_date = after.index(b'\x84')+tag_date

        print(f'Load separation with date tag \nPrevious = {previous} \nAfter = {after}')

        tag_status = after.index(b'\x85') # identify of status tag
        length_status = after[tag_status+1] # identify the length of status tag field
        aux_number = (int.from_bytes(after[tag_status+2:tag_status+2+length_status], byteorder="big"))+datetime.datetime.now().hour+1 #is necessary the conversion of bytes to int to manipulate the number
        new_status = aux_number.to_bytes(length_status, byteorder='big') #new status at the original we added the current hour plus 1

        new_load = previous+after[:tag_status+2]+new_status+after[tag_status+2+length_status:] # construction of the new load
        packet.load=new_load

        src = packet.src[:7]+packet.dst[7:] # modify of the source MAC
        packet.src = src

        print(f'\nModified GOOSE packet')
        packet.show()

        scapy.wrpcap('goose_modification.pcap',packet,append = True) #save the modified packet packet
        counter += 1

captures=scapy.sniff(iface='VirtualBox Host-Only Ethernet Adapter', prn=sniffed)
```

```
Original GOOSE packet
###[ Ethernet ]### 
  dst       = 01:0c:cd:01:00:05
  src       = 00:21:c1:24:85:86
  type      = 0x88b8
###[ Raw ]### 
     load      = '\x00\x05\x00\\x96\x00\x00\x00\x00a\\x81\\x8b\\x80\x1dAA1J1Q01A1LD0/LLN0$GO$GRGoose\\x81\x02\x1a6\\x82\x19AA1J1Q01A1LD0/LLN0$GRTest\\x83\x1aAA1J1Q01A1LD0/LLN0.GRGoose\\x84\x08c\\x86!\\xfb\\xdb\x0cO$\\x85\x01\x01\\x86\x02p\\xa0\\x87\x01\x00\\x88\x01d\\x89\x01\x00\\x8a\x01\x03\\xab\x12\\x83\x01\x00\\x84\x03\x03\x00\x00\\x91\x08\x00\x00\x00\x00\x00\x00\x00\x00'

Load separation with date tag 
Previous = b'\x00\x05\x00\x96\x00\x00\x00\x00a\x81\x8b\x80\x1dAA1J1Q01A1LD0/LLN0$GO$GRGoose\x81\x02\x1a6\x82\x19AA1J1Q01A1LD0/LLN0$GRTest\x83\x1aAA1J1Q01A1LD0/LLN0.GRGoose' 
After = b'\x84\x08c\x86!\xfb\xdb\x0cO$\x85\x01\x01\x86\x02p\xa0\x87\x01\x00\x88\x01d\x89\x01\x00\x8a\x01\x03\xab\x12\x83\x01\x00\x84\x03\x03\x00\x00\x91\x08\x00\x00\x00\x00\x00\x00\x00\x00'

Modified GOOSE packet
###[ Ethernet ]### 
  dst       = 01:0c:cd:01:00:05
  src       = 00:21:cd:01:00:05
  type      = 0x88b8
###[ Raw ]### 
     load      = '\x00\x05\x00\\x96\x00\x00\x00\x00a\\x81\\x8b\\x80\x1dAA1J1Q01A1LD0/LLN0$GO$GRGoose\\x81\x02\x1a6\\x82\x19AA1J1Q01A1LD0/LLN0$GRTest\\x83\x1aAA1J1Q01A1LD0/LLN0.GRGoose\\x84\x08c\\x86!\\xfb\\xdb\x0cO$\\x85\x01\x0e\\x86\x02p\\xa0\\x87\x01\x00\\x88\x01d\\x89\x01\x00\\x8a\x01\x03\\xab\x12\\x83\x01\x00\\x84\x03\x03\x00\x00\\x91\x08\x00\x00\x00\x00\x00\x00\x00\x00'
```

Although these changes are displayed on the screen, it is easier to interpret and visualize them in wireshark, so both the original message and the modified message are saved in a .pcap file.