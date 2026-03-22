---
applyTo: "**/*.md"
---

# Instrucciones: Diagramas Mermaid para Documentación de Producto

## Principios Generales

1. **Siempre usar sintaxis Mermaid válida** — Se renderiza en GitHub, GitLab y VS Code
2. **Abre con el tipo de diagrama** en la primera línea del bloque de código
3. **Añade `title`** cuando el tipo de diagrama lo soporta
4. **Mantén los nodos legibles** — Etiquetas de máximo ~40 caracteres
5. **Usa relaciones semánticas** — Los tipos de relación deben ser correctos

---

## Diagramas de Entidad-Relación (`erDiagram`)

### Sintaxis
```
erDiagram
    ENTIDAD1 ||--o{ ENTIDAD2 : "relacion"
    ENTIDAD1 {
        tipo nombre
        tipo nombre2
    }
```

### Tipos de Relación
| Símbolo | Significado |
|---|---|
| `||` | Exactamente uno |
| `o|` | Cero o uno |
| `}|` | Uno o más |
| `}o` | Cero o más |
| `||--||` | Uno a uno |
| `||--o{` | Uno a muchos (0 o más) |
| `||--|{` | Uno a muchos (1 o más) |
| `}|--|{` | Muchos a muchos |

### Tipos de Datos Recomendados
```
string, integer, float, boolean, datetime, date, enum, uuid, text, json
```

### Ejemplo para ATS
```mermaid
erDiagram
    JOB_POSTING ||--o{ APPLICATION : "recibe"
    CANDIDATE ||--o{ APPLICATION : "envía"
    APPLICATION ||--o{ INTERVIEW : "genera"
    
    JOB_POSTING {
        uuid id
        string title
        text description
        string status
        datetime publishedAt
    }
    CANDIDATE {
        uuid id
        string fullName
        string email
        string resumeUrl
    }
```

---

## Diagramas C4 — Modelo C4 en Mermaid

### C4 Context (Nivel 1) — Vista del sistema completo

```
C4Context
    title Título del Diagrama
    
    Person(alias, "Nombre", "Descripción")
    System(alias, "Nombre", "Descripción")
    System_Ext(alias, "Sistema Externo", "Descripción")
    
    Rel(persona, sistema, "Acción", "Protocolo")
    Rel(sistema, externo, "Integra con", "API/REST")
```

### C4 Container (Nivel 2) — Componentes desplegables

```
C4Container
    title Título
    
    Person(alias, "Nombre", "Rol")
    
    System_Boundary(sb, "Nombre del Sistema") {
        Container(app, "Nombre App", "Tecnología", "Descripción")
        ContainerDb(db, "Base de Datos", "PostgreSQL", "Almacena X")
        Container(api, "API Gateway", "Kong/AWS", "Enruta peticiones")
    }
    
    System_Ext(ext, "Sistema Externo", "Descripción")
    
    Rel(alias, app, "Usa", "HTTPS")
    Rel(app, db, "Lee/Escribe", "SQL")
```

### C4 Component (Nivel 3) — Interior de un contenedor

```
C4Component
    title Título del Componente
    
    Container_Boundary(cb, "Nombre del Servicio") {
        Component(comp1, "Nombre", "Tecnología", "Responsabilidad")
        Component(comp2, "Nombre", "Tecnología", "Responsabilidad")
    }
    
    ContainerDb(db, "DB", "PostgreSQL", "")
    Rel(comp1, comp2, "Llama a", "interno")
    Rel(comp1, db, "Persiste", "SQL")
```

### Notas C4
- `Person` = usuario humano
- `System` = sistema a documentar
- `System_Ext` = sistema externo fuera de nuestro control
- `Container` = servicio/app desplegable
- `ContainerDb` = base de datos
- `Component` = clase/módulo dentro de un Container
- `Rel(from, to, "label")` = relación entre elementos
- Los alias **no deben tener espacios** — usa snake_case o camelCase

---

## Casos de Uso con `flowchart TB`

Para representar casos de uso (actores + acciones), usa flowchart:

```
flowchart TB
    A((Actor)) --> B[Caso de Uso 1]
    A --> C[Caso de Uso 2]
    B --> D{Decisión}
    D -->|Sí| E[Flujo exitoso]
    D -->|No| F[Flujo alternativo]
    
    style A fill:#f9f,stroke:#333
    style E fill:#9f9,stroke:#333
    style F fill:#f99,stroke:#333
```

### Estilos de Nodos en Flowchart
| Sintaxis | Interpretación |
|---|---|
| `((Actor))` | Actor / Persona (círculo doble) |
| `[Proceso]` | Proceso o acción (rectángulo) |
| `{Decisión}` | Punto de decisión (rombo) |
| `[(Base de datos)]` | Almacenamiento |
| `>Anotación]` | Nota asimétrica |

---

## Diagramas de Flujo de Proceso (`flowchart LR`)

Para arquitecturas horizontales:

```
flowchart LR
    subgraph Frontend
        UI[React SPA]
    end
    subgraph Backend  
        GW[API Gateway]
        SVC[Microservicios]
    end
    subgraph Data
        DB[(PostgreSQL)]
        CACHE[(Redis)]
    end
    
    UI -->|HTTPS| GW
    GW --> SVC
    SVC --> DB
    SVC --> CACHE
```

---

## Lean Canvas con `graph LR`

Para el Lean Canvas, representar con una estructura tipo tabla usando subgraphs:

```
graph TB
    subgraph Canvas["🎯 LEAN CANVAS — LTI ATS"]
        direction TB
        P["📌 PROBLEMA\n1. Procesos lentos\n2. Falta colaboración\n3. Sin IA"]
        S["💡 SOLUCIÓN\n1. Automatización\n2. Workspace colaborativo\n3. AI Screening"]
        UVP["⭐ PROPUESTA DE VALOR\nEl ATS más inteligente\npara equipos modernos"]
        CS["👥 SEGMENTOS\nEmpresas tech 200-5000\nStartups en crecimiento"]
    end
```

**Alternativa recomendada**: Usar una **tabla Markdown** para el Lean Canvas, ya que es más legible y estructurada que un diagrama.

---

## Errores Comunes a Evitar

1. **No usar `->` en erDiagram** — Usar `||--o{` con la notación correcta
2. **No usar espacios en alias C4** — `job_posting` en vez de `Job Posting`
3. **No anidar subgraphs infinitamente** en flowchart — máx. 2 niveles
4. **Cerrar siempre los bloques** `{}` en C4 Boundary
5. **El título va DENTRO del bloque**, no fuera
6. **Los backticks en etiquetas de nodos** deben escaparse o evitarse
