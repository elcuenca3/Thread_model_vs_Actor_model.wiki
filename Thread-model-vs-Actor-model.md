## Thread model
Un hilo es un único flujo de ejecución dentro de un proceso. Los hilos no pueden ejecutarse por sí mismos; necesitan la supervisión del proceso principal en ejecución. En cada proceso, hay varios subprocesos en ejecución. Un hilo, en efecto, es muy similar a un proceso pero con la diferencia de que un hilo siempre corre dentro del contexto de otro programa.

![](https://scontent.xx.fbcdn.net/v/t1.15752-0/p206x206/186498459_506215794142779_5972019530755816668_n.jpg?_nc_cat=102&ccb=1-3&_nc_sid=58c789&_nc_ohc=CPK_vZTbzOIAX9_ccg2&_nc_ad=z-m&_nc_cid=0&_nc_ht=scontent.xx&tp=6&oh=fcb68d2a82fe47c53850793b553d4021&oe=60C66D1F)

El modelo de participante está diseñado para facilitar el diseño del sistema basado en la concurrencia. Se basa en pequeñas entidades llamadas participantes que se envían mensajes entre sí y se comportan de cierta manera cuando se recibe a cada participante.
Los actores pueden crear otros actores y tienen la capacidad de supervisar a los que crean. La creación de actores sirve para delegar tareas, lo cual es útil para aliviar responsabilidades y diseñar un buen modelo de actores

![](https://scontent.xx.fbcdn.net/v/t1.15752-9/186522408_489729662072149_8068053964975851389_n.png?_nc_cat=110&ccb=1-3&_nc_sid=58c789&_nc_ohc=LX_JvY9CzJ8AX_jZmpH&_nc_ad=z-m&_nc_cid=0&_nc_ht=scontent.xx&oh=006c74cb62a7f72ec6bc369baa6e76e0&oe=60C81826)

## Diferencias 

* A diferencia del modelo de threads basado en bloqueos y datos compartidos, el modelo Actor proporciona otro modelo que no comparte ningún dato, sino que se basa en el paso de mensajes para realizar la programación concurrente.
* El Actor puede realizar la poderosa función de la programación paralela, es un mecanismo de concurrencia basado en el modelo de eventos.
* Los actores pueden considerarse entidades independientes y no están relacionados entre sí. Sin embargo, pueden comunicarse a través de mensajes. 
* Un actor encapsula parte de su estado y lógica de aplicación.
* el sistema de actores está organizado en una jerarquía en forma de árbol.

## Video
* [Video](https://www.youtube.com/watch?v=HV6gv0OcupU) 

## Bibliografía 

* [Bibliografía 1](https://www.geeksforgeeks.org/thread-models-in-operating-system/)
* [Bibliografía 2](https://es.slideshare.net/JGuillermoCC/hilos-en-javatodo)
* [Bibliografía 3](https://homepages.fhv.at/thjo/lecturenotes/sysarch/actors.html)
* [Bibliografía 4](https://www.adictosaltrabajo.com/2015/10/26/introduccion-a-akka-para-java-con-ejemplos/)
* [Bibliografía 5](https://programmerclick.com/article/92631088663/)