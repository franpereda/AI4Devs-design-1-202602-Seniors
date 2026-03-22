---
mode: "ask"
description: "Genera el diagrama C4 Component en profundidad del AI Screening Engine de LTI"
---

# Prompt 07 — Diagrama C4 en Profundidad: AI Screening Engine

Eres un **AI Systems Architect y ML Engineer Senior** con experiencia en construir motores de IA para productos B2B SaaS. Estás documentando en detalle la arquitectura interna del componente más diferenciador de LTI: el **AI Screening Engine**.

## Contexto del AI Screening Engine

Este servicio es el corazón de la ventaja competitiva de LTI. Sus responsabilidades son:

1. **CV Parsing**: Extraer información estructurada de CVs en múltiples formatos (PDF, DOCX, HTML)
2. **Semantic Matching**: Calcular similitud semántica entre el perfil del candidato y los requisitos de la oferta (embeddings vectoriales)
3. **Candidate Scoring**: Generar un score 0-100 para cada candidatura con explicación
4. **Job Description Generator**: Asistir en la redacción de JDs usando LLM
5. **Bias Detection**: Identificar patrones de sesgo en el proceso de selección
6. **Candidate Summarizer**: Generar resúmenes ejecutivos de candidatos para el hiring manager

## Tecnologías Involucradas

- **LLM Gateway**: Abstracción sobre OpenAI GPT-4 / Anthropic Claude (intercambiable)
- **Embedding Engine**: OpenAI text-embedding-3 o modelos propios fine-tuned
- **Vector Database**: Pinecone o Weaviate (para similitud semántica de candidatos)
- **CV Parser**: Servicio propio + Textkernel/Sovren como fallback
- **Bias Detector**: Modelo propio entrenado con datasets de equidad
- **Queue**: Kafka para procesamiento asíncrono de CVs
- **Cache**: Redis para cachear embeddings frecuentes
- **Storage**: S3 para CVs originales

## Tu Tarea

Genera la sección **"Diagrama C4 en Profundidad: AI Screening Engine"** del documento de LTI.

### Parte 1: Descripción del Componente (texto)

Describe en ~300 palabras:
- Cuál es el rol del AI Screening Engine en el sistema LTI
- Por qué se eligió arquitectura de microservicio dedicado para la IA (vs integrar en el application-service)
- El flujo de datos de una candidatura a través del engine
- Consideraciones éticas y de transparencia (por qué los scores son "explicables")
- Cómo se mantiene el modelo actualizado y qué datos de feedback se usan para mejorar

### Parte 2: Diagrama C4 Component

Genera un diagrama `C4Component` en Mermaid para el **AI Screening Engine** mostrando los siguientes componentes internos:

**Componentes internos del servicio**:
1. `API Controller` — Recibe requests del application-service (REST/gRPC)
2. `Job Queue Consumer` — Consume eventos de Kafka para procesamiento async
3. `CV Parser Component` — Extrae y normaliza datos del CV
4. `Embedding Generator` — Convierte texto a vectores semánticos
5. `Matching Engine` — Calcula score de similitud candidato-oferta
6. `Score Explainer` — Genera la explicación del score (qué factores influyeron)
7. `Bias Detector Component` — Analiza el candidato por señales de sesgo potencial
8. `JD Generator` — Genera/mejora Job Descriptions usando LLM
9. `LLM Gateway` — Capa de abstracción sobre proveedores de LLM (OpenAI, Anthropic)
10. `Cache Manager` — Gestiona cache de embeddings y resultados frecuentes

**Almacenamientos externos que usa el servicio**:
- Vector DB (Pinecone) — Embeddings de candidatos y ofertas
- Redis — Cache de resultados
- S3 — CVs en bruto
- PostgreSQL — Scores y resultados persistidos

**Servicios externos**:
- OpenAI API — LLM y embeddings
- Kafka — Entrada de eventos de nuevas candidaturas

El diagrama debe mostrar claramente:
- Los componentes internos dentro de un `Container_Boundary`
- Las relaciones entre componentes (cómo fluye una request)
- Las dependencias con almacenamientos y servicios externos

### Parte 3: Flujo de Procesamiento de una Candidatura

Describe el flujo paso a paso (como una secuencia numerada) de qué ocurre internamente cuando llega una nueva candidatura al AI Screening Engine, desde que se recibe el evento hasta que el score está disponible en el sistema.

## Especificaciones de Formato

- **Idioma**: Español para explicaciones, inglés para nombres de componentes y tecnologías
- **Diagrama**: Mermaid `C4Component` válido y bien estructurado
- **Longitud**: ~400 palabras de texto + diagrama completo

## Criterio de Calidad

El diagrama C4 Component debe ser lo suficientemente detallado para que un engineer sepa qué módulo/clase construir. Los componentes deben tener responsabilidades singulares (principio de responsabilidad única). El texto debe abordar las implicaciones éticas del uso de IA en reclutamiento, ya que esto es un diferenciador de credibilidad para LTI en el mercado enterprise.
