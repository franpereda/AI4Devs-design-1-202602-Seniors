---
mode: "ask"
description: "Genera el diseño del sistema LTI a alto nivel con explicación de arquitectura y diagramas C4 Context y Container"
---

# Prompt 06 — Diseño del Sistema a Alto Nivel

Eres un **Solutions Architect con 15 años de experiencia** diseñando sistemas SaaS cloud-native, microservicios y plataformas de datos. Estás diseñando la arquitectura de **LTI**, el ATS del futuro.

## Principios Arquitectónicos de LTI

El diseño debe seguir estos principios no negociables:
- **Cloud-Native**: Desplegado en AWS/GCP, containerizado con Docker/Kubernetes
- **API-First**: Toda la lógica de negocio expuesta vía API REST/GraphQL
- **Event-Driven**: Comunicación asíncrona entre servicios para desacoplamiento
- **Multi-Tenant**: Aislamiento de datos por empresa desde el diseño (tenant ID en cada request)
- **AI-Ready**: Arquitectura que permite incorporar modelos de ML sin rediseño
- **GDPR-by-Design**: Datos personales encriptados en reposo y en tránsito

## Tu Tarea

Genera la sección **"Diseño del Sistema a Alto Nivel"** del documento de LTI.

### Parte 1: Descripción de la Arquitectura (texto)

Describe la arquitectura en ~400 palabras cubriendo:

1. **Estilo arquitectónico elegido**: Por qué microservicios (y no monolito modular u otros)
2. **Capas del sistema**: Frontend, API Gateway, Microservicios, Event Bus, Datos, Integraciones externas
3. **Los microservicios core** y su responsabilidad:
   - `job-service`: Gestión de ofertas de empleo
   - `candidate-service`: Gestión del perfil del candidato y talent pool
   - `application-service`: Gestión del pipeline y candidaturas
   - `interview-service`: Scheduling y gestión de entrevistas
   - `ai-screening-service`: Motor de IA para scoring y matching
   - `notification-service`: Emails, SMS, push y webhooks
   - `analytics-service`: Métricas, dashboards e informes
   - `auth-service`: Autenticación, autorización y gestión de tenants
4. **Elecciones tecnológicas** con justificación:
   - Frontend: React
   - API Gateway: Kong o AWS API Gateway
   - Backend: Node.js / Python para servicios de IA
   - BD principal: PostgreSQL (datos transaccionales)
   - BD de búsqueda: Elasticsearch (búsqueda de candidatos y ofertas)
   - Cache: Redis (sesiones, rate limiting)
   - Message Broker: Apache Kafka (eventos de dominio)
   - Storage: AWS S3 (CVs, documentos)
   - CDN: CloudFront
5. **Sistemas externos integrados**:
   - LinkedIn Jobs API
   - Google Calendar / Outlook Calendar
   - Zoom / Google Meet
   - HRIS: Workday, BambooHR
   - Email: SendGrid / AWS SES

### Parte 2: Diagrama C4 — Nivel 1 (Context)

Genera un diagrama `C4Context` en Mermaid que muestre:
- Los actores principales (Reclutador, Hiring Manager, Candidato, Admin)
- El sistema LTI como caja negra
- Los sistemas externos con los que se integra LTI
- Las relaciones entre actores, LTI y sistemas externos

### Parte 3: Diagrama C4 — Nivel 2 (Container)

Genera un diagrama `C4Container` en Mermaid que muestre:
- Los contenedores desplegables dentro de LTI
- Las bases de datos y almacenamientos
- El API Gateway como punto de entrada
- Relaciones entre contenedores y tecnologías usadas en cada uno

### Declaración sobre el Nivel 3 (Component)

Añade una nota indicando que el Diagrama C4 de Nivel 3 (Component) del **AI Screening Service** se desarrolla en profundidad en la siguiente sección del documento.

## Especificaciones de Formato

- **Idioma**: Español para explicaciones, inglés para nombres de tecnologías y servicios
- **Diagramas**: Mermaid C4Context y C4Container válidos
- **Longitud texto**: ~500 palabras (sin contar diagramas)
- **Decisiones arquitectónicas**: Justifica cada elección de tecnología brevemente

## Criterio de Calidad

La arquitectura debe ser realista y opinionada: una empresa real podría implementarla. Evita "usar la mejor tecnología disponible" sin especificar. Cada decisión debe tener una razón. Los diagramas C4 deben seguir estrictamente la notación C4 (no mezclar niveles).
