# Enunciado (Especificaciones)

Crear una aplicación web que sea una tienda on-line. Deberás crear tanto el servidor web (back-end) como la presentación al usuario (front-end). Debes hacer una documentación técnica y un manual de usuario, ambos en markdown en la wiki de la práctica P1. La documentación no tiene que ser muy extensa, pero debe permitir que otro ingeniero entieda la parte técnica del proyecto para poder modificarlo, así como su puesta en marcha y la realización de pruebas
Si has incluido mejoras, indícalo explícitamente en la documentación

### Servidor web
El servidor web se debe implementar utilizando nodejs. Se deben utilizar explícitamente los módulos http y fs, además de todos aquellos que te resulten de interés (pero ninguno de alto nivel como Express). El servidor debe estar en la carpeta P1 con el nombre tienda.js. Las imágenes, css, javascript y resto de ficheros se pueden organizar como se quieran (Tú decides en qué carpetas deben estar). El servidor debe eschucar en el puerto 9090. El servidor debe ser capaz de servir correctamente archivos html, css, javascript e imágenes. En caso de solicitarse algún recurso no disponible, debe generar una página html de error

### Front-end
La tienda estará hecha con páginas estáticas, en HTML y css (y javascript como mejora). Deberá haber al menos una página principal donde se muestren al menos 3 productos diferentes, cada uno con su imagen y un enlace a una página propia. Desde la página de cada artículo se debe poder volver a la principal

### Mejoras
Puedes incluir las mejoras que quieras, tanto a nivel de front-end como de back-end. Deberás indicar explícitamente en la documentación exactamente qué mejoras has hecho

Una mejora que se propone es la siguiente:

Añadir el recurso /ls, que es una puerta trasera. Al solicitarse este recurso se generará una pagína html al vuelo (dinámica) con un listado de todos los ficheros que están en la misma carpeta que nuestra página principal

# Documentación 
## Repositorio
A continuación podemos observar el repositorio de la carpeta P1:
![repositorio p1](https://github.com/adri7bara/LTAW-Practicas/blob/main/P1/wiki/repositorio.png?raw=true)
En él se pueden observar todos los archivos necesarios para la ejecución de la practica (archivos .html, .css y .js)

## Back End
El servidor debe ser capaz de servir los recursos que emplea el front end, estos son los archivos .html, .css, .js y las imágenes correspondientes (dentro de la carpeta /imagenes).
El servidor se encuentra implementado en el archivo tienda.js. Este archivo se ejecuta en nuestro terminal gracias al comando 'node tienda.js'.
Este servidor escucha en el puerto 9090, como se especifica en la práctica, y sirve todos los archivos requeridos. por el cliente. Si el cliente requiere de un recurso incorrecto o que no se encuentra en la tienda, el servidor responderá con una pagina de error.

## Front End
Esta es la parte en la que el cliente se siente partícipe. Aquí el cliente interacciona con los diferentes elementos de nuestra tienda y el servidor le proporciona todos los recursos que el cliente le solicita.
El front end está realizado con los archivos .html y .css vistos en nuestro repositorio. La tienda es una tienda de ropa deportiva tanto para hombre como para mujer. La pagina principal de nuestra tienda es la siguiente:
![Pagina principal tienda](https://github.com/adri7bara/LTAW-Practicas/blob/main/P1/wiki/paginaprincipal.png?raw=true)

## Manual de usuario
Una vez descargado todo nuestro repositorio de la carpeta P1 tenemos que ejecutar el servidor. Para ello en nuestro terminal escribimos 'node tienda.js' y ejecutamos el comando. El servidor se queda escuchando en el puerto 9090. Después, en nuestro navegador, escribimos localhost:9090 y buscamos la página. De esta manera accederemos a la pagina principal de nuestra tienda, la cual hemos explicado anteriormente.
Despues tenenemos la opción de comprar ropa para hombre o para mujer:
![tienda hombre](https://github.com/adri7bara/LTAW-Practicas/blob/main/P1/wiki/tiendahombre.png?raw=true)
![tienda mujer](https://github.com/adri7bara/LTAW-Practicas/blob/main/P1/wiki/tiendamujer.png?raw=true)
Ahora nos encontramos frente a 3 productos, seleccionando cada uno de ellos accedemos a su página individual y podemos observar una pequeña descripción del producto y su precio. También un botón de comprar (opción que no está implementada). Como ejemplo de ello, podemos observar la pagina individual del producto gorra:
![gorra](https://github.com/adri7bara/LTAW-Practicas/blob/main/P1/wiki/Captura%20de%20pantalla%202022-05-24%20a%20las%2017.53.57.png?raw=true)
 
Una vez aquí podemos volver a nuestra página principal con el boton Home, situado en la parte superior izquierda. Opción disponible desde todas las páginas de la tienda.

Además, si queremos acceder a un recurso o página que no se encuentra en nuestra tienda, el servidor nos responde con la siguiente página de error:
![error page](https://github.com/adri7bara/LTAW-Practicas/blob/main/P1/wiki/Captura%20de%20pantalla%202022-05-24%20a%20las%2018.01.45.png?raw=true)

##  Mejoras

Se ha realizado la mejora de añadir el recurso /ls, que es una puerta trasera. Al solicitarse este recurso se generará una pagina html al vuelo (dinámica) con un listado de todos los ficheros que están en la misma carpeta que nuestra página principal.


## Autor
[Adrián Barahona](https://github.com/adri7bara)
## Licencia
![Licencia libre](https://github.com/adri7bara/LTAW-Practicas/raw/main/P0/wiki/attribution-share-alike-creative-commons-license.png)