---
mode: "ask"
description: "Genera los 3 casos de uso principales de LTI con actores, flujos detallados y diagramas Mermaid"
---

# Prompt 04 — Casos de Uso Principales de LTI

Eres un **Analista de Negocio Senior y UX Strategist** con experiencia en sistemas HR y ATS. Estás documentando los casos de uso del sistema **LTI** para el equipo de desarrollo.

## Actores del Sistema LTI

Define los siguientes actores antes de los casos de uso:
- **Reclutador**: Usuario principal que gestiona el proceso de selección end-to-end
- **Hiring Manager**: Responsable del área que toma la decisión final de contratación
- **Candidato**: Persona externa que aplica a una oferta de empleo
- **Sistema de IA**: Componente interno que realiza screening, scoring y automatizaciones
- **Admin HR**: Gestiona la configuración del sistema y los permisos

## Tu Tarea

Documenta los **3 casos de uso principales** de LTI. Estos deben ser los más representativos del valor diferencial del sistema.

### Caso de Uso 1: Publicación de Oferta y Captación de Candidatos

**Descripción**: Cubre el ciclo completo desde que el Hiring Manager solicita una nueva contratación hasta que los primeros candidatos cualificados aparecen en el pipeline.

**Elementos a incluir**:
- Actor principal y actores secundarios
- Precondiciones
- Flujo principal (pasos numerados)
- Flujos alternativos (al menos 1)
- Postcondiciones / Resultado
- Nota sobre el rol de la IA en este caso de uso

**Diagrama**: Flowchart TB en Mermaid mostrando el flujo completo con decisiones.

---

### Caso de Uso 2: Screening Colaborativo con IA y Feedback del Equipo

**Descripción**: El proceso por el cual el team de reclutamiento (Reclutador + Hiring Manager) revisa candidaturas, recibe recomendaciones de la IA y toma decisiones colaborativas sobre a quién avanzar en el pipeline.

**Elementos a incluir**:
- Actor principal y actores secundarios
- Precondiciones
- Flujo principal mostrando la colaboración entre roles
- El momento de intervención de la IA y cómo el humano valida/rechaza su recomendación
- Flujo alternativo (candidato borderline que requiere discusión)
- Postcondiciones
- Cómo este caso de uso diferencia a LTI de sus competidores

**Diagrama**: Flowchart TB con actores diferenciados y punto de decisión colaborativa.

---

### Caso de Uso 3: Coordinación y Evaluación de Entrevistas

**Descripción**: Desde que se decide entrevistar a un candidato hasta que el equipo completa las evaluaciones y toma la decisión de avanzar a oferta o descartar.

**Elementos a incluir**:
- Actor principal y actores secundarios (reclutador, entrevistadores, candidato)
- Precondiciones
- Flujo de scheduling automático con candidato
- Flujo de la entrevista (guía, notas, scorecard)
- Proceso de consolidación de evaluaciones del panel
- Decisión final y comunicación al candidato
- Postcondiciones
- Flujo alternativo: candidato cancela / no aparece

**Diagrama**: Flowchart TB mostrando la secuencia temporal y los actores involucrados.

---

## Especificaciones de Formato

### Para cada caso de uso:
```markdown
### Caso de Uso N: [Nombre]

**Actor Principal**: [rol]
**Actores Secundarios**: [roles]
**Precondiciones**: 
- [condición 1]
- [condición 2]

**Flujo Principal**:
1. [paso 1]
2. [paso 2]
...

**Flujo Alternativo A — [nombre]**:
1. [paso alternativo]
...

**Postcondiciones**:
- [resultado 1]

#### Diagrama

```mermaid
flowchart TB
    ...
```
```

### Notas de Diagrama Mermaid
- Usa formas de nodo apropiadas: `((Actor))` para personas, `[Acción]` para procesos, `{Decisión}` para bifurcaciones
- Diferencia visualmente los actores usando `style` o subgraphs
- El diagrama debe ser legible con 10-15 nodos máximo

## Criterio de Calidad

Los casos de uso deben representar escenarios reales que ocurren en empresas con procesos de selección activos. El flujo debe ser lo suficientemente detallado para guiar el desarrollo, pero no tan granular como para especificar UI. Cada caso de uso debe hacer evidente por qué LTI es superior a usar Excel + email.
