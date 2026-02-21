# Informe de Análisis de Procesos
## Gestión de Encuestas Académicas
### Comparación con Caso Base y Propuesta de Mejora

**Curso:** AREM — Universidad de La Sabana  
**Año:** 2025

---

## 1. Introducción

El presente informe tiene como objetivo analizar el proceso actual de gestión y distribución de informes de encuestas académicas a cargo de Johana, coordinadora del área, en el contexto del curso AREM de la Universidad de La Sabana. Se identifican las principales problemáticas del proceso, se contrastan con el caso base referencial (sistema de citas médicas), y se proponen mejoras justificadas con base en el modelado de procesos realizado.

---

## 2. Descripción del Proceso Actual

El proceso actual involucra tres actores principales: Johana, el Sistema de gestión de encuestas y los Directores de Programa. A continuación se describe el flujo completo identificado durante el levantamiento de información.
<img width="1041" height="839" alt="image" src="https://github.com/user-attachments/assets/71e26b35-1835-4df7-8888-a1ccc264f101" />

### 2.1 Programación y Aplicación de la Encuesta

Johana es responsable de programar la aplicabilidad de la encuesta en el sistema al mismo tiempo que debe gestionar el envío de la encuesta a los directores de programa. Esta simultaneidad de tareas representa una primera fuente de ineficiencia, ya que ambas actividades recaen sobre la misma persona y deben ejecutarse de forma paralela, sin apoyo automatizado.

### 2.2 Recepción y Procesamiento del Reporte

Una vez activa la encuesta, el sistema genera un reporte consolidado con la información de todos los programas académicos. Sin embargo, este reporte es de carácter general y no puede ser compartido directamente con los directores, dado que todos los datos de los distintos programas quedan visibles de forma conjunta. Esto implica que cualquier director podría ver el desempeño de otros programas, lo cual es inapropiado desde el punto de vista de confidencialidad.

Por esta razón, Johana debe construir manualmente informes personalizados para cada director de programa, extrayendo únicamente la información correspondiente a su unidad académica. Este proceso manual es repetitivo, consume tiempo significativo y es altamente susceptible a errores humanos al traspasar datos de un informe a otro.

### 2.3 Organización y Distribución de Informes

Los informes personalizados son organizados en carpetas digitales por facultad, y dentro de cada carpeta se crea un archivo individual por director de programa. Cada archivo contiene el listado de estudiantes y profesores que aún no han respondido la encuesta. Luego, Johana comparte el archivo correspondiente con cada director.

### 2.4 Recordatorios a Profesores

Existe un paso adicional en el que el sistema debe enviar recordatorios automáticos por Teams a los profesores que no han completado la encuesta, incluyendo el enlace directo para hacerlo. Sin embargo, este mecanismo no siempre funciona de forma automática, y en ocasiones Johana debe intervenir manualmente para garantizar que los mensajes sean enviados.

### 2.5 Problemas Identificados

- El reporte del sistema es general y no permite compartirse directamente por razones de confidencialidad entre programas.
- Johana debe crear informes personalizados de forma manual para cada programa, lo que genera reprocesos.
- El proceso es poco eficiente al requerir que una sola persona programe la encuesta y gestione la distribución simultáneamente.
- El traspaso manual de información entre informes es una fuente recurrente de errores humanos.
- El envío de recordatorios por Teams no está completamente automatizado, requiriendo intervención manual.

---

## 3. Caso Base: Sistema de Citas Médicas

El caso base de referencia corresponde al diagrama de flujo del sistema de agendamiento de citas médicas, modelado con swimlanes para los actores Paciente y Sistema de Citas. Este modelo fue utilizado como referencia estructural para representar el proceso de Johana bajo la misma notación y lógica de flujo.

### 3.1 Descripción del Caso Base

En el sistema de citas médicas, el proceso inicia con la selección de una especialidad por parte del paciente. El sistema consulta la base de datos de médicos disponibles, obtiene la disponibilidad horaria y propone una fecha. A continuación, se presenta una compuerta de decisión: si la solicitud es aprobada, se asigna la cita y se notifica al paciente mediante un mensaje de finalización; si no es aprobada, el sistema consulta nuevamente la disponibilidad y propone una nueva fecha hasta lograr la asignación.

### 3.2 Características Clave del Caso Base

