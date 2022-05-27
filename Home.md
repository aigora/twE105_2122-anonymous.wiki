# WIKI SCAPE ROOM ESCAPA COMO PUEDAS:

## INTRODUCCIÓN:

Hemos desarrollado el código de un scape room, implementando diferentes detalles que comentaremos más adelante que han hecho el juego, interactivo e interesante.

Nuestros objetivos al inicio del trabajo eran hacer del juego una experiencia disfrutable y entretenida mediante la utilización de todos los contenidos aprendidos en el aula. 
Más específicamente queríamos implementar niveles de dificultad pero a medida que avanzábamos nuestros objetivos se hicieron más ambiciosos e introducimos zombies que incrementaban la dificultad y hacían la trama más interesante.
Por lo tanto estamos muy contentos con el resultado final del trabajo, ya que ha superado por completo nuestras espectativas iniciales.
## FUNCIONALIDADES IMPLEMENTADAS 
* Seleccionar el color del texto y del fondo en el menú de opciones al principio del juego, para jugar con los colores que más te gusten.
* Observar diferentes parámetros como la salud que te queda, los objetos que llevas guardados en la mochila, las herramientas que has creado y los números del código que has conseguido (necesitarás el código para ganar el juego).
//meter fotos 
* Ir a cada una de las habitaciones que hemos implementado: jardín, baño, dormitorio, carpintería y salida.
* Encontrar zombies, pero no te preocupes, puedes atacar o si tienes suerte huir de ellos.
*Vallar ventanas para evitar que puedan entrar los zombies.
* Recuperar vida comiendo chocolatinas o relajándote en el baño.
* Crear herramientas para talar árboles, atacar zombies o tapiar ventanas.
* Minijuegos para conseguir recursos, como el tres en raya, el piedra, papel o tijera y encuentra el número aleatorio.
* Guardar partida para poder continuir desde dónde lo habías dejado en otro momento.
## TUTORIAL

##### OBJETIVO PRINCIPAL
El principal objetivo es conseguir el código que podrás encontrar en los cofres para escapar de la casa sin morir.
##### INCONVENIENTES
Durante el camino irás encontrando diferentes obstáculos a los que tendrás que enfrentarte como por ejemplo zombies que intentarán matarte, pueden entrar por las ventanas de las habitaciones o por las vallas rotas del jardín. Debes tapar las ventanas y arreglar las vallas si quieres que aparezcan menos zombies. 
Encontrarás también minijuegos que deberás ganar para conseguir objetos o el Jefe final llamado Bowser al que tendrás que vencer para poder escapar.
##### FACILIDADES
Para conseguir escapar hemos puesto a tu disposición diferentes aspectos que harán tu experiencia de juego algo más sencilla.
En cada habitación podrás realizar una actividad diferente:
* Baño: podrás recuperar vida pero tendrás que esperar un segundo por cada punto de vida que quieras conseguir, además podrás vallar ventanas para que no entren zombies y abrir cajones para obtener materiales.
* Carpintería: hay cofres en los que conseguir materiales, con esos materiales podrás construir herramientas con las que matar zombies o vallar ventanas y que no aparezcan. Además puedes abrir un cofre con código para escapar posteriormente.
* Jardín: con un hacha puedes conseguir madera para fabricar herramientas o arreglar vallas para que no entren los zombies.
* Dormitorio: aquí reaparecerás cuando mueras, puedes conseguir materiales de los cajones y hay un dispensador por si no tienes más cajones y necesitas materiales.
* Salida: te enfrentarás al jefe en un piedra, papel o tijera. Si consigues vencerle y tienes todos los dígitos del código, podrás escapar. 

## FUNCIONES
`void juego();` Esta es la función principal, genera los objetos que tienes al principio y es en la que está el fichero donde se guardan las partidas y te lleva al resto de funciones importantes como ir, observar...
También genera de forma aleatoria el número de cofres y ventanas que van a aparecer en la partida, para que cada partida sea diferente y personalizada.

`void observar(int eleccion, objetos mochila, int *salud1, int codigo[3]);`  Sirve para observar los diferentes parámetros: objetos de la mochila, las herramientas, el mapa o la salud.

