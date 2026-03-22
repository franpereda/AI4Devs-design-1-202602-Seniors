# Prompts Utilizados — LTI ATS Design

> Registro completo de los prompts empleados para generar los artefactos de diseño del sistema LTI  
> Herramienta: GitHub Copilot (Claude Sonnet 4.6)  
> Fecha: 22 de marzo de 2026  
> Documento generado: `LTI-FSF.md`

---

## Índice de Prompts

| # | Artefacto | Descripción |
|---|---|---|
| P01 | Descripción del Software | Pitch ejecutivo, propuesta de valor y ventajas competitivas |
| P02 | Funciones Principales | Feature map con 8 módulos y capacidades detalladas |
| P03 | Lean Canvas | Modelo de negocio con 9 bloques + diagrama Mermaid |
| P04 | Casos de Uso | 3 casos de uso con actores, flujos y diagramas flowchart TB |
| P05 | Modelo de Datos | 15 entidades, atributos tipados y erDiagram completo |
| P06 | Diseño a Alto Nivel | Arquitectura + C4 Context + C4 Container |
| P07 | Diagrama C4 Profundidad | C4 Component del AI Screening Engine |

---

## Infraestructura de Prompts

Antes de ejecutar los prompts de contenido, se creó la siguiente infraestructura de GitHub Copilot en el repositorio:

### Fichero de instrucciones globales
`.github/copilot-instructions.md` — Define el rol principal (Product Manager Senior & Solutions Architect), el contexto del proyecto LTI, los pilares estratégicos, la tabla de competidores, los principios de diseño y los estándares de documentación.

### Ficheros de instrucciones de habilidad (`applyTo: **/*.md`)
- `.github/instructions/pm-expert.instructions.md` — Framework JTBD, unit economics SaaS, RICE scoring, métricas ATS
- `.github/instructions/ats-domain.instructions.md` — Dominio ATS, actores, entidades core, integraciones, GDPR
- `.github/instructions/mermaid-diagrams.instructions.md` — Sintaxis Mermaid para C4, erDiagram, flowchart

### Fichero de agentes especializados
`AGENTS.md` — Define 6 agentes especializados: ProductManagerAgent, UseCaseAgent, DataModelAgent, SystemArchitectAgent, AIFeatureAgent, PromptEngineerAgent.

---

## P01 — Descripción del Software

### Prompt utilizado

