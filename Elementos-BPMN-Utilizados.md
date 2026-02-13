# Elementos BPMN Utilizados

## 📚 Catálogo de Símbolos BPMN del Diagrama

Esta página describe en detalle cada elemento BPMN utilizado en el modelo de agendamiento automatizado de citas médicas, explicando su función específica en el proceso.

---

## 🔵 EVENTOS (Events)

Los eventos marcan momentos clave en el proceso: inicio, interrupciones o finalización. En este modelo se utilizan 4 eventos.

### 1. Evento de Inicio (Start Event)
**Símbolo:** Círculo simple con borde delgado (○)

**Ubicación en el diagrama:**
- **Lane:** Paciente
- **Nombre:** "Inicio"

**Función en el proceso:**
Marca el comienzo del proceso cuando el paciente accede al sistema de citas. Este evento se dispara cuando:
- El paciente hace click en "Agendar cita" en la plataforma web/móvil
- El paciente accede a la sección de citas en la app
- Se activa la funcionalidad de agendamiento

**Tipo de inicio:** Start Event None (inicio simple sin trigger específico)

**Características:**
- No tiene trigger externo específico
- Representa la decisión consciente del paciente de iniciar el proceso
- Solo puede haber UN evento de inicio en el flujo principal

---

### 2. Evento de Mensaje - Inicio (Message Intermediate Throw Event)
**Símbolo:** Círculo con borde simple y sobre (envelope) en su interior (○✉)

**Ubicación en el diagrama:**
- **Lane:** Sistema de citas
- **Nombre:** "Inicio mensaje"

**Función en el proceso:**
Representa el **momento en que el sistema inicia el envío** de la notificación de confirmación al paciente. Este evento marca la transición de la fase de asignación a la fase de comunicación.

**Tipo:** Intermediate Throw Message Event (evento intermedio de envío de mensaje)

**Características:**
- Indica que se está **enviando** un mensaje (throw)
- El mensaje contiene: detalles de la cita confirmada
- Canales de comunicación: Email y/o SMS
- Es un punto de control para trazabilidad del proceso

**Cuándo se dispara:**
Inmediatamente después de que la actividad "Cita asignada" se completa exitosamente.

**Contenido del mensaje típico:**
```
Asunto: Cita médica confirmada - Clínica Salud Viva

Estimado/a [Nombre Paciente],

Su cita ha sido confirmada:
- Especialidad: [Cardiología]
- Médico: [Dr. Juan Pérez]
- Fecha: [15 de Febrero 2026]
- Hora: [10:00 AM]
- Lugar: [Consultorio 305, Edificio A]

Preparación requerida: [Instrucciones si aplica]

Para cancelar o reprogramar: [Enlace]
```

---

### 3. Evento de Mensaje - Fin (Message End Event)
**Símbolo:** Círculo con borde grueso y sobre en su interior (⊙✉)

**Ubicación en el diagrama:**
- **Lane:** Sistema de citas
- **Nombre:** "Finalización mensaje"

**Función en el proceso:**
Indica que la notificación ha sido **enviada exitosamente** y confirma la recepción por parte del sistema de mensajería (no necesariamente la lectura por el paciente).

**Tipo:** End Message Event (evento de fin con mensaje)

**Características:**
- Marca el fin de la fase de comunicación
- Confirma que el mensaje salió del sistema
- Puede registrar: timestamp de envío, canal utilizado, estado de entrega

**Validaciones que puede incluir:**
- ✅ Email enviado sin rebote
- ✅ SMS entregado al operador móvil
- ⚠️ Puede no garantizar que el paciente leyó el mensaje

---

### 4. Evento de Fin (End Event)
**Símbolo:** Círculo con borde grueso (⊙)

**Ubicación en el diagrama:**
- **Lane:** Sistema de citas
- **Nombre:** "Solicitud finalizada"

**Función en el proceso:**
Marca el **final exitoso** del proceso completo de agendamiento de citas. Indica que todas las actividades se completaron satisfactoriamente.

**Tipo:** End Event None (fin simple sin resultado específico)

**Estado final del proceso:**
- Cita registrada en base de datos
- Notificación enviada al paciente
- Agenda del médico actualizada
- Proceso cerrado sin errores

