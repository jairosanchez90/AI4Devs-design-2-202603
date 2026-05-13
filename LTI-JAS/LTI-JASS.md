# LTI — El ATS del Futuro

> Documento de diseño de producto y arquitectura técnica para el equipo fundador.

---

## 1. Descripción del Software

### 1.1 Qué es LTI

LTI es el ATS diseñado para la era de la IA: no un gestor de CVs, sino un copiloto inteligente que transforma cómo las empresas contratan.

El reclutamiento moderno está roto. Los equipos pierden el 60% de su tiempo en tareas manuales, toman decisiones sin datos y pierden candidatos top por procesos lentos y descoordinados. Los ATS existentes digitalizaron el problema sin resolverlo.

LTI lo resuelve con IA que filtra, puntúa y asiste en cada etapa del funnel, colaboración nativa entre HR y managers, y analítica predictiva que convierte el reclutamiento en una ventaja competitiva.

**Para quién:** Equipos de Talent Acquisition en empresas de 50–500 empleados que contratan de forma recurrente.

**Por qué ahora:** La IA generativa democratiza capacidades que antes eran imposibles para una startup, y el mercado ATS ($3.2B, creciendo al 8% anual) está listo para ser disrumpido.

---

### 1.2 Valor Añadido y Ventajas Competitivas

#### Diferenciadores Clave

| Dimensión | ATS Tradicional | LTI |
|---|---|---|
| Screening | Keywords + filtros manuales | IA multidimensional: skills, fit, contexto, potencial |
| Colaboración | Email externo + comentarios estáticos | Workspace nativo HR + Manager con decisiones trazables |
| Redacción | 100% manual | Co-piloto IA que aprende el tono de la empresa |
| Analítica | Reportes históricos | Insights predictivos + alertas proactivas de riesgo |
| Candidato | Formularios genéricos, silencio | Comunicación automatizada, personalizada, con marca |
| Integración | Silos cerrados | API-first, conectores nativos con el ecosistema HR |

#### Innovaciones Clave

- **IA en el flujo, no como add-on:** Cada acción del reclutador tiene asistencia IA contextual, sin salir de la plataforma
- **Scoring estructurado y auditable:** Reduce sesgo y cumple con regulaciones de equidad (EU AI Act, EEOC)
- **Colaboración que cierra el loop:** HR y managers deciden juntos, en el mismo espacio, con datos compartidos

#### El Moat (Ventaja Difícil de Copiar)

- **Datos propios de reclutamiento:** Cada contratación retroalimenta el modelo — el sistema mejora con el uso
- **Red de benchmarking sectorial:** Con escala, LTI sabrá qué perfiles funcionan en cada industria/rol mejor que cualquier competidor
- **Switching cost elevado:** Una vez que el equipo colabora dentro de LTI y el modelo aprende el estilo de la empresa, el costo de cambio es alto

---

### 1.3 Funciones Principales

#### MVP — Lo Mínimo que Entrega Valor Real

- **Smart Screening con IA**
  Motor que analiza CVs y genera un score de compatibilidad por posición. Reduce el cribado manual de horas a minutos. Es el core que debe funcionar excepcionalmente bien desde el día 1.

- **Pipeline Visual Kanban**
  Vista drag-and-drop del funnel por posición. Estado de candidatos en tiempo real, visible para HR y hiring manager. Elimina los threads de email y las hojas de cálculo paralelas.

- **Colaboración básica HR + Manager**
  Feedback estructurado, aprobaciones y comentarios dentro de la plataforma. El hiring manager ve solo lo que necesita ver. Si el manager no entra, el ATS fracasa.

- **Automatización de comunicaciones**
  Plantillas inteligentes para confirmaciones, rechazos y seguimientos. Reducción de ghosting y mejora inmediata de candidate experience.

- **Job posting multicanal**
  Publicación en LinkedIn, Indeed y portal propio desde un solo lugar.

#### Roadmap 6–18 Meses

- **Co-piloto IA para redacción (mes 3–6)** — Job descriptions, scorecards y emails personalizados
- **Scoring estructurado de entrevistas (mes 4–7)** — Formularios por competencia, resumen ejecutivo IA
- **Analítica predictiva (mes 6–12)** — Time-to-hire, dropout risk, fuentes efectivas, diversidad
- **Assessments técnicos integrados (mes 9–15)** — Codility, TestGorilla o módulo propio
- **Gestión de oferta y onboarding (mes 12–18)** — Cartas de oferta digitales, handoff a HRIS

---

### 1.4 Lean Canvas

