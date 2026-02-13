# Caso Base: Clínica Salud Viva

## 📍 Descripción de la Organización

**Clínica Salud Viva** es una institución médica que ofrece:
- Atención médica presencial
- Plataforma digital para gestión de citas

### Características Técnicas
- **Sistema de gestión:** ERP administrativo
- **Plataforma de citas:** Sistema web/móvil 
- **Base de datos:** Información de médicos, especialidades y disponibilidad
- **Notificaciones:** Email y SMS automatizado

## 🎯 Proceso a Modelar

### Agendamiento Automatizado de Citas Médicas

**Actor principal:** Paciente

**Objetivo:** Permitir que el paciente agende una cita médica de forma rápida y sencilla mediante un sistema automatizado que genera propuestas inteligentes basadas en disponibilidad real.

### Filosofía del Diseño

Este proceso sigue un enfoque **UX-first** (User Experience primero):
- **Minimizar decisiones del usuario:** El paciente solo elige especialidad y aprueba/rechaza
- **Automatización inteligente:** El sistema selecciona automáticamente médico y fecha
- **Reducir fricción:** Proceso rápido (menos de 1 minuto)
- **Prevenir errores:** El sistema valida disponibilidad antes de presentar opciones

### Flujo General del Proceso

#### Fase 1: Entrada del Paciente
1. **Inicio:** El paciente accede al sistema de citas
2. **Selección de especialidad:** El paciente elige la especialidad médica requerida (única entrada directa)

#### Fase 2: Generación Automática (Sistema)
3. **Consulta de médicos:** El sistema consulta la base de datos de médicos disponibles para esa especialidad
4. **Selección automática de médico:** El sistema selecciona un médico según:
   - Disponibilidad actual
   - Algoritmo de balanceo de carga
   - Criterios de priorización (experiencia, calificación, etc.)

5. **Consulta de disponibilidad:** El sistema verifica fechas y horarios disponibles del médico seleccionado
6. **Selección automática de fecha:** El sistema elige una fecha/hora disponible (típicamente la más próxima)

7. **Presentación de propuesta:** El sistema muestra al paciente:
   - "Su cita con [Dr. Nombre] el [Fecha] a las [Hora]"

#### Fase 3: Decisión del Paciente
8. **Validación:** El paciente evalúa la propuesta
   - **Si aprueba (SÍ):** → Ir a Fase 4
   - **Si rechaza (NO):** → Ir a Fase 2 (Reasignación)

#### Fase 4: Reasignación Automática (Si aplica)
9. **Nueva consulta de disponibilidad:** El sistema busca alternativas
10. **Generación de nueva propuesta:** El sistema puede variar:
    - ✅ **Mismo médico + diferente fecha** (si tiene otras fechas disponibles)
    - ✅ **Diferente médico + misma fecha** (si otro doctor está disponible ese día)
    - ✅ **Diferente médico + diferente fecha** (combinación completamente nueva)

11. **Retorno a validación:** Presenta nueva propuesta → Volver al paso 8

#### Fase 5: Confirmación Final (Sistema)
12. **Asignación de cita:** El sistema registra la cita en la base de datos
13. **Envío de notificación:** Se envía confirmación automática por correo/SMS
14. **Fin:** Proceso completado exitosamente

## 🔑 Puntos Críticos del Proceso

### 1. Algoritmo de Selección Automática
**Criticidad:** Alta

El sistema debe seleccionar médico y fecha siguiendo criterios claros:
- **Disponibilidad real:** Verificación en tiempo real
- **Balanceo de carga:** Distribuir equitativamente entre médicos
- **Proximidad temporal:** Priorizar fechas más cercanas
- **Calidad del servicio:** Considerar calificaciones/especialización

### 2. Manejo de Rechazos
**Criticidad:** Media

El sistema debe:
- Generar alternativas válidas al instante
- Evitar proponer la misma combinación dos veces
- Tener estrategia de escalamiento si no hay disponibilidad (ej: después de 3 rechazos)

### 3. Validación de Disponibilidad
**Criticidad:** Crítica

Prevenir:
- Sobrecupos (dos pacientes en el mismo horario)
- Propuestas de horarios ya ocupados
- Conflictos de agenda del médico

### 4. Confirmación Efectiva
**Criticidad:** Alta

El sistema debe garantizar que:
- La notificación llegue al paciente
- Contenga toda la información necesaria (lugar, hora, médico, preparación)
- Tenga opciones de cancelación/modificación

### 5. Experiencia del Usuario
**Criticidad:** Alta

El proceso debe ser:
- **Rápido:** Menos de 60 segundos desde inicio hasta confirmación
- **Claro:** El paciente entiende qué está aprobando
- **Confiable:** Sin errores técnicos que frustren al usuario

## 👥 Actores Involucrados

| Actor | Rol | Responsabilidades |
|-------|-----|-------------------|
| **Paciente** | Usuario final | • Seleccionar especialidad<br>• Aprobar/rechazar propuesta del sistema<br>• Recibir confirmación |
| **Sistema de citas** | Aplicación automatizada | • Consultar base de datos<br>• Generar propuestas automáticas<br>• Validar disponibilidad<br>• Asignar citas<br>• Enviar notificaciones |

## 🌟 Importancia Estratégica

Este proceso es crítico para:

### Eficiencia Operacional
- **Optimizar gestión de recursos médicos:** Balanceo automático de carga
- **Reducir tiempos administrativos:** Menos llamadas telefónicas de agendamiento
- **Maximizar ocupación de agenda:** Algoritmo llena espacios disponibles eficientemente

### Experiencia del Paciente
- **Acceso 24/7:** El paciente agenda cuando le convenga
- **Inmediatez:** Confirmación en menos de 1 minuto
- **Simplicidad:** Interfaz amigable sin curva de aprendizaje

### Escalabilidad
- **Campañas masivas:** Vacunación, jornadas preventivas
- **Picos de demanda:** Temporada de gripe, emergencias sanitarias
- **Crecimiento:** Soporta aumento de pacientes sin aumentar personal administrativo

> 📌 **Siguiente paso:** Revisar el [[Análisis del Diagrama BPMN|Analisis-Diagr