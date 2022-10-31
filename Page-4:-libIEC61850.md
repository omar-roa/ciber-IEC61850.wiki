**Note:** Before installing the tools you must run the command: `sudo apt update`  
## Step 1 - Download:
For the simulation in the virtual machine was used the libIEC61850 library of MZ-Automation which is open source, the version used is 1.5.1 and the extension file .tar.gz from the GitHub repository was downloaded at the following link: [libIEC61850 1.5.1](https://github.com/mz-automation/libiec61850/releases). 

This can be done with the command:  
`sudo wget https://github.com/mz-automation/libiec61850/archive/refs/tags/v1.5.1.tar.gz`  

## Step 2 - Decompress:  
Then to decompress it we can use:  
`sudo tar xzvf v1.5.1.tar.gz`  

Documentation related to the library can be found in [libIEC61850](https://libiec61850.com)  

## Step 3 - Compile:
The library is developed in C so it is necessary to compile it before use, however before compiling it, it is recommended that the files in C are modified with the desired configurations. In this case the change was made in the example of goose publisher which is in the folder of the uncompressed library: **libiec61850-1.5.1/examples/goose_publisher** in which we modify the interface that will be used to send the goose publisher sample messages:
  
![image](https://user-images.githubusercontent.com/75587152/184151991-f18585af-9a8e-47c4-8790-115b1df2d095.png)  
This modification of the file can be done with the command:  `sudo nano <File name>`  

Now for the compilation of the library and / or the examples, we need the use of some Ubuntu tools such as **GCC** and **Make** which we can install with the build essentials package with the following command:  
`sudo apt install build-essentials`  

After this installation we can run `sudo make examples` with which we will compile the examples, in turn we can compile the library with the command: `sudo make` 

*These commands must be executed from the root folder of the library.*

## Step 4 - Use:
To use the goose publisher example we return to the folder where we make the modification of the file and execute the compiled file with the command:  
`sudo ./goose_publisher_example`  

If everything went well we can do the capture in wireshark on the host machine as shown below:
  
![image](https://user-images.githubusercontent.com/75587152/184157834-eda64709-be51-424d-854d-1ca35ff27564.png)
