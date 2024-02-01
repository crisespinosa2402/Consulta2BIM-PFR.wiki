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

**_`RxJava:`_** _Diseñado para Java._

_**`RxJS:`** Desarrollado para JavaScript._

_**`Rx.NET`**_: Orientado a .NET._

_Estas implementaciones se fundamentan en la biblioteca ReactiveX, ofreciendo una interfaz coherente para la programación reactiva en diversos lenguajes de programación._

**_`Reactor (Project Reactor):`_**

_Reactor, un marco de programación reactiva diseñado para Java, proporciona abstracciones que facilitan el trabajo con flujos de datos de manera reactiva. Es comúnmente empleado en el desarrollo de aplicaciones basadas en el framework Spring._

**_`Akka:`_**

_Akka se presenta como un conjunto de herramientas y un entorno de ejecución para la construcción de sistemas distribuidos y concurrentes basados en el modelo de actores. Este toolkit es idóneo para la implementación de sistemas reactivos capaces de gestionar eficientemente la concurrencia y la escalabilidad._

**_`Vert.x:`_**

_Vert.x, un toolkit destinado a la creación de aplicaciones reactivas en la Máquina Virtual de Java (JVM), destaca por su adecuación al desarrollo de aplicaciones que requieren escalabilidad y alto rendimiento._

**_`Angular:`_**

_Angular, un framework de desarrollo para la construcción de aplicaciones web de página única (SPA), incorpora un enfoque reactivo para gestionar eventos y actualizaciones en la interfaz de usuario._

**_`Vue.js:`_**

_Vue.js, un framework progresivo para la construcción de interfaces de usuario, aunque no exclusivamente reactivo, exhibe características reactivas en su sistema de componentes y en la manipulación del Document Object Model (DOM)._

**Operadores**

_Los operadores son las piezas esenciales que permiten que el código asincrónico sea compuesto fácilmente de forma declarativa._

_**Operadores de creación:**_

**`create()`**

_Convierte una función onSubscription en un Observable._

