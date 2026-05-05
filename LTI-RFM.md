# LTI-RFM — Requerimientos funcionales y modelo (V1)

## Descripción breve del software LTI

**LTI (Talent Tracking System)** es un **ATS (Applicant Tracking System)** orientado a equipos de reclutamiento: centraliza el **ciclo completo** desde la creación de vacantes hasta la contratación, manteniendo candidatos, postulaciones y etapas del proceso en un único sistema.

En la primera versión, LTI busca convertir información dispersa (CVs, notas, correos) en **datos consultables y accionables**, reduciendo fricción operativa y acelerando decisiones de selección sin depender de integraciones complejas.

## Flujo del sistema (referencia ATS)

La referencia de producto para LTI V1 sigue el flujo clásico de un ATS en **7 etapas** (creación → publicación → recepción → revisión → evaluación → entrevistas → contratación).

![Flujo ATS de referencia para LTI V1](docs/assets/ats-flow.png)

```mermaid
flowchart LR
  A[Creación de vacantes] --> B[Publicación en canales\n(web, job boards, redes, etc.)]
  B --> C[Recepción de postulaciones]
  C --> D[Revisión y screening]
  D --> E[Evaluaciones en línea]
  E --> F[Programación de entrevistas]
  F --> G[Contratación / cierre]
```

## Valor añadido

- **Unificación operativa**: un solo lugar para vacantes, candidatos, evaluaciones y estado del proceso.
- **Canales de captación integrados (V1 pragmático)**: plantillas de publicación, enlaces de postulación y registro centralizado de aplicaciones (la profundidad de integraciones por canal puede crecer por iteraciones).
- **Mejora de calidad de matching**: criterios explícitos (skills, seniority, ubicación, modalidad, salario band, idiomas) y ranking explicable en la etapa de revisión.
- **Visibilidad del pipeline**: estados claros, responsables y próximos pasos para reducir cuellos de botella.
- **Base técnica escalable**: modelo de datos consistente (Prisma) y API (Express) preparada para evolucionar a integraciones (ATS, calendario, email) en iteraciones posteriores.

## Ventajas competitivas (V1)

- **Flujo ATS completo “de punta a punta” en MVP**: conecta publicación, ingreso de aplicaciones y operación diaria del reclutamiento en un solo flujo.
- **Matching orientado a datos**: menos “búsqueda manual infinita”; más **filtros + scoring** con reglas transparentes.
- **Trazabilidad del proceso**: decisiones y cambios de estado quedan **registrados** (auditoría básica), útil para equipos distribuidos.
- **Arquitectura full-stack estándar**: React + Express + Prisma + PostgreSQL facilita **despliegue, mantenimiento y contratación** de talento técnico.

## Funciones principales (V1)

### 1) Creación de vacantes

- **Requisición / job requisition**: datos de la posición, equipo, hiring manager, prioridad, presupuesto (opcional), ubicación/modalidad.
- **Definición de criterios**: skills obligatorias/opcionales, seniority, idiomas, experiencia mínima, checklist de screening.
- **Plantillas**: descripciones reutilizables por rol/familia de puesto.

### 2) Publicación en canales (web, job boards, redes, etc.)

- **Estado de publicación**: borrador / publicada / pausada / cerrada.
- **Canal “por enlace” (V1)**: URL de postulación pública por vacante + metadatos para campañas (UTM) y seguimiento básico de origen.
- **Paquete de difusión**: textos exportables y checklist operativo (la automatización profunda por API de cada job board queda como evolución).

### 3) Recepción de postulaciones

- **Aplicación candidata**: captura de datos mínimos, CV/adjuntos, consentimientos, respuestas a preguntas knockout (si existen).
- **Antiduplicados**: detección básica por email/teléfono y por similitud de nombre (heurística simple).
- **Bandeja de ingreso**: cola de aplicaciones “nuevas” asociadas a vacante y fuente.

### 4) Revisión y screening de aplicaciones

