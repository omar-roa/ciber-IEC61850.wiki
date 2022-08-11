# **Bienvenidos a ciber-IEC61850 wiki!**
 ## **1. Virtual Box**
 ### **Paso 1 Instalación virtual box:** 
La instalación del virtual box se hace sobre Windows 10 la versión instalada de virtual box es la 6.1.34r la cual es posible descargar en el siguiente enlace [Oracle Virtual Box](https://www.virtualbox.org/wiki/Downloads)
![image](https://user-images.githubusercontent.com/75587152/184142028-69dcf7fc-6160-4168-8a1e-71dbe75b47a0.png)  
En la figura se muestra la versión exacta con la cual se trabajó
En la configuración de la virtual box para el posterior montaje de Ubuntu 22 se recomienda seleccionar un VHD reservado dinámicamente de al menos 50 GB, a su vez en la asignación de la RAM al menos 4 GB
 ### **Paso 2 Ubuntu 22:**
La versión instalada de Ubuntu server del virtual box es la versión 22 el cual se descargó desde la página oficial de Ubuntu [Downloads Ubuntu](https://ubuntu.com/download/server)
![image](https://user-images.githubusercontent.com/75587152/184143250-74466b86-d2fb-4aa5-8693-b6298bc76f75.png)  
En la imagen se muestra la versión exacta instalada en la virtual box
Para la configuración de Ubuntu en virtual box si no se es un usuario experimentado en la instalación de Ubuntu server con darle siguiente será suficiente puesto que no se necesita más allá de la configuración inicial y a su vez las diferentes herramientas que se usarán se mencionará su proceso de instalación
 ### **Paso 3 Descarga y compilado de la librería IEC61850:**
**Nota:** Antes de instalar las herramientas se debe correr el comando `sudo apt update`  

Para la simulación en la maquina virtual se utilizó la librería libIEC61850 de MZ-Automation la cual es open source, la versión utilizada es la 1.5.1 y se descargo el archivo de extensión .tar.gz del repositorio de GitHub en el siguiente enlace [libIEC61850 1.5.1](https://github.com/mz-automation/libiec61850/releases) esto lo podemos realizar con el comando  
`sudo wget https://github.com/mz-automation/libiec61850/archive/refs/tags/v1.5.1.tar.gz`  

Luego para descomprimirlo podemos usar  
`sudo tar xzvf v1.5.1.tar.gz`  

La documentación relacionada a la librería se puede encontrar [libIEC61850](https://libiec61850.com)  

La librería se encuentra en C por lo cual es necesario compilarla antes de su uso, sin embargo antes de compilarla es recomendable que se modifiquen los archivos en C con las configuraciones deseadas en este caso se realizó el cambio en el ejemplo de goose publisher el cual se encuentra en la carpeta de la librería descomprimida **libiec61850-1.5.1/examples/goose_publisher** en el cual modificamos la interfaz que se usará para enviar los mensajes de ejemplo de goose publisher
![image](https://user-images.githubusercontent.com/75587152/184151991-f18585af-9a8e-47c4-8790-115b1df2d095.png)  
Esta modificación del archivo la podemos realizar con el comando `sudo nano <Nombre del archivo>`

Ahora bien para el compilado de la librería y/o de los ejemplos necesitamos el uso de algunas herramientas de Ubuntu tales como GCC y Make las cuales podemos instalar con el paquete de build essentials con el siguiente comando  
`sudo apt install build-essentials`

Posterior a esta instalación podemos ejecutar `sudo make examples` con el cual compilaremos los ejemplos a su vez podemos compilar la librería con el comando `sudo make` estos comandos los debemos ejecutar desde la carpeta raíz de la librería.  

Para usar el ejemplo goose publisher volvemos a la carpeta donde realizamos la modificación del archivo y ejecutamos el archivo compilado con el comando  
`sudo ./goose_publisher_example`  
Si todo salió bien podemos hacer la captura en wireshark en la maquina anfitrión como se muestra a continuación  
![image](https://user-images.githubusercontent.com/75587152/184157834-eda64709-be51-424d-854d-1ca35ff27564.png)
