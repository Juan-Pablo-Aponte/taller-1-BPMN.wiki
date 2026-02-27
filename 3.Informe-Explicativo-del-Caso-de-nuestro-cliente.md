# Informe de Análisis de Procesos

## Gestión de Encuestas Académicas

### Comparación con Caso Base y Propuesta de Mejora

**Curso:** AREM — Universidad de La Sabana  
**Año:** 2025

---

## 1. Introducción

El presente informe tiene como objetivo analizar el proceso actual de gestión y distribución de informes de encuestas académicas en el contexto del curso AREM de la Universidad de La Sabana. El proceso involucra tres actores principales: el **Proveedor** del sistema de encuestas, la **Directiva** (representada por Johana, coordinadora del área) y los **Directores de Programa**. Se identifican las principales problemáticas del proceso, se contrastan con el caso base referencial (sistema de citas médicas), y se proponen mejoras justificadas con base en el modelado de procesos realizado mediante diagramas de flujo con swimlanes.

---
![flujo caso universidad drawio_page-0001](https://github.com/user-attachments/assets/e86c7e5f-c0c1-4176-a709-10022f6d1aef)
---
## 2. Descripción del Proceso Actual

El proceso fue modelado en un diagrama de flujo con tres carriles (swimlanes), cada uno correspondiente a uno de los actores del proceso. A continuación se describe el flujo completo.

### 2.1 Rol del Proveedor

El proceso inicia en el carril del **Proveedor**, quien es el responsable de generar el reporte general de la encuesta dentro del sistema. Una vez generado, el reporte es enviado a la Directiva mediante un mensaje. Este actor no tiene intervención posterior en el flujo; su única responsabilidad es producir y transmitir el reporte consolidado.

### 2.2 Rol de la Directiva

La **Directiva** recibe el reporte general a través del mensaje enviado por el Proveedor. A partir de ese punto, asume la mayor carga operativa del proceso:

1. **Consulta el reporte general:** revisa el contenido consolidado que incluye información de todos los programas académicos.
2. **Identifica directores y programas:** mapea manualmente qué directores corresponden a qué programas dentro del reporte.
3. **Filtra datos del programa (manualmente):** extrae de forma manual únicamente la información correspondiente a cada programa, dado que el reporte llega de forma general y no puede compartirse directamente por razones de confidencialidad.
4. **Crea un archivo Excel para el director:** genera un archivo individualizado con los datos filtrados del programa correspondiente.
5. **Compuerta de decisión — ¿más programas?:** el flujo verifica si quedan más programas por procesar. Si la respuesta es **sí**, el proceso regresa al paso de filtrado y se repite el ciclo para el siguiente director. Si la respuesta es **no**, se procede al envío.
6. **Envío del reporte personalizado al director:** una vez que no quedan más programas por procesar, la Directiva envía el archivo Excel personalizado a cada director a través de un mensaje.

### 2.3 Rol del Director de Programa

El **Director de Programa** es el actor receptor al final del flujo. Recibe el mensaje con su reporte personalizado, lo que marca el cierre del proceso con el estado **proceso finalizado**.

### 2.4 Problemas Identificados

- El reporte del Proveedor llega de forma consolidada y no puede compartirse directamente con los directores por razones de confidencialidad entre programas.
- La Directiva debe filtrar y crear archivos manualmente para cada programa, lo que genera un ciclo repetitivo de alto consumo de tiempo.
- El proceso de filtrado y creación de archivos es completamente manual, lo que lo hace altamente susceptible a errores humanos al traspasar datos de un informe a otro.
- La Directiva concentra toda la carga operativa del proceso: recepción, identificación, filtrado, creación de archivos y envío.
- No existe automatización en ningún paso del carril de la Directiva, a diferencia de lo que ocurre en el caso base.
- El ciclo de repetición (¿más programas?) no tiene un mecanismo de control de calidad; si se omite un programa por error, no hay alerta que lo detecte.

---

## 3. Caso Base: Sistema de Citas Médicas

El caso base de referencia corresponde al diagrama de flujo del sistema de agendamiento de citas médicas, modelado con swimlanes para los actores **Paciente** y **Sistema de Citas**. Este modelo fue utilizado como referencia estructural para representar el proceso bajo la misma notación y lógica de flujo.

### 3.1 Descripción del Caso Base

En el sistema de citas médicas, el proceso inicia con la selección de una especialidad por parte del paciente. El sistema consulta la base de datos de médicos disponibles, obtiene la disponibilidad horaria y propone una fecha. A continuación, se presenta una compuerta de decisión: si la solicitud es aprobada, se asigna la cita y se notifica al paciente mediante un mensaje de finalización; si no es aprobada, el sistema consulta nuevamente la disponibilidad y propone una nueva fecha hasta lograr la asignación.

### 3.2 Características Clave del Caso Base

- Flujo estructurado con responsabilidades claramente separadas por actor (swimlanes).
- Compuerta de decisión explícita con caminos definidos para cada resultado (aprobado / no aprobado).
- Notificaciones automáticas al finalizar el proceso (mensajes de inicio y finalización).
- Consulta a bases de datos integrada al flujo del proceso, sin intervención manual.
- Proceso cerrado con un estado final definido: solicitud finalizada.

---

## 4. Diferencias entre el Proceso Actual y el Caso Base

| Dimensión | Caso Base (Sistema de Citas) | Proceso Actual (Encuestas) |
|---|---|---|
| **Automatización** | Alta: el sistema consulta bases de datos y genera respuestas automáticamente. | Nula en la Directiva: el filtrado, la creación de archivos y el envío son completamente manuales. |
| **Actores involucrados** | Paciente y Sistema de Citas (2 carriles). | Proveedor, Directiva y Director de Programa (3 carriles). |
| **Personalización de salidas** | El sistema asigna la cita a un paciente específico de forma individual y automática. | La Directiva crea manualmente un archivo Excel diferente para cada director de programa. |
| **Gestión del ciclo repetitivo** | No aplica: cada solicitud es un flujo independiente. | Existe una compuerta de decisión (¿más programas?) que controla la repetición, pero el ciclo es manual. |
| **Gestión de errores** | Compuerta de decisión formal que redirige el flujo si la cita no es aprobada. | No existe mecanismo de control de calidad; un programa omitido no genera alerta. |
| **Carga operativa** | Distribuida entre el paciente y el sistema. | Concentrada casi completamente en la Directiva. |
| **Confidencialidad** | La información de cada cita es manejada individualmente por el sistema. | El Proveedor entrega un reporte consolidado que la Directiva debe segmentar manualmente para proteger la privacidad entre programas. |
| **Estado final** | Definido y notificado automáticamente: solicitud finalizada. | Definido visualmente en el diagrama (proceso finalizado), pero el cierre depende de que la Directiva complete manualmente todos los envíos. |

---

## 5. Justificaciones y Mejoras Propuestas

Con base en el análisis comparativo anterior y en la estructura del diagrama actual, se identifican las siguientes mejoras prioritarias:

### 5.1 Automatización del Filtrado y Generación de Reportes por Programa

**Justificación:** el mayor cuello de botella del proceso ocurre en el carril de la Directiva, específicamente en los pasos de filtrado manual y creación de archivos Excel individuales. Este ciclo repetitivo consume tiempo significativo y es la principal fuente de errores humanos.

**Mejora propuesta:** implementar en el sistema del Proveedor la capacidad de generar automáticamente un archivo personalizado por programa desde el momento en que produce el reporte general, filtrando los datos de cada programa antes del envío. Esto eliminaría los pasos de filtrado manual en el carril de la Directiva y reduciría el ciclo repetitivo a un simple reenvío o notificación.

### 5.2 Incorporación de un Control de Calidad en el Ciclo de Repetición

**Justificación:** la compuerta de decisión (¿más programas?) controla si el ciclo continúa, pero no verifica que todos los programas hayan sido procesados correctamente. Un error de omisión pasaría desapercibido.

**Mejora propuesta:** agregar una verificación automática al final del ciclo que contraste los programas procesados contra el listado completo de programas del reporte general. Si alguno fue omitido, el sistema debe generar una alerta antes de proceder al envío.

### 5.3 Automatización del Envío al Director de Programa

**Justificación:** actualmente el envío del reporte personalizado es un paso manual a cargo de la Directiva. Si el Proveedor genera los archivos segmentados automáticamente, el envío podría realizarse directamente desde el sistema sin pasar por la Directiva.

**Mejora propuesta:** configurar el sistema del Proveedor para que, una vez generados los archivos personalizados, los envíe automáticamente a cada director de programa, alineando el proceso con el modelo de notificaciones automáticas del caso base.

### 5.4 Definición Formal de un Estado de Cierre Verificable

**Justificación:** el estado "proceso finalizado" en el carril del Director de Programa depende de que la Directiva haya completado todos los envíos. No existe una confirmación automática de que el proceso se cerró de forma completa y correcta.

**Mejora propuesta:** incorporar un mensaje de confirmación automático hacia la Directiva una vez que todos los directores hayan recibido su reporte, similar al mecanismo de "solicitud finalizada" del caso base. Esto permite auditar el proceso y garantizar trazabilidad.

### 5.5 Redistribución de la Carga Operativa de la Directiva

**Justificación:** el carril de la Directiva concentra cinco pasos operativos consecutivos, todos manuales. Esto genera una dependencia crítica en una sola persona y hace el proceso frágil ante ausencias o errores.

**Mejora propuesta:** con las automatizaciones propuestas en los puntos anteriores, el rol de la Directiva debería limitarse a la supervisión y validación de calidad del proceso, reservando su intervención para excepciones o casos especiales que requieran criterio humano.

---

> *Este informe fue elaborado en el marco del curso AREM de la Universidad de La Sabana, con base en el levantamiento de información del proceso real y el modelado mediante diagramas de flujo con swimlanes. Los actores del proceso corresponden a: Proveedor, Directiva y Director de Programa, según el diagrama construido por el equipo.*