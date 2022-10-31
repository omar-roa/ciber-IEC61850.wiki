**Note:** During the installation/configuration/use of WSL different problems may occur which will eventually be listed and their possible solution.  
## Step 1 - Install Ubuntu 22 as a Windows 10 subsystem:  
**Problem:** During this step it may happen that after downloading from the microsoft store the subsystem is not "installed" which may be due to the need to activate WSL virtualization for which there are two possible options: 
1. Using the command in PowerShell with administrator permissions:  

`dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart`  

which is documented in: [Microsoft WSL](https://docs.microsoft.com/en-us/windows/wsl/install-manual)  
2. Also graphically we can try by entering Settings > Applications > Programs and Features (located on the right side) > Activate or deactivate Windows features.

In the window that appears we select Windows Subsystem for Linux, as shown in the following image:
  
![image](https://user-images.githubusercontent.com/75587152/184174228-e4894f91-d47e-412e-a47e-502be5cac58d.png)  

For this solution, we can find its step by step in: [Solución Gráfica](https://www.makeuseof.com/enable-windows-subsystem-for-linux/)  

*Regardless of the solution used we must restart the computer.*  

## **Step 2 - Installing Scapy and Yersinia:**
For the installation of these tools we simply have to run the following commands:  

`sudo apt install scapy`  
`sudo apt install yersinia`  

## **Step 3 - Packet capture with scapy:**
For scapy to work correctly in the WSL we must change the version of the distribution from WSL to WSL2 for which we must follow step 4 of the following link: [Microsoft WSL](https://docs.microsoft.com/en-us/windows/wsl/install-manual), in which we install the WSL update.

After this we must run the command in PowerShell `wsl --set-version <Distribution name> 2`, after the change we can use Scapy for packet capture. However at this time we will not hear anything in this logical interface for which in the configuration of the center of networks and resources and shares, and then in the network connections we must implement a bridge connection, this we do by selecting the vEthernet interface (WSL) and the physical interface that we want to listen to by right clicking and then in bridge connections:
  
![image](https://user-images.githubusercontent.com/75587152/184180763-06d2f806-878c-485e-ab24-d9dfbcbe1c9e.png)  

**Tip: The selection of the WSL interface must be selected in the bridge adapter each time we are going to use the subsystem.**

After this process we will be able to listen to the packets that arrive at this physical interface with which the bridge is made.  

**Current issue:**  
Although packets have been listened to capture and modified with scapy, when they are sent are not being published on the network. It is believed that the packet stays in the WSL interface and does not reach the bridge adapter:
  
![Captura y modificacion Scapy](https://user-images.githubusercontent.com/75587152/184179902-a57a8827-9e7f-40b1-8617-b3a1d8f065c3.jpeg)
