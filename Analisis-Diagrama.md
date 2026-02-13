# Análisis del Diagrama BPMN

## 📊 Descripción General del Modelo

El diagrama BPMN modelado representa el proceso de **agendamiento automatizado de citas médicas** utilizando la notación estándar BPMN. La característica principal de este diseño es la **minimización de la interacción del paciente** mediante un sistema inteligente que genera propuestas automáticas de médico y fecha.

### Paradigma del Modelo: Semi-Automatizado

Este proceso implementa un patrón de **"Asistente Inteligente"** donde:
- El **paciente** define el objetivo (especialidad) y toma decisiones finales (aprobar/rechazar)
- El **sistema** asume toda la complejidad de búsqueda, validación y generación de opciones
- La **interacción es mínima**: Solo 2 decisiones del paciente en todo el flujo

## 🏊 Estructura del Diagrama:

<img width="1174" height="710" alt="Screenshot 2026-02-13 061336" src="https://github.com/user-attachments/assets/45b204e4-9e4e-4984-a72a-f82266bc5634" />

El diagrama utiliza **2 lanes** dentro de un pool denominado "sistema":

### 1️⃣ Lane: Paciente
**Responsabilidad:** Entrada de requerimientos y decisión final

**Elementos clave:**
- **Evento de inicio** (círculo simple): Punto de entrada al sistema
- **Actividad:** "Selección de una especialidad" - Única configuración directa del paciente
- **Gateway exclusivo (X):** "¿Aprobada?" - Punto de decisión binaria sobre la propuesta del sistema

**Características:**
- Solo **2 interacciones** en todo el proceso
- **Carga cognitiva mínima:** No necesita revisar calendarios ni comparar médicos
- **Decisión simple:** Sí/No sobre una propuesta ya validada

### 2️⃣ Lane: Sistema de Citas
**Responsabilidad:** Generación automática, validación y ejecución

**Elementos clave:**

#### Actividades de Consulta a Base de Datos
- "Consulta la base de datos (médicos)"
- "Consulta la base de datos (disponibilidad)" (aparece 2 veces: inicial y reasignación)

#### Actividades de Selección Automática
- "Médico" - El sistema elige automáticamente un médico disponible
- "Fecha" - El sistema elige automáticamente una fecha disponible

#### Actividades de Reasignación (Flujo de Rechazo)
- "Nueva fecha" - Generación de propuesta alternativa

#### Actividades de Finalización
- "Cita asignada" - Confirmación y registro de la cita

#### Eventos de Comunicación
- **Evento de mensaje - inicio** (círculo con sobre): Inicio del envío de notificación
- **Evento de mensaje - fin** (círculo grueso con sobre): Confirmación de envío exitoso

#### Evento de Cierre
- **Evento de fin** (círculo grueso): "Solicitud finalizada"

**Características:**
- **Automatización completa** de búsqueda y validación
- **Lógica de reasignación inteligente** que puede variar médico Y/O fecha
- **Sin intervención manual** en la fase de confirmación

## 🔄 Flujo Detallado del Proceso

