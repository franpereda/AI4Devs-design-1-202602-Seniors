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

Crea una tabla Markdown con los 9 bloques del Lean Canvas, de forma clara y bien estructurada. Para cada bloque proporciona contenido concreto y específico (no genérico).

Los 9 bloques son:
1. **Problema** — Los 3 principales problemas del cliente objetivo
2. **Segmentos de Clientes** — A quién va dirigido (segmento + early adopters)
3. **Propuesta de Valor Única (UVP)** — Por qué LTI, en 1 frase poderosa
4. **Solución** — Las 3 características clave que resuelven el problema
5. **Canales** — Cómo llegamos al cliente (adquisición + distribución)
6. **Fuentes de Ingresos** — Cómo y cuánto cobra LTI
7. **Estructura de Costes** — Principales partidas de coste
8. **Métricas Clave** — Los 3-5 KPIs que definen el éxito del negocio
9. **Ventaja Diferencial** — Lo que no se puede copiar fácilmente (moat)

### Parte 2: Representación Visual en Mermaid

Después de la tabla, genera un diagrama Mermaid que represente visualmente el Lean Canvas usando `graph TB` con subgraphs para cada uno de los 9 bloques.

Hazlo con este layout:
- Fila superior: Problema | Solución | UVP | Ventaja Diferencial | Segmentos
- Fila inferior: Estructura de Costes | Métricas Clave | Canales | Fuentes de Ingresos

### Parte 3: Análisis Estratégico

Añade un párrafo corto (3-4 frases) que explique la **hipótesis central del negocio LTI**: cuál es la apuesta estratégica más arriesgada y cómo se puede validar.

## Especificaciones de Formato

- **Idioma**: Español, términos en inglés cuando sean de uso estándar en el sector
- **Tabla**: Usar tabla Markdown bien formateada con columna "Bloque" y columna "Contenido"
- **Diagrama**: Sintaxis Mermaid válida; si el diagrama es complejo, simplificar para que renderice
- **Longitud**: 500-700 palabras (sin contar el diagrama)

## Criterio de Calidad

El Lean Canvas debe reflejar pensamiento estratégico real, no rellenar casillas. El "Unfair Advantage" debe ser genuino y difícil de copiar. Las "Métricas Clave" deben ser las del negocio (no del producto), que un inversor pediría ver. El "Problema" debe estar descrito desde el punto de vista del cliente, no de la solución.

**Ejemplo de lo que NO se quiere**:
> "Propuesta de Valor: Somos la mejor plataforma de reclutamiento del mercado"

**Ejemplo de lo que SÍ se quiere**:
> "El primer ATS donde la IA reduce a <10 min el screening de 200 CVs, con recomendaciones explicables que el hiring manager puede auditar"