**Postcondiciones:**
- El sistema puede generar: registro en logs, actualización de KPIs, notificación al médico
- El paciente tiene: confirmación de cita, información completa, opción de modificar/cancelar

---

## 📦 ACTIVIDADES (Activities)

Las actividades representan trabajo realizado dentro del proceso. En este modelo hay 8 actividades divididas entre paciente y sistema.

### 📋 Actividad del Paciente

#### Selección de Especialidad
**Símbolo:** Rectángulo con esquinas redondeadas

**Nombre:** "Selección de una especialidad"

**Lane:** Paciente

**Función:**
Única actividad de **entrada directa** del paciente. El usuario selecciona la especialidad médica que necesita de una lista predefinida.

**Tipo de actividad:** User Task (tarea de usuario)

**Detalles de implementación:**
- **Input:** Lista desplegable con especialidades disponibles
- **Opciones típicas:** Cardiología, Dermatología, Pediatría, Medicina General, etc.
- **Validación:** Campo obligatorio, debe seleccionarse una opción
- **Output:** ID de la especialidad seleccionada

**Características:**
- Es la **única configuración** que el paciente ingresa manualmente
- No requiere conocimiento previo de médicos
- Define el alcance de las consultas posteriores del sistema

---

### 🖥️ Actividades del Sistema

#### 1. Consulta la Base de Datos (Médicos)
**Nombre:** "Consulta la base de datos (médicos)"

**Lane:** Sistema de citas

**Función:**
El sistema busca en la base de datos todos los médicos disponibles para la especialidad seleccionada por el paciente.

**Tipo de actividad:** Service Task (tarea de servicio automatizada)

**Query típico (pseudo-SQL):**
```sql
SELECT medico_id, nombre, calificacion, disponibilidad_general
FROM medicos
WHERE especialidad_id = [especialidad_seleccionada]
  AND activo = true
  AND acepta_nuevos_pacientes = true
ORDER BY disponibilidad_general DESC, calificacion DESC
```

**Output:**
Lista de médicos elegibles, ordenada por criterios de priorización.

**Criterios de selección:**
- Médicos activos en la clínica
- Con la especialidad requerida
- Que acepten nuevos pacientes
- Ordenados por disponibilidad y calificación

---

#### 2. Médico (Selección Automática)
**Nombre:** "Médico"

**Lane:** Sistema de citas

**Función:**
El sistema **selecciona automáticamente** un médico de la lista obtenida en la consulta anterior.

**Tipo de actividad:** Service Task (tarea automatizada con lógica de negocio)

**Algoritmo de selección:**
```
1. Priorizar médicos con mayor disponibilidad próxima
2. Aplicar balanceo de carga (distribuir pacientes equitativamente)
3. Considerar calificación/experiencia (si hay empate)
4. Seleccionar el primero que cumpla todos los criterios
```

**Output:**
- ID del médico seleccionado
- Nombre completo del médico
- Especialidad
- Número de consultorio (para incluir en confirmación)

**Características importantes:**
- **NO hay intervención del paciente** en esta selección
- El algoritmo garantiza distribución equitativa
- Transparencia: podría informar al paciente el criterio usado

---

#### 3. Consulta la Base de Datos (Disponibilidad) - Primera Vez
**Nombre:** "Consulta la base de datos (disponibilidad)"

**Lane:** Sistema de citas

**Función:**
El sistema verifica las fechas y horarios disponibles del médico previamente seleccionado.

**Tipo de actividad:** Service Task

**Query típico:**
```sql
SELECT fecha, hora_inicio, hora_fin, duracion_cita
FROM agenda
WHERE medico_id = [medico_seleccionado]
  AND fecha >= CURRENT_DATE
  AND estado = 'disponible'
  AND bloqueado = false
ORDER BY fecha ASC, hora_inicio ASC
LIMIT 10
```

**Output:**
Lista de slots disponibles (fecha + hora) del médico, ordenados cronológicamente.

**Validaciones:**
- Solo fechas futuras
- Horarios dentro del horario laboral del médico
- Slots no bloqueados por mantenimiento, vacaciones, etc.

---