```mermaid
block-beta
  columns 5

  Problem["PROBLEMA
  ---
  1. Cribado manual
  consume 60%+ del
  tiempo de RRHH
  2. HR y managers
  desalineados:
  decisiones lentas
  3. Candidatos top
  abandonan procesos
  lentos
  ---
  ⚠ Hip: ¿Es el
  pain #1 real?"]

  Solution["SOLUCION
  ---
  • Smart Screening IA
  • Pipeline Kanban
  colaborativo
  • Automatizacion
  de comunicaciones
  • Co-piloto IA
  para redaccion
  ---
  ⚠ Hip: ¿Confian
  en la IA para
  descartar CVs?"]

  UVP["PROPUESTA
  DE VALOR UNICA
  ---
  El ATS que hace
  el trabajo,
  no solo lo
  registra.

  'Contrata 3x
  mas rapido con
  la mitad del
  esfuerzo'"]

  Advantage["VENTAJA
  COMPETITIVA
  ---
  • IA mejora con
  cada contratacion
  • Benchmarking
  sectorial con
  escala
  • UX co-diseñada
  con reclutadores
  • Switching cost
  por datos e
  historial
  ---
  ⚠ Hip: ¿Moat
  antes de copia?"]

  Customers["SEGMENTOS
  DE CLIENTES
  ---
  Early adopters:
  Scale-ups tech
  Serie A/B
  50-300 empleados
  2-5 personas RRHH

  Secundario:
  Medianas empresas
  no-tech con alto
  volumen
  ---
  ⚠ Hip: ¿Tech
  o no-tech first?"]

  Metrics["METRICAS
  CLAVE
  ---
  • Time-to-hire
  objetivo: -40%
  • Manager activo
  en primeras 48h
  • Churn mensual
  menor al 2%
  • NPS candidato
  mayor a 50
  ---
  ⚠ Hip: ¿Medible
  en early stage?"]

  space:3

  Channels["CANALES
  ---
  • Venta directa
  B2B founders-led
  • Comunidades HR
  LinkedIn y Slack
  • Content marketing
  benchmark reports
  • Trial 14 dias
  PLG organico
  ---
  ⚠ Hip: ¿Inbound
  o outbound en
  seed?"]

  Cost["ESTRUCTURA DE COSTOS
  ---
  Infraestructura cloud (AWS/GCP) · APIs de IA - mayor costo en etapa inicial
  Equipo seed: 2-3 eng + 1 producto + 1 growth
  CAC founders-led sales = bajo en seed, sube con equipo de ventas
  Runway objetivo seed: 18-24 meses
  ---
  ⚠ Hipotesis: ¿El costo de IA escala de forma sostenible con el precio del producto?"]:2

  Revenue["FUENTES DE INGRESOS
  ---
  SaaS mensual por seats: Starter €99/mes · Business €399-799/mes · Enterprise contrato anual custom
  MRR objetivo mes 12: €30-50K
  Add-ons futuros: assessments tecnicos · background checks · job board premium
  ---
  ⚠ Hipotesis: ¿El cliente paga por seats o prefiere pago por posicion publicada?"]:3
```

---

### 1.5 Supuestos Críticos a Validar

| # | Supuesto | Riesgo | Validación |
|---|---|---|---|
| 1 | La IA de screening es suficientemente buena para confiar en ella | Si falla, LTI es solo otro ATS caro | A/B test con 10 pilotos: IA vs. manual en mismas posiciones |
| 2 | El hiring manager adoptará la plataforma activamente | Sin manager dentro, no hay colaboración | Medir % managers activos en <48h sin empuje de HR |
| 3 | El cliente paga por IA integrada (no usa ChatGPT aparte) | Si es "nice to have", el premium no se sostiene | Pricing test: con/sin IA a distintos prospects |

---

## 2. Casos de Uso

### 2.1 Smart Screening con IA

**Objetivo:** Reducir el tiempo de cribado manual automatizando la evaluación y clasificación de candidatos mediante IA.

**Actores:**
- Candidato (externo)
- Reclutador / HR
- Motor de IA (sistema interno)

**Flujo principal:**
1. Candidato envía su candidatura a una vacante publicada
2. LTI recibe el CV y lo asocia a la Job Description activa
3. El Motor de IA analiza el CV contra los criterios de la posición (skills, experiencia, fit)
4. La IA genera un score multidimensional y un resumen ejecutivo
5. El candidato aparece en el pipeline del Reclutador con su ranking
6. El Reclutador revisa el score y decide la acción: avanzar, revisar o descartar
7. LTI dispara la comunicación automática correspondiente al candidato

**Variaciones / Excepciones:**
- CV con información insuficiente → la IA marca como "incompleto", cola de revisión manual
- Score en zona gris (50–70%) → el sistema sugiere revisión manual antes de descartar
- Reclutador anula el score → puede sobreescribir con justificación

```mermaid
sequenceDiagram
    actor Candidato
    actor Reclutador
    participant LTI
    participant MotorIA as Motor IA

    Candidato->>LTI: Envía candidatura (CV + datos)
    LTI->>MotorIA: Procesa CV contra Job Description
    MotorIA->>MotorIA: Analiza skills, experiencia y fit
    MotorIA->>LTI: Devuelve score + resumen ejecutivo

    alt CV con información insuficiente
        LTI->>Reclutador: Alerta perfil incompleto — revisión manual
    else Score menor al 50%
        LTI->>Reclutador: Candidato rankeado (descarte sugerido)
        Reclutador->>LTI: Confirma descarte
        LTI->>Candidato: Email de rechazo automatizado
    else Score entre 50% y 80%
        LTI->>Reclutador: Candidato rankeado (revisión manual sugerida)
        Reclutador->>LTI: Revisa perfil y decide
        LTI->>Candidato: Comunicación según decisión
    else Score mayor al 80%
        LTI->>Reclutador: Candidato destacado en pipeline
        Reclutador->>LTI: Avanza a entrevista
        LTI->>Candidato: Email de confirmación de entrevista
    end
```

---

### 2.2 Colaboración HR + Hiring Manager en Pipeline

**Objetivo:** Alinear en tiempo real al Reclutador y al Hiring Manager durante la evaluación de candidatos, eliminando la dependencia del email y centralizando las decisiones con trazabilidad.

**Actores:**
- Reclutador / HR
- Hiring Manager
- Sistema LTI

**Flujo principal:**
1. Reclutador avanza un candidato a la etapa de revisión por Manager en el pipeline Kanban
2. LTI notifica automáticamente al Hiring Manager (email + notificación in-app)
3. El Manager accede a la plataforma y revisa el perfil del candidato y el score de IA
4. El Manager deja feedback estructurado por competencias dentro de LTI
5. El Reclutador recibe el feedback y toma la decisión conjunta
6. Ambos aprueban el avance: el candidato pasa a la siguiente etapa
7. LTI registra la decisión con autor y timestamp (trazabilidad)

**Variaciones / Excepciones:**
- Manager no responde en 48h → LTI genera alerta automática al Reclutador
- Manager y Reclutador en desacuerdo → escalada a tercer revisor
- Manager rechaza sin feedback → LTI bloquea y solicita justificación mínima

