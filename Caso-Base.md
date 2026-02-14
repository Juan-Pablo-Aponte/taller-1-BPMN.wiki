# Caso Base: Clínica Salud Viva

##  Descripción de la Organización

**Clínica Salud Viva** es una institución médica que ofrece:
- Atención médica presencial
- Plataforma digital para gestión de citas

### Características Técnicas
- **Sistema de gestión:** ERP administrativo
- **Plataforma de citas:** Sistema web/móvil 
- **Base de datos:** Información de médicos, especialidades y disponibilidad
- **Notificaciones:** Email y SMS automatizado

##  Proceso a Modelar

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

5. **Consulta de disponibilidad:** El sistema verifica fechas y horarios disponibles del médico seleccionado

6. **Presentación de propuesta:** El sistema muestra al paciente:
   - Las posibles "[Fechas] a las [Horas] con el [Dr. Nombre]"

#### Fase 3: Decisión del Paciente
8. **Validación:** El paciente evalúa la propuesta
   - **Si aprueba (SÍ):** → Ir a Fase 4
   - **Si rechaza (NO):** → Ir a Fase 2 (Reasignación)

#### Fase 4: Reasignación
9. **Nueva consulta de disponibilidad:** El sistema muestra nuevamente la disponibilidad con ese [Dr. Nombre]

### En caso de que el usuario decida buscar sin seleccionar el [Dr. Nombre] en especifico, el sistema hará una consulta de disponibilidad, en donde tenga las siguientes posibilidades.
10. **Generación de nueva propuesta:** El sistema puede variar:
    -  **Mismo médico + diferente fecha** (si tiene otras fechas disponibles)
    -  **Diferente médico + misma fecha** (esto aplica únicamente si el usuario selecciona la fecha y la especialidad, es decir, no selecciona un [Dr. Nombre] en especifico)
    -  **Diferente médico + diferente fecha** (combinación alternativa a la anterior, pero con cambio de fecha)

11. **Retorno a validación:** Presenta nueva propuesta → Volver al paso 8

#### Fase 5: Confirmación Final (Sistema)
12. **Asignación de cita:** El sistema registra la cita en la base de datos
13. **Envío de notificación:** Se envía confirmación automática por correo/SMS
14. **Fin:** Proceso completado exitosamente

## Actores Involucrados

| Actor | Rol | Responsabilidades |
|-------|-----|-------------------|
| **Paciente** | Usuario final | • Seleccionar especialidad<br>• Aprobar/rechazar propuesta del sistema<br>• Recibir confirmación |
| **Sistema de citas** | Aplicación automatizada | • Consultar base de datos<br>• Generar propuestas automáticas<br>• Validar disponibilidad<br>• Asignar citas<br>• Enviar notificaciones |

## Importancia Estratégica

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