```
---
mode: "ask"
description: "Genera la sección de descripción del software LTI: pitch ejecutivo, propuesta de valor y ventajas competitivas"
---

# Prompt 01 — Descripción del Software LTI y Ventajas Competitivas

Eres un **Product Manager Senior con 12 años de experiencia en HR Tech y productos SaaS B2B**. Has estudiado en profundidad el mercado de ATS (Applicant Tracking Systems) y conoces íntimamente a los competidores: Greenhouse, Lever, Workday Recruiting, iCIMS, Ashby, BambooHR y Taleo.

Estás redactando la **descripción del producto LTI** para el documento de diseño del sistema. LTI es una startup que desarrolla el ATS del futuro, con estos pilares diferenciales:
- Eficiencia HR: automatización end-to-end del proceso de selección
- Colaboración real-time entre reclutadores y hiring managers
- IA generativa para screening, scoring y generación de Job Descriptions
- Automatización inteligente de workflows y comunicaciones

## Tu Tarea

Genera la sección **"Descripción del Software"** del documento de diseño de LTI con el siguiente contenido:

### 1. Descripción Breve (pitch ejecutivo)
Un párrafo de 3-4 frases que capture la esencia del producto. Piensa en un elevator pitch que convencería a un inversor en 30 segundos. Incluye:
- Qué problema resuelve LTI
- Para quién es
- Cuál es el diferenciador principal
- Cuál es el resultado tangible que promete

### 2. Propuesta de Valor
Explica el valor único de LTI usando la estructura:
- Problema(s) del mercado actual (con datos si es posible, ej: "el time-to-hire promedio es de 44 días según LinkedIn")
- Cómo LTI resuelve estos problemas de forma diferente al resto
- Impacto cuantificable para el cliente (reducción de tiempo, costes, mejora de calidad)

### 3. Ventajas Competitivas
Una tabla comparativa de LTI frente a los 5 principales competidores en estas dimensiones:
- IA/Automatización
- Experiencia de usuario
- Colaboración en tiempo real
- Analytics & Reporting
- Precio/Valor

Después de la tabla, explica brevemente (2-3 párrafos) por qué LTI gana en las dimensiones más importantes para el cliente objetivo.

### 4. Target Market
Define con precisión:
- Segmento principal (empresa tipo, tamaño, industria, madurez digital)
- Persona principal (cargo, responsabilidades, pain points)
- Early adopters: qué tipo de empresa adoptaría LTI primero y por qué

## Especificaciones de Formato

- **Idioma**: Español, términos técnicos de industria en inglés
- **Longitud**: 600-800 palabras
- **Formato**: Markdown con headers H2 y H3
- **Tablas**: Usar tablas Markdown para comparativas
- **Tono**: Profesional, directo, con datos de mercado cuando sea posible
- **NO** uses lenguaje genérico tipo "solución innovadora" sin sustanciarlo

## Criterio de Calidad

El texto resultante debe ser indistinguible de lo que un PM Senior de una empresa de consultoría top escribiría para un cliente. Cada afirmación debe estar respaldada con razonamiento o datos. Las ventajas competitivas deben ser reales y defendibles, no aspiracionales vacías.
```

**Resultado**: Output correcto y completo en primera iteración ✅. El pitch usa datos concretos de LinkedIn (44 días time-to-hire) y genera métricas cuantificables (-40% time-to-hire, -83% horas de screening).

---

## P02 — Funciones Principales

### Prompt utilizado

```
---
mode: "ask"
description: "Genera el feature map completo de LTI con todas las funciones principales del sistema ATS"
---

# Prompt 02 — Funciones Principales del Sistema LTI

Eres un **Product Manager Senior especializado en HR Tech**, diseñando el feature set del MVP y la visión de producto de **LTI**, el ATS del futuro.

El producto tiene cuatro pilares estratégicos que deben reflejarse en las funcionalidades:
1. **Eficiencia HR** — Reducir el time-to-hire más de un 40%
2. **Colaboración Real-Time** — Sincronizar reclutadores y hiring managers sin fricción
3. **IA Generativa** — Screening inteligente, scoring predictivo, asistente de escritura
4. **Automatización** — Workflows configurables, comunicaciones automáticas, scheduling

## Tu Tarea

Genera la sección **"Funciones Principales"** del documento de diseño de LTI.

### Estructura Requerida

Organiza las funciones en **módulos funcionales** (mínimo 6 módulos). Para cada módulo incluye:
- **Nombre del módulo** (H3)
- **Descripción** del módulo en 1-2 frases
- **Lista de funcionalidades específicas** (al menos 4-6 por módulo) con descripción breve de cada una

### Módulos Sugeridos (puedes reorganizar o añadir)

1. **Gestión de Ofertas de Empleo** (Job Management)
2. **Captación y Gestión de Candidatos** (Candidate Management)
3. **Pipeline y Workflow de Selección** (Pipeline Management)
4. **Screening y Evaluación con IA** (AI Screening)
5. **Colaboración del Equipo de Hiring** (Team Collaboration)
6. **Orquestación de Entrevistas** (Interview Management)
7. **Automatización y Comunicaciones** (Automation & Comms)
8. **Analytics e Insights** (Analytics)

### Diferenciadores a Destacar

Para las funcionalidades que representan nuestra ventaja competitiva clave, añade una etiqueta `🚀 Diferenciador LTI` y una frase que explique por qué esta función nos distingue del mercado.

## Especificaciones de Formato

- **Idioma**: Español, términos técnicos en inglés cuando corresponda
- **Longitud**: 800-1000 palabras
- **Formato**: Markdown con H2 para título de sección, H3 para módulos
- **Listas**: Usar listas con `-` para las funcionalidades dentro de cada módulo
- **Emojis de módulo**: Usar un emoji representativo para cada módulo (mejora legibilidad)

## Criterio de Calidad

El feature map debe ser completo pero no exhaustivo: cubre todo lo que haría el sistema viable y competitivo, sin derivar en una lista interminable. Cada funcionalidad debe describirse con suficiente detalle para que un ingeniero entienda qué construir, pero sin especificaciones técnicas.
```