```mermaid
sequenceDiagram
    actor Reclutador
    actor Manager as Hiring Manager
    participant LTI

    Reclutador->>LTI: Avanza candidato a revisión de Manager
    LTI->>Manager: Notificación (email + in-app)
    Manager->>LTI: Accede y revisa perfil + score IA

    alt Manager no responde en 48h
        LTI->>Reclutador: Alerta de inactividad del Manager
        Reclutador->>Manager: Seguimiento directo
    else Manager rechaza sin feedback
        LTI->>Manager: Bloquea acción — solicita justificación
        Manager->>LTI: Agrega feedback mínimo requerido
    else Manager aprueba con feedback
        Manager->>LTI: Feedback estructurado por competencias
        LTI->>Reclutador: Notifica feedback disponible
        Reclutador->>LTI: Revisa feedback y confirma decisión conjunta
        LTI->>LTI: Registra decisión con autor y timestamp
        LTI->>Reclutador: Candidato avanza a siguiente etapa
    else Manager y Reclutador en desacuerdo
        LTI->>Reclutador: Habilita escalada a tercer revisor
        Reclutador->>LTI: Asigna revisor adicional
    end
```

---

### 2.3 Automatización de Comunicaciones con Candidatos

**Objetivo:** Mantener al candidato informado en cada etapa del proceso sin intervención manual del Reclutador, mejorando la experiencia del candidato y reduciendo el ghosting.

**Actores:**
- Sistema LTI (actor principal automatizado)
- Reclutador / HR (configura reglas y puede intervenir)
- Candidato (receptor)

**Flujo principal:**
1. El Reclutador configura las reglas de comunicación por etapa del pipeline
2. Un candidato cambia de etapa en el pipeline (trigger de evento)
3. LTI evalúa qué regla de comunicación corresponde al cambio de estado
4. El sistema genera el mensaje personalizado con los datos del candidato y la vacante
5. LTI envía el mensaje por el canal definido (email / SMS)
6. El sistema registra el envío y el estado de entrega
7. Si el candidato responde, LTI notifica al Reclutador

**Variaciones / Excepciones:**
- Error de entrega (email rebotado) → LTI alerta al Reclutador para gestión manual
- Candidato responde al email → respuesta centralizada en el hilo del candidato
- Reclutador quiere personalizar un mensaje puntual → puede editar el borrador antes del envío

```mermaid
flowchart TD
    A([Candidato cambia de etapa\nen el pipeline]) --> B{¿Existe regla de\ncomunicación para\nesta etapa?}

    B -- No --> C[Reclutador recibe alerta\npara gestión manual]
    C --> D[Reclutador redacta\ny envía mensaje]

    B -- Sí --> E{¿Reclutador quiere\nrevisar antes\ndel envío?}

    E -- Sí --> F[LTI muestra borrador\npersonalizado]
    F --> G[Reclutador edita\ny aprueba]
    G --> H[LTI envía mensaje]

    E -- No --> H

    H --> I{¿Entrega exitosa?}

    I -- No --> J[LTI alerta al Reclutador\nemail rebotado]
    J --> C

    I -- Sí --> K[LTI registra envío\ncon timestamp]
    K --> L{¿Candidato\nresponde?}

    L -- No --> M([Fin del flujo])
    L -- Sí --> N[Respuesta centralizada\nen hilo del candidato]
    N --> O[LTI notifica\nal Reclutador]
    O --> M
```

---

## 3. Modelo de Datos

### 3.1 Entidades Principales

#### Company (Tenant raíz)

| Atributo | Tipo | Descripción |
|---|---|---|
| id | uuid | Identificador único del tenant |
| name | string | Nombre de la empresa |
| domain | string | Dominio corporativo (ej: acme.com) |
| plan | string | Plan SaaS activo (starter, business, enterprise) |
| settings | jsonb | Configuración global del tenant (branding, idioma, etc.) |
| created_at | datetime | Fecha de creación |
| updated_at | datetime | Última modificación |
| deleted_at | datetime | Soft delete |

#### User

| Atributo | Tipo | Descripción |
|---|---|---|
| id | uuid | Identificador único |
| company_id | uuid | FK → Company (tenant al que pertenece) |
| name | string | Nombre completo |
| email | string | Email corporativo (único por tenant) |
| role | string | Rol: recruiter, hiring_manager, admin |
| avatar_url | string | URL de foto de perfil |
| is_active | boolean | Usuario activo o deshabilitado |
| last_login_at | datetime | Último acceso a la plataforma |
| created_at | datetime | Fecha de creación |
| updated_at | datetime | Última modificación |
| deleted_at | datetime | Soft delete |

#### Job (Vacante)

| Atributo | Tipo | Descripción |
|---|---|---|
| id | uuid | Identificador único |
| company_id | uuid | FK → Company |
| created_by | uuid | FK → User (reclutador responsable) |
| hiring_manager_id | uuid | FK → User (manager asignado) |
| title | string | Título de la posición |
| description | text | Descripción completa del rol |
| requirements | text | Requisitos técnicos y blandos |
| location | string | Ubicación (o "Remote") |
| employment_type | string | full_time, part_time, contract, freelance |
| status | string | draft, published, paused, closed |
| published_at | datetime | Fecha de publicación |
| closing_date | datetime | Fecha límite para aplicar |
| channels | jsonb | Canales donde se publicó (LinkedIn, Indeed, etc.) |
| ai_tags | jsonb | Tags generados por IA a partir de la descripción |
| created_at | datetime | Fecha de creación |
| updated_at | datetime | Última modificación |
| deleted_at | datetime | Soft delete |

#### PipelineStage (Etapas del pipeline por vacante)

| Atributo | Tipo | Descripción |
|---|---|---|
| id | uuid | Identificador único |
| job_id | uuid | FK → Job |
| name | string | Nombre de la etapa (ej: Screening, Entrevista HR) |
| order | int | Posición en el pipeline (1, 2, 3…) |
| stage_type | string | applied, screening, interview, offer, hired, rejected |
| auto_action | jsonb | Acción automática al entrar a esta etapa |
| created_at | datetime | Fecha de creación |
| updated_at | datetime | Última modificación |

