Mod4_act5!

Para esta actividad lo que se pide es que se realice un programa en python, para que en su raspberry pueda jugar en una animación de 800x600 pixeles, donde el objeto a animar se desplaza a lo largo y ancho de la pantalla de juego. Deberá cambiar el objeto de animación de 54x79 pixeles. Además debe cambiar los efectos sonoros del juego. Deberá agregar un icono en el escritorio para su acceso usando un script.
El código como siempre inicia importando las librerías que requerimos, en este caso usaremos las de pygame incluyendo la de random y la de mixer, después creamos unos mensajes para cuando exista el caso que los sonidos o las imágenes no se puedan reproducir. después se especifica la dirección en donde se tendrá el script.

En 13 lineas creamos una función para crear los recursos visuales. Una vez hecho esto pasamos a crear las clases de los objetos del juego, asi es como logramos que el puño se mueva siguiendo la dirección del mouse una vez que el puño choca con la niña esta gira en su mismo eje y avanza hacia otra dirección en linea recta.
creamos una clase con las especificaciones de velocidad y también especificando los bordes del juego para que la niña pueda rebotar correctamente cuando choca con el puño.

Se llama a la función main y seguido de esto se inicializa todo lo antes creado, también se crea el fondo y el titulo al igual que se preparan los objetos, los sonidos, y los tiempos.

Se genera el loop del main y se crea un handle  para terminar el juego. Por ultimo se llama la función main para ejecutar el programa.

Icono en escritorio

Para crear el icono en el escritorio fueron necesarias unas lineas de código que asignan la imagen a usar en el icono, se especifica en donde es que se tiene que colocar y en otras lineas es en donde indicamos que acciones son las que debe realizar dicho icono, esto nos lleva al código de python en donde se localizan nuestras instrucciones del juego para que al presionar el icono creado, se corra e inicie el juego.