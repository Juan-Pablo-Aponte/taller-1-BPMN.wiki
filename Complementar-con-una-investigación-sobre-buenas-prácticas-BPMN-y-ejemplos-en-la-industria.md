BPMN busca que los procesos sean entendibles por negocio y al mismo tiempo por software, por lo tanto el diagrama debe poder explicarse solo, sin necesidad de que alguien lo interprete, para esto se debe mantener un flujo consistente, idealmente de izquierda a derecha, para así evitar cruces de flechas y dejar explícitos inicio y fin.
Por otro lado, también es importante resaltar el uso correcto de participantes y comunicación, cuando hay actores independientes lo mas correcto es usar pools, y conectar la interacción con message flows, la cual se usa para la comunicación entre pools. 
Finalmente , aplicar convenciones claras de nombres y decisión, es decir, tareas de formato verbo + objeto, como por ejemplo "consultar disponibilidad", o eventos describiendo un estado, como por ejemplo "cita confirmada", y Gateway como preguntas "¿Cita aprobada?" con salidas de condición que permitan una decisión. En conclusión se puede resumir en estos puntos sencillos:

* Un flujo consistente de izquierda a derecha evitando las líneas cruzadas.
* Definir de manera clara el comienzo y fin.
* Si el proceso crece, es mejor usar subprocesos
* Tareas: Verbo + Sustantivo
* Gateway: Como pregunta y con condiciones en las salidas
* Usa pools por participantes independientes
* Message flow solo entre pools
*
