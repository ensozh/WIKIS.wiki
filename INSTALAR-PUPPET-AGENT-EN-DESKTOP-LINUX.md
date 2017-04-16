# INTRODUCCIÓN

Ya hemos instalado un Puppet Server (si aun no lo viste puedes acceder a nuestro tutorial siguiendo este Link) pero el Server de Puppet no brinda ninguna funcion importante si es que no tenemos un equipo adicional instalado con Puppet Agent. Por tanto en este pequeño wiki avanzaremos con esta instalacio.

## REQUISITOS

Debido a que hemos instalado Puppet server en un equipo con Sistema Operativo Ubuntu 14. ahora realizaremos la intalacion del agent en un equipo con el mismo sistema operativo.

## PROCEDIMIENTO

Conéctate usando Putty a tu instancia con Ubuntu 14.

![image](https://cloud.githubusercontent.com/assets/25909163/25067676/e6c6ae08-2218-11e7-9668-08f4b8443b76.png)

Primero debes ejecutar el siguiente comando:

**sudo apt-get install puppet**

Esto instala un script de inicio de Puppet que permite que se ejecute como un demonio (Daemon) o programa residente como puedes ver en la siguiente imagen:

![image](https://cloud.githubusercontent.com/assets/25909163/25067696/ffe9de2c-2219-11e7-9d99-9dc5604a05d0.png)

El comando te pedira que confirmes su ejecucion debido a que usara aproximadamente 20 Mbytes en tu equipo, solo debes confirmar esto presionando la tecla Y y luiego Enter. Una vez que el comando termine su ejecucion mostrara el resultado como se muestra a continuación:

![image](https://cloud.githubusercontent.com/assets/25909163/25067708/3ebcb2fa-221a-11e7-9e39-2fccc34d8c65.png)

Hasta este punto podemos decir que tu equipo ya cuenta con puppet sin embargo aun no lo inicies porque se deben realizar unos pasos mas.

Ahora debemos realizar el upgrade o actualizacion de puppet, para esto usaremos el siguiente comando:

**sudo apt-get update**

lo cual nos deberá dar como resultado la siguiente pantalla:

![image](https://cloud.githubusercontent.com/assets/25909163/25067721/c17fe16c-221a-11e7-88b9-0b47589675a7.png)

Ahora aseguraremos que tenemos la ultima versión de Puppet con el siguiente comando:

**sudo puppet resource package puppet ensure=latest**

lo cual nos deberá dar el siguiente resultado:

![image](https://cloud.githubusercontent.com/assets/25909163/25067749/280b466a-221b-11e7-98b6-fc6a2fd81a98.png)

Ahora se debe reiniciar Puppet con el siguiente comando:






Do not start the puppet service yet.