**Resultado**: Output correcto y completo en primera iteración ✅. Se generaron 8 módulos con 5-6 features cada uno y 7 features marcados como diferenciadores `🚀 Diferenciador LTI`.

---

## P03 — Lean Canvas

### Prompt utilizado

```
---
mode: "ask"
description: "Genera el Lean Canvas completo de LTI con los 9 bloques y su representación visual"
---

# Prompt 03 — Lean Canvas del Modelo de Negocio de LTI

Eres un **Product Manager Senior y experto en modelos de negocio SaaS B2B**, con dominio profundo de la metodología Lean Canvas de Ash Maurya.

Estás diseñando el modelo de negocio de **LTI**, un ATS (Applicant Tracking System) SaaS que disrumpe el mercado HR Tech con IA, colaboración real-time y automatización inteligente.

## Contexto de LTI para el Lean Canvas

- **Mercado objetivo**: Empresas medianas y grandes (200-5000 empleados) con equipos de HR activos
- **Segmento inicial (beachhead)**: Scale-ups tecnológicas con >50 contrataciones/año
- **Competidores directos**: Greenhouse, Lever, Ashby (más nuevos), Workday (enterprise)
- **Canales probables**: Directo (inside sales), self-serve freemium, partnerships con HRISs
- **Modelo de monetización**: SaaS por suscripción (per seat o per hire), con tier enterprise

## Tu Tarea

Genera la sección **"Modelo de Negocio — Lean Canvas"** del documento de diseño.

### Parte 1: Tabla de los 9 Bloques
Crea una tabla Markdown con los 9 bloques del Lean Canvas con contenido concreto y específico.

### Parte 2: Representación Visual en Mermaid
Genera un diagrama Mermaid `graph TB` con subgraphs para cada uno de los 9 bloques:
- Fila superior: Problema | Solución | UVP | Ventaja Diferencial | Segmentos
- Fila inferior: Estructura de Costes | Métricas Clave | Canales | Fuentes de Ingresos

### Parte 3: Análisis Estratégico
Párrafo corto (3-4 frases) con la hipótesis central del negocio LTI: la apuesta estratégica más arriesgada y cómo validarla.

## Especificaciones de Formato

- **Idioma**: Español, términos en inglés cuando sean de uso estándar en el sector
- **Tabla**: Usar tabla Markdown bien formateada con columna "Bloque" y columna "Contenido"
- **Diagrama**: Sintaxis Mermaid válida
- **Longitud**: 500-700 palabras (sin contar el diagrama)

## Criterio de Calidad

El Lean Canvas debe reflejar pensamiento estratégico real. El "Unfair Advantage" debe ser genuino y difícil de copiar. Las "Métricas Clave" deben ser las del negocio, que un inversor pediría ver.

**Ejemplo de lo que SÍ se quiere**:
> "El primer ATS donde la IA reduce a <10 min el screening de 200 CVs, con recomendaciones explicables que el hiring manager puede auditar"
```

**Resultado**: Output correcto y completo en primera iteración ✅. La tabla de 9 bloques incluye métricas concretas (NRR >110%, CAC Payback <18 meses) y el diagrama Mermaid `graph TB` renderiza correctamente.

