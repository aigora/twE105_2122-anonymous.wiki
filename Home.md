# WIKI SCAPE ROOM "YOU WILL DIE":

![](https://github.com/aigora/twE105_2122-anonymous/blob/master/Images/logo.png)

## INTRODUCCIÓN:

Hemos desarrollado el código de un scape room, implementando diferentes detalles que comentaremos más adelante que han hecho el juego, interactivo e interesante.

Nuestros objetivos al inicio del trabajo eran hacer del juego una experiencia disfrutable y entretenida mediante la utilización de todos los contenidos aprendidos en el aula. 
Más específicamente queríamos implementar niveles de dificultad pero a medida que avanzábamos nuestros objetivos se hicieron más ambiciosos e introducimos zombies que incrementaban la dificultad y hacían la trama más interesante.
Por lo tanto estamos muy contentos con el resultado final del trabajo, ya que ha superado por completo nuestras espectativas iniciales.
## FUNCIONALIDADES IMPLEMENTADAS 

* Observar diferentes parámetros como la salud que te queda, los objetos que llevas guardados en la mochila, las herramientas que has creado y los números del código que has conseguido (necesitarás el código para ganar el juego).
![](https://github.com/aigora/twE105_2122-anonymous/blob/master/Images/observar1.jpg)
* Ir a cada una de las habitaciones que hemos implementado: jardín, baño, dormitorio, carpintería y salida.
* Encontrar zombies, pero no te preocupes, puedes atacarles o si tienes suerte huir de ellos.
![](https://github.com/aigora/twE105_2122-anonymous/blob/master/Images/zombies.jpg)
* Vallar ventanas para evitar que puedan entrar los zombies.
* Recuperar vida comiendo chocolatinas o relajándote en el baño.
* Crear herramientas para talar árboles, atacar zombies o tapiar ventanas.
![](https://github.com/aigora/twE105_2122-anonymous/blob/master/Images/herramientas.jpg)
* Minijuegos para conseguir recursos, como el tres en raya, el piedra, papel o tijera y encuentra el número aleatorio.
![](https://github.com/aigora/twE105_2122-anonymous/blob/master/Images/tres%20en%20raya.png)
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

###### FUNCIONES DEL SCAPE ROOM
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

`void clonarMatriz(char tableroOriginal[FILAS][COLUMNAS], char destino[FILAS][COLUMNAS]);` Copia la matriz con las piezas que están ya puestas para poder seguir con la partida.

`void limpiarTablero(char tablero[FILAS][COLUMNAS]);`  Quita las piezas del tablero para la siguiente partida.

`void imprimirTablero(char tablero[FILAS][COLUMNAS]);` Imprime el tablero en pantalla.

`int coordenadasVacias(int y, int x, char tablero[FILAS][COLUMNAS]);`  Nos dice si el tablero está vacío en las coordenadas indicadas. 

`void colocarPieza(int y, int x, char pieza, char tablero[FILAS][COLUMNAS]);`  Te permite colocar la pieza donde quieras.

`int contarHaciaArriba(int x, int y, char jugador, char tablero[FILAS][COLUMNAS]);`  Comprueba hacia arriba si hay tres piezas iguales.

`int contarHaciaDerecha(int x, int y, char jugador, char tablero[FILAS][COLUMNAS]);`  Comprueba hacia la derecha si hay tres piezas iguales.

`int contarHaciaArribaDerecha(int x, int y, char jugador, char tablero[FILAS][COLUMNAS]);`  Comprueba en diagonal hacia arriba a la derecha si hay tres piezas iguales.

`int contarHaciaAbajoDerecha(int x, int y, char jugador, char tablero[FILAS][COLUMNAS]);`  Comprueba en diagonal hacia abajo a la derecha si hay tres piezas iguales.

`int comprobarSiGana(char jugador, char tablero[FILAS][COLUMNAS]);` Comprueba si uno de los dos jugadores ha ganado.

`char oponenteDe(char jugador);`  Devuelve el jugador contrario, es decir, si coloca pieza el jugador O, la proxima pieza será del jugador X.

`void hablar(char *mensaje, char jugador);`  Imprime mensajes en pantalla a lo largo de la partida.

`int empate(char tableroOriginal[FILAS][COLUMNAS]);` Si todos los huecos del tablero están ocupados ha habido un empate.

`int aleatorio_en_rango(int minimo, int maximo);`  Devuelve un número aleatorio dentro de los rangos establecidos.

`void obtenerCoordenadasAleatorias(char jugador, char tableroOriginal[FILAS][COLUMNAS], int *yDestino, int *xDestino);`
Elige dos coordenadas aleatorias y válidas.

`void coordenadasParaGanar(char jugador, char tableroOriginal[FILAS][COLUMNAS], int *yDestino, int *xDestino);`
La máquina elige el mejor lugar para poner la pieza y ganar.

`int contarSinSaberCoordenadas(char jugador, char copiaTablero[FILAS][COLUMNAS]);` Piensa cúal es la mejor posición, ésta función está dentro de otra.

`void coordenadasParaMayorPuntaje(char jugador, char tableroOriginal[FILAS][COLUMNAS], int *yDestino, int *xDestino, int *conteo);` La máquina elige el mejor lugar para ganar, complementa a contar sin saber coordenadas.
 
`void elegirCoordenadasCpu(char jugador, char tablero[FILAS][COLUMNAS], int *yDestino, int *xDestino);` La máquina elige coordenadas siguiendo los siguientes criterios:  
   * 1. Ganar si se puede.
   * 2. Hacer perder al oponente si está a punto de ganar.
   * 3. Tomar el mejor movimiento del oponente (en donde obtiene el mayor puntaje).
   * 4. Tomar mi mejor movimiento (en donde obtengo mayor puntaje).
   * 5. Elegir la de la esquina superior izquierda (0,0).
   * 6. Coordenadas aleatorias.

`int iniciarJuego(int modo);`  Inicia el tres en raya.

`char jugadorAleatorio();` Elige que jugador empieza de forma aleatoria.

`void tresenraya(int *i);` Imprime el texto de la descripción del juego e inicia el juego mediante la función `iniciarJuego`.

## FICHEROS

Hemos creado un fichero que hemos utilizado para guardar la partida en caso de que no puedas continuar jugando al juego.
![](https://github.com/aigora/twE105_2122-anonymous/blob/master/Images/guardar%20partida.png)
En la función `void juego();` hemos incorporado un fichero de lectura que almacena los datos de la partida según el siguiente orden:
   * 1. Objetos de la mochila (guardados en una estructura).
   * 2. Herramientas (guardadas en otra estructura).
   * 3. Los puntos de vida que tenemos.
   * 4. El número de ventanas que hay en cada habitación (almacenadas en un vector).
   * 5. El número de cajones que hay en cada habitación (almacenadas en un vector).
   * 6. Los dígitos del código (almacenados en un vector).
```
 FILE *guardado;
guardado = fopen("guardado.txt", "r");
    fscanf(guardado, "%i,%i,%i,%i,%i,%i,%i,%i,%i,%i,%i,%i,%i,%i,%i,%i,%i", &mochila.palo, &mochila.cinta, &mochila.cristal, &mochila.chocolate, &mochila.piedra, &mochila.hacha, &mochila.cuchillo, &mochila.martillo, &salud, &ventanas[0], &ventanas[1], &ventanas[2], &cajones[0], &cajones[1], &codigo[0], &codigo[1], &codigo[2]);
    fclose(guardado);
```
Todos los datos son guardados en un archivo de texto y el criterio de separación ha sido la coma.
Al empezar a jugar la próxima vez te pregunta si quieres jugar una partida nueva o quieres reanudar la anterior, si eliges la segunda opción abre el fichero anterior y lee los datos.
Si prefieres empezar una partida nueva, abre el fichero en modo escritura y pone todos los parámetros a 0 para borrar los datos guardados.
```
FILE *p;
p = fopen("guardado.txt", "w");
        fprintf(p, "0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0");
        fclose(p);
```
