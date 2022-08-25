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