- **Vista de reclutador**: lista filtrable, ordenación, etiquetas, motivos de descarte.
- **Matching interno (reglas + scoring)**:
  - filtros duros (must-have): skills críticas, seniority mínimo, idioma, ubicación/modalidad.
  - scoring suave: coincidencia parcial de skills, afinidad de experiencia, ajuste salarial, disponibilidad.
- **Resultados explicables**: motivos del score (qué subió/bajó el ranking) para facilitar revisión humana.
- **Acciones**: shortlist, descarte con motivo, “siguiente paso” sugerido.

### 5) Evaluaciones en línea

- **Asignación**: envío/activación de evaluación asociada a etapa (técnica, idioma, cultura, etc.).
- **Resultados**: puntuación, umbral de aprobación, adjuntos/evidencias, comentarios del evaluador.
- **Reglas de avance**: pasar a entrevista solo si cumple criterios (manual o semi-automatizado en V1).

### 6) Programación de entrevistas

- **Agenda operativa**: fechas propuestas, confirmación, participantes (panel), ubicación/enlace.
- **Feedback estructurado**: rubricas cortas, decisión (sí/no/tal vez), notas.
- **Historial**: cambios de estado y comentarios asociados a cada entrevista.

### 7) Contratación / cierre

- **Oferta y aceptación**: registro de decisión final, fecha de inicio, documentación básica.
- **Cierre de vacante**: motivo de cierre, métricas simples (tiempo en etapa, funnel).
- **Handoff operativo**: checklist mínimo de siguiente pasos con el equipo de onboarding (si la organización lo usa).

### Capacidades transversales mínimas (necesarias para operar)

- **Autenticación y roles** (mínimo): reclutador, hiring manager, admin (alcance exacto se implementa en backend).
- **Búsqueda y listados** con paginación: candidatos, vacantes, aplicaciones.
- **Exportación básica** (opcional en V1): CSV de candidatos shortlist por vacante.

## Lean Canvas — modelo de negocio (LTI)

```mermaid
flowchart TB
  subgraph LC["Lean Canvas — LTI (MVP Reclutamiento)"]
    P1["Problema\n- Información de candidatos dispersa\n- Publicación y seguimiento inconsistente entre canales\n- Screening lento y poco estandarizado"]
    P2["Segmentos de clientes\n- Equipos de reclutamiento interno (SMB)\n- Agencias de selección pequeñas\n- Startups en crecimiento con hiring frecuente"]
    P3["Propuesta de valor única\n- ATS end-to-end en MVP con foco operativo\n- Screening con matching explicable + evaluaciones + entrevistas\n- Base técnica simple y mantenible"]
    P4["Solución (V1)\n- Vacantes + publicación + captación centralizada\n- Revisión/screening + matching\n- Evaluaciones + entrevistas + cierre/contratación"]
    P5["Canales\n- Venta directa B2B\n- Partnerships con consultoras\n- Contenido técnico / demos"]
    P6["Flujo de ingresos\n- SaaS por asiento/mes\n- Planes por volumen de vacantes activas\n- Add-ons: reporting avanzado, integraciones"]
    P7["Estructura de costos\n- Infra (cloud + DB)\n- Desarrollo y soporte\n- Marketing y ventas"]
    P8["Métricas clave\n- Tiempo medio de cierre de vacante\n- Tasa de conversión por etapa del ATS\n- Calidad percibida del screening (feedback)\n- Activación: vacantes publicadas y aplicaciones centralizadas"]
    P9["Ventaja injusta (aspiracional)\n- Dataset propio de descripciones/requisitos\n- Modelo de scoring afinado por industria\n- Integraciones profundas con job boards y calendario"]
  end

  P1 --- P2
  P2 --- P3
  P3 --- P4
  P4 --- P5
  P5 --- P6
  P6 --- P7
  P7 --- P8
  P8 --- P9
```

## Casos de uso principales (V1)