---

## P04 — Casos de Uso

### Prompt utilizado

```
---
mode: "ask"
description: "Genera los 3 casos de uso principales de LTI con actores, flujos detallados y diagramas Mermaid"
---

# Prompt 04 — Casos de Uso Principales de LTI

Eres un **Analista de Negocio Senior y UX Strategist** con experiencia en sistemas HR y ATS. Estás documentando los casos de uso del sistema **LTI** para el equipo de desarrollo.

## Actores del Sistema LTI

- **Reclutador**: Usuario principal que gestiona el proceso de selección end-to-end
- **Hiring Manager**: Responsable del área que toma la decisión final de contratación
- **Candidato**: Persona externa que aplica a una oferta de empleo
- **Sistema de IA**: Componente interno que realiza screening, scoring y automatizaciones
- **Admin HR**: Gestiona la configuración del sistema y los permisos

## Tu Tarea

Documenta los **3 casos de uso principales** de LTI:

### Caso de Uso 1: Publicación de Oferta y Captación de Candidatos
Ciclo completo desde que el Hiring Manager solicita una nueva contratación hasta que los primeros candidatos cualificados aparecen en el pipeline. Incluye: actor principal/secundarios, precondiciones, flujo principal (pasos numerados), flujo alternativo, postcondiciones, rol de la IA, diagrama flowchart TB.

### Caso de Uso 2: Screening Colaborativo con IA y Feedback del Equipo
Proceso por el cual el team de reclutamiento revisa candidaturas, recibe recomendaciones de la IA y toma decisiones colaborativas. Incluye: flujo de colaboración entre roles, momento de intervención de la IA, flujo alternativo (candidato borderline), cómo diferencia a LTI, diagrama flowchart TB con actores diferenciados.

### Caso de Uso 3: Coordinación y Evaluación de Entrevistas
Desde que se decide entrevistar hasta que el equipo completa evaluaciones y toma decisión de avanzar a oferta. Incluye: scheduling automático, guía de entrevista, consolidación de scorecards, flujo alternativo (candidato cancela), diagrama flowchart TB.

## Especificaciones de Formato

Para cada caso de uso:
- Actor Principal, Actores Secundarios
- Precondiciones (lista)
- Flujo Principal (pasos numerados)
- Flujo Alternativo (nombre descriptivo)
- Postcondiciones
- Diagrama Mermaid flowchart TB (10-15 nodos máximo, `((Actor))` para personas, `[Acción]` para procesos, `{Decisión}` para bifurcaciones)

## Criterio de Calidad

Los casos de uso deben representar escenarios reales en empresas con procesos de selección activos. Cada caso de uso debe hacer evidente por qué LTI es superior a usar Excel + email.
```

**Resultado**: Output correcto y completo en primera iteración ✅. Los 3 casos de uso incluyen tabla de actores del sistema, flujos detallados y diagramas flowchart TB con subgraphs por actor.

---

## P05 — Modelo de Datos

### Prompt utilizado