#### Candidate (Candidato)

| Atributo | Tipo | Descripción |
|---|---|---|
| id | uuid | Identificador único |
| company_id | uuid | FK → Company (aislamiento por tenant) |
| full_name | string | Nombre completo |
| email | string | Email del candidato |
| phone | string | Teléfono de contacto |
| linkedin_url | string | URL de perfil LinkedIn |
| cv_url | string | URL del CV almacenado (S3/GCS) |
| cv_text | text | Texto extraído del CV para procesamiento IA |
| embedding | vector | Embedding vectorial del CV para búsqueda semántica |
| ai_tags | jsonb | Tags extraídos por IA (skills, tecnologías, etc.) |
| source | string | Origen: linkedin, indeed, referral, direct |
| created_at | datetime | Fecha de creación |
| updated_at | datetime | Última modificación |
| deleted_at | datetime | Soft delete |

#### Application (Candidatura)

| Atributo | Tipo | Descripción |
|---|---|---|
| id | uuid | Identificador único |
| job_id | uuid | FK → Job |
| candidate_id | uuid | FK → Candidate |
| stage_id | uuid | FK → PipelineStage (etapa actual) |
| status | string | active, hired, rejected, withdrawn |
| ai_score | float | Score global generado por la IA (0–100) |
| ai_summary | text | Resumen ejecutivo generado por IA |
| ai_score_detail | jsonb | Score desglosado por dimensión (skills, fit, exp.) |
| recruiter_notes | text | Notas internas del reclutador |
| discard_reason | string | Motivo de descarte (si aplica) |
| applied_at | datetime | Fecha en que el candidato aplicó |
| created_at | datetime | Fecha de creación |
| updated_at | datetime | Última modificación |
| deleted_at | datetime | Soft delete |

#### AIEvaluation (Evaluación IA por candidatura)

| Atributo | Tipo | Descripción |
|---|---|---|
| id | uuid | Identificador único |
| application_id | uuid | FK → Application |
| model_version | string | Versión del modelo IA usado |
| ai_score | float | Score calculado en esta evaluación |
| ai_summary | text | Resumen ejecutivo generado |
| score_detail | jsonb | Desglose de puntuación por dimensión |
| embedding | vector | Embedding generado del CV en este momento |
| ai_tags | jsonb | Tags identificados en esta evaluación |
| triggered_by | string | Evento que disparó la evaluación (apply, cv_update) |
| created_at | datetime | Fecha de la evaluación |

#### Interview (Entrevista)

| Atributo | Tipo | Descripción |
|---|---|---|
| id | uuid | Identificador único |
| application_id | uuid | FK → Application |
| scheduled_by | uuid | FK → User (quien agendó) |
| interview_type | string | hr_screen, technical, cultural, panel, final |
| scheduled_at | datetime | Fecha y hora de la entrevista |
| duration_min | int | Duración en minutos |
| location | string | URL de videollamada o dirección física |
| status | string | scheduled, completed, cancelled, no_show |
| notes | text | Notas post-entrevista del entrevistador |
| created_at | datetime | Fecha de creación |
| updated_at | datetime | Última modificación |

#### InterviewParticipant (Participantes de entrevista)

| Atributo | Tipo | Descripción |
|---|---|---|
| id | uuid | Identificador único |
| interview_id | uuid | FK → Interview |
| user_id | uuid | FK → User (entrevistador) |
| role | string | interviewer, observer |
| confirmed | boolean | Si confirmó asistencia |

#### Feedback (Evaluación estructurada post-entrevista)

| Atributo | Tipo | Descripción |
|---|---|---|
| id | uuid | Identificador único |
| application_id | uuid | FK → Application |
| interview_id | uuid | FK → Interview (nullable, puede ser feedback general) |
| submitted_by | uuid | FK → User (quien da el feedback) |
| scores | jsonb | Puntuaciones por competencia (ej: {"comunicacion": 4, "tecnico": 5}) |
| recommendation | string | hire, no_hire, maybe |
| comments | text | Comentario libre del evaluador |
| is_visible_to_manager | boolean | Si el reclutador lo comparte con el manager |
| submitted_at | datetime | Fecha de envío del feedback |
| created_at | datetime | Fecha de creación |
| updated_at | datetime | Última modificación |

#### CommunicationTemplate (Plantillas de comunicación)

| Atributo | Tipo | Descripción |
|---|---|---|
| id | uuid | Identificador único |
| company_id | uuid | FK → Company |
| created_by | uuid | FK → User |
| name | string | Nombre descriptivo de la plantilla |
| trigger_stage | string | Etapa del pipeline que dispara el envío |
| channel | string | email, sms |
| subject | string | Asunto del email (soporta variables) |
| body | text | Cuerpo del mensaje (soporta variables como {{candidate_name}}) |
| is_active | boolean | Si la plantilla está habilitada |
| created_at | datetime | Fecha de creación |
| updated_at | datetime | Última modificación |

#### Message (Historial de comunicaciones enviadas)

| Atributo | Tipo | Descripción |
|---|---|---|
| id | uuid | Identificador único |
| application_id | uuid | FK → Application |
| template_id | uuid | FK → CommunicationTemplate (nullable si es manual) |
| sent_by | uuid | FK → User (nullable si fue automático) |
| channel | string | email, sms |
| recipient_email | string | Email destino |
| subject | string | Asunto enviado |
| body | text | Cuerpo del mensaje enviado |
| status | string | sent, delivered, bounced, failed |
| sent_at | datetime | Fecha de envío |
| delivered_at | datetime | Fecha de entrega confirmada |
| candidate_reply | text | Respuesta del candidato (si aplica) |
| created_at | datetime | Fecha de creación |