Los tres casos de uso siguientes cubren el núcleo operativo del ATS: **captación**, **decisión con matching** y **cierre del proceso**. Los diagramas son **diagramas de casos de uso UML** (actores, casos de uso como elipses lógicas, frontera del sistema `«Sistema LTI»` y relaciones `«include»` / asociación); encajan con el flujo de siete etapas descrito arriba.

*Notación Mermaid:* el actor se representa con forma circular `((Actor))` y el caso de uso con `([Nombre del caso de uso])` (óvalo alargado). La asociación actor–caso de uso es una flecha sólida; la dependencia `«include»` es una flecha punteada hacia el caso de uso **incluido** (UML: el caso base incorpora el comportamiento del incluido).

### CU1 — Publicar vacante y recibir postulaciones

**Actores:** Reclutador (o Admin), Candidato, Sistema LTI.

**Descripción:** El reclutador crea y configura una vacante, la publica y obtiene un canal de captación (enlace público). El candidato envía su postulación; el sistema valida duplicados básicos, registra la aplicación en estado inicial y la asocia a la vacante y a la fuente (UTM/origen).

**Criterios de éxito:** La vacante queda en estado publicable; existe al menos un medio de aplicación; cada postulación genera un registro único de `Application` vinculado a `Candidate` y `JobPosting`.

```mermaid
flowchart TB
  subgraph Sistema_CU1["«Sistema LTI» — ámbito CU1"]
    direction TB
    UC1_1([Definir vacante y criterios de captación])
    UC1_2([Publicar vacante y exponer canal de postulación])
    UC1_3([Postular a vacante publicada])
    UC1_4([Registrar postulación y adjuntos])
    UC1_5([Resolver candidato y antiduplicados])
    UC1_3 -.->|«include»| UC1_4
    UC1_4 -.->|«include»| UC1_5
  end

  R1((Reclutador))
  AD((Administrador))
  C1((Candidato))

  R1 --> UC1_1
  R1 --> UC1_2
  AD --> UC1_1
  AD --> UC1_2
  C1 --> UC1_3
```

### CU2 — Revisar postulaciones con screening y matching

**Actores:** Reclutador, Sistema LTI.

**Descripción:** El reclutador consulta el listado de aplicaciones de una vacante, aplica filtros y ordenación. El sistema calcula **matching** (reglas duras + puntuación suave) y muestra explicación del score. El reclutador marca shortlist, descarta con motivo o avanza de etapa (p. ej. a evaluación).

**Criterios de éxito:** Cada decisión relevante queda registrada; el candidato visible refleja el estado actual del pipeline y el historial mínimo de cambios.

```mermaid
flowchart TB
  subgraph Sistema_CU2["«Sistema LTI» — ámbito CU2"]
    direction TB
    UC2_1([Consultar postulaciones de una vacante])
    UC2_2([Calcular matching y explicación de score])
    UC2_3([Aplicar decisión de screening])
    UC2_4([Registrar evento de cambio de estado])
    UC2_1 -.->|«include»| UC2_2
    UC2_3 -.->|«include»| UC2_4
  end

  R2((Reclutador))

  R2 --> UC2_1
  R2 --> UC2_3
```

### CU3 — Evaluar, entrevistar y cerrar contratación

**Actores:** Reclutador, Hiring manager (opcional), Candidato, Sistema LTI.

**Descripción:** Para aplicaciones avanzadas, el sistema gestiona **evaluaciones en línea** (asignación y resultado), **entrevistas** (fecha, panel, feedback estructurado) y el **cierre**: oferta aceptada o rechazo final. Al contratar o cerrar la vacante, se consolidan métricas básicas del proceso.

**Criterios de éxito:** Existen registros de `Assessment` e `Interview` ligados a la `Application`; el estado final (HIRED / REJECTED / cierre de vacante) es trazable.

