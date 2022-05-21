# Websockets
> Hacer una aplicación Web de Chat, en el que múltiples usuarios puedan hablar entre sí a través del Navegador
> Programa servidor node.js

## Intercambio de datos
* Biblioteca socket.io. 
* La aplicación web se desarrollará utilizando el paquete express de Node.
## Servidor
* Cada mensaje enviado por uno de los participantes será visible para el resto. 
* Responderá a comandos especiales. La respuesta sólo la verá el cliente que haya enviado el comando (El resto NO lo verán)
  * /help: Mostrará una lista con todos los comandos soportados
  * /list: Devolverá el número de usuarios conectados
  * /hello: El servidor nos devolverá el saludo
  * /date: Nos devolverá la fecha
* Mensaje que empieza por el carácter '/', lo interpretará como un comando y lo procesará (pero no lo enviará al resto de usuarios del chat). 
* El resto de mensajes que no sean comandos sí los re-enviará a los participantes del chat

## Mejoras
* Sonidos.
* Usuarios con nicknames
* "El usuario x está escribiendo..."
* Mostrar los usuarios que están conectados