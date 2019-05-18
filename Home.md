El **objetivo principal** de nuestro trabajo era crear un juego en el cual empiezas con un millón de euros y en una serie de preguntas tienes que apostar tu dinero para mantenerlo hasta la ronda final. 
Dentro de este juego, los objetivos más importantes fueron que esas preguntas se agruparan en distintos grupos según su dificultad, que no se repitiesen y que las preguntas y las respuestas se generasen de manera aleatoria. Finalmente conseguimos estos objetivos y además conseguimos comprobar si un usuario era nuevo o no y si el dinero que repartía en las preguntas, se repartía de manera correcta.



El juego es un remake del programa **_ATRAPA UN MILLÓN_**. 
Comienzas con un millón de euros repartidos en 40 fajos de 25.000€. El juego tiene tres bloques de dificultad; que irá aumentando conforme avances en el juego. El dinero que apuestes a la opción correcta, será el dinero disponible para la siguiente pregunta. Puede que consigas terminar todas las preguntas con todo o parte del dinero inicial, o puede que apuestes el dinero a las opciones equivocadas y no ganes nada. Para cada pregunta, podrás elegir entre dos posibles temas.
* Bloque 1: consta de 4 preguntas. Dicha pregunta tiene 4 posibles respuestas. En este bloque solo podrás apostar dinero a 3 de las 4 respuestas posibles. 
* Bloque 2: consta de 3 preguntas. En este caso solo habrá 3 posibles respuestas y solo podrás apostar dinero a 2 de ellas. 
* Bloque 3: solo habrá una única pregunta (pregunta final). Sólo habrá dos posibles opciones y tendrás que apostar todo el dinero que te quede a una de ellas. 

Ahora, profundizaremos en el programa en sí y explicaremos el funcionamiento del juego a través de todas las pantallas posibles a lo largo del juego. La primera pantalla que sale en el juego Carlos (el presentador del juego) nos da la bienvenida y nos pregunta nuestro nombre y apellidos. En caso de ser nuevos en el juego nos dará a elegir entre si queremos que nos explique las normas o no.
![](foto 1)
Si ya hemos jugado antes al juego no nos explicará las normas y ya nos da la opción de saltar a la siguiente pantalla.
![](foto 2).
Una vez pulsado el botón de intro para avanzar a la siguiente pantalla, nos aparecerá la primera elección de temas. Al elegir un tema nos saldrá una pregunta con cuatro posibles respuestas. Repartiremos el dinero siguiendo las normas que se explicaron anteriormente.









Ahora, explicaremos el código más detalladamente ciñéndonos los archivos .c y .h que constituyen el programa.
Para empezar, comenzaremos con el archivo dedicado a las funciones: 

