```mermaid
flowchart TB
  subgraph Sistema_CU3["«Sistema LTI» — ámbito CU3"]
    direction TB
    UC3_1([Gestionar evaluación en línea])
    UC3_2([Programar entrevista])
    UC3_3([Registrar feedback de entrevista])
    UC3_4([Registrar resultado de evaluación])
    UC3_5([Emitir decisión de contratación u oferta])
    UC3_6([Cerrar proceso de selección o vacante])
    UC3_1 -.->|«include»| UC3_4
    UC3_2 -.->|«include»| UC3_3
    UC3_5 -.->|«include»| UC3_6
  end

  R3((Reclutador))
  HM((Hiring manager))
  C3((Candidato))

  R3 --> UC3_1
  R3 --> UC3_2
  R3 --> UC3_5
  R3 --> UC3_6
  HM --> UC3_3
  C3 --> UC3_1
```

## Modelo de datos

Convenciones: tipos alineados a **PostgreSQL** vía Prisma; `UUID` identificadores; fechas en UTC (`Timestamptz`). Los nombres de entidad están en **PascalCase**; atributos en **camelCase** en API y **snake_case** opcional solo en BD (aquí se muestra nombre lógico).

### Diagrama entidad–relación (MER)

```mermaid
erDiagram
  User ||--o{ JobPosting : "crea_gestiona"
  Candidate ||--o{ Application : "presenta"
  JobPosting ||--o{ Application : "recibe"
  Application ||--o{ ApplicationEvent : "historial"
  Application ||--o{ Interview : "agenda"
  Application ||--o{ Assessment : "evalúa"
  Candidate ||--o{ Attachment : "documentos"
  Application ||--o{ Attachment : "adjuntos"
  JobPosting ||--o{ JobSkill : "requisitos"
  Skill ||--o{ JobSkill : "usado_en"
  Candidate ||--o{ CandidateSkill : "posee"
  Skill ||--o{ CandidateSkill : "catalogo"

  User {
    uuid id PK
    string email UK
    string passwordHash
    enum role
    string fullName
    timestamptz createdAt
  }

  JobPosting {
    uuid id PK
    uuid createdById FK
    uuid hiringManagerId FK
    string title
    text description
    enum workMode
    string location
    enum seniority
    enum status
    string publicSlug UK
    timestamptz publishedAt
    timestamptz closedAt
    timestamptz createdAt
    timestamptz updatedAt
  }

  Candidate {
    uuid id PK
    string email UK
    string phone
    string fullName
    text linkedInUrl
    text portfolioUrl
    timestamptz createdAt
    timestamptz updatedAt
  }

  Application {
    uuid id PK
    uuid jobPostingId FK
    uuid candidateId FK
    enum status
    string source
    text utmCampaign
    decimal matchScore
    text matchExplanation
    timestamptz appliedAt
    timestamptz updatedAt
  }

  ApplicationEvent {
    uuid id PK
    uuid applicationId FK
    uuid actorUserId FK
    enum fromStatus
    enum toStatus
    string action
    text note
    timestamptz createdAt
  }

  Skill {
    uuid id PK
    string name UK
    string category
  }

  JobSkill {
    uuid id PK
    uuid jobPostingId FK
    uuid skillId FK
    boolean mandatory
    int minLevel
  }

  CandidateSkill {
    uuid id PK
    uuid candidateId FK
    uuid skillId FK
    int level
    int yearsExperience
  }

  Interview {
    uuid id PK
    uuid applicationId FK
    timestamptz scheduledAt
    int durationMinutes
    string locationOrLink
    text panelUserIds
    text feedbackJson
    enum outcome
    timestamptz createdAt
  }

  Assessment {
    uuid id PK
    uuid applicationId FK
    string type
    decimal score
    boolean passed
    text evaluatorNotes
    timestamptz completedAt
    timestamptz createdAt
  }

  Attachment {
    uuid id PK
    uuid candidateId FK
    uuid applicationId FK
    string fileName
    string mimeType
    int sizeBytes
    string storageUrl
    enum kind
    timestamptz uploadedAt
  }
```