#### 4. Fecha (Selección Automática)
**Nombre:** "Fecha"

**Lane:** Sistema de citas

**Función:**
El sistema **selecciona automáticamente** una fecha y hora disponible de las opciones obtenidas.

**Tipo de actividad:** Business Rule Task (tarea con regla de negocio)

**Algoritmo de selección:**
```
1. Seleccionar la fecha MÁS PRÓXIMA disponible
2. Si hay múltiples horarios el mismo día, preferir:
   - Horarios de mañana (8AM-12PM) > Tarde (2PM-6PM)
   - Horas en punto (10:00 AM) > Medias horas (10:30 AM)
3. Reservar temporalmente el slot por 5 minutos
```

**Output:**
- Fecha de la cita
- Hora de inicio
- Duración estimada
- ID del slot reservado temporalmente

**Características:**
- **NO hay intervención del paciente**
- Prioriza proximidad temporal (atención rápida)
- Reserva temporal previene doble agendamiento

---

#### 5. Consulta la Base de Datos (Disponibilidad) - Segunda Vez
**Nombre:** "Consulta la base de datos (disponibilidad)" (segunda instancia)

**Lane:** Sistema de citas

**Función:**
Cuando el paciente **rechaza** la propuesta inicial, el sistema vuelve a consultar disponibilidad para generar una alternativa.

**Tipo de actividad:** Service Task

**Diferencia con la primera consulta:**
```sql
-- Excluir la combinación previamente propuesta
WHERE medico_id = [medico_seleccionado] 
  AND NOT (fecha = [fecha_rechazada] AND hora_inicio = [hora_rechazada])
  
-- O buscar en otros médicos si es necesario
WHERE especialidad_id = [especialidad_original]
  AND medico_id != [medico_previamente_propuesto]
```

**Output:**
Nueva lista de opciones, excluyendo la ya rechazada.

---

#### 6. Nueva Fecha (Generación de Alternativa)
**Nombre:** "Nueva fecha"

**Lane:** Sistema de citas

**Función:**
El sistema genera una **nueva propuesta** alternativa después de que el paciente rechazó la anterior.

**Tipo de actividad:** Business Rule Task (con lógica compleja)

**Lógica de reasignación:**
```
SI hay otras fechas disponibles con el mismo médico:
   → Proponer: Mismo médico + Fecha diferente
   → Criterio: Siguiente fecha más próxima
   
SI NO hay otras fechas con ese médico:
   → Buscar otro médico de la misma especialidad
   → Consultar su disponibilidad
   → Proponer: Médico diferente + Cualquier fecha disponible

SI hay otro médico disponible en la misma fecha:
   → Proponer: Médico diferente + Misma fecha
   → (Asume que el paciente quiere esa fecha específica)

SI NO hay ninguna alternativa obvia:
   → Proponer: Médico diferente + Fecha diferente
   → Buscar combinación completamente nueva
```

**Output:**
Nueva propuesta con:
- Médico (puede ser el mismo o diferente)
- Fecha/hora (puede ser la misma o diferente)
- Mensaje explicativo (opcional): "Generando nueva opción..."

**Características:**
- Algoritmo adaptativo basado en disponibilidad
- Puede variar cualquier parámetro (médico, fecha, o ambos)
- Evita proponer la misma combinación dos veces

---

#### 7. Cita Asignada
**Nombre:** "Cita asignada"

**Lane:** Sistema de citas

**Función:**
El sistema **confirma y registra** definitivamente la cita en la base de datos después de la aprobación del paciente.

**Tipo de actividad:** Service Task (tarea crítica)

**Acciones realizadas:**
```
1. Validación final de disponibilidad (prevenir race conditions)
2. Bloquear el slot en la agenda del médico
3. Insertar registro en tabla de citas:
   INSERT INTO citas (paciente_id, medico_id, fecha, hora, especialidad, estado)
   VALUES ([paciente], [medico], [fecha], [hora], [especialidad], 'confirmada')
4. Actualizar agenda del médico:
   UPDATE agenda SET estado = 'ocupado' WHERE id = [slot_id]
5. Liberar reservas temporales de otros slots
6. Generar ID único de la cita para referencia futura
```

