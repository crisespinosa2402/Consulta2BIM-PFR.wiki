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

**Ventajas y desventajas**

_**Ventajas:**_

* **Mejora la escalabilidad:** _La programación reactiva aprovecha los recursos de forma eficiente y puede escalar fácilmente para manejar un gran número de solicitudes._
* **Alta disponibilidad:** _La programación reactiva se diseña para asegurar que los sistemas estén disponibles durante los períodos de alta demanda._
* **Mejora la eficiencia:** _La programación reactiva se diseña de tal manera que no se desperdicien recursos. Esto mejora la eficiencia y reduce los costos de computación._
* **Simplifica la programación de aplicaciones concurrentes:** _La programación reactiva simplifica la creación de aplicaciones concurrentes, lo que permite a los desarrolladores centrarse en la lógica de negocios en lugar de administrar los hilos._
* **Mejora el rendimiento:** _La programación reactiva se diseña para minimizar el tiempo de respuesta y mejorar el rendimiento de la aplicación. Esto permite que la aplicación responda rápidamente a las solicitudes del usuario._

_**Desventajas**_
* **Mayor complejidad:** _La programación reactiva puede ser más complicada que otras formas de programación. Esto significa que los desarrolladores deben tener una comprensión más profunda de la programación para poder utilizarla de forma eficaz. Esto también significa que los errores pueden ser más difíciles de diagnosticar y corregir._
* **Mayor curva de aprendizaje:** _Debido a la mayor complejidad de la programación reactiva, también hay una mayor curva de aprendizaje para los desarrolladores. Esto significa que los desarrolladores pueden necesitar pasar más tiempo aprendiendo y practicando los conceptos básicos antes de poder comenzar a escribir código._
* **Falta de soporte:** _Debido a que la programación reactiva es relativamente nueva, todavía hay una falta de soporte en comparación con otras formas de programación más establecidas. Esto significa que los desarrolladores pueden tener dificultades para encontrar una amplia gama de documentación y recursos útiles si necesitan ayuda para construir aplicaciones con programación reactiva._

**Frameworks:**

_**Bibliotecas de Programación Reactiva:**_

**_RxJava:_** _Diseñado para Java._

_**RxJS:** Desarrollado para JavaScript._

_**Rx.NET**_: Orientado a .NET._

_Estas implementaciones se fundamentan en la biblioteca ReactiveX, ofreciendo una interfaz coherente para la programación reactiva en diversos lenguajes de programación._

**_Reactor (Project Reactor):_**

_Reactor, un marco de programación reactiva diseñado para Java, proporciona abstracciones que facilitan el trabajo con flujos de datos de manera reactiva. Es comúnmente empleado en el desarrollo de aplicaciones basadas en el framework Spring._

**_Akka:_**

_Akka se presenta como un conjunto de herramientas y un entorno de ejecución para la construcción de sistemas distribuidos y concurrentes basados en el modelo de actores. Este toolkit es idóneo para la implementación de sistemas reactivos capaces de gestionar eficientemente la concurrencia y la escalabilidad._

**_Vert.x:_**

_Vert.x, un toolkit destinado a la creación de aplicaciones reactivas en la Máquina Virtual de Java (JVM), destaca por su adecuación al desarrollo de aplicaciones que requieren escalabilidad y alto rendimiento._

**_Angular:_**

_Angular, un framework de desarrollo para la construcción de aplicaciones web de página única (SPA), incorpora un enfoque reactivo para gestionar eventos y actualizaciones en la interfaz de usuario._

**_Vue.js:_**

_Vue.js, un framework progresivo para la construcción de interfaces de usuario, aunque no exclusivamente reactivo, exhibe características reactivas en su sistema de componentes y en la manipulación del Document Object Model (DOM)._



