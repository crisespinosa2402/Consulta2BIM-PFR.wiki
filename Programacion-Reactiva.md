**Programacion Reactiva**

_Se trata de un enfoque paradigmático que se centra en manipular flujos de datos, ya sean finitos o infinitos, de manera asíncrona. En resumen, las aplicaciones reaccionan a los cambios ejecutando eventos, y este paradigma se enfoca en gestionar eficientemente flujos de datos asíncronos, siguiendo el patrón Observer._

_En lugar de consultar continuamente los cambios, los eventos se realizan de manera asíncrona, permitiendo que los observadores los procesen cuando hay un cambio de estado en un objeto. La motivación detrás de este enfoque surge de la necesidad de superar las limitaciones de escalabilidad en los modelos de desarrollo actuales, caracterizados por un uso ineficiente de la CPU debido a operaciones de entrada/salida, un exceso de uso de memoria con grandes pools de hilos y la ineficacia de interacciones bloqueantes._

_El modelo de programación reactiva ha evolucionado de manera significativa desde su concepción en 2010. Las librerías que lo implementan se clasifican en generaciones de acuerdo a su grado de madurez:_

_Generación 0: java.util.Observable/Observer proporcionaban la base de uso del [patrón Observer del Gang of Four](https://en.wikipedia.org/wiki/Observer_pattern). Tienen los inconvenientes de su simplicidad y falta de opciones de composición._

* _1ª Generación: en 2010 Microsoft publica RX.NET, que en 2013 sería portado a entorno Java a través de la librería RxJava. Evolucionó el concepto de Observable/Observer incorporando la composición de operaciones, pero presentaba limitaciones arquitectónicas._

* _2ª Generación: se solucionan los problemas de backpressure y se introducen dos nuevas interfaces: Subscriber y Producer._

* _3ª y 4ª Generación: se caracterizan principalmente por haber eliminado la incompatibilidad entre las múltiples librerías del ecosistema reactive a través de la adopción de la [especificación Reactive Streams](http://www.reactive-streams.org/), que fija dos clases base Publisher y Subscriber. Entran dentro de esta generación proyectos como RxJava 2.x, Project Reactor y Akka Streams._

**Patrón de observador**

_Este modelo de comportamiento se encuentra dentro de los 23 patrones de diseño reconocidos de la "Banda de los Cuatro", los cuales se ocupan de desafíos de diseño recurrentes en el desarrollo de software orientado a objetos. Su propósito es facilitar la creación de objetos que sean flexibles, reutilizables y más sencillos de implementar, modificar, probar y reutilizar._

_El patrón de observador aborda diversas problemáticas, entre las que se incluyen:_

* _Establecer una dependencia de uno a muchos entre objetos sin acoplarlos de manera estrecha._

* _Automáticamente actualizar un número variable de objetos dependientes cuando un objeto cambia de estado._

* _Permitir que un objeto notifique a múltiples otros objetos._

_Establecer una dependencia uno a muchos entre objetos mediante la actualización directa del estado por parte de un objeto (sujeto) puede resultar inflexible al acoplar el sujeto a objetos dependientes específicos. Aunque puede ser útil en casos de rendimiento o acoplamiento estrecho de implementación, los objetos así acoplados pueden ser difíciles de implementar y carecen de reutilización debido a sus referencias a objetos con interfaces diversas._

_Por otro lado, la implementación de Subject y Observer permite que, al cambiar de estado, un sujeto notifique y actualice automáticamente a todos los observadores registrados, posiblemente de manera asincrónica. La única responsabilidad del sujeto es mantener una lista de observadores, llamando a su operación update(). Los observadores, a su vez, se encargan de registrarse y anular el registro del sujeto, así como de actualizar su estado cuando son notificados. Esta relación, conocida como publicación-suscripción, mantiene un bajo acoplamiento entre sujeto y observadores, permitiendo la adición y eliminación independiente de observadores en tiempo de ejecución sin conocimiento explícito entre ellos._

**Ejemplo:**

_A continuación se muestra un ejemplo escrito en [Java](https://en.wikipedia.org/wiki/Java_(programming_language)) que toma la entrada del teclado y maneja cada línea de entrada como un evento. Cuando se proporciona una cadena desde System.in, notifyObservers()se llama al método para notificar a todos los observadores de la ocurrencia del evento, en forma de una invocación de sus métodos de actualización_

![image](https://github.com/crisespinosa2402/Consulta2BIM-PFR/assets/115649783/c5d8e1f3-aaed-4a2d-a038-980baeccd420)
![image](https://github.com/crisespinosa2402/Consulta2BIM-PFR/assets/115649783/bb697f21-95e6-49d6-8128-fbc2a551a0ab)




