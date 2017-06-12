1.- INTRODUCCIÓN

Windows Powershell es una herramienta de Windows (disponible desde windows 7 o superior) basada en linea de comandos que permite una mejor y rápida administración e implementación. Hace uso de comandos interactivos y comandos base denominados “cmdlets” (commandlets), permite una mayor eficiencia y menor trabajo por parte de los administradores de infraestructura y servidores.

Seguramente te estás pensando que el clásico CMD de Windows Powershell sin embargo Powershell amplia las capacidades y características de “cmd” además de incorporar la posibilidad de escribir y ejecutar scripts de forma nativa y automatizar tareas fácilmente.

En este breve ejemplo, vamos a  configurar y administrar todo el entorno Window 2012 R2.

2.- PRIMEROS PASOS

Windows en un principio no permite la ejecución de Scripts en Powershell por lo cual tendremos que habilitar esto mediante el cambio de la política respectiva como se detalla paso a paso a continuación:

3.- Abra la herramienta "Powershell" accediendo a la misma desde el menú como se muestra a continuación y asegurandote que accedes a esta herramienta como ADMINISTRADOR:

![image](https://user-images.githubusercontent.com/25909163/27038469-1d95f5ac-4f59-11e7-9060-a475652b98bd.png)

Posteriormente ejecute el comando "Set-ExecutionPolicy Unrestricted", esta ejecución le dara un mensaje de alerta como se muestra a continuación. para nuestro ejemplo diremos que estamos de acuerdo escogiendo la opción Si. (Se debe tener en cuenta que la habilitación de los Scripts estará disponible solamente por esta sesión).

![image](https://user-images.githubusercontent.com/25909163/27038715-c6ac6068-4f59-11e7-9ab4-43490c3fb236.png)

Una vez ejecutado este comando podremos comenzar a trabajar con Scripts durante esta sesión de Powershell.

4.- Ahora comenzaremos con la creación de nuestro primer SCRIPT, para esto necesitamos abrir la herramienta "PowerShell Integrated Scripting Environment". Esta herramienta también debe ser ejecutada como administrador puesto que en su entorno de resultados se verán los resultados de los comandos o scripts que vayamos a crear.

Este script va a ser algo sencillo, que es lo que hará:
    i.- Obtendrá el contenido del directorio actual y lo guardara en el archivo LISTADO.TXT
    ii.- Buscara el texto Documents en el archivo recientemente creado y esta linea donde se encuentre este texto sera 
    guardado en el archivo resultado.txt
    iii.- Limpiara la pantalla
    iv.- Mostrara el contenido del archivo resultado el cual lógicamente sera el resultado de la búsqueda del texto 
    Documents en el vaciado del archivo Listado.txt

el codigo entonces sería el siguiente:
______________________________________________________________________________
#. [GUARDA EL CONTENIDO DEL DIRECTORIO ACTUAL EN EL ARCHIVO LISTADO.TXT EN EL ESCRITORIO]
Get-ChildItem | Format-Table | Out-File -FilePath C:\Users\Administrator\Desktop\SCRIPTS\listado.txt 

#. [BUSCA EL TEXTO "DOCUMENTS" EN EL ARCHIVO CREADO Y GUARDA EL RESULTADO EN EL NUEVO ARCHIVO RESULTADO.TXT]
Select-String "Documents" C:\Users\Administrator\Desktop\SCRIPTS\listado.txt | Out-File -Filepath C:\Users\Administrator\Desktop\SCRIPTS\resultado.txt

#. [LIMPÌA LA PANTALLA]
Clear-Host

#. [MUESTRA EL CONTENIDO DEL ARCHIVO RESULTADO.TXT]
Get-Content C:\Users\Administrator\Desktop\SCRIPTS\resultado.txt
___________________________________________________________________

mostrando nuestro Script, seria asi:
![image](https://user-images.githubusercontent.com/25909163/27044168-a9a67a60-4f6a-11e7-853a-06be365ee6e1.png)

si lo ejecutamos presionando F5 el resultado deberá ser:

![image](https://user-images.githubusercontent.com/25909163/27044221-cdf577b8-4f6a-11e7-9506-9e5d3dc45fd9.png)

Por último grabaremos nuestro primer Scripts con el nombre "CREAR ARCHIVOS Y BÚSQUEDA DE CADENA" 

5.- INSTALACIÓN DE UNA HERRAMIENTA CON POWERSHELL
Luego de haber aprendido a habilitar la ejecución de Powershell y crear nuestro primer script, vamos a realizar la instalación de una herramienta que nos permita realizar conexiones mediante el protocolo SSH. (emulando el uso de una herramienta como la conocida PUTTY)

como primer paso limpiaremos nuestra ventana de comandos de powershell para comenzar desde cero (no la cierres puesto que como indique en los primeros pasos, nuestra ventana de powershell cuenta con la protección de ejecución de Scripts deshabilitada para que podamos trabajar).

Para limpiar la pantalla ejecuta el comando "Clear-Host"
A continuación ejecutaremos el comando "Get-command -Module Posh-SSH" y veremos que no nos da ningún resultado puesto que POSH-SSH no se encuentra instalado.

![image](https://user-images.githubusercontent.com/25909163/27053728-5256e778-4f8c-11e7-8a1a-0b842ff0f0c9.png)

Ahora ejecutaremos el comando "Find-Module Posh-SSH | Install-Module" y veremos que nuestro equipo encuentra el origen para descargar la herramienta pero nos pide que confirmemos nuestra intención de instalar esta herramienta de una fuente externa, cabalmente desde NUGGET como se ve a continuación:

![image](https://user-images.githubusercontent.com/25909163/27053827-cb82ea7a-4f8c-11e7-9254-5e360798ae48.png)
Debido a que esa es nuestra intención presionaremos en el botón "Yes"
Powershell completara la descarga como se muestra a continuación:
![image](https://user-images.githubusercontent.com/25909163/27053909-15494bb8-4f8d-11e7-9fe7-797a40a090c7.png)

POsteriormente nos pedirá que confirmemos para que se proceda con la instalación de lo recientemente descargado:
![image](https://user-images.githubusercontent.com/25909163/27054011-6ee33350-4f8d-11e7-83d9-803d24ea046c.png)
Aceptaremos la instalación presionando el botón "Yes to All".

Ahora volveremos a ejecutar el comando "Get-Command -Module Posh" y podremos ver que ahora si nos da el resultado de las posibles opciones para el uso de esta herramienta recientemente instalada:

![image](https://user-images.githubusercontent.com/25909163/27054376-b2038b34-4f8e-11e7-82e1-393009db7310.png)

Como ultimo paso mostrare el comando que debe ejecutarse para poder conectarnos desde nuestro equipo (Windows 2012) a un equipo que soporte conexiones SSH sin tener la herramienta PUTTY instalada en nuestra maquina. Para esto ejecutaremos el comando New.SSHSession -ComputerName [dirección IP del equipo al cual queremos conectarnos] -Credential  (Get-Credential)

El equipo remoto aunque en este ejemplo no se muestre, nos solicitara los credenciales y el password para establecer la conexión.

![image](https://user-images.githubusercontent.com/25909163/27054668-af785c72-4f8f-11e7-86f9-8abc1ffc87d0.png)
Obtendremos la siguiente petición en la cual Powershell nos pedirá que confirmemos nuestra intención de establecer la conexión mostrándonos el Fingerprint del servidor al cual nos estamos conectando. Aceptamos y Powershell nos mostrara la SessionID, Host  y estado:

![image](https://user-images.githubusercontent.com/25909163/27054900-9bfef574-4f90-11e7-865e-960d63e1b232.png)

Por ultimo para este punto, probaremos la ejecución de un comando en base a SSH en nuestro servidor recientemente conectado para esto ejecutaremos el comando "Invoke-SSHCommand -SessionID 0 -Command 'uname -a'" y obtendremos la siguiente imagen donde se puede verificar el resultado de la operación:

![image](https://user-images.githubusercontent.com/25909163/27055185-a004a50a-4f91-11e7-96bc-31e52ad010e8.png)