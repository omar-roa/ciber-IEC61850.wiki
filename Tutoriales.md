## CLI Scapy 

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