`void mostrarmochila(objetos mochila);`   Imprime los objetos de la mochila, que forman parte de una estructura.

`void mostrarherramientas(objetos mochila);`   Imprime las herramientas, que forman parte de una estructura.

`void mapa();` Imprime el mapa.

`void salud_(int *salud2);`  Imprime la salud que se introduce mediante un puntero.

`objetos ir(objetos mochila, int *salud, int i, int *ventanas, int *cajones, int *codigo);`  Sirve para ir a todas las habitaciones, hemos metido la salud, número de ventanas y cajones y el código mediante punteros.

`objetos jardin(objetos mochila, int *salud4, int *ventanasjardin, int *codigo);` Puedes comer, talar árboles ganando el minijuego de acertar el número al azar, arreglar vallas y abrir el cofre para conseguir un dígito del código.

`int bano(objetos mochila, int salud, int *ventanasbano, int *codigo);` puedes recuperar vida, vallar ventanas y abrir el cofre para conseguir un dígito del código.

`objetos dormitorio(objetos mochila, int *salud7, int *cajonesdormitorio);` Puedes abrir cajones para conseguir materiales o usar el dispensador si se te acaban.

`objetos carpinteria(objetos mochila, int *salud6, int *ventanascarpinteria, int *cajonescarpinteria, int *codigo);`
Puedes abrir cajones para obtener materiales, crear herramientas para matar zombies, vallar ventanas y abrir el cofre para conseguir un dígito del código.

`objetos crear(objetos mochila);` Se usa dentro de la función de la carpintería y sirve para crear las herramientas.

`objetos cajones(objetos cajon);` Genera de forma aleatoria los objetos que aparecen en los cajones.

`objetos agarrar(objetos mochila);` Sirve para coger todos los objetos o por el contrario seleccionar aquellos que te interesa recoger y se usa dentro de las habitaciones que tienen cajones.

`objetos zombies(objetos mochila,int i, int *salud5);` Genera zombies aleatorios si hay ventanas y nos permite huir o atacarle.

`objetos muerte(objetos mochila, int *salud);`  Te quita tus objetos cuando mueres.

###### FUNCIONES DEL TRES EN RAYA

`void clonarMatriz(char tableroOriginal[FILAS][COLUMNAS], char destino[FILAS][COLUMNAS]);`

`void limpiarTablero(char tablero[FILAS][COLUMNAS]);`

`void imprimirTablero(char tablero[FILAS][COLUMNAS]);`

`int coordenadasVacias(int y, int x, char tablero[FILAS][COLUMNAS]);`

`void colocarPieza(int y, int x, char pieza, char tablero[FILAS][COLUMNAS]);`

`int contarHaciaArriba(int x, int y, char jugador, char tablero[FILAS][COLUMNAS]);`

`int contarHaciaDerecha(int x, int y, char jugador, char tablero[FILAS][COLUMNAS]);`

`int contarHaciaArribaDerecha(int x, int y, char jugador, char tablero[FILAS][COLUMNAS]);`

`int contarHaciaAbajoDerecha(int x, int y, char jugador, char tablero[FILAS][COLUMNAS]);`

`int comprobarSiGana(char jugador, char tablero[FILAS][COLUMNAS]);`
`char oponenteDe(char jugador);`
`void hablar(char *mensaje, char jugador);`
`int empate(char tableroOriginal[FILAS][COLUMNAS]);`
`int aleatorio_en_rango(int minimo, int maximo);`
`void obtenerCoordenadasAleatorias(char jugador, char tableroOriginal[FILAS][COLUMNAS], int *yDestino, int *xDestino);`
`void coordenadasParaGanar(char jugador, char tableroOriginal[FILAS][COLUMNAS], int *yDestino, int *xDestino);`
`int contarSinSaberCoordenadas(char jugador, char copiaTablero[FILAS][COLUMNAS]);`
`void coordenadasParaMayorPuntaje(char jugador, char tableroOriginal[FILAS][COLUMNAS], int *yDestino, int *xDestino, int *conteo);`
`void elegirCoordenadasCpu(char jugador, char tablero[FILAS][COLUMNAS], int *yDestino, int *xDestino);`
`int iniciarJuego(int modo);`
`char jugadorAleatorio();`
`void tresenraya(int *i);`
