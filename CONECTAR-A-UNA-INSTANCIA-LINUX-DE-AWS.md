# INTRODUCCIÓN

Si estas inmerso en el mundo de AWS seguramente ya sabes que es una instancia de Windows y la manera de acceder a ella (que es sencilla) sin embargo si eres una persona que no esta muy familiarizada con hacer el mismo proceso pero con instancias Linux, este corto tutorial te va a ayudar.

#  QUE NECESITAS?

El sistema operativo LINUX de forma nativa, no cuenta con una herramienta de acceso remoto gráfica como Windows (por motivos obvios) por lo cual se debe considerar el uso de la herramienta PUTTY (http://www.putty.org/) la cual nos permitirá conectarnos mediante una consola con nuestra maquina linux en AWS.

Para identificar la instancia con la cual deseamos conectarnos, es necesario obtener la dirección DNS con la cual configuraremos la herramienta Putty, para esto es necesario que copies la dirección de la pantalla de instancia como se muestra a continuación:

![image](https://cloud.githubusercontent.com/assets/25909163/24842049/6b48f1d6-1d5f-11e7-8cf9-03f7c0549198.png)

La dirección DNS es aquella que es una cadena de caracteres seguida de "amazonaws.com".

Por ultimo necesitas la llave de Key-Pair.PEM maestra que fue generada para tu cuenta al momento de su apertura.

antes de seguir debemos hacer una pequeña conversión de nuestro archivo Key-Pair.PEM al formato PPK que es el reconocido y utilizado por Putty. Para esto primero debemos abrir la herramienta PuttyGen :

![image](https://cloud.githubusercontent.com/assets/25909163/24841973/fb19ad20-1d5d-11e7-90f3-7cc1533f3dd2.png)

Presiona el el botón LOAD y busca el archivo .PEM que es el Key-Pair asignado a tu cuenta como se muestra a continuación (asegúrate de establecer que se muestren todos los archivos):

![image](https://cloud.githubusercontent.com/assets/25909163/24841994/5c029584-1d5e-11e7-9dbf-25b4e8896055.png)

Abre el archivo y PuttyGEn importara el archivo como se muestra en la siguiente pantalla:

![image](https://cloud.githubusercontent.com/assets/25909163/24842003/88d7b436-1d5e-11e7-935f-4f0d7096204c.png)

Para guardar el certificado recientemente abierto en el nuevo formato presiona el botón "Save Private Key" (si gustas puedes poner un password pero a efectos de hacer este mini tutorial mas simple obviaremos este paso).

![image](https://cloud.githubusercontent.com/assets/25909163/24842014/db84c890-1d5e-11e7-94e9-106955e296b7.png)

Escribe un nombre para el nuevo arhcivo a ser generado (te recomiendo que sea el mismo nombre del archivo PEM origanal) y guarda el mismo para generar el nuevo archivo PPK.

![image](https://cloud.githubusercontent.com/assets/25909163/24842065/c5c17d7c-1d5f-11e7-85f5-d64429220255.png)

Así habrás generado el archivo PPK como se muestra a continuación (archivo PEM que dio origen al archivo PPK):

![image](https://cloud.githubusercontent.com/assets/25909163/24842080/0182ca5a-1d60-11e7-8c2b-87c8ce9d120c.png)


# CONECTARNOS CON NUESTRO NUEVO ARCHIVO PPK

Para conectarnos a nuestra maquina linux debemos abrir la herramienta Putty.

![image](https://cloud.githubusercontent.com/assets/25909163/24841925/5b70d258-1d5d-11e7-9612-a20187420e82.png)

En el TextBox "Host Name (Or IP Address)" introduce la direccion DNS que copiaste anteriormente como se muestra a continuación:

![image](https://cloud.githubusercontent.com/assets/25909163/24842097/72767338-1d60-11e7-87c4-7c32f5503316.png)

Luego en la parte izquierda (Category) sigue la ruta : "Connection > SSH > Auth" como se muestra en la siguiente imagen: 

![image](https://cloud.githubusercontent.com/assets/25909163/24842115/d97ca17e-1d60-11e7-8f7e-f6803a267bb2.png)

Presiona el Botón "Browse" y busca el archivo PPK que recientemente has creado para abrirlo como en el siguiente ejemplo:

![image](https://cloud.githubusercontent.com/assets/25909163/24842130/0bfaba6e-1d61-11e7-8285-9396d1c7ba26.png)

Posteriormente presiona el botón OPEN:

Putty abrirá una consola conectando con tu maquina de Linux en AWS a la espera de que introduzcas el usuario "Login As" en este caso, como mi maquina es Ubuntu introduciré "Ubuntu" y después presiono la tecla enter.

![image](https://cloud.githubusercontent.com/assets/25909163/24842170/b03a056c-1d61-11e7-9471-26dc4bde0f7a.png)

Putty nos mostrara la siguiente imagen en la cual como se puede ver, ya estamos conectados y habilitados para trabajar sobre linea de comandos en nuestro equipo con Sistema Operativo Linux.

![image](https://cloud.githubusercontent.com/assets/25909163/24842179/db8dd82e-1d61-11e7-8fe7-0a1de07db869.png)