---

### 3.2 Relaciones Entre Entidades

- **Company → User** `1:N` — Una empresa tiene múltiples usuarios con distintos roles
- **Company → Job** `1:N` — Una empresa gestiona múltiples vacantes
- **Company → Candidate** `1:N` — Los candidatos están aislados por tenant
- **Company → CommunicationTemplate** `1:N` — Cada empresa define sus propias plantillas
- **Job → PipelineStage** `1:N` — Cada vacante tiene su propio pipeline configurado
- **Job → Application** `1:N` — Una vacante recibe múltiples candidaturas
- **Candidate → Application** `1:N` — Un candidato puede aplicar a varias vacantes
- **Application → PipelineStage** `N:1` — Cada candidatura está en una etapa del pipeline
- **Application → AIEvaluation** `1:N` — Una candidatura puede tener múltiples evaluaciones IA (re-scoring)
- **Application → Interview** `1:N` — Una candidatura puede tener varias entrevistas
- **Application → Feedback** `1:N` — Múltiples evaluadores pueden dejar feedback por candidatura
- **Application → Message** `1:N` — Historial completo de comunicaciones por candidatura
- **Interview → InterviewParticipant** `1:N` — Una entrevista tiene uno o varios entrevistadores
- **Interview → Feedback** `1:N` — Feedback estructurado por entrevista (uno por evaluador)
- **User → InterviewParticipant** `1:N` — Un usuario puede participar en múltiples entrevistas
- **CommunicationTemplate → Message** `1:N` — Una plantilla genera múltiples mensajes enviados

---

### 3.3 Diagrama ER

```mermaid
erDiagram
    Company ||--o{ User : "tiene"
    Company ||--o{ Job : "publica"
    Company ||--o{ Candidate : "gestiona"
    Company ||--o{ CommunicationTemplate : "define"

    User ||--o{ Job : "crea"
    User ||--o{ Feedback : "envía"
    User ||--o{ InterviewParticipant : "participa"

    Job ||--o{ PipelineStage : "configura"
    Job ||--o{ Application : "recibe"

    Candidate ||--o{ Application : "genera"

    Application }o--|| PipelineStage : "está en"
    Application ||--o{ AIEvaluation : "tiene"
    Application ||--o{ Interview : "agenda"
    Application ||--o{ Feedback : "recibe"
    Application ||--o{ Message : "genera"

    Interview ||--o{ InterviewParticipant : "incluye"
    Interview ||--o{ Feedback : "origina"

    CommunicationTemplate ||--o{ Message : "produce"

    Company {
        uuid id
        string name
        string domain
        string plan
        jsonb settings
    }

    User {
        uuid id
        uuid company_id
        string name
        string email
        string role
        boolean is_active
    }

    Job {
        uuid id
        uuid company_id
        uuid created_by
        uuid hiring_manager_id
        string title
        string status
        jsonb channels
        jsonb ai_tags
    }

    PipelineStage {
        uuid id
        uuid job_id
        string name
        int order
        string stage_type
        jsonb auto_action
    }

    Candidate {
        uuid id
        uuid company_id
        string full_name
        string email
        string cv_url
        vector embedding
        jsonb ai_tags
        string source
    }

    Application {
        uuid id
        uuid job_id
        uuid candidate_id
        uuid stage_id
        string status
        float ai_score
        text ai_summary
        jsonb ai_score_detail
    }

    AIEvaluation {
        uuid id
        uuid application_id
        string model_version
        float ai_score
        text ai_summary
        vector embedding
        jsonb ai_tags
    }

    Interview {
        uuid id
        uuid application_id
        string interview_type
        datetime scheduled_at
        string status
    }

    InterviewParticipant {
        uuid id
        uuid interview_id
        uuid user_id
        string role
        boolean confirmed
    }

    Feedback {
        uuid id
        uuid application_id
        uuid interview_id
        uuid submitted_by
        jsonb scores
        string recommendation
        text comments
    }

    CommunicationTemplate {
        uuid id
        uuid company_id
        string name
        string trigger_stage
        string channel
        text body
        boolean is_active
    }

    Message {
        uuid id
        uuid application_id
        uuid template_id
        string channel
        string status
        text candidate_reply
        datetime sent_at
    }
```

---

## 4. Diseño del Sistema a Alto Nivel

### 4.1 Decisión Arquitectónica: Monolito Modular

Para un equipo seed de 3–5 ingenieros, **monolito modular** es la decisión correcta. Los microservicios añaden overhead operacional que consume tiempo de ingeniería que en seed debe ir al producto. El monolito modular permite separar responsabilidades internamente sin pagar ese costo hasta que el equipo y el tráfico lo justifiquen.

**Excepción:** El servicio de IA se separa desde el inicio como servicio independiente porque tiene requisitos de cómputo diferentes (GPU, latencia variable) y puede escalar de forma aislada.

---

### 4.2 Componentes Principales

| Componente | Tecnología | Responsabilidad |
|---|---|---|
| Frontend | Next.js + TypeScript + Tailwind | Panel reclutador, vista manager, portal candidatos |
| Backend API | Node.js + Fastify + TypeScript | Monolito modular: auth, jobs, applications, interviews, feedback, communications, integrations |
| AI Service | Python + FastAPI | Extracción texto, embeddings, scoring, resúmenes, co-piloto redacción |
| Message Queue | AWS SQS / Cloud Tasks | Desacopla tareas asíncronas: IA, emails, notificaciones |
| Base de Datos | PostgreSQL 16 + pgvector | Persistencia multi-tenant con embeddings vectoriales |
| Cache | Redis (Upstash) | Sesiones, rate limiting, resultados frecuentes |
| Object Storage | AWS S3 / GCS | CVs y assets con pre-signed URLs |
| Auth | Auth0 / Supabase Auth | JWT + OAuth2, no construir desde cero |
| Observabilidad | Sentry + PostHog | Errores + analytics de producto |

