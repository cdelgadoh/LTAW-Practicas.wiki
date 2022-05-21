# Electron
> Convertir el servidor de Chat de la práctica 3 en una aplición Electron nativa.

## INDICE
* [Documentación técnica](https://github.com/cdelgadoh/LTAW-Practicas/wiki/Pr%C3%A1ctica-4#documentaci%C3%B3n-t%C3%A9cnica)
* [Mejoras](https://github.com/cdelgadoh/LTAW-Practicas/wiki/Pr%C3%A1ctica-4/#mejoras)
* [Manual de usuario](https://github.com/cdelgadoh/LTAW-Practicas/wiki/Pr%C3%A1ctica-4#manual-de-usuario)

## Documentación técnica
 **Interfaz gráfica**
* Versión de node
* Versión de Electron
* Versión de Chrome
* URL a la que se deben conectar los clientes para chatear
* Mostrar los mensajes que llegan al servidor, del resto de usuarios
* Botón de pruebas para enviar un mensaje a todos los clientes conectados
* La URL a la que se conectan los clientes deberá obtener la dirección IP de la máquina en la que se está ejecutando.
* No hace falta que esté empaquetada. 
* Se arranca al ejecutar npm start
## Mejoras
* Mostrar la URL de conexión mediante un código QR.
* Mostrar más información del sistema: arquitectura, máquina, directorios.
* A nivel front-end (P3).

## Manual de usuario
* Descargar módulos necesario mediante el comando `npm i`. Puedes introducir `npm install` para instalar todos los módulos definidos en package.json.
* Introducimos en el terminal `npm start` y se abrirá la aplicación electron.
* Ahora abrimos un navegador web e introducimos: `127.0.0.1:9090` ó `localhost:9090`.
* Ahora podremos enviar y recibir mensajes.
* También puedes conectarte mediante la IP mostrada o a partir del código QR.