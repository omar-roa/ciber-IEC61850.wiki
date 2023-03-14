En esta página se listan las diferentes herramientas y sus respectivas utilidades. 

Antes de instalar cualquier herramienta en Ubuntu se debe correr `sudo apt update` o en su defecto `sudo apt-get update` según sea el caso.

# 1. Scapy
## Sniffing, manipulación de paquetes
### Página oficial: [Scapy](https://scapy.net)
### **Instalación:**
Para su instalación en Ubuntu 22 podemos ejecutar el comando: `sudo apt install scapy`
### **Uso:**  
Se puede usar de diversas formas, tanto scapy "puro" como invocado en un archivo de Python.
- Para su uso puro, podemos escribir el comando: `sudo scapy -C`  
- Para usar los métodos de scapy en un archivo Python, debemos importarlo con `import scapy.all as scapy`

# 2. Yersinia
## Ataques capa 2
### Página oficial: [Yersinia](https://yersinia.net)  
### Página Ubuntu: [Ubuntu Yersinia](https://manpages.ubuntu.com/manpages/jammy/man8/yersinia.8.html)
### **Instalación:**
Para su instalación en Ubuntu 22 podemos ejecutar el comando: `sudo apt install yersinia`
### **Uso:**  
Para abrir la interfaz de yersinia usamos `sudo yersinia -I`