---
mode: "ask"
description: "Genera el archivo prompts.md con el registro completo de todos los prompts utilizados en el ejercicio"
---

# Prompt 09 — Generación del Archivo prompts.md

Eres un **Technical Writer** documentando el proceso de trabajo con IA para el ejercicio de diseño del sistema LTI.

## Tu Tarea

Genera el archivo `prompts.md` que debe acompañar al documento principal `LTI-[INICIALES].md`. Este archivo documenta **todos los prompts** que se utilizaron para generar el contenido del ejercicio.

## Estructura Requerida del archivo prompts.md

```markdown
# Prompts Utilizados — LTI ATS Design

> Registro completo de los prompts empleados para generar los artefactos de diseño del sistema LTI
> Herramienta: GitHub Copilot (Claude Sonnet)
> Fecha: [fecha]

---

## Índice de Prompts

| # | Artefacto | Descripción |
|---|---|---|
| P01 | Descripción del Software | Pitch, propuesta de valor y ventajas competitivas |
| P02 | Funciones Principales | Feature map con módulos y capacidades |
| P03 | Lean Canvas | Modelo de negocio con 9 bloques |
| P04 | Casos de Uso | 3 casos de uso con diagramas Mermaid |
| P05 | Modelo de Datos | Entidades, atributos y relaciones (erDiagram) |
| P06 | Diseño a Alto Nivel | Arquitectura + C4 Context + C4 Container |
| P07 | Diagrama C4 Profundidad | C4 Component del AI Screening Engine |

---

## P01 — Descripción del Software

[Texto completo del prompt utilizado]

---

## P02 — Funciones Principales

[Texto completo del prompt utilizado]

---

[... y así sucesivamente para cada prompt]
```

## Qué Incluir en Cada Entrada de Prompt

Para cada prompt, incluye:
1. **Número y título** del artefacto generado
2. **El texto completo del prompt** tal como fue enviado al asistente de IA
3. **Notas de iteración** (si el prompt fue refinado, indica qué cambió y por qué)
4. **Resultado obtenido** — Una frase describiendo si el output fue el esperado o requirió ajustes

## Formato del Registro de Iteraciones

Si un prompt requirió refinamiento, usar este formato:

```markdown
### Iteración 1 (prompt original)
[Texto del primer intento]

**Resultado**: El output no incluyó el diagrama Mermaid completo / faltaba la sección X

### Iteración 2 (prompt refinado)
[Texto del prompt refinado con los ajustes]

**Resultado**: Output correcto y completo ✅
```

## Nota de Transparencia

El archivo `prompts.md` es importante por dos razones:
1. **Reproducibilidad**: Permite que otros puedan regenerar los artefactos con el mismo nivel de calidad
2. **Aprendizaje**: Muestra el proceso iterativo real de trabajar con IA generativa en tareas de product management

## Instrucción de Uso

Completa los textos de cada prompt con los prompts **exactos** que utilizaste (los de los archivos `.prompt.md` de este proyecto, más cualquier ajuste que hayas realizado durante la conversación con el asistente de IA).

La longitud del `prompts.md` debería ser similar a la suma de los prompts individuales, más las notas de iteración. No hay un límite de longitud — lo importante es el registro completo y honesto.
