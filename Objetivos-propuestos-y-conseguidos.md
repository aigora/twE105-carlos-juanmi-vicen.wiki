El **objetivo principal** de nuestro trabajo era crear un juego en el cual empiezas con un millón de euros y en una serie de preguntas tienes que apostar tu dinero para mantenerlo hasta la ronda final. 
Dentro de este juego, los objetivos más importantes fueron que esas preguntas se agruparan en distintos grupos según su dificultad, que no se repitiesen y que las preguntas y las respuestas se generasen de manera aleatoria. Finalmente conseguimos estos objetivos y además conseguimos comprobar si un usuario era nuevo o no y si el dinero que repartía en las preguntas, se repartía de manera correcta.



El juego es un remake del programa **_ATRAPA UN MILLÓN_**. 
Comienzas con un millón de euros repartidos en 40 fajos de 25.000€. El juego tiene tres bloques de dificultad; que irá aumentando conforme avances en el juego. El dinero que apuestes a la opción correcta, será el dinero disponible para la siguiente pregunta. Puede que consigas terminar todas las preguntas con todo o parte del dinero inicial, o puede que apuestes el dinero a las opciones equivocadas y no ganes nada. Para cada pregunta, podrás elegir entre dos posibles temas.
* Bloque 1: consta de 4 preguntas. Dicha pregunta tiene 4 posibles respuestas. En este bloque solo podrás apostar dinero a 3 de las 4 respuestas posibles. 
* Bloque 2: consta de 3 preguntas. En este caso solo habrá 3 posibles respuestas y solo podrás apostar dinero a 2 de ellas. 
* Bloque 3: solo habrá una única pregunta (pregunta final). Sólo habrá dos posibles opciones y tendrás que apostar todo el dinero que te quede a una de ellas. 

Ahora, profundizaremos en el programa en sí y explicaremos el funcionamiento del juego a través de todas las pantallas posibles a lo largo del juego. La primera pantalla que sale en el juego Carlos (el presentador del juego) nos da la bienvenida y nos pregunta nuestro nombre y apellidos. En caso de ser nuevos en el juego nos dará a elegir entre si queremos que nos explique las normas o no.
![](https://github.com/aigora/twE105-carlos-juanmi-vicen/blob/master/Images/Captura%201.PNG)
Si ya hemos jugado antes al juego no nos explicará las normas y ya nos da la opción de saltar a la siguiente pantalla.
![](https://github.com/aigora/twE105-carlos-juanmi-vicen/blob/master/Images/Captura%202%20ya%20se%20sabe%20el%20nombre.PNG)
Una vez pulsado el botón de intro para avanzar a la siguiente pantalla, nos aparecerá la primera elección de temas. Al elegir un tema nos saldrá una pregunta con cuatro posibles respuestas. Repartiremos el dinero siguiendo las normas que se explicaron anteriormente. Una vez repartido el dinero nos preguntará si estamos seguros de la respuesta, en caso de estarlo deberemos confirmar para saber la respuesta correcta, si no estamos seguros de la respuesta aun estamos a tiempo de cambiarlo. Una vez confirmado, nos saldrá la respuesta correcta y el dinero total que nos queda.

![](https://github.com/aigora/twE105-carlos-juanmi-vicen/blob/master/Images/imagen%203%2C%20contesto%20bien.PNG)

En el caso de no haber repartido dinero en la respuesta correcta el juego ha terminado.
![](https://github.com/aigora/twE105-carlos-juanmi-vicen/blob/master/Images/IMAGEN%204%20PIERDES.PNG)

Si hemos depositado dinero en la respuesta correcta seguiremos avanzando a lo largo de las ocho preguntas, pero si fallamos una a lo largo de las ocho el juego termina. Si acertamos la última pegunta habremos ganado el dinero que tengamos en nuestro poder en la octava pregunta menos el porcentaje que se lleve hacienda.
![](foto 5)








Ahora, explicaremos el código más detalladamente ciñéndonos los archivos .c y .h que constituyen el programa.
Para empezar, comenzaremos con el archivo dedicado a las funciones: 

















