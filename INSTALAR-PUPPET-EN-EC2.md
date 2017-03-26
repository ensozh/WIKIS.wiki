# COMO INSTALAR PUPPET EN UBUNTU Y AWS-EC2

![image](https://cloud.githubusercontent.com/assets/25909163/24334413/a8579aec-1237-11e7-81d4-87d2e635d1b3.png)

Antes de comenzar, quiero aclarar que este tutorial asume que ya se cuenta con ciertos conocimientos basicos de Linux, en el caso de que no los tengas aun, te recomiendo dar un paseo por nuestro anterior publicación.

## QUE ES PUPPET?

Esta sobre entendido que en el futuro inmediato la gestión de sistemas va a estar sujeta a la administración de herramientas de configuración. AL respecto, esta tecnología o visión de administración ya existía y podemos referirnos a soluciones como Microsoft SCCM (System Center Configuration Manager), HP Server Automation, u otros que son de pago sin embargo actualmente tenemos otras alternativas que no dejan de ser competitivas e interesantes como ser Puppet.

## ¿Para qué puede servir aprender a manejar Chef y Puppet?

Puppet trabaja con manifiestos los cuales son la descripción hecha código fuente de cómo se configura un servicio o software. Una vez que se domina este código, se puede iniciar servicios de forma mucho mas rápida que lo habitual.

## INSTALACION 

Ahora comenzaremos la instalación de Puppet en un equipo con Ubuntu 14.x. Asumimos que usted ya ha creado su instancia de Ubuntu en EC2 de Amazon y sabe como administrarla usando Putty (preferentemente).

### Muevase al directorio /tmp

cd /tmp

### Descarge la versione stable de Puppet

wget https://apt.puppetlabs.com/puppetlabs-release-trusty.deb

### Instale el programa recientemente descaragdo

dpkg -i puppetlabs-release-trusty.deb

### Actualice la fuente de repositorios de software

apt-get update

apt-get install puppetmaster 

### Habiendo instalado Puppet, verifique la versión instalada

puppet -V

![image](https://cloud.githubusercontent.com/assets/25909163/24335026/be809cd6-1243-11e7-9914-2959df018769.png)

Como se pudo verificar, tenemos la versión 3.8.7. Ahora debemos modificar la confoguración como se muestra a continuación:

nano /etc/puppet/puppet.conf

Comente la linea con el texto "templatedir=$confdir/templates" como se muestra a continuación y guarde el archivo.

![image](https://cloud.githubusercontent.com/assets/25909163/24335140/9a26d358-1245-11e7-8d15-07a8b2b6a574.png)

Como siguiente paso, detenga el servidor Puppet y posteriormente inicielo nuevamente con los siguientes comandos:
 
service puppetmaster stop
service puppetmaster start

si no tiene ningún mensaje de error entonces asumimos que se instalo de forma correcta y el servicio esta funcionando sin inconvenientes.

## INSTALACIÓN DEL CLIENTE EN NUESTRO EQUIPO UBUNTU

Ahora realizaremos la instalación y configuración de Ubuntu Desktop como un cliente Puppet