### Enumeraciones compartidas

| Nombre | Valores |
|--------|---------|
| `UserRole` | `ADMIN`, `RECRUITER`, `HIRING_MANAGER` |
| `JobPostingStatus` | `DRAFT`, `PUBLISHED`, `PAUSED`, `CLOSED` |
| `ApplicationStatus` | `NEW`, `UNDER_REVIEW`, `ASSESSMENT`, `INTERVIEW`, `OFFER`, `HIRED`, `REJECTED` |
| `WorkMode` | `ONSITE`, `REMOTE`, `HYBRID` |
| `Seniority` | `INTERN`, `JUNIOR`, `MID`, `SENIOR`, `LEAD` |
| `InterviewOutcome` | `PENDING`, `POSITIVE`, `NEGATIVE`, `NO_SHOW` |
| `AttachmentKind` | `CV`, `COVER_LETTER`, `OTHER` |

### Atributos por entidad

#### User

| Atributo | Tipo | Descripción breve |
|----------|------|------------------|
| `id` | UUID | PK |
| `email` | VARCHAR(255) | Único, login |
| `passwordHash` | VARCHAR(255) | Hash (nunca en claro) |
| `role` | `UserRole` | Permisos |
| `fullName` | VARCHAR(255) | Nombre visible |
| `createdAt` | TIMESTAMPTZ | Alta |

#### JobPosting

| Atributo | Tipo | Descripción breve |
|----------|------|------------------|
| `id` | UUID | PK |
| `createdById` | UUID | FK → User |
| `hiringManagerId` | UUID | FK → User (nullable en borrador) |
| `title` | VARCHAR(200) | Título de la vacante |
| `description` | TEXT | Descripción y requisitos narrativos |
| `workMode` | `WorkMode` | Modalidad |
| `location` | VARCHAR(200) | Ciudad o “Remote” |
| `seniority` | `Seniority` | Nivel esperado |
| `status` | `JobPostingStatus` | Ciclo de vida |
| `publicSlug` | VARCHAR(80) | Slug único para URL pública |
| `publishedAt` | TIMESTAMPTZ | Nullable hasta publicar |
| `closedAt` | TIMESTAMPTZ | Nullable |
| `createdAt` | TIMESTAMPTZ | Creación |
| `updatedAt` | TIMESTAMPTZ | Última modificación |

#### Candidate

| Atributo | Tipo | Descripción breve |
|----------|------|------------------|
| `id` | UUID | PK |
| `email` | VARCHAR(255) | Único a nivel sistema (V1) |
| `phone` | VARCHAR(40) | Nullable |
| `fullName` | VARCHAR(255) | Nombre completo |
| `linkedInUrl` | TEXT | Nullable |
| `portfolioUrl` | TEXT | Nullable |
| `createdAt` | TIMESTAMPTZ | Primera captura |
| `updatedAt` | TIMESTAMPTZ | Última actualización de perfil |

#### Application

| Atributo | Tipo | Descripción breve |
|----------|------|------------------|
| `id` | UUID | PK |
| `jobPostingId` | UUID | FK → JobPosting |
| `candidateId` | UUID | FK → Candidate |
| `status` | `ApplicationStatus` | Etapa del pipeline |
| `source` | VARCHAR(100) | Origen (ej. web, referido) |
| `utmCampaign` | VARCHAR(200) | Nullable, campaña |
| `matchScore` | DECIMAL(5,2) | Nullable hasta calcular |
| `matchExplanation` | TEXT | Texto o JSON legible |
| `appliedAt` | TIMESTAMPTZ | Momento de postulación |
| `updatedAt` | TIMESTAMPTZ | Último cambio |

**Restricción recomendada:** único (`jobPostingId`, `candidateId`) para una postulación por candidato y vacante.

#### ApplicationEvent

