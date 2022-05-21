# Websockets
> Hacer una aplicación Web de Chat, en el que múltiples usuarios puedan hablar entre sí a través del Navegador
> Programa servidor node.js

## INDICE
* [**Documentación técnica**](https://github.com/cdelgadoh/LTAW-Practicas/wiki/Práctica-3#documentacion-técnica)
* [**Mejoras**](https://github.com/cdelgadoh/LTAW-Practicas/wiki/Práctica-3#mejoras)
* [**Manual de  usuario**](https://github.com/cdelgadoh/LTAW-Practicas/wiki/Práctica-3#manual-de-usuario)

## Documentación técnica
**Intercambio de datos**
* Biblioteca socket.io. 
* La aplicación web se desarrollará utilizando el paquete express de Node.
**Servidor**
* Cada mensaje enviado por uno de los participantes será visible para el resto. 
* Responderá a comandos especiales. La respuesta sólo la verá el cliente que haya enviado el comando (El resto NO lo verán)
  * /help: Mostrará una lista con todos los comandos soportados
  * /list: Devolverá el número de usuarios conectados
  * /hello: El servidor nos devolverá el saludo
  * /date: Nos devolverá la fecha
* Mensaje que empieza por el carácter '/', lo interpretará como un comando y lo procesará (pero no lo enviará al resto de usuarios del chat). 
* El resto de mensajes que no sean comandos sí los re-enviará a los participantes del chat

## Mejoras
* A nivel front-end.
* Sonidos.
* Usuarios con nicknames
* "El usuario x está escribiendo..."
* Mostrar los usuarios que están conectados

## Manual de usuario
* Primero tienes de descargar los módulos colors, express, socket.io mediante `npm i express`, `npm i colors`, `npm i socket.io`.
* Ahora en la carpeta P3 abrimos el terminal e introducimos el comando `node server.js`.
* Introducimos en el navegador: `127.0.0.1:9090` ó `localhost:9090`.
* A continuación tendrás abierto el chat en el que podrás poner tu nickname, usar los comandos definidos y muchas cosas más.