### Secuencia Completa con Análisis
```
┌─────────────────────────────────────────────────────────────┐
│ FASE 1: ENTRADA DEL PACIENTE                                │
└─────────────────────────────────────────────────────────────┘

1. [INICIO] → Paciente accede al sistema de citas
   └─ Trigger: Click en "Agendar cita" en plataforma web/móvil

2. [Paciente] Selección de especialidad
   └─ Input: Lista desplegable de especialidades disponibles
   └─ Output: Especialidad seleccionada (ej: "Cardiología")

┌─────────────────────────────────────────────────────────────┐
│ FASE 2: GENERACIÓN AUTOMÁTICA INICIAL                       │
└─────────────────────────────────────────────────────────────┘

3. [Sistema] Consulta BD médicos
   └─ Query: SELECT * FROM medicos WHERE especialidad = [seleccionada] AND activo = true
   └─ Output: Lista de médicos disponibles para esa especialidad

4. [Sistema] Selección automática de médico
   └─ Algoritmo: Priorización por disponibilidad, balanceo de carga, calificación
   └─ Output: Médico asignado (ej: "Dr. Juan Pérez")

5. [Sistema] Consulta BD disponibilidad
   └─ Query: SELECT fechas_disponibles FROM agenda WHERE medico_id = [seleccionado]
   └─ Output: Fechas/horarios libres del médico

6. [Sistema] Selección automática de fecha
   └─ Algoritmo: Fecha más próxima disponible
   └─ Output: Fecha/hora asignada (ej: "15 Feb 2026, 10:00 AM")

7. [Sistema] Presentación de propuesta al paciente
   └─ UI: "Su cita con Dr. Juan Pérez el 15 Feb 2026 a las 10:00 AM"
   └─ Botones: [Aprobar] [Rechazar]

┌─────────────────────────────────────────────────────────────┐
│ FASE 3: DECISIÓN DEL PACIENTE                               │
└─────────────────────────────────────────────────────────────┘

8. [GATEWAY - Paciente] ¿Aprobada?

   ┌──────────────────────────────────────────────────────────┐
   │ CAMINO A: SÍ (Aprobación)                                │
   └──────────────────────────────────────────────────────────┘
   
   9a. [Sistema] Cita asignada
       └─ Acción: INSERT INTO citas (paciente, medico, fecha, estado)
       └─ Estado: "Confirmada"
   
   10a. [Sistema] Evento: Inicio mensaje
        └─ Trigger: Activación del motor de notificaciones
   
   11a. [Sistema] Envío de notificación
        └─ Canales: Email + SMS
        └─ Contenido: Confirmación con detalles completos
        └─ Template: "Cita confirmada con Dr. [Nombre]..."
   
   12a. [Sistema] Evento: Finalización mensaje
        └─ Confirmación: Mensaje enviado exitosamente
   
   13a. [FIN] Solicitud finalizada
        └─ Estado final: Proceso completado con éxito

   ┌──────────────────────────────────────────────────────────┐
   │ CAMINO B: NO (Rechazo)                                   │
   └──────────────────────────────────────────────────────────┘
   
   9b. [Sistema] Consulta BD disponibilidad (segunda vez)
       └─ Query: Buscar alternativas excluyendo la propuesta rechazada
   
   10b. [Sistema] Nueva fecha
        └─ Lógica de reasignación:
            • OPCIÓN 1: Mismo médico + diferente fecha
              └─ Si el Dr. Pérez tiene otros horarios disponibles
            
            • OPCIÓN 2: Diferente médico + misma fecha
              └─ Si otro cardiólogo está disponible el 15 Feb a las 10:00 AM
            
            • OPCIÓN 3: Diferente médico + diferente fecha
              └─ Combinación completamente nueva
        
        └─ Criterio de selección: Algoritmo busca la mejor alternativa disponible
   
   11b. [RETORNA AL GATEWAY] Presenta nueva propuesta
        └─ Volver al paso 8: "Su cita con Dr. María López el 16 Feb 2026 a las 2:00 PM"
        └─ Ciclo continúa hasta que paciente apruebe
```

### Análisis del Loop de Reasignación

**Trigger del loop:** Rechazo del paciente (selección de "NO")

**Condición de salida:** Aprobación del paciente (selección de "SÍ")

**Iteraciones posibles:** Ilimitadas en el modelo actual

## 🎯 Elementos BPMN Identificados

### Tabla Completa de Elementos

| Categoría | Tipo Específico | Cantidad | Ubicación en Lane | Función en el Proceso |
|-----------|----------------|----------|-------------------|----------------------|
| **Eventos** | Inicio simple | 1 | Paciente | Punto de entrada al proceso |
| | Mensaje - inicio | 1 | Sistema | Inicio del envío de confirmación |
| | Mensaje - fin | 1 | Sistema | Finalización del envío |
| | Fin simple | 1 | Sistema | Término exitoso del proceso |
| **Actividades** | Selección especialidad | 1 | Paciente | Input del usuario |
| | Consulta BD médicos | 1 | Sistema | Búsqueda de médicos disponibles |
| | Médico (selección auto) | 1 | Sistema | Asignación automática de médico |
| | Consulta BD disponibilidad | 2 | Sistema | Verificación de fechas (inicial + reasignación) |
| | Fecha (selección auto) | 1 | Sistema | Asignación automática de fecha |
| | Nueva fecha | 1 | Sistema | Generación de propuesta alternativa |
| | Cita asignada | 1 | Sistema | Confirmación de asignación |
| **Gateways** | Exclusivo (XOR) | 1 | Paciente | Decisión de aprobación |
| **Swimlanes** | Pool | 1 | - | Contenedor "sistema" |
| | Lanes | 2 | - | Paciente + Sistema de citas |
| **Conectores** | Flujos de secuencia | 13+ | Ambos | Orden de ejecución |

### Desglose por Tipo BPMN

**Flow Objects (Objetos de Flujo):**
- Eventos: 4
- Actividades: 8
- Gateways: 1
- **Total:** 13 elementos

**Connecting Objects (Conectores):**
- Flujos normales: 10
- Flujos condicionales (Sí/No): 2
- Flujo de retorno (loop): 1
- **Total:** 13 conexiones

**Swimlanes (Organización):**
- Pool: 1
- Lanes: 2

## 📌 Conclusión del Análisis

Este modelo BPMN representa un **proceso altamente automatizado y centrado en el usuario** que equilibra:

- **Eficiencia:** Reducción drástica de tiempo y pasos
- **Simplicidad:** Interacción mínima del paciente
- **Flexibilidad:** Capacidad de reasignación automática
- **Fiabilidad:** Validación previa de disponibilidad