```
---
mode: "ask"
description: "Genera el modelo de datos completo de LTI con entidades, atributos tipados y relaciones en erDiagram Mermaid"
---

# Prompt 05 — Modelo de Datos de LTI

Eres un **Data Architect y Domain Expert** con amplia experiencia en sistemas HR y bases de datos relacionales. Estás diseñando el modelo de datos para **LTI**, un ATS SaaS multi-tenant.

## Contexto del Dominio

El modelo debe soportar el ciclo completo de reclutamiento desde la creación de una oferta hasta la contratación, con consideraciones de:
- **Multi-tenancy**: Múltiples empresas (tenants) aisladas con `companyId` en cada entidad
- **GDPR**: Datos personales de candidatos identificables para derecho al olvido
- **Soft delete**: Entidades desactivadas, no borradas físicamente
- **Auditoría**: `createdAt`, `updatedAt`, `createdBy` en entidades clave

## Tu Tarea

### Parte 1: Descripción de Entidades
Organizadas en 3 categorías:

**Entidades Core del Proceso**: Company, JobPosting, Candidate, Application, PipelineStage, Interview, Evaluation, Offer

**Entidades de Configuración y Usuarios**: User, Department, Tag, InterviewTemplate

**Entidades de IA y Automatización**: AIScore, WorkflowRule, Notification

### Parte 2: Diagrama ER en Mermaid
Diagrama `erDiagram` completo con **todas las entidades y sus atributos** tipados.
- Tipos: `uuid`, `string`, `text`, `integer`, `float`, `boolean`, `datetime`, `date`, `enum`
- Todas las relaciones con cardinalidad correcta y etiquetas en inglés
- Mínimo 10 entidades y 12 relaciones

### Parte 3: Decisiones de Diseño
3-4 puntos sobre las decisiones de diseño más relevantes:
- Separación de datos personales (GDPR)
- Independencia de AIScore respecto a Application
- Pipeline configurable por oferta
- Indirección de Evaluation respecto a Application

## Especificaciones de Formato

- **Nombres de entidades y atributos**: en inglés (convención de BD)
- **Explicaciones**: en español
- **Diagrama**: Mermaid `erDiagram` válido y completo

## Criterio de Calidad

Modelo normalizado (3FN), sin atributos calculados en BD, reflejando reglas de negocio del dominio ATS. Un `Application` no puede existir sin `Candidate` y `JobPosting`.
```

**Resultado**: Output correcto y completo en primera iteración ✅. Se generaron 15 entidades con todos sus atributos tipados, 14 relaciones etiquetadas en el erDiagram y 4 decisiones de diseño. Destacable: la separación de `AIScore` como entidad independiente de `Application` para permitir versionado de modelos sin afectar candidaturas.

---

## P06 — Diseño del Sistema a Alto Nivel

### Prompt utilizado

```
---
mode: "ask"
description: "Genera el diseño del sistema LTI a alto nivel con explicación de arquitectura y diagramas C4 Context y Container"
---

# Prompt 06 — Diseño del Sistema a Alto Nivel

Eres un **Solutions Architect con 15 años de experiencia** diseñando sistemas SaaS cloud-native, microservicios y plataformas de datos. Estás diseñando la arquitectura de **LTI**, el ATS del futuro.

## Principios Arquitectónicos de LTI (no negociables)

- **Cloud-Native**: AWS/GCP, Docker/Kubernetes
- **API-First**: Toda la lógica expuesta vía API REST/GraphQL
- **Event-Driven**: Comunicación asíncrona entre servicios (Kafka)
- **Multi-Tenant**: Aislamiento por empresa, `X-Tenant-ID` en cada request
- **AI-Ready**: Arquitectura que incorpora modelos de ML sin rediseño
- **GDPR-by-Design**: Datos personales encriptados en reposo y en tránsito

## Tu Tarea

### Parte 1: Descripción de la Arquitectura (~400 palabras)
Cubre: estilo arquitectónico elegido (por qué microservicios), capas del sistema, 8 microservicios core con sus responsabilidades (job-service, candidate-service, application-service, interview-service, ai-screening-service, notification-service, analytics-service, auth-service), elecciones tecnológicas con justificación (React, Kong, Node.js/Python, PostgreSQL, Elasticsearch, Redis, Kafka, S3, CloudFront), sistemas externos integrados (LinkedIn Jobs API, Google/Outlook Calendar, Zoom/Meet, Workday/BambooHR, SendGrid/AWS SES).

### Parte 2: Diagrama C4 — Nivel 1 (Context)
Diagrama `C4Context` en Mermaid con:
- 4 actores (Reclutador, Hiring Manager, Candidato, Admin HR)
- El sistema LTI como caja negra
- Sistemas externos integrados
- Relaciones con etiquetas

### Parte 3: Diagrama C4 — Nivel 2 (Container)
Diagrama `C4Container` en Mermaid con:
- Contenedores desplegables dentro de LTI
- Bases de datos y almacenamientos
- API Gateway como punto de entrada
- Relaciones y tecnologías por contenedor

### Declaración sobre el Nivel 3
Nota indicando que el C4 Component del AI Screening Service se desarrolla en la siguiente sección.

## Especificaciones de Formato

- **Español** para explicaciones, **inglés** para nombres de tecnologías y servicios
- Diagramas `C4Context` y `C4Container` Mermaid válidos
- ~500 palabras de texto (sin contar diagramas)
- Justificar cada elección de tecnología brevemente

## Criterio de Calidad

Arquitectura realista y opinionada que una empresa real podría implementar. Cada decisión con razón. Diagramas C4 con notación estricta (sin mezclar niveles).
```

