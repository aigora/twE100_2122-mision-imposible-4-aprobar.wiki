Bienvenido a la wiki de misión imposible aprobar 4

![](https://github.com/aigora/twE100_2122-mision-imposible-4-aprobar/blob/master/images/mision%20imposible%204%20logo.png)


Este trabajo trata de un escaperoom, el objetivo es que a través de unas habitaciones(menús), vayas avanzando en el juego y llegues a una prueba final que debe ser superada para escapar finalmente.

Vamos a ir explicando el proceso a través de imágenes de la ejecución del código:

-El programa comienza dándote unas normas básicas sobre el escaperoom, y pidiéndote tu nombre de usuario para almacenarlo en la estructura de jugador, que contiene el nombre y la puntuación del jugador:

![](https://github.com/aigora/twE100_2122-mision-imposible-4-aprobar/blob/master/images/1.png)

Después de ingresar el nombre a la estructura, se abre el menú principal:

![](https://github.com/aigora/twE100_2122-mision-imposible-4-aprobar/blob/master/images/2.png)

Desde el cual se puede ver la puntuación:

![](https://github.com/aigora/twE100_2122-mision-imposible-4-aprobar/blob/master/images/3%20puntuacion.png)

Salir:

![](https://github.com/aigora/twE100_2122-mision-imposible-4-aprobar/blob/master/images/4%20salir.png)

Las otras dos opciones son el modo fácil o el modo difícil, los dos modos son análogos, lo único que varia es cuanta puntuación se gana en cada juego, y la dificultad de estos, por lo que voy a mostrar la ejecución del modo fácil como ejemplo:

![](https://github.com/aigora/twE100_2122-mision-imposible-4-aprobar/blob/master/images/5modofacil.png)

Después de elegir el modo fácil, se pasa a la primera habitación, esta se trata de un menú en el que se pueden elegir varias acciones a realizar para ganar puntuación y conseguir la llave con la cual vas avanzando de habitación, cada modo tiene un número diferente de habitaciones a superar para avanzar a la prueba final. 
La primera opción es buscar entre las cajas, se puede fallar:

![](https://github.com/aigora/twE100_2122-mision-imposible-4-aprobar/blob/master/images/6cajasfallo.png)

O conseguir la llave:

![](https://github.com/aigora/twE100_2122-mision-imposible-4-aprobar/blob/master/images/7cajasacierto.png)

En todo momento se esta mostrando al jugador su puntuación en ese momento y en que habitación se encuentra, se actualiza en cada juego, y se puede perder puntuación si se falla.
La siguiente opción es buscar la llave entre unas estanterías, en las cuales puedes fallar y caerte:

![](https://github.com/aigora/twE100_2122-mision-imposible-4-aprobar/blob/master/images/8estanteriafallo.png)

O conseguir la llave:

![](https://github.com/aigora/twE100_2122-mision-imposible-4-aprobar/blob/master/images/9estanteriaacierto.png)

La cuarta opción es encender un ordenador que se encuentra en la habitación con el cual se juega a un juego aleatorio con el que se puede conseguir una llave y aumentar la puntuación.

Uno es el tres en raya, en el cual juegas contra la IA del ordenador al que tienes que vencer:

![](https://github.com/aigora/twE100_2122-mision-imposible-4-aprobar/blob/master/images/10tresenraya.png)

El jugador tiene las cruces, y avanzas seleccionando el número que quieres rellenar, el ordenador rellena de 0 después de cada movimiento del jugador.

El otro juego es el ahorcado:

![](https://github.com/aigora/twE100_2122-mision-imposible-4-aprobar/blob/master/images/ejemploadivinarpalabra.png)

En este juego se te dan las opciones de probar con una letra o adivinar la palabra completa, cada vez que se intenta adivinar algo se pierde una vida, y si se acierta la letra se rellena en la línea de resultado, ejemplo:

![](https://github.com/aigora/twE100_2122-mision-imposible-4-aprobar/blob/master/images/letra.png)

El tercer juego disponible es como el ahorcado pero se trata de adivinar un país siguiendo unas pistas, el funcionamiento es el mismo, si fallas se te da otra pista y se te resta una vida, y si aciertas consigues la llave.

Y por último, al conseguir llegar a la habitación 4 en el modo fácil, se llega a la prueba final que es el trivia:

![](https://github.com/aigora/twE100_2122-mision-imposible-4-aprobar/blob/master/images/11habitacion4comienzotrivia.png)

Para ganar se tienen que acertar las 4 preguntas, al acabar se vuelve al menú principal, y entonces puedes volver a jugar, ver tu puntuación o salir del juego definitivamente, ejemplo del acierto:

![](https://github.com/aigora/twE100_2122-mision-imposible-4-aprobar/blob/master/images/12aciertotriviaverpuntuacionosalir.png)
.

Hemos utilizado una librería propia de funciones, para poder tener todo el código de estas fuera del archivo del menú principal en el main, en este archivo se encuentran las funciones de todos los juegos de las habitaciones, y las funciones usadas internamente en estos, también se encuentran las funciones de nivel fácil y nivel difícil.

Estas se ejecutan de esta manera, en el main se encuentra el bucle del menú principal, dentro de este se ejecutan las dos funciones `int nivel_facil()` e `int nivel_dificil()`, dentro de estas se ejecuta otro bucle de menú en el cual están las funciones de cada opción, la función `void buscarcajas ()`, 
la función `void buscarestanteria ()` y `void juegoaleatorio ()`, esta última tiene dentro las dos funciones de los juegos `void ahorcado()` y
`void tres_en_raya ()`, por último están las dos funciones del trivia `int trivia_facil()` y `int trivia_dificil()` y la función `continuar()` que sirve para crear espacios y que no se ejecute el código de golpe.


En este programa usamos dos ficheros, el _nombreypuntuaciones.txt_, en este fichero se almacenan los datos del jugador (incluidos en una estructura con forma _char nombre[]_ e _int puntuacion_) y se actualizan después del desarrollo del juego, se borra y se rellena con la información del siguiente jugador después de cada ejecución del programa.

El siguiente fichero es _normascaperoom.txt_ que simplemente se lee al comienzo del programa para mostrar las normas en pantalla.

EL fichero de _instrucciones_nivel_dificil.txt_ también simplemente se lee para mostrar en pantalla las diferencias del nivel difícil con el fácil.

Y por último el fichero de la palabras del juego del ahorcado _palabras_ahorcado.txt_ en el que están almacenadas las palabras que salen aleatoriamente en el juego, a este archivo se le pueden añadir nuevas palabras cuando se quiera, al hacerlo en un fichero es mas cómodo añadirlas.

Finalmente hemos añadido en el menú un modo arcade en el cual puedes repetir todos los juegos sin límite de habitaciones para ver a que puntuación o habitación eres capaz de llegar.

Por último añado el diagrama de flujo para terminar de entender bien el funcionamiento del juego:

[Diagrama](https://github.com/aigora/twE100_2122-mision-imposible-4-aprobar/blob/master/Diagrama%20mision%20imposible.pdf)


