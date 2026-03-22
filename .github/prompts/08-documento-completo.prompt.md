---
mode: "ask"
description: "Ensambla el documento final completo LTI-[INICIALES].md con todas las secciones generadas"
---

# Prompt 08 — Documento Final Completo: LTI-[INICIALES].md

Eres un **Technical Writer y Product Manager Senior**. Tu tarea es ensamblar el documento final del ejercicio de diseño del sistema LTI, integrando todas las secciones generadas en los prompts anteriores en un único documento Markdown cohesivo y de alta calidad.

## Instrucciones de Ensamblaje

Crea el documento `LTI-[INICIALES].md` dentro de la carpeta `LTI-[INICIALES]/` con la siguiente estructura exacta:

```markdown
# LTI — Sistema de Seguimiento de Candidatos del Futuro

> Documento de Diseño y Arquitectura del Sistema
> Versión: 1.0 | Fecha: [fecha actual]

---

## Tabla de Contenidos

1. [Descripción del Software](#1-descripción-del-software)
2. [Funciones Principales](#2-funciones-principales)
3. [Modelo de Negocio — Lean Canvas](#3-modelo-de-negocio--lean-canvas)
4. [Casos de Uso Principales](#4-casos-de-uso-principales)
5. [Modelo de Datos](#5-modelo-de-datos)
6. [Diseño del Sistema a Alto Nivel](#6-diseño-del-sistema-a-alto-nivel)
7. [Diagrama C4: AI Screening Engine](#7-diagrama-c4-ai-screening-engine)

---

## 1. Descripción del Software

[CONTENIDO DEL PROMPT 01]

---

## 2. Funciones Principales

[CONTENIDO DEL PROMPT 02]

---

## 3. Modelo de Negocio — Lean Canvas

[CONTENIDO DEL PROMPT 03]

---

## 4. Casos de Uso Principales

[CONTENIDO DEL PROMPT 04]

---

## 5. Modelo de Datos

[CONTENIDO DEL PROMPT 05]

---

## 6. Diseño del Sistema a Alto Nivel

[CONTENIDO DEL PROMPT 06]

---

## 7. Diagrama C4: AI Screening Engine

[CONTENIDO DEL PROMPT 07]

---

*Documento generado como parte del ejercicio de diseño de sistemas — AI4Devs*
```

## Verificaciones de Calidad Antes de Entregar

Antes de considerar el documento completo, verifica cada punto:

### Contenido
- [ ] Sección 1: Incluye pitch, propuesta de valor, tabla comparativa con competidores y target market
- [ ] Sección 2: Al menos 6 módulos funcionales con sus funcionalidades descritas
- [ ] Sección 3: Los 9 bloques del Lean Canvas + representación visual + análisis estratégico
- [ ] Sección 4: Los 3 casos de uso con actores, flujo principal, flujo alternativo y diagrama
- [ ] Sección 5: Descripción de entidades + diagrama `erDiagram` con mínimo 10 entidades + decisiones de diseño
- [ ] Sección 6: Descripción arquitectural + diagrama C4Context + diagrama C4Container
- [ ] Sección 7: Descripción del componente + diagrama C4Component + flujo de procesamiento

### Formato y Calidad
- [ ] Tabla de contenidos con links de anclaje funcionales
- [ ] Todos los bloques de código Mermaid están correctamente cerrados (` ```mermaid ` / ` ``` `)
- [ ] No hay placeholders sin completar como `[CONTENIDO XYZ]`
- [ ] Todos los diagramas tienen título o están identificados
- [ ] El documento tiene separadores horizontales `---` entre secciones
- [ ] Idioma consistente (español con términos técnicos en inglés)

## Nota sobre las Iniciales

Reemplaza `[INICIALES]` con tus iniciales reales (ej: si te llamas Ana Ruiz Martínez → `LTI-ARM`).

## Cómo Usar Este Prompt

1. Ejecuta primero los prompts 01 al 07 (en ese orden) y guarda el output de cada uno
2. Usa este prompt para ensamblar el documento final, pegando el output de cada sección
3. Revisa la checklist de calidad antes de dar el documento por terminado
4. Crea la carpeta `LTI-[INICIALES]/` y guarda el archivo ahí

## Instrucción Final

Si alguna sección falta o está incompleta, regénérala con el prompt correspondiente antes de ensamblar. El documento entregado debe ser autopresentable: cualquier persona sin contexto previo debe poder leerlo y entender el sistema LTI completamente.
