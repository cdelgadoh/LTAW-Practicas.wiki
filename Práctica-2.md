# Interacción cliente-servidor

> Ampliar la tienda on-line de la práctica 1. 
> Deberás crear tanto el servidor web (back-end) como la presentación al usuario (front-end). 
> Debes hacer una documentación técnica y un manual de usuario, ambos en markdown en la wiki de la práctica P1.

## INDICE
* [**Documentación técnica**](https://github.com/cdelgadoh/LTAW-Practicas/wiki/Pr%C3%A1ctica-2/#documentacion-tecnica)
* [**Mejoras**](https://github.com/cdelgadoh/LTAW-Practicas/wiki/Pr%C3%A1ctica-2/#mejoras)
* [**Manual de usuario**](https://github.com/cdelgadoh/LTAW-Practicas/wiki/Pr%C3%A1ctica-2/#manual-de-usuario)

## Documentación técnica
**Base de datos en fichero JSON**
La tienda deberá tener una base de datos implementada en el fichero tienda.json. Debe contener los siguientes datos:

* Usuarios: Todos los usuarios registrados en la tienda. Cada usuario tiene un nombre (el que se usa para el login), un nombre real y una dirección de correo

* Productos: Todos los productos disponibles en la tienda. Para cada producto, se deberá tener: nombre, descripción, precio y cantidad en stock

* Pedidos: Registro de los pedidos realizados. Cada pedido contiene la siguiente información: nombre de usuario, dirección de envío, numero de la tarjeta y una lista con los nombres de los productos comprados.

**Front-end**
* Página principal con los productos disponibles. Cada producto tendrá su propia página donde aparecerá toda su información y un botón para añadir al carrito de la compra.

* Página para hacer el login del usuario.
* Página para hacer el procesamiento del pedido

**Usuarios**
* Dos usuarios: root y otro, previamente registrados. 
* La primera vez que te conectas la tienda mostrará su página principal, donde estará la opción de acceder a tu cuenta (login). 
* Si no has accedido a tu cuenta no podrás realizar ninguna compra, aunque sí navegador por ella de forma anónima

**Login**
* Se pedirá que introduzcas el nombre del usuario. 
* Si es correcto, aparecerá la página principal y se te indicará que estás conectado.
**Carrito de la compra**
* Se irán añadiendo todos los productos. 
* No habrá opción de quitar del carrito

**Procesamiento de la compra**
* Usuario finalizará la compra. 
* La tienda mostrará una página con el contenido actual del carrito y un formulario para solicituar al usuario los siguientes datos adicionales: 
  * Dirección de envío y número de tarjeta para realizar el pago. 
* Una vez introducidos, la tienda confirmará que el pedido se ha realizado y almacenará este pedido en la base de datos (fichero tienda.json)

**Búsqueda con autocompletado**
* Buscar un producto mediante una caja de búsqueda. 
* Al escribir 3 ó más caracteres, aparecerá un menú desplegable con las opciones posibles. 
* Al apretar el botón de buscar se enviará esta información, y el servidor devolverá una página con información sobre el producto (o ir directamente a la página d

## Mejoras

* A nivel de front-end.

## Manual de usuario
* Dentro de la carpeta P2/Tienda abrimos un terminal e introducimos `node tienda.js`.
* Abrimos el navegador e introducimos `127.0.0.1:9090` ó `localhost:9090`.
* Para realizar un pedido necesitamos hacer el login:
  * Introducir usuario y contraseña
* Ahora puedes acceder al carro, añadir productos y visualizar el pedido.
