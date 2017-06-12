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





