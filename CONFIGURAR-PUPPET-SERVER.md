# INTRODUCCIÓN

Ya hemos realizado en nuestro tutorial anterior el proceso de instalación de Puppet server, no obstante este no va a funcionar sin que lo configuremos y precisamente este nuevo Wiki tiene el propósito de explicar como se desarrolla esta tarea.

## PROCEDIMIENTO

Vamos a comenzar a realizar la configuración de nuestro servidor Puppet en el mismo equipo donde realizamos la instalación anteriormente.

**1. ESTABLECER EL NOMBRE DEL SERVIDOR PUPPET**

Es necesario establecer el nombre del servidor Puppet de tal forma que este pueda ser encontrado por sus dependientes, además de esto se debe incluir cada nombre DNS al cual los agentes deberan conectar.

Aquellos agentes que no estén configurados intentaran de conectarse a un servidor llamado "Puppet" por tanto configurar el servidor Puppet con este nombre va a disminuir el trabajo por lo cual pasaremos a configurar nuestro servidor con este nombre. para saber somo se llama nuestro servidor debemos usar el comando "hostname" el cual nos dará como resultado el nombre actual de nuestra instancia.

![image](https://cloud.githubusercontent.com/assets/25909163/25072415/b659af3a-229b-11e7-91bc-988f6822e454.png)

como se podrá observar, en este caso nuestro equipo tiene el nombre "ip-172-31-25-178" por tanto procederemos a cambiarlo ejecutando el comando "sudo nano hostname" y posteriormente cambiaremos el texto del archivo con el cual se identifica actualmente nuestra maquina por el texto que deseamos que se llame nuestro equipo, es decir borramos el texto "ip-172-31-25-178" y en su lugar escribimos "Puppet".   para grabar este cambio presionamos las teclas Ctrl-X, el editor nos preguntara si deseamos grabar y confirmamos presionando la tecla Y. Si pudimos realizar esto sin problemas nuestra pantalla debería quedar con un prompt como el que se muestra a continuación.

![image](https://cloud.githubusercontent.com/assets/25909163/25072630/a7068192-22a1-11e7-8adc-2ef60e368ac2.png)

Ahora debemos editar el archivo Puppet.conf para configurar el DNS con el nombre de nuestro equipo recientemente cambiado. En el caso de nuestra instalación, el archivo se encuentra en la ruta /etc/puppet/. Nos ubicamos en esta posicion:

![image](https://cloud.githubusercontent.com/assets/25909163/25072846/fa9f6a44-22a6-11e7-9393-c9a443f30974.png)

y si realizamos un listado del contenido de este directorio podremos ver que el archivo que queremos editar "puppet.conf" se encuentra ahí:

![image](https://cloud.githubusercontent.com/assets/25909163/25072857/44255f48-22a7-11e7-9ab1-b68f568cb6d4.png)

procedemos a editarlo con el commando "sudo nano puppet.conf"

En la parte de MAIN se debe aumentar el texto "dns_alt_names = puppet" como se muestra a continuación:

![image](https://cloud.githubusercontent.com/assets/25909163/25072878/e119395a-22a7-11e7-8bdd-725b8f4008cd.png)

habiendo realizado esto, grabamos el archivo presionando Ctrl - X y luego la letra Y confirmando los cambios.

Como en nuestro caso estamos realizando solamente la instalacion de un servidor Puppet, ejecutaremos el siguiente comando:

$ sudo puppet master --verbose --no-daemonize

Esto creara el certificado Puppet Master con el apropiado registro DNS.  Una vez terminado el comando este mostrara la version de puppet ejecutandose. 

![image](https://cloud.githubusercontent.com/assets/25909163/25072969/a2d7bb4c-22a9-11e7-97fb-c03537487485.png)

Cancele el proceso presionando Ctrl -C

**2. CONFIGURAR LOS MÓDULOS Y MANIFIESTOS**

Como esta instalación ha sido realizada sin previa configuración definida anteriormente, debemos crear el Manifiesto principal y contar con los módulos necesarios.