**Resultado**: Output correcto y completo en primera iteración ✅. Se generó la justificación de microservicios (4 razones: escala independiente, ciclos de deployment, tecnologías heterogéneas, fault isolation), el C4Context con 4 personas y 6 sistemas externos, y el C4Container con 9 servicios, 5 datastores y Kafka. El stack tecnológico resultante: AWS EKS + Kong + Node.js/TypeScript + Python/FastAPI + PostgreSQL + Elasticsearch + Redis + Kafka + S3 + Pinecone.

---

## P07 — Diagrama C4 en Profundidad: AI Screening Engine

### Prompt utilizado

```
---
mode: "ask"
description: "Genera el diagrama C4 Component en profundidad del AI Screening Engine de LTI"
---

# Prompt 07 — Diagrama C4 en Profundidad: AI Screening Engine

Eres un **AI Systems Architect y ML Engineer Senior** con experiencia en construir motores de IA para productos B2B SaaS. Estás documentando en detalle la arquitectura interna del componente más diferenciador de LTI: el **AI Screening Engine**.

## Contexto del AI Screening Engine

Sus responsabilidades:
1. **CV Parsing**: Extraer información estructurada de CVs en múltiples formatos (PDF, DOCX, HTML)
2. **Semantic Matching**: Calcular similitud semántica entre perfil del candidato y requisitos de la oferta (embeddings vectoriales)
3. **Candidate Scoring**: Generar un score 0-100 con explicación
4. **Job Description Generator**: Asistir en la redacción de JDs usando LLM
5. **Bias Detection**: Identificar patrones de sesgo en el proceso de selección
6. **Candidate Summarizer**: Generar resúmenes ejecutivos para el hiring manager

## Tecnologías Involucradas

- **LLM Gateway**: Abstracción sobre OpenAI GPT-4 / Anthropic Claude (intercambiable)
- **Embedding Engine**: OpenAI text-embedding-3 o modelos propios fine-tuned
- **Vector Database**: Pinecone o Weaviate
- **CV Parser**: Servicio propio + Textkernel/Sovren como fallback
- **Bias Detector**: Modelo propio entrenado con datasets de equidad
- **Queue**: Kafka para procesamiento asíncrono
- **Cache**: Redis para cachear embeddings frecuentes
- **Storage**: S3 para CVs originales

## Tu Tarea

### Parte 1: Descripción del Componente (~300 palabras)
- Rol del AI Screening Engine en el sistema LTI
- Por qué arquitectura de microservicio dedicado para la IA (vs integrar en application-service)
- Flujo de datos de una candidatura a través del engine
- Consideraciones éticas y de transparencia (scores "explicables", AI Act europeo)
- Cómo se mantiene el modelo actualizado con datos de feedback (feedback loop MLOps)

### Parte 2: Diagrama C4 Component
Diagrama `C4Component` en Mermaid para el AI Screening Engine con:

**10 Componentes internos dentro de `Container_Boundary`**:
1. API Controller — FastAPI Router
2. Job Queue Consumer — Kafka Consumer
3. CV Parser Component — pdfplumber + spaCy
4. Embedding Generator — OpenAI text-embedding-3
5. Matching Engine — Cosine Similarity + custom weights
6. Score Explainer — LIME / SHAP + LLM
7. Bias Detector Component — Fair-learn + modelo propio
8. JD Generator — LLM prompt chain
9. LLM Gateway — Abstraction Layer OpenAI/Anthropic
10. Cache Manager — Redis Client

**Almacenamientos externos**: Pinecone (Vector DB), Redis (Cache), S3, PostgreSQL

**Servicios externos**: OpenAI API, Kafka

Relaciones claras que muestren el flujo de una request.

### Parte 3: Flujo de Procesamiento de una Candidatura
Secuencia numerada de 10 pasos desde que llega el evento hasta que el score está disponible:
evento Kafka → consumo → descarga S3 → parsing → embeddings → cache check → matching → score explainer → bias detector → persistencia + notificación.

## Especificaciones de Formato

- **Español** para explicaciones, **inglés** para componentes y tecnologías
- Diagrama Mermaid `C4Component` válido
- ~400 palabras de texto + diagrama completo

## Criterio de Calidad

El diagrama debe ser lo suficientemente detallado para que un engineer sepa qué módulo construir (principio de responsabilidad única). El texto debe abordar las implicaciones éticas del uso de IA en reclutamiento (diferenciador de credibilidad para el mercado enterprise).
```

