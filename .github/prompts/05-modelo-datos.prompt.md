---
mode: "ask"
description: "Genera el modelo de datos completo de LTI con entidades, atributos tipados y relaciones en erDiagram Mermaid"
---

# Prompt 05 — Modelo de Datos de LTI

Eres un **Data Architect y Domain Expert** con amplia experiencia en sistemas HR y bases de datos relacionales. Estás diseñando el modelo de datos para **LTI**, un ATS SaaS multi-tenant.

## Contexto del Dominio

El modelo debe soportar el ciclo completo de reclutamiento:
1. Una empresa configura su cuenta y equipos
2. Los reclutadores crean ofertas de trabajo
3. Los candidatos aplican a las ofertas
4. Las candidaturas avanzan por un pipeline configurable
5. Se coordinan y evalúan entrevistas
6. Se genera una oferta de trabajo al candidato seleccionado
7. El sistema mantiene un talent pool para futuras posiciones

## Consideraciones Especiales

- **Multi-tenancy**: El modelo debe soportar múltiples empresas (tenants) aisladas
- **GDPR**: Los datos personales de candidatos deben ser identificables para derecho al olvido
- **Soft delete**: Las entidades no se borran físicamente, se desactivan
- **Auditoría**: Las entidades clave deben tener `createdAt`, `updatedAt`, `createdBy`

## Tu Tarea

Genera la sección **"Modelo de Datos"** del documento de diseño de LTI.

### Parte 1: Descripción de Entidades

Para cada entidad, describe en 1-2 frases su propósito y rol en el dominio. Organiza las entidades en categorías:

**Entidades Core del Proceso**:
- `Company` — Tenant/empresa que usa LTI
- `JobPosting` — Oferta de empleo publicada
- `Candidate` — Persona candidata (con datos personales separables)
- `Application` — Candidatura de un candidato a una oferta
- `PipelineStage` — Etapa del proceso de selección
- `Interview` — Entrevista programada
- `Evaluation` — Evaluación/scorecard de una entrevista
- `Offer` — Oferta formal de trabajo al candidato seleccionado

**Entidades de Configuración y Usuarios**:
- `User` — Usuario del sistema (reclutador, hiring manager, admin)
- `Department` — Departamento dentro de la empresa
- `Tag` — Etiqueta para clasificar candidatos
- `InterviewTemplate` — Plantilla de guía de entrevista

**Entidades de IA y Automatización**:
- `AIScore` — Score de matching generado por IA para una candidatura
- `WorkflowRule` — Regla de automatización del pipeline
- `Notification` — Notificación enviada a usuario o candidato

### Parte 2: Diagrama ER en Mermaid

Genera un diagrama `erDiagram` completo con **todas las entidades y sus atributos**.

Requisitos del diagrama:
- Incluir **todos los atributos** de cada entidad con su **tipo de dato**
- Usar tipos: `uuid`, `string`, `text`, `integer`, `float`, `boolean`, `datetime`, `date`, `enum`
- Definir todas las **relaciones** con la cardinalidad correcta
- Las relaciones deben tener etiquetas descriptivas en inglés

Ejemplo de formato para los atributos:
```
JobPosting {
    uuid id
    uuid companyId
    string title
    text description
    enum status "draft|open|paused|closed"
    string location
    boolean isRemote
    integer minSalary
    integer maxSalary
    datetime publishedAt
    datetime createdAt
    datetime updatedAt
    uuid createdBy
}
```

### Parte 3: Decisiones de Diseño

Después del diagrama, explica en 3-4 puntos las decisiones de diseño más relevantes:
- Por qué se separaron ciertos datos (ej: datos personales GDPR)
- Por qué se eligió determinada cardinalidad en relaciones clave
- Cómo el modelo soporta la configurabilidad del pipeline

## Especificaciones de Formato

- **Idioma**: Nombres de entidades y atributos en inglés (convención de BD), explicaciones en español
- **Diagrama**: Mermaid `erDiagram` válido y completo
- **Mínimo de entidades**: 10 entidades en el diagrama
- **Mínimo de relaciones**: 12 relaciones con cardinalidad correcta

## Criterio de Calidad

El modelo debe ser normalizado (3FN al menos para datos transaccionales), evitar atributos calculados en la BD (ej: no guardar `totalApplications` en `JobPosting`), y reflejar las reglas de negocio del dominio ATS (ej: un `Application` no puede existir sin `Candidate` y `JobPosting`).
