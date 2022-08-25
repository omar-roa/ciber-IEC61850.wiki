**Note:** Before installing the tools you must run the command `sudo apt update`  

## **Step 1 Installation**
For installation in Ubuntu 22 we can run the following command  
`sudo apt install scapy`  

## **Step 2 Common use**  
It can be used in various ways both "pure" and invoked scapy in a python file
For its pure use we can write the command  
`sudo scapy -C`  

To use all scapy methods in a python file we must import it with  
`import scapy.all as scapy`

## **Actual code**
The actual code can identify and filter the GOOSE messages in this process the packet is modify and we change the status and sequence number, we do this identifying the bytes that use GOOSE to mark this segment, we part of the fact of every message had a date mark and the next is the status and sequence number, these marks are the bytes 84, 85, 86 for date, status and sequence respectively  
![image](https://user-images.githubusercontent.com/75587152/186551694-83ac97f4-9a05-4925-a70b-d200a4acbcd7.png)
![image](https://user-images.githubusercontent.com/75587152/186552036-1f19d394-5ed8-4c0c-b4b8-38f10962924f.png)

