Mod4_act5!

Para esta actividad lo que se pide es que se realice un programa en python, para que en su raspberry pueda jugar en una animación de 800x600 pixeles, donde el objeto a animar se desplaza a lo largo y ancho de la pantalla de juego. Deberá cambiar el objeto de animación de 54x79 pixeles. Además debe cambiar los efectos sonoros del juego. Deberá agregar un icono en el escritorio para su acceso usando un script.
El codigo como siempre inicia importando las librerias que requerimos, en este caso usaremos las de pygame incluyendo la de random y la de mixer, despues creamos unos mensajes para cuando exista el caso que los sonidos o las imagenes no se puedan reproducir. despues se especifica la direccion en donde se terdra el script.

En 13 lineas creamos una funcion para crear los recursos visuales. Una vez hecho esto pasamos a crear las clases de los objetos del juego, asi es como logramos que el puño se mueva siguendo la direccion del mouse una vez que el puño choca con la niña esta gira en su mismo eje y avanza hacia otra direccion en linea recta.
creamos una clase con las especificaciones de velocidad y tambien especificando los bordes del juego para que la niña pueda rebotar correctamente cuando choca con el puño.

Se llama a la funcion main y seguido de esto se inicializa todo lo antes creado, tambien se crea el fondo y el titulo al igual que se preparan los objetos, los sonidos, y los tiempos.

Se genera el loop del main y se crea un handle  para terminar el juego. Por ultimo se llama la funcion main para ejecutar el programa.