| Atributo | Tipo | Descripción breve |
|----------|------|------------------|
| `id` | UUID | PK |
| `applicationId` | UUID | FK → Application |
| `actorUserId` | UUID | FK → User (nullable si acción sistema) |
| `fromStatus` | `ApplicationStatus` | Nullable en creación |
| `toStatus` | `ApplicationStatus` | Estado resultante |
| `action` | VARCHAR(80) | Etiqueta de acción (ej. REJECT) |
| `note` | TEXT | Comentario libre |
| `createdAt` | TIMESTAMPTZ | Evento |

#### Skill

| Atributo | Tipo | Descripción breve |
|----------|------|------------------|
| `id` | UUID | PK |
| `name` | VARCHAR(120) | Único |
| `category` | VARCHAR(80) | Nullable (ej. backend, idioma) |

#### JobSkill

| Atributo | Tipo | Descripción breve |
|----------|------|------------------|
| `id` | UUID | PK |
| `jobPostingId` | UUID | FK → JobPosting |
| `skillId` | UUID | FK → Skill |
| `mandatory` | BOOLEAN | Obligatoria vs deseable |
| `minLevel` | INTEGER | Escala 1–5 (convención V1) |

#### CandidateSkill

| Atributo | Tipo | Descripción breve |
|----------|------|------------------|
| `id` | UUID | PK |
| `candidateId` | UUID | FK → Candidate |
| `skillId` | UUID | FK → Skill |
| `level` | INTEGER | Escala 1–5 |
| `yearsExperience` | INTEGER | Nullable |

#### Interview

| Atributo | Tipo | Descripción breve |
|----------|------|------------------|
| `id` | UUID | PK |
| `applicationId` | UUID | FK → Application |
| `scheduledAt` | TIMESTAMPTZ | Inicio |
| `durationMinutes` | INTEGER | Duración |
| `locationOrLink` | VARCHAR(500) | Sala o URL |
| `panelUserIds` | TEXT | Lista serializada UUIDs (V1); normalizar a tabla N:M en evolución |
| `feedbackJson` | TEXT | Rubrica/feedback estructurado |
| `outcome` | `InterviewOutcome` | Resultado |
| `createdAt` | TIMESTAMPTZ | Alta |

#### Assessment

| Atributo | Tipo | Descripción breve |
|----------|------|------------------|
| `id` | UUID | PK |
| `applicationId` | UUID | FK → Application |
| `type` | VARCHAR(80) | Técnica, idioma, etc. |
| `score` | DECIMAL(6,2) | Puntuación |
| `passed` | BOOLEAN | Aprueba umbral |
| `evaluatorNotes` | TEXT | Nullable |
| `completedAt` | TIMESTAMPTZ | Nullable hasta completar |
| `createdAt` | TIMESTAMPTZ | Alta |

#### Attachment

| Atributo | Tipo | Descripción breve |
|----------|------|------------------|
| `id` | UUID | PK |
| `candidateId` | UUID | FK → Candidate |
| `applicationId` | UUID | FK → Application (nullable si es doc global del candidato) |
| `fileName` | VARCHAR(255) | Nombre original |
| `mimeType` | VARCHAR(120) | Tipo MIME |
| `sizeBytes` | INTEGER | Tamaño |
| `storageUrl` | TEXT | Ruta o URL en almacenamiento |
| `kind` | `AttachmentKind` | CV, carta, otro |
| `uploadedAt` | TIMESTAMPTZ | Subida |

### Relaciones (cardinalidad)

