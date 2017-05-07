INTRODUCCION

Ya hemos realizado en el wiki anterior la instalación de el agente de puppet en una maquina con S.O. Linux (además de instalar puppet en un servidor para que cumpla la función de Puppet Master) ahora realizaremos la instalación del agente de Puppet en una maquina con S.O. Windows para que esta dependa del servidor Puppet Master que ya instalamos en una primera instancia.

ANTES DE COMENZAR

En este punto de trabajo con puppet asumimos que tu ya cuentas con el conocimiento necesario o básico de como funciona puppet.
Para este laboratorio utilizaremos el mismo servidor Puppet Master que usamos en ocasiones anteriores y debemos tener ya instalado un equipo corriendo un S.O. Windows. Comencemos....

La instalación del agente de puppet es mas sencilla de lo que te puedas imaginar (casi tan sencilla como darle next , next a excepción de un paso). lo primero que tendremos que hacer es descargar la versión del agente Puppet mas reciente y estable desde el sitio :  https://downloads.puppetlabs.com/Windows 

![image](https://cloud.githubusercontent.com/assets/25909163/25784699/98617832-333f-11e7-9e8f-189af3240d43.png)

En nuestro caso descargaremos la versión puppet-x64-latest.msi

habiendo descargado el instalador solo debemos iniciarlo y presionar el botón siguiente hasta el momento donde el instalador nos consulte la dirección o nombre del servidor "Puppet Master" como se muestra a continuación.

![image](https://cloud.githubusercontent.com/assets/25909163/25784718/ee1f885e-333f-11e7-8eaf-dc6e30ce316c.png)

En nuestro caso pondremos la direccion "puppetmaster.test.org" puesto que es la dirección que creamos anteriormente cuando instalamos nuestro servidor puppet master en el primer wiki de este tema.

posteriormente haremos click en siguiente hasta que el instalador termine su trabajo.  una vez que el agente haya sido instalado (así de simple) el mismo agente se comunicara cada 10 minutos con el servidor de puppet para actualizar el estado de la maquina.

Ahora vamos a probar la comunicación de nuestro equipo windows y su coordinación con el servidor puppet master con un simple manifiesto. Para esta tarea yo he creado el archivo "host.pp" con el siguiente texto:

![image](https://cloud.githubusercontent.com/assets/25909163/25784759/8e493672-3340-11e7-83e7-4d8d86f6b0a3.png)

Lo que hará este manifest es establecer en el equipo windows a el nodo "Router" con la dirección IP 192.168.0.1

Una vez creado el manifest utilizaremos powershell para acceder a su ubicación. como prueba de que la ejecución de este manifest tendra un efecto podemos tratar de comunicarnos con el host router mediante el siguiente comando "ping router" pero veremos que powershell nos dira que no encuentra el host solicitado como se ve en la siguiente imagen:

![image](https://cloud.githubusercontent.com/assets/25909163/25784782/3a2d203e-3341-11e7-8006-40fd692f6296.png)

Ahora procederemos a aplicar el manifiesto host.pp con el comando "puppet apply -t host.pp" y verificaremos que puppet aplicara la configuración establecida en el manfiesto como se muestra a continuación:

![image](https://cloud.githubusercontent.com/assets/25909163/25784818/a23b4b92-3341-11e7-800d-7857e147163b.png)

y para verificar que nuestro agente de windows tiene funcionando y coordinando el agente con el servidor puppet realizaremos nuevamente el comando "ping router" y podremos verificar que windows ya conoce que que la dirección IP de router es 192.168.0.1 (obviamente nos dará el mensaje de Connection Time Out) porque el supuesto equipo router no existe.

![image](https://cloud.githubusercontent.com/assets/25909163/25784841/e972cb8e-3341-11e7-9a2f-23670eadeb64.png)
