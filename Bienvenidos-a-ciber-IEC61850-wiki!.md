 ## **1. Virtual Box**
 ### **Paso 1 - Instalación virtual box:** 
La instalación del virtual box se hace sobre Windows 10 y la versión instalada de virtual box es la 6.1.34r, la cual es posible descargar en el siguiente enlace: [Oracle Virtual Box](https://www.virtualbox.org/wiki/Downloads)

En la figura se muestra la versión exacta con la cual se trabajó:
![image](https://user-images.githubusercontent.com/75587152/184142028-69dcf7fc-6160-4168-8a1e-71dbe75b47a0.png)  

Además, en la configuración del virtual box, para el posterior montaje de Ubuntu 22 se recomienda seleccionar un VHD reservado dinámicamente de al menos 50 GB y a su vez en la asignación de la RAM se recomienda al menos 4 GB.
 ### **Paso 2 - Ubuntu 22:**
La versión instalada de Ubuntu server del virtual box es la versión 22, el cual se descargó desde la página oficial de Ubuntu en el siguiente enlace: [Downloads Ubuntu](https://ubuntu.com/download/server)

En la imagen se muestra la versión exacta instalada en el virtual box:
![image](https://user-images.githubusercontent.com/75587152/184143250-74466b86-d2fb-4aa5-8693-b6298bc76f75.png)  

Para la configuración de Ubuntu en virtual box, si no se es un usuario experimentado en la instalación de Ubuntu server, solo seleccionando siguiente será suficiente puesto que no se necesita nada más allá de la configuración inicial, y a su vez las diferentes herramientas que se usarán mencionarán su proceso de instalación.
 ### **Paso 3 - Descarga y compilado de la librería IEC61850:**
**Nota:** Antes de instalar las herramientas se debe correr el comando: `sudo apt update`  

Para la simulación en la máquina virtual se utilizó la librería libIEC61850 de MZ-Automation, la cual es open source, la versión utilizada es la 1.5.1 y se descargó el archivo de extensión .tar.gz del repositorio de GitHub en el siguiente enlace: [libIEC61850 1.5.1](https://github.com/mz-automation/libiec61850/releases), esto se puede realizar con el comando:  
`sudo wget https://github.com/mz-automation/libiec61850/archive/refs/tags/v1.5.1.tar.gz`  

Luego para descomprimirlo se puede usar el comando:  
`sudo tar xzvf v1.5.1.tar.gz`  

La documentación relacionada con la librería se puede encontrar en: [libIEC61850](https://libiec61850.com)  

Por otro lado, la librería se encuentra en C, por lo cual es necesario compilarla antes de su uso, sin embargo antes de compilarla es recomendable que se modifiquen los archivos en C con las configuraciones deseadas, en este caso se realizó el cambio en el ejemplo de goose publisher el cual se encuentra en la carpeta de la librería descomprimida, en el *path*: **libiec61850-1.5.1/examples/goose_publisher**, en el cual se modificó la interfaz que se usará para enviar los mensajes de ejemplo de goose publisher, como se puede ver en la siguiente imagen:  

![image](https://user-images.githubusercontent.com/75587152/184151991-f18585af-9a8e-47c4-8790-115b1df2d095.png)  

Esta modificación del archivo se puede realizar con el comando: `sudo nano <Nombre del archivo>`

Ahora bien, para el compilado de la librería y/o de los ejemplos, se necesita del uso de algunas herramientas de Ubuntu, tales como **GCC** y **Make**, las cuales se pueden instalar con el paquete de build essentials con el siguiente comando:  
`sudo apt install build-essential`

Posterior a esta instalación, se puede ejecutar el comando `sudo make examples` con el cual se compilarán los ejemplos. A su vez se puede compilar la librería con el comando `sudo make`. *Estos comandos se deben ejecutar desde la carpeta raíz de la librería.*  

Para usar el ejemplo goose publisher, se debe volver a la carpeta donde se realizó la modificación del archivo y se ejecuta el archivo compilado con el comando:  
`sudo ./goose_publisher_example`  

Si todo salió bien , se puede hacer la captura en wireshark en la máquina anfitrión como se muestra en la imagen a continuación (recuerde configurar la tarjeta de red de la máquina virtual en modo "Adaptador: Sólo Anfitrión" mediante la ruta Máquina > Configuración > Red > Conectado a):  

![image](https://user-images.githubusercontent.com/75587152/184157834-eda64709-be51-424d-854d-1ca35ff27564.png)

## 2. WSL
**Nota:** Durante la instalación/configuración/uso de WSL pueden ocurrir diferentes problemas los cuales se listarán eventualmente, además de su posible solución.
### **Paso 1 - Instalación de Ubuntu 22 como subsistema de Windows 10:**
Para este paso debemos referirnos a la Microsoft Store y buscar la distribución de Ubuntu que deseamos, en este caso Ubuntu 22, luego de encontrarla simplemente debemos darle en instalar, posterior a ello la abrimos y esperamos a que se auto configure. 
 
**Problema:** Durante este paso puede ocurrir que después de descargada desde la Microsoft Store, el subsistema no se "instale" lo cual puede deberse a que sea necesaria la activación de la virtualización de WSL, para lo cual hay dos posibles opciones: 
1. Usando el comando en PowerShell con permisos de administrador `dism.exe /online /enable-feature /featurename:VirtualMachinePlatform /all /norestart` el cual se documenta en [Microsoft WSL](https://docs.microsoft.com/en-us/windows/wsl/install-manual). 
2. También de forma gráfica podemos intentar, entrando en Configuraciones > Aplicaciones > Programas y características (ubicada al lado derecho) > Activar o desactivar las características de Windows. 
En la ventana que aparece seleccionamos Subsistema de Windows para Linux, como se ve en la imagen:  
![image](https://user-images.githubusercontent.com/75587152/184174228-e4894f91-d47e-412e-a47e-502be5cac58d.png)  
Para esta solución, podemos encontrar su paso a paso en [Solución Gráfica](https://www.makeuseof.com/enable-windows-subsystem-for-linux/)  

*Sin importar la solución empleada debemos reiniciar el equipo.*
### **Paso 2 - Instalación de Scapy y Yersinia**
Para la instalación de estas herramientas simplemente debemos correr los siguientes comandos:  
`sudo apt install scapy`  
`sudo apt install yersinia`  
### **Paso 3 - Captura de paquetes con Scapy**
Para que scapy funcione correctamente en el WSL, debemos cambiar la versión de la distribución de WSL a WSL2, para lo cual debemos seguir el paso 4 del siguiente enlace: [Microsoft WSL](https://docs.microsoft.com/en-us/windows/wsl/install-manual), en el cual instalamos la actualización de WSL. 

Posterior a esto debemos correr el siguiente comando en PowerShell: `wsl --set-version <Nombre de la distribución> 2` 

Así, luego de este cambio podremos usar Scapy ({Corregir:} Cómo se hace la captura en scapy) para la captura de paquetes. Sin embargo, en este momento no escucharemos nada en esta interfaz lógica, para lo cual en la configuración del centro de redes y recursos compartidos, y luego en las conexiones de red debemos implementar una conexión puente, esto lo hacemos seleccionando la interfaz vEthernet (WSL) y la interfaz física que queremos escuchar, haciendo clic derecho y luego clic en conexiones puente, como se muestra en la imagen:
  
![image](https://user-images.githubusercontent.com/75587152/184180763-06d2f806-878c-485e-ab24-d9dfbcbe1c9e.png)  
**Nota: La selección de la interfaz de WSL debe hacerse en el adaptador puente cada vez que vayamos a usar el subsistema.**  

Después de este proceso podremos escuchar los paquetes que llegan a esta interfaz física con la que se hace el puente.  

**Problema actual:**  
Si bien se ha logrado la escucha, captura y modificación de los paquetes con Scapy, cuando estos se envían no están siendo publicados en la red, se cree que el paquete se queda en la interfaz de WSL y no alcanza a llegar al adaptador puente:
  
![Captura y modificacion Scapy](https://user-images.githubusercontent.com/75587152/184179902-a57a8827-9e7f-40b1-8617-b3a1d8f065c3.jpeg)

