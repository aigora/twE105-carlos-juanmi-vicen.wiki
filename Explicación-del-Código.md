Ahora, explicaremos el **código** más detalladamente ciñéndonos a los archivos .c y .h que constituyen el programa.
Para empezar, comenzaremos con el archivo dedicado a las funciones (mylib.h):
![](https://github.com/aigora/twE105-carlos-juanmi-vicen/blob/master/Images/0mylibh.PNG)
Como podemos ver, en esta ventana, únicamente asignaremos los distintos _#define_ que utilizaremos en el archivo main como es el caso del los temas del primer bloque (NUMT1) o el número de respuestas del segundo bloque (NUMR2). Además, añadiremos las demás librerías y las funciones del programa. Así, entrando en el archivo .c dedicado a las funciones, vamos a proceder a explicarlas:
![](https://github.com/aigora/twE105-carlos-juanmi-vicen/blob/master/Images/0primerasfunciones.PNG)
Estas dos primeras funciones consisten en:
* La primera hace que al imprimir el texto en la consola, no aparezca todo el código de golpe, si no que haya un retardo de 10 mili-segundos entre cada letra, siendo más cómodo y atractivo para el programa.
* La segunda crea un vector de longitud 'x' de forma que los números asignados a cada casilla del vector sean aleatorios y desordenados (por ejemplo: si x=4, el orden puede ser [0,1,2,3] ó [2,0,3,1] ó [1,3,2,0]...)
![](https://github.com/aigora/twE105-carlos-juanmi-vicen/blob/master/Images/0segundasfunciones.PNG)
Esta función sirve para comprobar si el dinero asignado a cada respuesta que demos a las preguntas está repartido de forma correcta. Comprueba si la cantidad apostada es mayor o menor a la cantidad poseída o si no hay alguna respuesta con apuesta 0. Además, da la opción de repetir el proceso en el caso de que no estemos seguros del reparto. La función ComprobarDinero2 y ComprobarDinero3 son iguales a esta pero eliminando la cuarta apuesta en ComprobarDinero2 y  la cuarta y la tercera en ComprobarDinero3.
![](https://github.com/aigora/twE105-carlos-juanmi-vicen/blob/master/Images/0tercerasfunciones.PNG)
Esta función únicamente obtiene el número de fajos de dinero que vamos a apostar a cada opción. Las funciones Apuesta2 y Apuesta3 son iguales, pero estas obtienen un número menor de apuestas.

Una vez explicados estos dos archivos, comenzaremos explicando el .c principal que contiene a **_main_**.
Lo primero de todo es explicar las distintas estructuras y sus ramificaciones:
![](https://github.com/aigora/twE105-carlos-juanmi-vicen/blob/master/Images/01.PNG)
La estructura 'global' es la última, Ntema, de la que partiremos. Esta estructura almacenará los distintos temas de cada bloque. En el caso del primero, 8 temas (un vector de 8); en el caso del segundo, 6 temas; y en el caso del tercero, 2 temas. Cada tema a su vez tiene asignado un título y dos preguntas. Estas preguntas tienen cuatro respuestas posibles (cada pregunta y cada respuesta tiene su contenido propio). 
![](https://github.com/aigora/twE105-carlos-juanmi-vicen/blob/master/Images/02.PNG)
Ya en el main, asignaremos los int, float y char correspondientes y abriremos los ficheros que contienen los nombres, temas, preguntas y respuestas.
![](https://github.com/aigora/twE105-carlos-juanmi-vicen/blob/master/Images/03.PNG)
A continuación, este for nos servirá para asignar a cada estructura su correspondiente contenido. Este for se repite 3 veces para asignar a los 3 bloques.
![](https://github.com/aigora/twE105-carlos-juanmi-vicen/blob/master/Images/04.PNG)
En este apartado, primero generaremos los vectores aleatorios de tamaño 8, 6, 2, 4 y 6.
En segundo lugar, nombraremos a las estructuras de temas desordenados y acto seguido las asignaremos. (Mediante los siguientes for, asignamos los temas que estaban ordenados a otra estructura con el mismo contenido pero de forma desordenada).
![](https://github.com/aigora/twE105-carlos-juanmi-vicen/blob/master/Images/05.PNG)
En este apartado comprobaremos si el nombre que nos da el usuario está en el fichero 'nombres' y en el caso de que no, lo añadimos y le preguntamos si quiere saber las normas.
![](https://github.com/aigora/twE105-carlos-juanmi-vicen/blob/master/Images/06.PNG)
A partir de aquí, printearemos los dos temas posibles (de la estructura de temas desordenados) y lo compararemos con la respuesta del usuario. Después, printearemos la pregunta y las respuestas también de forma aleatoria (pero cohesionada) y utilizaremos la función apuesta1 para obtener las distintas apuestas a cada respuesta. Posteriormente comprobaremos que las cantidades sean correctas y comprobaremos la respuesta correcta. Para ello, nuestra respuesta correcta siempre va a ser la primera de las 4 posibles en el archivo. Como antes se han generado de forma aleatoria, las compararemos una a una para saber en qué posición está la opción correcta y el dinero apostado a esta opción será el dinero restante.
Una vez sabido este dinero, printeamos la solución final y el dinero restante.
Mediante un for, repetimos este proceso 4 veces en el primer bloque; 3 en el segundo; y una en el último, reduciendo el número de posibles respuestas y el número de temas. 
Finalmente, si se llega a la última pregunta y se acierta, imprimimos el dinero ganado y cerramos los archivos utilizados.
