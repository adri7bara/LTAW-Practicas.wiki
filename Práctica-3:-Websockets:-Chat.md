# Enunciado (Especificaciones)
Hacer una aplicación Web de Chat, en el que múltiples usuarios puedan hablar entre sí a través del Navegador. La aplicación consiste en un programa servidor hecho en node.js, al que se conectan los clientes desde los navegadores. Cada vez que un usuario se conecte al servidor se le enviará un mensaje de bienvenida, que sólo él verá, y aunciará al resto de participantes que se ha conectado alguien nuevo

Para el intercambio de datos entre los clientes y el servidor se utilizará la biblioteca socket.io. Además, la aplicación web se desarrollará utilizando el paquete express de Node

Cada mensaje enviado por uno de los participantes será visible para el resto. El servidor se encargará de esta tarea. Además, el servidor responderá a estos comandos especiales. La respuesta sólo la verá el cliente que haya enviado el comando (El resto NO lo verán)

* /help: Mostrará una lista con todos los comandos soportados
* /list: Devolverá el número de usuarios conectados
* /hello: El servidor nos devolverá el saludo
* /date: Nos devolverá la fecha

Cuando el servidor detecta que llega un mensaje que empieza por el carácter '/', lo interpretará como un comando y lo procesará (pero no lo enviará al resto de usuarios del chat). El resto de mensjaes que no sean comandos sí los re-enviará a los participantes del chat



# Documentación 
## Repositorio
A continuación podemos observar el repositorio de la carpeta P3:
![repo p3](https://github.com/adri7bara/LTAW-Practicas/blob/main/P3/wiki/repop3.png?raw=true)
En él observamos que se encuentra el servidor en el archivo server.js. Los demás archivos que no son servidor se encuentran en la carpeta public:
![repo public](https://github.com/adri7bara/LTAW-Practicas/blob/main/P3/wiki/public.png?raw=true)
En esta carpeta se encuentran los archivos de la parte pública de cliente (client.js, client.html y client.css).

## Back End
El servidor se encuentra implementado en el archivo server.js. Este servidor parte del ejemplo 09 obtenido de la sesión 9 de las clases de laboratorio, al que se le han ido añadiendo diferentes funciones y características nuevas.
Se procesa la entrada de texto del front end y se enviar a los distintos clientes los distintos mensajes y recursos.
![server](https://github.com/adri7bara/LTAW-Practicas/blob/main/P3/wiki/server.png?raw=true)


## Front End
En esta práctica dividimos el frontend en dos apartados. La parte de .html y .css y la .js del cliente.
Gracias a la parte html y css obtenemos el siguiente diseño de chat:
![chat](https://github.com/adri7bara/LTAW-Practicas/blob/main/P3/wiki/chat.png?raw=true)
La parte js del cliente, implementada en el archivo client.js es la siguiente:
![client](https://github.com/adri7bara/LTAW-Practicas/blob/main/P3/wiki/client.png?raw=true)


## Manual de usuario
EL primer paso es instalar node, lo instalaremos npm i node al igual que algunas de sus dependencia npm i websocket npm i socket.io npm i express npm i color.

Para poder ejecutarlo utilizaremos el comando node server.js en nuestro terminal. Se quedará escuchando en el puerto 8000.
Para poder ejecutar los diferentes clientes, en nuestro navegador escribiremos la url localhost:8000 y nos aparecerá la siguiente pagina principal que hemos descrito y visto antes:
![client](https://github.com/adri7bara/LTAW-Practicas/blob/main/P3/wiki/chat.png?raw=true)
Podemos introducir nuevos mensajes. Si no se elige nombre de usuario antes de enviar mensajes, el usuario aparecerá con el nombre predeterminado 'Unknown'. Cuando se elija un nombre de usuario, se asignará ese nombre durante el uso del chat.
A parte de los mensajes, podemos introducir los comandos /help (muestra la información de los comandos), /list (muestra el número de usuarios conectados), /hello (el server te saluda) y /date (se muestra la información actual de la fecha).
![client](https://github.com/adri7bara/LTAW-Practicas/blob/main/P3/wiki/chat2.png?raw=true)
##  Mejoras
Como mejora se ha introducido el que los usuarios puedas elegir su propio nickname.




## Autor
[Adrián Barahona](https://github.com/adri7bara)
## Licencia
![Licencia libre](https://github.com/adri7bara/LTAW-Practicas/raw/main/P0/wiki/attribution-share-alike-creative-commons-license.png)