![image](https://github.com/crisespinosa2402/Consulta2BIM-PFR/assets/115649783/3979f6e7-5c41-4597-9266-427c18cbd368)

![image](https://github.com/crisespinosa2402/Consulta2BIM-PFR/assets/115649783/9487780f-4f11-41cb-8bb7-17c9e801812c)

**`of()`**

_Simplemente convierte una lista de argumentos en una secuencia observable._

![image](https://github.com/crisespinosa2402/Consulta2BIM-PFR/assets/115649783/d8ef76bf-931b-4eae-8ae2-3dd3d86cc430)

**`from()`**

_Crea una secuencia Observable de una matriz o un objeto que se puede iterar._

![image](https://github.com/crisespinosa2402/Consulta2BIM-PFR/assets/115649783/2b85a87b-34e3-48b8-8b94-8ebc4af1c8f5)

**Operadores de transformación:**

**_`map()`_**

_Transforma cada elemento de la secuencia Observable. Se puede considerar similar a la función de mapa de Array._

![image](https://github.com/crisespinosa2402/Consulta2BIM-PFR/assets/115649783/defc68e4-0fce-4df5-aaba-15c89e689e09)

**Operadores de filtrado:**

**`filter()`**

_Filtra los elementos de la colección y solo nos obtendremos los que cumplan la condición de filtro._

![image](https://github.com/crisespinosa2402/Consulta2BIM-PFR/assets/115649783/48dce601-0d19-488d-9009-1ffaa2c83b7e)

**Operadores de combinación:**

**`merge()`**

_Merge se suscribe a cada entrada dada y simplemente reenvía (sin hacer ninguna transformación) todos los valores de todos los observables de entrada a la salida. La salida observable sólo se completa una vez que se han completado todas las observables de entrada. Cualquier error entregado por un observable será emitido inmediatamente en la salida del observable._

![image](https://github.com/crisespinosa2402/Consulta2BIM-PFR/assets/115649783/b6eafcf0-5053-41bd-afab-3297958ace03)


**Operadores de multidifusión:**

**`do()`**

_Intercepta cada emisión en la fuente y ejecuta una función, pero devuelve una salida que es idéntica a la fuente._

![image](https://github.com/crisespinosa2402/Consulta2BIM-PFR/assets/115649783/e4e350db-c438-4079-8d1f-ba7b89b332b5)


**Ejemplo:** _Mapear cada click a la posición clientX de ese click, mientras también se registra el evento de clic_

![image](https://github.com/crisespinosa2402/Consulta2BIM-PFR/assets/115649783/e0fe52c6-3e53-4fc0-9775-c1ab18fcb6b6)

**`multicast()`**

_Devuelve un Observable que emite los resultados de la invocación de un selector en los elementos emitidos por un ConnectableObservable(clase que extiende de Observable) que comparte una sola suscripción al stream subyacente._

![image](https://github.com/crisespinosa2402/Consulta2BIM-PFR/assets/115649783/89236dc0-1b6c-43ba-b54e-f967f490c946)


**Operadores de manejo de errores:**

**`catch()`**

`Detecta errores en el observable para ser manejado devolviendo un nuevo observable o lanzando un error.`

![image](https://github.com/crisespinosa2402/Consulta2BIM-PFR/assets/115649783/3da29bd7-59f7-4564-ae14-788a35a21fa1)

**Operadores de utilidad:**

**`toPromise()`**

_Convierte una secuencia Observable en una promesa compatible con ES2015._

![image](https://github.com/crisespinosa2402/Consulta2BIM-PFR/assets/115649783/62e83501-0258-439c-846b-9706b71387df)

**`toArray()`**

_Convierte una secuencia Observable en un array._

**Operadores condicionales:**

**`find()`**

_Emite sólo el primer valor emitido por la fuente Observable que cumple con alguna condición._

![image](https://github.com/crisespinosa2402/Consulta2BIM-PFR/assets/115649783/7e82193a-6eed-4e2e-8564-4a1e5266bb21)

**Ejemplo:** _buscar y emitir el primer click que sucede en un elemento ‘DIV’_

![image](https://github.com/crisespinosa2402/Consulta2BIM-PFR/assets/115649783/d69e1c26-5639-4650-a0f8-2a521e16392b)

**Operadores matematicos:**

**`count()`**

_Cuenta el número de emisiones en la fuente y emite ese número cuando se completa la fuente._

![image](https://github.com/crisespinosa2402/Consulta2BIM-PFR/assets/115649783/115a9971-7944-4c6e-a9ba-f7b74ab00eb7)

**Ejemplo:** _contar cuántos números impares hay entre 1 y 100_

![image](https://github.com/crisespinosa2402/Consulta2BIM-PFR/assets/115649783/a021272d-5d11-45fe-9ce8-bd3a9626d065)

**Referencias bibliográficas:**

* _Rubio, E. (2017, 14 de noviembre). Programación Reactiva, uso de la librería RxJs. Adictos al Trabajo. https://www.adictosaltrabajo.com/2017/11/14/programacion-reactiva-uso-de-la-libreria-rxjs/#046_

* _Leiva, A. (2020, 6 de agosto). Curso Arquitecturas Gratis: Ingeniería de software, Kotlin, Programación Reactiva. "Programación Reactiva: Qué es, para qué sirve y cómo usarla en Android." https://antonioleiva.com/curso-arquitecturas-gratis/_

* _Radio Michi. (2022, 14 de diciembre). Programación Reactiva: Ventajas y Desventajas. Tech Blog. https://radiomichi.com/programacion-reactiva-ventajas-y-desventa/#:~:text=En%20conclusi%C3%B3n%2C%20la%20programaci%C3%B3n%20reactiva,aprendizaje%20y%20falta%20de%20soporte._

* _Desarrollo Web. (2017, 10 de marzo). ¿Qué es la Programación Reactiva? Una introducción. Profile. https://profile.es/blog/que-es-la-programacion-reactiva-una-introduccion/_

* _Wikipedia. (2024, 25 de enero). Observer pattern. En Wikipedia. https://en.wikipedia.org/wiki/Observer_pattern_