---

### 4.3 Flujo de Datos Principal

Desde que un candidato aplica hasta que es evaluado:

1. Candidato envía candidatura desde el portal público
2. Backend API crea `Application` en PostgreSQL con status `active`
3. Backend publica evento `application.created` en la queue
4. AI Service consume el evento, descarga el CV desde S3
5. AI Service extrae texto, genera embedding y calcula score
6. AI Service publica evento `ai.evaluation.completed` con resultados
7. Backend actualiza `Application` con `ai_score`, `ai_summary`, `ai_tags` y crea `AIEvaluation`
8. Reclutador ve el candidato rankeado en el pipeline Kanban en tiempo real
9. Backend publica evento `application.stage_changed` al avanzar el candidato
10. Sistema de comunicaciones envía email automático al candidato via SendGrid

---

### 4.4 Escalabilidad y Seguridad

**Escalabilidad:**

| Componente | Prioridad | Estrategia |
|---|---|---|
| AI Service | Primera | Instancias independientes, GPU bajo demanda, autoescalado por cola |
| Backend API | Segunda | Horizontal scaling detrás de load balancer |
| Queue | Desde el inicio | Managed service, no auto-gestionada |
| PostgreSQL | Más tarde | Read replicas + PgBouncer |
| Frontend | Bajo coste | CDN + static hosting (Vercel) |

**Seguridad:**
- **Autenticación:** JWT (15min TTL) + refresh tokens. OAuth2 para Google/LinkedIn
- **Multi-tenant:** Middleware que valida `company_id` en cada request sin excepción
- **Roles:** RBAC — `admin`, `recruiter`, `hiring_manager`
- **GDPR:** Soft delete, data export por candidato, consentimiento, cifrado en reposo
- **API:** Rate limiting por tenant, HTTPS, CORS restringido, secrets en secret manager

---

### 4.5 Diagrama de Arquitectura

```mermaid
flowchart TD
    subgraph Clients["Clientes"]
        REC["Reclutador\n(Browser)"]
        MGR["Hiring Manager\n(Browser)"]
        CAND["Candidato\n(Browser)"]
    end

    subgraph Frontend["Frontend — Next.js"]
        WEB["Web App SPA\nPanel Reclutador\nVista Manager\nPortal Candidatos"]
    end

    subgraph Backend["Backend API — Monolito Modular (Node.js + Fastify)"]
        AUTH["auth"]
        JOBS["jobs"]
        APPS["applications"]
        INTERVIEWS["interviews"]
        FEEDBACK["feedback"]
        COMMS["communications"]
        AICLIENT["ai-client"]
        INTEGRATIONS["integrations"]
    end

    subgraph AIService["AI Service (Python + FastAPI)"]
        EXTRACT["Extracción texto CV"]
        EMBED["Generación embeddings"]
        SCORE["Scoring IA"]
        SUMMARY["Resumen ejecutivo"]
        COPILOT["Co-piloto redacción"]
    end

    subgraph Data["Capa de Datos"]
        PG[("PostgreSQL + pgvector\nMulti-tenant")]
        REDIS[("Redis\nCache + Sesiones")]
        S3[("S3 / GCS\nCVs + Assets")]
    end

    subgraph Queue["Message Queue (SQS / Cloud Tasks)"]
        Q["Cola de eventos\napplication.created\nstage_changed\ncommunication.send\ninterview.scheduled"]
    end

    subgraph External["Integraciones Externas"]
        LINKEDIN["LinkedIn Jobs API"]
        INDEED["Indeed API"]
        SENDGRID["SendGrid\nEmail"]
        TWILIO["Twilio\nSMS"]
        GCAL["Google Calendar"]
        LLM["OpenAI / Anthropic\nLLM API"]
    end

    REC --> WEB
    MGR --> WEB
    CAND --> WEB

    WEB -->|"HTTPS REST"| Backend

    AUTH --> REDIS
    Backend --> PG
    Backend --> Q
    AICLIENT -->|"HTTP"| AIService

    Q -->|"Consume eventos"| AIService
    Q -->|"Consume eventos"| COMMS
    Q -->|"Consume eventos"| INTEGRATIONS

    AIService --> S3
    AIService --> LLM
    AIService -->|"Publica resultados"| Q
    AIService --> PG

    INTEGRATIONS --> LINKEDIN
    INTEGRATIONS --> INDEED
    COMMS --> SENDGRID
    COMMS --> TWILIO
    INTEGRATIONS --> GCAL

    Backend --> S3
```

---

## 5. Diagramas C4

El modelo C4 describe la arquitectura en niveles de zoom progresivo: Context (sistema en el mundo), Container (piezas desplegables) y Component (internos de un módulo).

---

### 5.1 Nivel 1 — Contexto del Sistema

Muestra LTI como caja negra en relación con actores y sistemas externos.

```mermaid
C4Context
    title Nivel 1 — Contexto del Sistema LTI

    Person(recruiter, "Reclutador / HR", "Gestiona vacantes, candidatos y pipeline")
    Person(manager, "Hiring Manager", "Revisa candidatos y da feedback")
    Person(candidate, "Candidato", "Aplica a vacantes y recibe comunicaciones")

    System(lti, "LTI ATS", "Plataforma SaaS de gestión de reclutamiento con IA")

    System_Ext(linkedin, "LinkedIn Jobs API", "Publicación de vacantes")
    System_Ext(indeed, "Indeed API", "Publicación de vacantes")
    System_Ext(sendgrid, "SendGrid", "Envío de emails transaccionales")
    System_Ext(gcal, "Google Calendar", "Agendado de entrevistas")
    System_Ext(llm, "OpenAI / Anthropic", "LLM para scoring y redacción")
    System_Ext(s3, "S3 / GCS", "Almacenamiento de CVs y assets")

    Rel(recruiter, lti, "Gestiona vacantes y candidatos", "HTTPS")
    Rel(manager, lti, "Revisa candidatos y da feedback", "HTTPS")
    Rel(candidate, lti, "Aplica a vacantes", "HTTPS")

    Rel(lti, linkedin, "Publica vacantes", "REST API")
    Rel(lti, indeed, "Publica vacantes", "REST API")
    Rel(lti, sendgrid, "Envía emails", "REST API")
    Rel(lti, gcal, "Crea eventos de entrevista", "REST API")
    Rel(lti, llm, "Scoring y generación de texto", "REST API")
    Rel(lti, s3, "Almacena y lee CVs", "SDK")
```