- Flujo estructurado con responsabilidades claramente separadas por actor (swimlanes).
- Compuerta de decisión explícita con caminos definidos para cada resultado (aprobado / no aprobado).
- Notificaciones automáticas al finalizar el proceso (mensajes de inicio y finalización).
- Consulta a bases de datos integrada al flujo del proceso, sin intervención manual.
- Proceso cerrado con un estado final definido: solicitud finalizada.

---

## 4. Diferencias entre el Proceso de Johana y el Caso Base

| Dimensión | Caso Base (Sistema de Citas) | Proceso de Johana (Encuestas) |
|---|---|---|
| **Automatización** | Alta: el sistema consulta bases de datos y genera respuestas automáticamente. | Baja: Johana interviene manualmente en la mayoría de pasos del proceso. |
| **Personalización de salidas** | El sistema asigna la cita a un médico específico de forma individual. | Johana debe crear un informe diferente para cada director manualmente. |
| **Gestión de errores** | Existe una compuerta de decisión que maneja el rechazo y genera un nuevo intento. | No existe un mecanismo formal de control de errores; los errores se detectan a posteriori. |
| **Notificaciones** | Automáticas: mensajes de inicio y finalización generados por el sistema. | Parcialmente manuales: los recordatorios por Teams requieren intervención de Johana. |
| **Separación de responsabilidades** | El paciente y el sistema tienen roles claramente delimitados. | Johana asume simultáneamente múltiples roles: operador, generador y distribuidor de informes. |
| **Confidencialidad** | La información de cada cita es manejada de forma individual por el sistema. | El sistema genera un reporte consolidado que Johana debe segmentar manualmente para proteger la privacidad. |
| **Estado final del proceso** | Definido y notificado: solicitud finalizada. | Difuso: no hay un estado formal de cierre del proceso de distribución. |

---

## 5. Justificaciones y Mejoras Propuestas

Con base en el análisis comparativo anterior, se identifican las siguientes mejoras prioritarias para hacer el proceso de Johana más eficiente, confiable y escalable:

### 5.1 Automatización de la Segmentación de Reportes

**Justificación:** el mayor cuello de botella del proceso es la creación manual de informes personalizados. Esto no solo consume tiempo, sino que introduce errores al traspasar datos entre archivos.

**Mejora propuesta:** implementar en el sistema la capacidad de generar automáticamente un archivo personalizado por programa, a partir del reporte general, filtrando únicamente los datos del programa correspondiente. Este archivo podría ser compartido directamente con el director desde el sistema, eliminando la intervención manual de Johana.

### 5.2 Automatización Completa de Recordatorios por Teams

**Justificación:** el envío de recordatorios depende parcialmente de la disponibilidad de Johana, lo que genera inconsistencias y retrasos en la comunicación con los profesores.

**Mejora propuesta:** configurar una regla automática en el sistema que envíe el mensaje de recordatorio por Teams con el enlace de la encuesta a todos los profesores que no hayan respondido, en un horario definido, sin requerir intervención humana. Esto se alinea con el modelo de notificaciones automáticas del caso base.

### 5.3 Incorporación de una Compuerta de Decisión Formal

**Justificación:** a diferencia del caso base, el proceso actual no cuenta con una verificación formal del estado de respuesta de cada profesor antes de generar el informe final.

**Mejora propuesta:** incluir en el flujo una compuerta de decisión explícita que verifique si el profesor completó la encuesta. Si no lo hizo, se activa el recordatorio automático; si ya respondió, el sistema actualiza el registro como confirmado. Esto reduce los errores y da trazabilidad al proceso.

### 5.4 Definición de un Estado Final del Proceso

**Justificación:** en el proceso actual no existe un cierre formal. Una vez distribuidos los informes, no hay confirmación ni notificación de que el ciclo se completó.

**Mejora propuesta:** incorporar un mensaje de finalización automático, similar al del caso base, que notifique a Johana y a los directores cuando el proceso de distribución haya concluido exitosamente. Esto mejora la trazabilidad y permite auditar el proceso.

### 5.5 Separación de Responsabilidades

**Justificación:** actualmente Johana concentra todas las tareas del proceso, desde la programación de la encuesta hasta la distribución de informes, lo cual es ineficiente y genera una dependencia crítica en una sola persona.

**Mejora propuesta:** redistribuir responsabilidades asignando al sistema las tareas automatizables (generación de reportes, envío de recordatorios, cierre del proceso) y reservando el rol de Johana para la supervisión y validación de calidad del proceso.

---

> *Este informe fue elaborado en el marco del curso AREM de la Universidad de La Sabana, con base en el levantamiento de información del proceso real y el modelado mediante diagramas de flujo con swimlanes.*