**Output:**
- ID de la cita creada
- Estado: "Confirmada"
- Timestamp de creación
- Datos completos para la notificación

**Validaciones críticas:**
- ✅ Slot sigue disponible (no fue tomado por otro paciente simultáneamente)
- ✅ Paciente no tiene otra cita en horario conflictivo
- ✅ Médico sigue activo y disponible

**Manejo de errores:**
```
SI slot ya ocupado:
   → Disparar evento de error
   → Volver a generar nueva fecha
   → Informar al paciente: "Esta opción fue tomada por otro paciente, generando alternativa..."
```

---

## 💎 GATEWAYS (Decisiones)

Los gateways controlan el flujo según condiciones o decisiones. En este modelo se utiliza 1 gateway.

### Gateway Exclusivo (XOR) - "¿Aprobada?"
**Símbolo:** Rombo con "X" en su interior (◇X)

**Ubicación:**
- **Lane:** Paciente (la decisión la toma el paciente)
- **Pregunta:** "¿Aprobada?"

**Función en el proceso:**
Punto de decisión donde el paciente **aprueba o rechaza** la propuesta automática generada por el sistema.

**Tipo:** Exclusive Gateway (XOR) - Solo UNA ruta puede ejecutarse

**Condiciones de las rutas:**

#### Ruta 1: SÍ (Aprobación)
**Etiqueta:** "sí"

**Condición:** El paciente hace click en botón [Aprobar] o [Aceptar]

**Consecuencia:**
- Flujo continúa hacia "Cita asignada"
- El proceso avanza a la fase de confirmación
- No hay más interacción del paciente

**Probabilidad esperada:** 70-80% (la mayoría aprueba la primera o segunda propuesta)

---

#### Ruta 2: NO (Rechazo)
**Etiqueta:** "no"

**Condición:** El paciente hace click en botón [Rechazar] o [Buscar otra opción]

**Consecuencia:**
- Flujo continúa hacia "Consulta la base de datos (disponibilidad)" [segunda vez]
- El sistema genera una nueva propuesta alternativa
- El proceso retorna al mismo gateway para nueva decisión

**Probabilidad esperada:** 20-30% (algunos pacientes rechazan 1-2 veces)

---

**Características del Gateway:**

**Exclusividad:**
- Solo UNA ruta se ejecuta en cada iteración
- NO pueden ejecutarse ambas simultáneamente
- Es una decisión binaria (Sí o No, no hay "Tal vez")

**Repetibilidad:**
- El gateway puede evaluarse múltiples veces en un mismo proceso
- Cada rechazo (NO) retorna al mismo gateway
- Solo la aprobación (SÍ) permite salir del loop

**Regla de negocio implícita:**
```
MIENTRAS (decisión == NO):
    generar_nueva_propuesta()
    preguntar_aprobación()

CUANDO (decisión == SÍ):
    asignar_cita()
    finalizar_proceso()
```

**Mejora sugerida (no implementada):**
```
Agregar contador de intentos:

SI intentos > 3:
   → Ofrecer búsqueda manual
   → Derivar a atención telefónica
```

---

## ➡️ CONECTORES (Sequence Flows)

**Símbolo:** Flechas continuas (→)

**Función:** Indican el orden de ejecución de las actividades

### Tipos de Conectores en el Diagrama

#### 1. Flujos Normales (Secuenciales)
**Cantidad:** ~10 flujos

**Ejemplos:**
- [Inicio] → [Selección de especialidad]
- [Consulta BD médicos] → [Médico]
- [Médico] → [Consulta BD disponibilidad]
- [Fecha] → [Gateway ¿Aprobada?]
- [Cita asignada] → [Inicio mensaje]

**Características:**
- Sin condiciones
- Se ejecutan automáticamente
- Flujo unidireccional

---

#### 2. Flujos Condicionales (Desde Gateway)
**Cantidad:** 2 flujos

**Ejemplos:**
- [Gateway] --SÍ--> [Cita asignada]
- [Gateway] --NO--> [Consulta BD disponibilidad]

**Características:**
- Tienen etiqueta de condición ("sí", "no")
- Solo uno se ejecuta por iteración
- Dependen de la decisión del usuario

