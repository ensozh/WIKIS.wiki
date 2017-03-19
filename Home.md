BIENVENIDO A NUESTRA PRIMERA PUBLICACION EN WIKI-GITHUB...... USANDO GITHUB

# INTRODUCCION A GITHUB**
Desarrollado por Linux Torvalds, GitHub es una herramienta que nos permite almacenar nuestro contenido (proyectos, archivos, código, etc.) utilizando el sistema de control de versiones Git.  Permitiendo además el trabajo en equipo de varios desarrolladores quienes orientados a un mismo objetivo incluyendo aspectos de control de versiones, control de calidad, aprobación para pases a producción seguimiento en tiempos de desarrollo, etc.
## 1.1.	USO DE GITHUB
Para el uso de esta herramienta lo primero es crear una cuenta, para este efecto uno puede hacerlo de forma gratuita en la página www.github.com (no se explica cómo se procede a la creación de una cuenta debido a que esta tarea es sencilla).
Una vez que tengamos una cuenta en GitHub, tendremos que instalar las herramientas necesarias en nuestro sistema que nos permitirán hacer uso de GitHub. En este caso realizaremos la explicación haciendo uso de un sistema operativo Microsoft Windows. Con este propósito se debe instalar la herramienta GIT.

# INSTALACION DE LA HERRAMIENTA GIT
La instalación de Git en Windows es tan sencilla como la instalación de cualquier otra herramienta pequeña, para esto se deben seguir los siguientes pasos:
## Visite el sitio  http://git-scm.com/download/win donde usted accederá a la siguiente pantalla:
![01 - git](https://cloud.githubusercontent.com/assets/25909163/23929580/a56bb87e-08fd-11e7-9ea7-2dc07ccfb15e.PNG)
Como se había comentado anteriormente. Este documento se concentra en el uso de GitHub bajo un entorno Windows por lo cual haremos click en este sistema operativo (recuadro de color rojo)

![02 - git](https://cloud.githubusercontent.com/assets/25909163/23929845/180de4b4-08ff-11e7-9969-ef18f8241ab8.PNG)

La herramienta Git comenzara a descargarse de manera automática por lo cual debemos recordar donde descargamos el archivo para su posterior ejecución. En este caso descargaremos el archivo en la carpeta “Herramientas Git” la cual se encuentra en el escritorio.
![03 - git](https://cloud.githubusercontent.com/assets/25909163/23929846/1816cc14-08ff-11e7-9e4c-cb17823fe159.PNG) 
## Posteriormente, ejecute el archivo recientemente descargado, la herramienta recientemente descargada le guiara en su instalación con los siguientes pasos:
![04 - git](https://cloud.githubusercontent.com/assets/25909163/23929848/181f2ada-08ff-11e7-831e-206287456c3f.PNG) 
## Haga click en el botón con el texto “Next>”
![05 - git](https://cloud.githubusercontent.com/assets/25909163/23929849/18247486-08ff-11e7-880a-8c812a1dc00a.PNG)
## Como siguiente paso la herramienta le mostrara las opciones con las que puede isntalarse, en nuestro caso dejaremos las opciones en su estado pre establecido. Haga click nuevamente en el botón “Next>”
![06 - git](https://cloud.githubusercontent.com/assets/25909163/23929851/1829b900-08ff-11e7-92ef-7c5a454282e4.PNG)
En la siguiente pantalla Git nos pregunta de que forma deseamos usar esta herramienta, la primera es la instalación solamente de Git Bash sin modificar el sistema operatvivo, la segunda (recomendada) permitirá hacer uso de los comandos de Git desde la herramienta de consola de Windows (conocida también como Command Prompt) y por ultimo (no recomendada) la inclusión en su totalidad de los comandos Git en el COmmand Prompt del sistema operativo, esto causara que algunos comandos propios de Windows como Find and Sort dejen de funcionar.  Para este ejemplo haremos caso a la misma recomendación y haremos uso de la segunda opción “Use Git from the Windows Command Prompt” como se muestra en la siguiente imagen:
![07 - git](https://cloud.githubusercontent.com/assets/25909163/23929852/183c32e2-08ff-11e7-8693-0031b14b40df.PNG)
Posteriormente Git nos pregunatara si deseamos usar OpenSSH como herramienta por defecto para la ejecución de comandos o Plink (usualmente existente en equipo que tienen instalado PuTTY) en este caso también aceptaron las opciones por defecto sugeridas por la instalación como se muestra en la siguiente imagen:
![08 - git](https://cloud.githubusercontent.com/assets/25909163/23929853/1842d962-08ff-11e7-8ce2-93fbf9ecd566.PNG) 
En el siguiente paso Git nos pedirá que confirmemos de que forma se debran tratar los fines de línea en los archivos de tipo TXT, en este ejemplo también aceptaron las opciones sugeridas, presione Next> para continuar:
![09 - git](https://cloud.githubusercontent.com/assets/25909163/23929854/1847df52-08ff-11e7-896e-fbc33be0978f.PNG) 
La siguiente ventana nos permite escoger el emulador de terminal que queremos utilizar, es reocmendable usar MinTTY en lugar del emulador que trae Windows debido a su rigidez, por lo tanto mantendremos la instalación como esta sugerida:
![10 - git](https://cloud.githubusercontent.com/assets/25909163/23929855/184e14e4-08ff-11e7-9f47-0e58e76b395b.PNG) 
Posteriormente Git comenzara la instalación (tomara unos segundos) 
![11 - git](https://cloud.githubusercontent.com/assets/25909163/23929856/18541e34-08ff-11e7-9559-113e684e0846.PNG) 
Por ultimo haremos click en el botón “Finish”

# PRIMEROS PASOS CON GIT
Ahora que ya tenemos Git instalado en nuestro sistema, debemos realizar una pequeña configuración en nuestro ambiente de trabajo. Esta tarea se debe realizar solamente una vez en el equipo de trabajo (si cambia de equipo deberá realizar esta configuración nuevamente en el nuevo equipo). De todos modos esta configuración también puede ser modificada en cualquier momento.
Git incluye una herramienta llamada “Git Config” que permite realizar la configuración y definir la forma en la cual Git va a trabajar enm adelante. Esta herramienta se encuentra ubicada en “C:\ProgramData\Git\config” en sistemas de Windows Vista o Superiores.
Para realizar esta tarea debe ejecutar la herramienta instalada “Git Bash”
Antes de ejecutar comandos en Git, asegúrate de iniciar esta herramienta como Administrador.
Una vez abierta la herramienta tendras en pantalla la siguiente consola:

![12 - git](https://cloud.githubusercontent.com/assets/25909163/23929857/1858ca6a-08ff-11e7-833a-52d8f74a15de.PNG) 

En este momento ingresaremos nuestros primero comandos Git los cuales deben ser la configuración de la herramienta. Para esto ejecuta los siguientes comandos:
$ git config --global user.name "tu nombre"
$ git config --global user.email tucorreo@electronico
Una vez más aclaramos que este paso se ejecutara una sola ocasión, en lo posterior Git siempre usara estos datos para cualquier proceso o tarea que se ejecute.

# EL EDITOR
Una vez configurada la identidad en Git, podemos configurar cual será nuestro editor por defecto, en caso de no hacerlo Git usara el editor por defecto del sistema operativo.
Si usted quiere usar un editor diferente como Notepad++, ejecute el siguiente comando:
$ git config --global core.editor "'C:/Program Files (x86)/Notepad++/notepad++.exe' -multiInst -nosession"

# VERIFICANDO LA CONFIGURACION

Si usted quiere verificar sus confioguraciones , puede usar el comando git config –list, este le mostrara todos los paramteros que fueron establecidos hasta ese momento como se muestra a continuación:

![13 - git](https://cloud.githubusercontent.com/assets/25909163/23929859/186739ba-08ff-11e7-87eb-bab565a4568b.PNG)

# EMPEZANDO CON GITHUB

Antes de comenzar, usted debe tener un conocimiento básico de: "Que es GIT?", "Cual es la diferencia con una herramienta centralizada de control de versionamiento". Asumo que si usted ha llegado a este punto, ha podido instalar y configurar Git en su equipo de manera correcta. De ser asi, es momento de aprender algunas cosas básicas de GIT.

A continuación abordaremos los factores básicos que usted necesita para sacar provecho a la herramienta GIT.

# TENER UN REPOSITORIO GIT

Existen dos formas de tener un rpeositorio GIT:

I.- "Importando un directorio de trabajo (ya existente en nuestro equipo) a un repositorio de GIT"
II.-"Clonando un repositorio ya existente desde un servidor GIT a un directorio en nuestro equipo"

Como primer paso, importaremos un directorio de trabajo a un repositorio GIT (primer caso) para este debe seguir los siguientes pasos:

### 1.- Dirijase al directorio en el cual se encuentran los archivos que forman parte de su proyecto y forman parte de su colaboración dentro de un equipo. en mi caso : "C:\Users\my user\Desktop\DEVOPS\AWS_CLI\scripts 2" haciendo uso de la herramienta "Git Bash" para un mejor entendimiento mostramos la siguiente pantalla:

![image](https://cloud.githubusercontent.com/assets/25909163/24024027/a05c1060-0a86-11e7-82d4-2ce41ec1c935.png)

habiendonos posicionado en el directporio donde se encuentran nuestros archivos quwe forman parte de nuestra colaboración procedemos a ejecutar el commando "git init" lo cual nos debera dar el siguiente resultado:

![image](https://cloud.githubusercontent.com/assets/25909163/24024143/6a4d6c52-0a87-11e7-8ab8-b0f9560eed8f.png)

Como resultado se habra creado un subdirectorio .GIT el cual contiene todos los archivos necesarios para gestionar el repositorio local (la estructura del repositorio). Sin embargo, aun no se esta ejecutando ningun seguimiento a los archivos que se encuentran en nuestro directorio.

posteriormente haremos uso del comando "git status" el cual nos dara como resultado el estado de nuestros archivos con respecto al repositorio como se muestra a continuacion:

![image](https://cloud.githubusercontent.com/assets/25909163/24024855/ebb9071a-0a8c-11e7-83b6-29a56ce441be.png)

Como se podra verificar, los archivos se muestran sin ninguna marca de seguimiento por lo cual ahora debemos asignar a los archivos el seguimiento respectivo. para esto usaremos el comando "Git add [nombre del archivo]" como se muestra acontinuacion, realizaremos esto con el archivo "00_SETUP_CONFIGURATION.PS1" como a continuacion se muestra:

![image](https://cloud.githubusercontent.com/assets/25909163/24024971/bf4563e4-0a8d-11e7-83b0-b8d627196189.png)

Ahora para verificar el cambio y asignación de seguimiento en el archivo indicado volveremos a ejecutar el comando "git status"

![image](https://cloud.githubusercontent.com/assets/25909163/24025004/04bf2068-0a8e-11e7-8318-eb69ca86f876.png)

como se podra verificar, el archivo 00_SETUP_CONFIGURATION.PS1 se ha separado del grupo de los demas archivos y ha cambiado el color de su texto de rojo a verde, esto indica que el primer archivo ahora tiene marca de seguimiento.

Ahora realizaremos lo mismo con los demas archivos, al igual que los comandos de Windows, Git nos permite hacer uso de comodines por tanto aplcaremos el comando "git add *.ps1".

![image](https://cloud.githubusercontent.com/assets/25909163/24025848/66f7b6be-0a93-11e7-9bce-e3cb202b5d62.png)

y nuevamente ejecutaremos el comandos "git status" para ver los efectos que causo el comando anterior:

![image](https://cloud.githubusercontent.com/assets/25909163/24025875/a1e4b4fc-0a93-11e7-83d5-d11d4196f885.png)

como se podrá observar, ahora todos los archivos se encuentran en color verde lo cual indica que están con marca de seguimiento ademas de pasar a un estado o area de Stagging.

![image](https://cloud.githubusercontent.com/assets/25909163/24059929/53f7d17c-0b27-11e7-8815-410ef56ffe76.png)

Veamos que sucede si realizamos un cambio a cualquira de nuestros archivos, en este caso al archivo 00_SETUP_CONFIGURATION.PS1 (en mi caso solo adicione texto a un comentario del scripts) y ejecutamos nuevamente el comando "GIT STATUS"

![image](https://cloud.githubusercontent.com/assets/25909163/24060971/f5e43986-0b2b-11e7-9dc1-61d9f8dce7e4.png)

Como se podra ver, el archivo al cual le hicimos una pequeña modificación ha vuelto a ponerse de color rojo y de encuentra en el área Modified.

Asumiremos que nuestro cambio es correcto, entonces debemos hacer que el archivo modificado sea llevado nuevamente al area de stage debajo del texto "changes to be commited" para esto haremos uso nuevamente del comando "GIT ADD"

![image](https://cloud.githubusercontent.com/assets/25909163/24061509/18c4c31a-0b2e-11e7-8cb2-454f84f0a968.png)

posteriormente ejecutaremos nuevamente el comando "git status" y como se puede observar, el archivo 
"00_SETUP_CONFIGURATION.PS1" esta nuevamente en el Stagging area.

Ahora que ya sabemos los pasos basicos para administrar nuetro contenido de manera local, vamos a promover nuestros archios al repositorio (COMMIT) haciendo uso del comando para este proposito.

"Git commit" lo cual nos mostrara la siguiente pantalla para que escribamos una breve descripcion de los archivos que estamos promoviendo en mi caso, escribir el texto "Mi primer commit"

![image](https://cloud.githubusercontent.com/assets/25909163/24062176/dbb0d56a-0b30-11e7-941a-37c66f61f2e9.png)

Debido a que GIt esta haciendo uso del editor VIM de linux (usualmente es por defecto el editor instalado) debemos comentar los cambios que estamos promoviendo (al hacer commit) y grabar el contenido del archivo de texto mostrado. Para esto debemos acudir un poco a nuestros conocimientos de linux entonces debemos salir del modo editor presionando la tecla <ESC> para posteriormente escribir el comando wq: (write and quit) y por ultimo ENTER.

Se debe tener en cuenta que si no adicionamos ningun texto descriptivo a nuestra promoción de contenido, GIT abortara el proceso.

# TRABAJANDO CON REPOSITORIOS REMOTOS

Para poder colaborar enviando su contenido a repositorios remotos, se debe conocer como gestionar los repositorios remotos que generalmente estan alojados en servidores en la nube. La colaboracion con otros miembros incluye la gestion de estos repositorios mediante los metodos Push and Pull para entregar y obtener conetnido en los repositorios. La gestion de repositorios tambien inlcuye como adicionar y quitar repositorios que ya no son validos, gestion de bracnhes (ramas), definir si deben tener segujiento o no, etc.  A partir de este punto en adelante comenzaremos el desarrollo de estos puntos.

# ADICIONANDO REPOSITORIOS REMOTOS

Para adicionar un nuevo repositorio en GIT se puede realizar la ejecucion de un comando "git remote add <shortname> <url>" pero antes veremos cual es el estado de nuestros repositorio mediante el comando "git remote -v"

![image](https://cloud.githubusercontent.com/assets/25909163/24074105/b9953d10-0bd8-11e7-9c6f-f34e3b5ea00f.png)

como se puede ver, no tenemos ningu repositorio remoto. ahora adicionaremos el repositorio 
"aws_scripts".

![image](https://cloud.githubusercontent.com/assets/25909163/24074173/cee710e8-0bd9-11e7-9a4f-086bb924d9e0.png)

ahora ejecutaremos nuevamente el comando "git remote -v" y veremos que nuestro resultado ahora muestra los repositorios existentes de manera remota.

![image](https://cloud.githubusercontent.com/assets/25909163/24074219/b74c1a9a-0bda-11e7-95ad-a3e409ec7dfe.png)

Nos concetraremos en el repositorio que tiene el texto PUSH.

# LLEVANDO NUESTRO CONTENIDO AL REPOSITORIO REMOTO - P U S H 

Una vez que tenemos listo nuestro repositorio remoto debemos realizar el envio de nuestro contenido. para esto haremos uso del comando: "git push origin master" 

![image](https://cloud.githubusercontent.com/assets/25909163/24074257/94cb3478-0bdb-11e7-9751-4a3b2ebe4ac7.png)

Como podras onbservar, he cambiado la palabra "origin" por el nombre corto de mi repositorio "aws_script".
En este punto es posible que nuestro antivirus o nuestro software de seguridad nos informe de un intento de conexion dudoso sim embargo como sabemos que es algo inciado por nosotros debemos aprobar este enlace.

Posteriormente aparecera una pantalla en la cual Git HUB nos pedira que insertemos nuestro login y password.

![image](https://cloud.githubusercontent.com/assets/25909163/24074282/e2a56614-0bdb-11e7-9e33-d98994294759.png)


Habiendo ingresado nuestros credenciales, podemos verificar que el comando ejecuta sin problemas. (en mi caso em equivoque de password por lo cual les pido omitan el mensaje de error)

![image](https://cloud.githubusercontent.com/assets/25909163/24074295/3aae7abc-0bdc-11e7-8a90-8dbb2bde1988.png)

Y ahora podemos ingresar a www.github para verificar que nuestro contenido ha sido publicado en el repositorio en el cual hemos estado trabajando.

![image](https://cloud.githubusercontent.com/assets/25909163/24074307/796f1edc-0bdc-11e7-9239-ce1c29cd7a4d.png)



![image](https://cloud.githubusercontent.com/assets/25909163/24081812/12ed254a-0c91-11e7-899b-353791cfd38d.png)