---

### 5.2 Nivel 2 — Contenedores

Descompone LTI en contenedores desplegables. Refleja la separación del AI Service y el uso de message queue para desacoplamiento asíncrono.

```mermaid
C4Container
    title Nivel 2 — Contenedores del Sistema LTI

    Person(recruiter, "Reclutador / HR", "")
    Person(manager, "Hiring Manager", "")
    Person(candidate, "Candidato", "")

    System_Boundary(lti, "LTI ATS") {
        Container(webapp, "Web App", "Next.js / TypeScript", "Panel de reclutador, vista de manager y portal de candidatos")
        Container(api, "Backend API", "Node.js + Fastify", "Monolito modular: jobs, applications, interviews, feedback, communications, integrations")
        Container(aiservice, "AI Service", "Python + FastAPI", "Scoring de candidatos, embeddings, resúmenes y co-piloto de redacción")
        Container(queue, "Message Queue", "AWS SQS", "Desacopla tareas asíncronas: evaluación IA, emails, notificaciones, publicaciones")
        ContainerDb(db, "Base de Datos", "PostgreSQL + pgvector", "Persistencia multi-tenant con soporte de embeddings vectoriales")
        ContainerDb(cache, "Cache", "Redis", "Sesiones, rate limiting y resultados frecuentes")
        ContainerDb(storage, "Object Storage", "S3 / GCS", "CVs, logos y assets multimedia")
    }

    System_Ext(sendgrid, "SendGrid", "")
    System_Ext(llm, "OpenAI / Anthropic", "")
    System_Ext(linkedin, "LinkedIn / Indeed", "")
    System_Ext(gcal, "Google Calendar", "")

    Rel(recruiter, webapp, "Usa", "HTTPS")
    Rel(manager, webapp, "Usa", "HTTPS")
    Rel(candidate, webapp, "Aplica", "HTTPS")

    Rel(webapp, api, "Consume", "REST / JSON")
    Rel(api, db, "Lee y escribe", "SQL")
    Rel(api, cache, "Lee y escribe", "Redis protocol")
    Rel(api, queue, "Publica eventos", "SQS SDK")
    Rel(api, storage, "Pre-signed URLs", "S3 SDK")

    Rel(queue, aiservice, "Entrega tareas IA", "SQS poll")
    Rel(queue, api, "Entrega eventos de respuesta", "SQS poll")

    Rel(aiservice, storage, "Lee CVs", "S3 SDK")
    Rel(aiservice, llm, "Scoring y texto", "REST API")
    Rel(aiservice, db, "Escribe evaluaciones", "SQL")

    Rel(api, sendgrid, "Envía emails", "REST API")
    Rel(api, linkedin, "Publica vacantes", "REST API")
    Rel(api, gcal, "Agenda entrevistas", "REST API")
```

---

### 5.3 Nivel 3 — Componentes

#### AI Service (Motor de Scoring)

El AI Service internamente se divide en workers especializados. Permite escalar solo el worker bajo carga sin afectar al resto. Pipeline asíncrono para no bloquear la API principal.

```mermaid
C4Component
    title Nivel 3 — Componentes del AI Service

    Container_Boundary(aiservice, "AI Service (Python + FastAPI)") {
        Component(router, "API Router", "FastAPI", "Expone endpoints síncronos para co-piloto de redacción desde el Backend API")
        Component(cvworker, "CV Worker", "Python / Worker", "Consume eventos application.created: descarga CV, extrae texto y dispara pipeline de evaluación")
        Component(extractor, "Text Extractor", "pdfplumber / Tika", "Extrae texto limpio de CVs en PDF o Word")
        Component(embedder, "Embedding Generator", "sentence-transformers", "Genera embeddings vectoriales del CV para búsqueda semántica en pgvector")
        Component(scorer, "Scoring Engine", "LangChain + OpenAI", "Evalúa CV contra Job Description en múltiples dimensiones: skills, experiencia, fit")
        Component(summarizer, "Summarizer", "LangChain + OpenAI", "Genera resumen ejecutivo del candidato orientado al reclutador")
        Component(tagger, "Tag Extractor", "LangChain + OpenAI", "Extrae skills, tecnologías y competencias del CV como tags estructurados en JSONB")
        Component(publisher, "Result Publisher", "SQS SDK", "Publica evento ai.evaluation.completed con score, summary, embedding y tags")
    }

    ContainerDb(storage, "S3 / GCS", "Object Storage")
    ContainerDb(db, "PostgreSQL + pgvector", "Base de datos")
    Container(queue, "Message Queue", "AWS SQS")
    System_Ext(llm, "OpenAI / Anthropic API", "LLM externo")

    Rel(queue, cvworker, "Entrega application.created", "SQS poll")
    Rel(cvworker, storage, "Descarga CV", "S3 SDK")
    Rel(cvworker, extractor, "Envía bytes del CV", "in-process")
    Rel(extractor, embedder, "Texto limpio", "in-process")
    Rel(extractor, scorer, "Texto limpio", "in-process")
    Rel(extractor, tagger, "Texto limpio", "in-process")
    Rel(scorer, llm, "Prompt de evaluación", "REST API")
    Rel(summarizer, llm, "Prompt de resumen", "REST API")
    Rel(tagger, llm, "Prompt de extracción", "REST API")
    Rel(embedder, db, "Almacena vector en pgvector", "SQL")
    Rel(scorer, summarizer, "Resultado scoring", "in-process")
    Rel(summarizer, publisher, "Score + summary + tags", "in-process")
    Rel(publisher, queue, "Publica ai.evaluation.completed", "SQS SDK")
    Rel(router, scorer, "Solicitud co-piloto síncrona", "in-process")
```

