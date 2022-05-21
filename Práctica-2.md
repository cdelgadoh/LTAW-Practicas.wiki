# Interacción cliente-servidor

> Ampliar la tienda on-line de la práctica 1. 
> Deberás crear tanto el servidor web (back-end) como la presentación al usuario (front-end). 
> Debes hacer una documentación técnica y un manual de usuario, ambos en markdown en la wiki de la práctica P1.


## Base de datos en fichero JSON
La tienda deberá tener una base de datos implementada en el fichero tienda.json. Debe contener los siguientes datos:

* Usuarios: Todos los usuarios registrados en la tienda. Cada usuario tiene un nombre (el que se usa para el login), un nombre real y una dirección de correo

* Productos: Todos los productos disponibles en la tienda. Para cada producto, se deberá tener: nombre, descripción, precio y cantidad en stock

* Pedidos: Registro de los pedidos realizados. Cada pedido contiene la siguiente información: nombre de usuario, dirección de envío, numero de la tarjeta y una lista con los nombres de los productos comprados.

## Front-end
* Página principal con los productos disponibles. Cada producto tendrá su propia página donde aparecerá toda su información y un botón para añadir al carrito de la compra

* Página para hacer el login del usuario.
* Página para hacer el procesamiento del pedido

## Usuarios
* Dos usuarios: root y otro, previamente registrados. 
* La primera vez que te conectas la tienda mostrará su página principal, donde estará la opción de acceder a tu cuenta (login). 
* Si no has accedido a tu cuenta no podrás realizar ninguna compra, aunque sí navegador por ella de forma anónima

## Login
El acceso a tu cuenta se hará mediante una opción disponible en la página principal. Al acceder a esa opción se pedirá que introduzcas el nombre del usuario. Si el usuario es correcto, aparecerá la página principal y se te indicará que estás conectado como el usuario tal (por simplicidad el acceso será sólo con el nombre del usuario. Pedir un password se deja como mejora)

## Carrito de la compra
Se implementará un carrito de la compra donde se irán añadiendo todos los productos. Para simplificar, no habrá opción de quitar del carrito

## Procesamiento de la compra
Una vez que el usuario ya ha metido productos en el carrito, pinchará en una opción para finalizar la compra. La tienda mostrará una página con el contenido actual del carrito y un formulario para solicituar al usuario los siguientes datos adicionales: dirección de envío y número de tarjeta para realizar el pago. Una vez introducidos, la tienda confirmará que el pedido se ha realizado y almacenará este pedido en la base de datos (fichero tienda.json)

## Búsqueda con autocompletado
La página principal debe ofrecer la opción de buscar un producto mediante una caja de búsqueda. Al escribir 3 ó más caracteres, aparecerá un menú desplegable con las opciones posibles. Al apretar el botón de buscar se enviará esta inforamción, y el servidor devolverá una página con información sobre el producto (o ir directamente a la página d

## Mejoras

* Puedes incluir las mejoras que quieras, tanto a nivel de front-end como de back-end.