| Origen | Destino | Cardinalidad | Semántica |
|--------|---------|--------------|-----------|
| User | JobPosting | 1:N | `createdById`: usuario que crea la vacante |
| User | JobPosting | 1:N | `hiringManagerId`: responsable de hiring |
| JobPosting | Application | 1:N | Una vacante recibe muchas postulaciones |
| Candidate | Application | 1:N | Un candidato puede postular a varias vacantes |
| Application | ApplicationEvent | 1:N | Historial ordenado por `createdAt` |
| Application | Interview | 1:N | Varias rondas posibles |
| Application | Assessment | 1:N | Varias pruebas posibles |
| Candidate | Attachment | 1:N | Documentos del perfil |
| Application | Attachment | 1:N | Adjuntos específicos de la postulación |
| JobPosting | JobSkill | 1:N | Requisitos de skills por vacante |
| Skill | JobSkill | 1:N | Skill reutilizable en muchas vacantes |
| Candidate | CandidateSkill | 1:N | Habilidades declaradas por candidato |
| Skill | CandidateSkill | 1:N | Skill en muchos candidatos |

## Diseño del sistema a alto nivel

LTI se concibe como un **sistema de software con arquitectura cliente–servidor** y persistencia relacional: una **SPA** en el navegador habla con una **API REST** sobre HTTPS; la API encapsula la lógica de aplicación y accede a **PostgreSQL** mediante **Prisma**. Los **adjuntos** (CV y similares) se sirven o almacenan vía un directorio de uploads expuesto como estático en la API (V1), con evolución natural hacia **almacenamiento objeto** (S3, Azure Blob, etc.) sin cambiar el contrato de negocio hacia el frontend.

**Principios de diseño (V1):**

- **Separación de capas:** presentación (React), aplicación y orquestación HTTP (Express), datos (Prisma + SQL), ficheros (abstracción mínima por rutas/servicio de almacenamiento).
- **Contratos explícitos:** intercambio **JSON** por REST; versionado de rutas bajo prefijo `/api/...`.
- **Seguridad y operación:** CORS restringido al origen del frontend; manejo centralizado de errores en API; variables de entorno para secretos y URLs.
- **Extensibilidad:** nuevos bounded contexts (vacantes, postulaciones, matching) se añaden como **routers y servicios** sin reescribir el núcleo HTTP.

**Flujo de datos típico:** el usuario interactúa con la SPA → la SPA invoca la API → la API valida y ejecuta casos de uso → Prisma persiste o consulta → la API devuelve DTOs JSON; en flujos con CV, la API (o un servicio dedicado) persiste metadatos en BD y el binario en almacenamiento.

### Diagrama — vista de contenedores (alto nivel, estilo C4 simplificado)

El siguiente diagrama sitúa **personas**, el **sistema LTI** y **dependencias externas** habituales. No sustituye un modelo C4 completo de contexto (ver sección siguiente para el zoom en un contenedor).

```mermaid
flowchart TB
  subgraph personas["Personas"]
    REC((Reclutador / Hiring manager))
    CAND((Candidato))
  end

  subgraph ext["Sistemas externos"]
    CANALES["Portales de empleo / web / redes\n(difusión; integración profunda evolutiva)"]
  end

  subgraph lti["Sistema de software: LTI"]
    FE["Contenedor: SPA web\nReact (CRA)"]
    BE["Contenedor: API REST\nNode.js + Express + TypeScript"]
    DB[("Contenedor: PostgreSQL")]
    FS["Recurso: ficheros / CV\n(uploads vía API estática)"]
  end

  REC --> FE
  CAND --> FE
  REC --> CANALES
  FE <-->|"HTTPS, JSON\nREST /api"| BE
  BE <-->|"SQL\n(Prisma)"| DB
  BE --> FS
  CAND -.->|"Postulación pública\n(enlace)"| FE
```

## Diagrama C4 — profundización en un contenedor

Se elige el contenedor **API REST (Express + TypeScript)** porque concentra **reglas de negocio**, **orquestación** de casos de uso, **autorización** (futura), **matching**, integración con **Prisma** y con **ficheros**. El frontend y la base de datos quedan como dependencias del diagrama de contexto anterior.