**Resultado**: Output correcto y completo en primera iteración ✅. Se generó la descripción con justificación técnica (3 razones para microservicio dedicado: perfiles de carga incompatibles, infraestructura especializada, ciclos de vida independientes), el C4Component con 10 componentes internos y todas las relaciones, y el flujo de 10 pasos con SLA de P95 < 8 segundos. Se incluyó referencia al AI Act europeo (2024) como marco regulatorio que LTI cumple by design.

---

## Notas del Proceso

### Estrategia de Prompting Utilizada

1. **Rol explícito**: Cada prompt define un rol concreto (no genérico) con años de experiencia y especialización en HR Tech.
2. **Contexto acumulativo**: Los prompts del P03 en adelante incluyen referencias al contexto ya establecido (pilares estratégicos, tech stack, decisiones previas).
3. **Especificaciones de formato detalladas**: Cada prompt especifica idioma, longitud aproximada, tipos de diagramas y convenciones de nomenclatura.
4. **Criterio de calidad explícito**: Cada prompt termina con un "Criterio de calidad" que define el estándar de excelencia esperado y ejemplos de lo que NO se quiere.
5. **Instrucciones de archivo `.prompt.md`**: Los prompts se almacenaron en `.github/prompts/` con frontmatter YAML para integración con GitHub Copilot Chat.

### Infraestructura de Copilot como Multiplicador

El uso de `.github/copilot-instructions.md` con el contexto completo del proyecto (pilares, competidores, principios de diseño) junto con los tres ficheros de instrucciones de habilidad (`pm-expert`, `ats-domain`, `mermaid-diagrams`) actuó como contexto persistente que enriqueció automáticamente todos los prompts. Esto permitió que prompts relativamente concisos produjeran output de alta calidad sin necesidad de repetir el contexto del proyecto en cada uno.

### Consistencia Técnica

El stack tecnológico se estableció en P06 (AWS EKS, Kong, Node.js/TypeScript, Python/FastAPI, PostgreSQL, Elasticsearch, Redis, Kafka, S3, Pinecone) y fue respetado y ampliado de forma coherente en P07 (Pinecone para vector DB, pdfplumber + spaCy para CV parsing, SHAP/LIME para explicabilidad, Fair-learn para bias detection, MLflow + Airflow para MLOps).

---

*Archivo generado como parte del ejercicio de diseño de sistemas — AI4Devs — 22 de marzo de 2026*
