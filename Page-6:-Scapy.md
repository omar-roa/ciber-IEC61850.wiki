**Note:** Before installing the tools you must run the command `sudo apt update`  

## **Step 1 - Installation:**
For the installation in Ubuntu 22, we can run the following command:  
`sudo apt install scapy`  

## **Step 2 - Common use:**  
It can be used in various ways both "pure" and invoked scapy in a python file
- For its pure use we can write the command:  
`sudo scapy -C`  

- To use all scapy methods in a python file we must import it with  
`import scapy.all as scapy`

## **Actual code:**
The actual code can identify and filter the GOOSE messages. In this process, the packet is modified and we change the status and sequence number, we do this identifying the bytes that use GOOSE to mark this segment, we part from the fact that every message had a date mark and the next is the status and sequence number, these marks are the bytes 84, 85, 86 for date, status and sequence respectively:
  
![image](https://user-images.githubusercontent.com/75587152/186551694-83ac97f4-9a05-4925-a70b-d200a4acbcd7.png)

![image](https://user-images.githubusercontent.com/75587152/186552036-1f19d394-5ed8-4c0c-b4b8-38f10962924f.png)

We modify the status number adding the actual hour of the machine:
  
![image](https://user-images.githubusercontent.com/75587152/186553085-9d1b34c3-42cd-4aeb-9f36-44d0ef63d85b.png)  

After that, we modify the source MAC, this helps to identify the modified packet:
  
![image](https://user-images.githubusercontent.com/75587152/186554101-7cda6cc1-cea6-413b-a28f-87ebb18c33f6.png)

Next we modify the sequence number, first we reset to zero and increment by 1, after every increment the new packet is armed and sent to the network:
  
![image](https://user-images.githubusercontent.com/75587152/186554237-b5e82f5d-5d90-4fb0-949e-205adec7052a.png)

![image](https://user-images.githubusercontent.com/75587152/186554457-03d5ceef-d6c1-4604-bbcd-2a000c733b02.png)