**Niveles C4 (recordatorio):** Contexto → **Contenedores** → **Componentes** → Código. Aquí se muestra una **vista de componentes (nivel 3)** *dentro* del contenedor API, alineada con el desglose modular previsto; la implementación actual del repositorio incluye sobre todo `index.ts`, `routes/candidates.ts`, `db.ts` y `paths.ts`, y el diagrama incorpora routers/servicios **evolutivos** para vacantes, postulaciones y matching.

### Vista de componentes (C4 nivel 3) — API REST

```mermaid
flowchart TB
  FE_CLIENT["Contenedor: SPA React\n(Create React App)"]

  subgraph api["Contenedor: API REST (Express + TypeScript)"]
    direction TB

    BOOT["Componente: Arranque y composición\n(index.ts, dotenv, app.listen)"]
    MW["Componente: Middleware HTTP\n(CORS, body parser, request id / logging)"]
    ERR["Componente: Manejo global de errores\n(error handler Express)"]

    R_CAND["Componente: Router REST\n/api/candidates"]
    R_JOBS["Componente: Router REST\n/api/job-postings\n(evolutivo)"]
    R_APPL["Componente: Router REST\n/api/applications\n(evolutivo)"]
    R_PUB["Componente: Router público\n/postular/:slug\n(evolutivo)"]

    S_CAND["Componente: Servicio de candidatos y adjuntos"]
    S_JOBS["Componente: Servicio de vacantes y publicación"]
    S_APPL["Componente: Servicio de postulaciones y pipeline"]
    S_MATCH["Componente: Motor de matching y explicación de score"]
    S_AUTH["Componente: Autenticación y autorización\n(JWT / sesión; evolutivo)"]

    PRISMA["Componente: Acceso a datos\n(Prisma Client, transacciones)"]
    PATHS["Componente: Rutas y política de almacenamiento de ficheros"]

    BOOT --> MW
    BOOT --> ERR
    MW --> R_CAND
    MW --> R_JOBS
    MW --> R_APPL
    MW --> R_PUB

    R_CAND --> S_CAND
    R_JOBS --> S_JOBS
    R_APPL --> S_APPL
    R_PUB --> S_APPL
    R_APPL --> S_MATCH
    R_JOBS --> S_MATCH

    S_CAND --> S_AUTH
    S_JOBS --> S_AUTH
    S_APPL --> S_AUTH
    S_MATCH --> S_AUTH

    S_CAND --> PRISMA
    S_JOBS --> PRISMA
    S_APPL --> PRISMA
    S_MATCH --> PRISMA

    S_CAND --> PATHS
  end

  DB[("PostgreSQL")]
  STORE[("Disco / uploads\nu objeto storage")]

  FE_CLIENT <-->|"HTTPS JSON"| MW
  PRISMA <-->|SQL| DB
  PATHS --> STORE
```

### Relaciones clave (lectura del diagrama C4)

| Desde | Hacia | Relación | Notas |
|-------|-------|----------|--------|
| SPA React | Middleware HTTP | Solicitudes REST | CORS acotado al origen del frontend |
| Routers | Servicios de dominio | Delegación | Handlers delgados; reglas en servicios |
| Servicios de dominio | Prisma Client | Persistencia | Un solo punto de acceso a BD por transacción de caso de uso |
| Servicio de candidatos | Almacenamiento de ficheros | Lectura/escritura | Metadatos en BD; binario en FS o bucket |
| Servicios | Autenticación | Dependencia transversal | En V1 puede estar ausente o mínima; el componente reserva el hueco |
| Motor de matching | Prisma | Consulta | Lee `JobSkill`, `CandidateSkill`, reglas de vacante y postulación |

### Alineación puntual con el código actual (referencia)

| Ruta / módulo actual | Rol en el diagrama C4 |
|--------------------|------------------------|
| `backend/src/index.ts` | Arranque, middleware CORS, montaje de routers, error handler |
| `backend/src/routes/candidates.ts` | Router `/api/candidates` |
| `backend/src/db.ts` | Instancia compartida de **Prisma Client** |
| `backend/src/paths.ts` | Resolución de directorio de **uploads** |