---

#### Módulo Applications (Pipeline de Candidaturas)

Orquesta el ciclo de vida completo de una candidatura. El cambio de etapa es un evento de dominio explícito que permite a otros módulos reaccionar de forma desacoplada.

```mermaid
C4Component
    title Nivel 3 — Módulo Applications (Backend API)

    Container_Boundary(api, "Backend API — Módulo Applications") {
        Component(appcontroller, "Application Controller", "Fastify Router", "Expone endpoints REST: crear candidatura, cambiar etapa, obtener pipeline, descartar candidato")
        Component(appservice, "Application Service", "TypeScript Service", "Lógica de negocio: validaciones, transiciones de etapa, reglas de descarte y orquestación")
        Component(stagevalidator, "Stage Transition Validator", "TypeScript", "Valida que la transición de etapa sea válida según el pipeline configurado de la vacante")
        Component(apprepo, "Application Repository", "Prisma ORM", "Acceso a datos: CRUD de Application, PipelineStage y AIEvaluation")
        Component(eventpublisher, "Event Publisher", "SQS SDK", "Publica eventos de dominio: application.created, application.stage_changed")
        Component(scoreaggregator, "Score Aggregator", "TypeScript", "Consolida scores de IA y feedback humano para ranking final en el pipeline Kanban")
    }

    ContainerDb(db, "PostgreSQL", "Base de datos")
    Container(queue, "Message Queue", "AWS SQS")
    Container(aiservice, "AI Service", "Python + FastAPI")
    Component(feedbackmod, "Módulo Feedback", "Backend API", "Provee feedback estructurado por competencia")
    Component(commsmod, "Módulo Communications", "Backend API", "Dispara comunicaciones automáticas")

    Rel(appcontroller, appservice, "Delega lógica", "in-process")
    Rel(appservice, stagevalidator, "Valida transición", "in-process")
    Rel(appservice, apprepo, "Lee y escribe", "in-process")
    Rel(appservice, eventpublisher, "Publica eventos", "in-process")
    Rel(appservice, scoreaggregator, "Consolida ranking", "in-process")
    Rel(apprepo, db, "SQL queries", "Prisma")
    Rel(eventpublisher, queue, "application.created / stage_changed", "SQS SDK")
    Rel(queue, aiservice, "Dispara evaluación IA", "SQS poll")
    Rel(queue, commsmod, "Dispara comunicación", "SQS poll")
    Rel(scoreaggregator, feedbackmod, "Lee feedback del panel", "in-process")
    Rel(scoreaggregator, apprepo, "Lee AIEvaluation", "in-process")
```

---

#### Módulo Communications (Automatización)

Sistema de reglas por etapa: el reclutador configura una vez, el sistema actúa de forma autónoma. Template rendering con variables dinámicas desacopla contenido del mecanismo de envío.

```mermaid
C4Component
    title Nivel 3 — Módulo Communications (Backend API)

    Container_Boundary(api, "Backend API — Módulo Communications") {
        Component(commscontroller, "Communications Controller", "Fastify Router", "Endpoints REST: CRUD de plantillas, historial de mensajes, preview de mensaje")
        Component(commsworker, "Communications Worker", "SQS Consumer", "Consume eventos communication.send desde la queue y orquesta el envío")
        Component(ruleengine, "Rule Engine", "TypeScript", "Evalúa qué plantilla aplica según la etapa del pipeline y el tenant")
        Component(templaterenderer, "Template Renderer", "Handlebars / Mustache", "Renderiza plantillas con variables dinámicas del candidato, vacante y empresa")
        Component(emailsender, "Email Sender", "SendGrid SDK", "Envía emails transaccionales y registra estado de entrega")
        Component(smssender, "SMS Sender", "Twilio SDK", "Envía SMS y registra estado de entrega")
        Component(messagerepo, "Message Repository", "Prisma ORM", "Persiste historial de mensajes enviados con estado y respuestas del candidato")
        Component(replyhandler, "Reply Handler", "Webhook receiver", "Recibe respuestas de candidatos via webhook de SendGrid y las centraliza en el hilo")
    }

    ContainerDb(db, "PostgreSQL", "Base de datos")
    Container(queue, "Message Queue", "AWS SQS")
    System_Ext(sendgrid, "SendGrid", "Email delivery")
    System_Ext(twilio, "Twilio", "SMS delivery")

    Rel(queue, commsworker, "Entrega communication.send", "SQS poll")
    Rel(commsworker, ruleengine, "Consulta regla activa", "in-process")
    Rel(ruleengine, db, "Lee CommunicationTemplate", "Prisma")
    Rel(ruleengine, templaterenderer, "Plantilla + variables", "in-process")
    Rel(templaterenderer, emailsender, "HTML renderizado", "in-process")
    Rel(templaterenderer, smssender, "Texto renderizado", "in-process")
    Rel(emailsender, sendgrid, "Envía email", "REST API")
    Rel(smssender, twilio, "Envía SMS", "REST API")
    Rel(emailsender, messagerepo, "Registra envío", "in-process")
    Rel(smssender, messagerepo, "Registra envío", "in-process")
    Rel(messagerepo, db, "Persiste Message", "Prisma")
    Rel(sendgrid, replyhandler, "Webhook respuesta candidato", "HTTP POST")
    Rel(replyhandler, messagerepo, "Actualiza candidate_reply", "in-process")
    Rel(commscontroller, messagerepo, "Lee historial", "in-process")
```