---

#### 3. Flujo de Retorno (Loop)
**Cantidad:** 1 flujo

**Ruta:** [Nueva fecha] → [Gateway ¿Aprobada?]

**Características:**
- Crea un ciclo de retroalimentación
- Permite múltiples iteraciones
- Solo se rompe cuando el paciente aprueba

**Visualización del loop:**
```
[Fecha] → [Gateway] --NO--> [Consulta BD] → [Nueva fecha]
            ↑                                      ↓
            └──────────────────────────────────────┘
```

---

## 🏊 SWIMLANES (Organización)

Las swimlanes organizan el diagrama por responsables.

### Pool: "Sistema"
**Función:** Contenedor general que engloba todo el proceso de agendamiento

**Alcance:** Desde que el paciente inicia hasta que el sistema confirma la finalización

**Elementos contenidos:** 2 lanes (Paciente + Sistema de citas)

---

### Lane 1: "Paciente"
**Responsable:** Usuario final / Paciente

**Elementos contenidos:**
- 1 Evento de inicio
- 1 Actividad (Selección de especialidad)
- 1 Gateway (¿Aprobada?)

**Responsabilidades:**
1. Iniciar el proceso
2. Definir la especialidad médica requerida
3. Aprobar o rechazar las propuestas del sistema

**Características:**
- **Interacción mínima:** Solo 2 puntos de contacto
- **Sin búsquedas manuales:** No elige médico ni fecha directamente
- **Decisión simple:** Sí/No binario

---

### Lane 2: "Sistema de Citas"
**Responsable:** Aplicación / Plataforma digital

**Elementos contenidos:**
- 6 Actividades (Consultas BD, Selecciones auto, Asignación)
- 3 Eventos (Mensaje inicio, Mensaje fin, Fin)

**Responsabilidades:**
1. Consultar base de datos de médicos y disponibilidad
2. Generar propuestas automáticas (médico + fecha)
3. Validar disponibilidad en tiempo real
4. Reasignar alternativas cuando hay rechazo
5. Confirmar y registrar citas aprobadas
6. Enviar notificaciones automáticas

**Características:**
- **Automatización completa:** 0 intervención humana
- **Inteligencia de selección:** Algoritmos de optimización
- **Gestión de excepciones:** Manejo de rechazos y reasignación

---

## 📋 Resumen de Elementos Utilizados

### Tabla Consolidada

| Categoría | Tipo Específico | Cantidad | Lane | Automatizado |
|-----------|----------------|----------|------|--------------|
| **Eventos** | Inicio simple | 1 | Paciente | - |
| | Mensaje - inicio | 1 | Sistema | ✅ |
| | Mensaje - fin | 1 | Sistema | ✅ |
| | Fin simple | 1 | Sistema | ✅ |
| **Actividades** | Selección (manual) | 1 | Paciente | ❌ |
| | Consulta BD | 2 | Sistema | ✅ |
| | Selección auto | 2 | Sistema | ✅ |
| | Reasignación | 1 | Sistema | ✅ |
| | Confirmación | 1 | Sistema | ✅ |
| **Gateways** | Exclusivo (XOR) | 1 | Paciente | ❌ |
| **Swimlanes** | Pool | 1 | - | - |
| | Lanes | 2 | - | - |
| **Conectores** | Totales | 13+ | Ambos | - |

### Porcentaje de Automatización
```
Actividades totales: 8
Actividades automatizadas: 7
Actividades manuales: 1

Nivel de automatización: 87.5%
```

---

## 📖 Interpretación de Símbolos - Guía Rápida
```
EVENTOS:
○        Inicio del proceso
○✉       Envío de mensaje
⊙✉       Fin con mensaje
⊙        Fin del proceso

ACTIVIDADES:
┌─────┐
│     │  Tarea (manual o automatizada)
└─────┘

GATEWAYS:
◇ X      Decisión exclusiva (solo una ruta)
◇ O      Decisión inclusiva (una o más rutas)
◇ +      Paralelo (todas las rutas)

CONECTORES:
→        Flujo de secuencia
--SÍ-->  Flujo condicional

SWIMLANES:
▭        Lane (responsable/rol)
```
