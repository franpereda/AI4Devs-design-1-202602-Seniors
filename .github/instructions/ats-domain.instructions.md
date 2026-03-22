---
applyTo: "**/*.md"
---

# Instrucciones: Dominio ATS y HR Tech

## ¿Qué es un ATS?

Un **Applicant Tracking System (ATS)** es el sistema de registro y gestión del proceso de selección de talento de una empresa. Es el hub central donde convergen:

- Las **ofertas de empleo** (job postings)
- Los **candidatos** y sus aplicaciones
- Los **procesos de evaluación** (screening, entrevistas, pruebas)
- Los **flujos de aprobación** (hiring committee, RRHH, directores)
- Las **comunicaciones** con candidatos y equipo

## Flujo de Reclutamiento Estándar

```
Requisición → Aprobación → Publicación → Captación → Screening → 
Entrevistas → Evaluación → Oferta → Contratación → Onboarding
```

Cada etapa tiene actores, herramientas y puntos de fricción distintos.

## Actores del Sistema ATS

| Actor | Rol | Pain Points Típicos |
|---|---|---|
| **Recruiter** | Gestiona el pipeline de candidatos end-to-end | Demasiadas tareas manuales, dispersión de información |
| **Hiring Manager** | Toma la decisión final de contratación | Falta de visibilidad del proceso, feedback lento |
| **Candidate** | Aplica a ofertas y atraviesa el proceso | Falta de comunicación, procesos largos y opacos |
| **HR Admin** | Configura el sistema y gestiona cumplimiento | Integraciones complejas, reportes difíciles |
| **Interviewer** | Evalúa candidatos en etapa de entrevistas | Acceso difícil a guías, formularios de feedback complejos |

## Entidades Core del Dominio ATS

### JobPosting (Oferta de Empleo)
- Título, descripción, requisitos
- Departamento, ubicación, modalidad (remoto/híbrido/presencial)
- Rango salarial, tipo de contrato
- Estado: borrador, publicada, pausada, cerrada
- Canales de publicación (LinkedIn, Indeed, web propia)

### Candidate (Candidato)
- Datos personales básicos (nombre, email, teléfono)
- CV/Resume (documento + datos parseados)
- Perfil LinkedIn, GitHub, Portfolio
- Tags y etiquetas de interés
- Historial de interacciones con la empresa (talent pool)

### Application (Candidatura)
- Candidato + JobPosting
- Etapa actual del pipeline
- Fecha de aplicación, fuente de captación
- Score de IA
- Notas del reclutador

### Pipeline Stage (Etapa del Pipeline)
- Etapas típicas: Aplicación → Phone Screen → Entrevista Técnica → Panel → Oferta
- Cada empresa configura sus propias etapas

### Interview (Entrevista)
- Tipo: phone screen, técnica, cultural, panel
- Entrevistadores asignados
- Fecha/hora, duración, modalidad (presencial/videollamada)
- Guía de entrevista, preguntas sugeridas
- Resultado y scorecard

### Evaluation (Evaluación)
- Criterios evaluados (habilidades técnicas, soft skills, fit cultural)
- Puntuaciones por criterio
- Comentarios del entrevistador
- Recomendación final (avanzar / no avanzar / en espera)

## Integraciones Clave para un ATS Moderno

### Captación de Candidatos
- **Job Boards**: LinkedIn Jobs, Indeed, Glassdoor, InfoJobs
- **GitHub/GitLab**: Para perfiles técnicos
- **Redes profesionales**: LinkedIn Recruiter API

### Comunicación y Scheduling
- **Email**: Gmail, Outlook (OAuth2)
- **Calendario**: Google Calendar, Outlook Calendar
- **Video**: Zoom, Google Meet, Teams
- **Mensajería**: Slack (notificaciones internas)

### HRIS y Payroll
- **Workday**: Traspaso del contratado a nómina
- **BambooHR, HiBob, Factorial**: Onboarding del empleado
- **SAP SuccessFactors**: Ecosistema enterprise

### Evaluación y Assessments  
- **CodeSignal, HackerRank**: Pruebas técnicas de coding
- **Pymetrics, Harver**: Evaluaciones de competencias
- **Predictive Index**: Evaluaciones de personalidad

### Verificación
- **Sterling, Checkr**: Background checks
- **Validate First**: Verificación de referencias

## Tendencias del Mercado ATS (2025-2026)

1. **AI-Powered Matching**: Más allá del keyword matching → matching semántico por competencias reales
2. **Candidate Experience CRM**: Nutrir talento aunque no haya posición abierta
3. **Skills-Based Hiring**: Evaluar habilidades sobre títulos y experiencia lineal
4. **Predictive Analytics**: Predecir qué candidatos tendrán mejor desempeño
5. **Bias Mitigation**: IA que detecta y reduce sesgos inconscientes en el proceso
6. **Internal Mobility**: ATS que también gestiona movilidad interna y promociones

## Regulaciones y Compliance

### GDPR (Europa)
- Consentimiento explícito para procesar datos de candidatos
- Derecho al olvido: borrado de datos a petición
- Portabilidad de datos
- Retención limitada: máx. 6-12 meses post-proceso sin oferta

### CCPA (California, USA)
- Derecho a saber qué datos se recopilan
- Derecho a eliminar datos personales
- Opt-out de venta de datos personales

### Igualdad de Oportunidades (EEO)
- EEOC reporting en USA
- Registro de decisiones para auditorías de equidad
- Anonimización opcional para screening ciego
