# User Stories — LTI ATS

## 1. Smart Screening con IA para nuevas candidaturas

**Título:** Evaluacion automatica de candidatos con IA

Como **Reclutador / HR**  
Quiero **que LTI analice automaticamente el CV de cada candidato contra los criterios de la vacante**  
Para **priorizar los perfiles con mayor compatibilidad y reducir el tiempo de cribado manual**

**Criterios de aceptación:**

- Given una vacante publicada con descripcion, requisitos y etapas de pipeline configuradas, When un candidato envia su candidatura con CV valido, Then LTI debe crear una `Application` en estado `active` asociada al `Job` y al `Candidate`.
- Given una candidatura creada, When se publica el evento `application.created`, Then el AI Service debe procesar el CV y devolver `ai_score`, `ai_summary`, `ai_score_detail`, `ai_tags` y `model_version`.
- Given que el AI Service completa la evaluacion, When el backend recibe el evento `ai.evaluation.completed`, Then debe actualizar la `Application` y crear un registro `AIEvaluation`.
- Given una candidatura evaluada, When el reclutador abre el pipeline de la vacante, Then debe ver al candidato con score global de 0 a 100, resumen ejecutivo y desglose por dimensiones como skills, experiencia y fit.
- Given un CV con informacion insuficiente, When el AI Service no puede evaluar con confianza, Then la candidatura debe marcarse como "incompleta" o equivalente y enviarse a una cola de revision manual.
- Given un score entre 50 y 70, When el reclutador visualiza el candidato, Then LTI debe mostrar una recomendacion de revision manual antes de permitir un descarte definitivo.
- Given que el reclutador decide sobrescribir la recomendacion IA, When confirma la accion, Then LTI debe solicitar una justificacion y guardar autor, timestamp y motivo.

**Notas técnicas:**

- Usar flujo asincrono con Message Queue para no bloquear la creacion de candidaturas.
- Persistir evaluaciones historicas en `AIEvaluation` para auditoria y comparacion entre versiones del modelo.
- Asegurar aislamiento multi-tenant validando `company_id` en `Candidate`, `Job` y `Application`.
- Almacenar el CV en S3/GCS y exponerlo al AI Service mediante URL segura o mecanismo equivalente.

## 2. Pipeline Kanban colaborativo por vacante

**Título:** Gestion visual del funnel de candidatos

Como **Reclutador / HR**  
Quiero **gestionar candidatos en un pipeline Kanban por vacante**  
Para **tener visibilidad en tiempo real del estado de cada proceso y coordinar decisiones sin hojas de calculo externas**

**Criterios de aceptación:**

- Given una vacante con etapas configuradas, When el reclutador abre el pipeline, Then LTI debe mostrar columnas ordenadas segun `PipelineStage.order`.
- Given una candidatura activa, When el reclutador la mueve de una etapa a otra valida, Then LTI debe actualizar `Application.stage_id` y registrar el cambio con autor y timestamp.
- Given una transicion no permitida por la configuracion del pipeline, When el reclutador intenta mover una candidatura, Then LTI debe bloquear la accion y mostrar el motivo.
- Given que una candidatura cambia de etapa, When el backend confirma el cambio, Then debe publicar el evento `application.stage_changed`.
- Given un candidato con evaluacion IA disponible, When se muestra en el Kanban, Then la tarjeta debe incluir al menos nombre, etapa actual, score IA, fuente y estado de revision.
- Given multiples usuarios del mismo tenant visualizando la vacante, When una candidatura cambia de etapa, Then la vista debe reflejar el nuevo estado sin requerir recarga manual o con actualizacion claramente disponible.

**Notas técnicas:**

- Implementar la logica de transiciones en el modulo `applications` mediante un `Stage Transition Validator`.
- El evento `application.stage_changed` debe habilitar automatizaciones de comunicacion y notificaciones.
- El hiring manager debe ver solo la informacion necesaria segun RBAC.

## 3. Feedback estructurado del Hiring Manager

**Título:** Revision de candidatos por Hiring Manager

Como **Hiring Manager**  
Quiero **revisar candidatos preseleccionados y dejar feedback estructurado por competencias**  
Para **alinear la decision con HR de forma trazable y reducir ciclos de aprobacion**

**Criterios de aceptación:**

- Given que un reclutador mueve una candidatura a revision de manager, When se guarda el cambio de etapa, Then LTI debe notificar al Hiring Manager por email y notificacion in-app.
- Given que el Hiring Manager abre una candidatura asignada, When revisa el perfil, Then debe poder ver datos relevantes del candidato, resumen IA, score y contexto de la vacante.
- Given que el Hiring Manager emite feedback, When envia la evaluacion, Then LTI debe guardar `scores`, `recommendation`, `comments`, `submitted_by` y `submitted_at`.
- Given que el Hiring Manager intenta rechazar un candidato sin comentario, When envia el feedback, Then LTI debe bloquear la accion y solicitar una justificacion minima.
- Given que el Hiring Manager no responde en 48 horas, When se cumple el plazo desde la notificacion inicial, Then LTI debe generar una alerta automatica al reclutador.
- Given que Reclutador y Hiring Manager tienen recomendaciones contradictorias, When el reclutador revisa la decision, Then LTI debe permitir asignar un tercer revisor o marcar la candidatura como escalada.
- Given que se toma una decision conjunta, When el reclutador confirma avance o descarte, Then LTI debe registrar autor, timestamp y decision final.

**Notas técnicas:**

- Usar la entidad `Feedback` para almacenar evaluaciones por candidatura y, cuando aplique, por entrevista.
- Aplicar RBAC para que usuarios con rol `hiring_manager` solo accedan a candidaturas de vacantes asignadas.
- La alerta de 48 horas puede ejecutarse mediante worker programado o evento diferido en la cola.

## 4. Comunicaciones automatizadas con candidatos

**Título:** Mensajeria automatica por cambio de etapa

Como **Reclutador / HR**  
Quiero **configurar plantillas y reglas de comunicacion por etapa del pipeline**  
Para **mantener informados a los candidatos sin enviar mensajes manuales repetitivos**

**Criterios de aceptación:**

- Given una empresa con plantillas activas, When el reclutador configura una regla para una etapa, Then LTI debe guardar plantilla, canal, asunto, cuerpo, variables disponibles y estado activo.
- Given una candidatura que cambia de etapa, When existe una regla activa para esa etapa, Then LTI debe generar un mensaje personalizado usando datos del candidato, vacante y empresa.
- Given una regla configurada con revision previa, When se dispara el mensaje, Then el reclutador debe poder previsualizar, editar y aprobar el contenido antes del envio.
- Given una regla configurada sin revision previa, When se dispara el cambio de etapa, Then LTI debe enviar el mensaje automaticamente por el canal definido.
- Given que el mensaje se envia correctamente, When el proveedor confirma el envio, Then LTI debe crear un registro `Message` con `status`, `sent_at`, `template_id` y destinatario.
- Given que el email rebota o falla, When SendGrid o el proveedor devuelve error, Then LTI debe marcar el mensaje como `bounced` o `failed` y alertar al reclutador.
- Given que el candidato responde al email, When LTI recibe el webhook de respuesta, Then debe centralizar la respuesta en el hilo de la candidatura y notificar al reclutador.

**Notas técnicas:**

- Usar `CommunicationTemplate` para reglas y plantillas por tenant.
- Renderizar variables con un motor tipo Handlebars o Mustache.
- Integrar SendGrid para email y Twilio para SMS cuando el canal este habilitado.
- Mantener historial completo en `Message` para auditoria y experiencia del candidato.

## 5. Publicacion multicanal de vacantes

**Título:** Publicacion centralizada de vacantes

Como **Reclutador / HR**  
Quiero **publicar una vacante en multiples canales desde LTI**  
Para **ampliar el alcance de candidatos sin duplicar carga operativa**

**Criterios de aceptación:**

- Given una vacante en estado `draft` con informacion obligatoria completa, When el reclutador selecciona canales de publicacion, Then LTI debe permitir elegir portal propio, LinkedIn e Indeed segun integraciones disponibles.
- Given que el reclutador confirma la publicacion, When al menos un canal responde exitosamente, Then LTI debe cambiar el estado del `Job` a `published` y registrar `published_at`.
- Given que se publica una vacante, When el canal devuelve identificador externo o URL, Then LTI debe guardarlo en `Job.channels`.
- Given que un canal falla durante la publicacion, When los demas canales son exitosos, Then LTI debe mostrar el resultado parcial y permitir reintentar solo el canal fallido.
- Given una vacante publicada, When un candidato aplica desde cualquier canal soportado, Then LTI debe registrar la fuente en `Candidate.source` o en la candidatura asociada.
- Given una vacante sin campos obligatorios, When el reclutador intenta publicarla, Then LTI debe bloquear la accion e indicar los campos faltantes.

**Notas técnicas:**

- Implementar conectores en el modulo `integrations` para LinkedIn e Indeed.
- El portal propio debe generar una URL publica de aplicacion asociada al `Job`.
- La publicacion debe ser idempotente para evitar duplicados ante reintentos.

## 6. Auditoria, seguridad y trazabilidad de decisiones

**Título:** Registro auditable de acciones criticas

Como **Administrador de Talent Acquisition**  
Quiero **contar con trazabilidad de evaluaciones, feedback, descartes y cambios de etapa**  
Para **cumplir requisitos de equidad, auditoria interna y mejora continua del proceso de contratacion**

**Criterios de aceptación:**

- Given una accion critica sobre una candidatura, When un usuario cambia etapa, descarta, sobrescribe score, aprueba o rechaza, Then LTI debe registrar usuario, timestamp, accion y justificacion cuando aplique.
- Given que una candidatura fue evaluada por IA, When un administrador revisa el historial, Then debe poder identificar score, resumen, version del modelo y fecha de evaluacion.
- Given que un candidato solicita exportacion o eliminacion de datos, When el administrador ejecuta la accion, Then LTI debe soportar exportacion y soft delete segun politicas GDPR.
- Given un usuario autenticado, When intenta acceder a datos de otro tenant, Then LTI debe bloquear el acceso independientemente del endpoint utilizado.
- Given roles diferentes, When un usuario accede a una funcionalidad, Then LTI debe aplicar permisos diferenciados para `admin`, `recruiter` y `hiring_manager`.

**Notas técnicas:**

- Aplicar middleware multi-tenant obligatorio en todos los endpoints.
- Usar JWT con TTL corto y refresh tokens, apoyado en Auth0 o Supabase Auth.
- Considerar tabla de auditoria dedicada si los campos actuales no cubren trazabilidad completa.
- Cifrar datos sensibles en reposo y proteger archivos mediante URLs prefirmadas.

---

# PROMPT 2 — Product Backlog Priorizado

## Criterio de priorizacion

La priorizacion usa MoSCoW con foco en entregar primero el MVP funcional de LTI: recibir candidaturas, evaluarlas con IA, gestionarlas en pipeline, colaborar con manager y mantener trazabilidad basica. Las estimaciones son iniciales y usan Fibonacci en Story Points.

| ID | User Story | Prioridad | Story Points | Justificacion | Dependencias |
|---|---|---:|---:|---|---|
| PB-01 | Registro auditable de acciones criticas | Must | 8 | Es una capacidad transversal para seguridad, multi-tenant, RBAC y trazabilidad. Sin esta base, el producto no puede operar con datos sensibles de candidatos ni soportar decisiones auditables. | Ninguna. Debe habilitar `Company`, `User`, roles, autenticacion y aislamiento por tenant. |
| PB-02 | Publicacion centralizada de vacantes | Must | 8 | Permite crear y activar la demanda del sistema: sin vacantes publicadas no hay candidaturas ni flujo de seleccion. Para MVP puede iniciar con portal propio y dejar conectores externos en alcance progresivo. | PB-01 para permisos, tenant y usuarios reclutadores. |
| PB-03 | Evaluacion automatica de candidatos con IA | Must | 13 | Es el diferenciador principal de LTI y valida la hipotesis critica del producto: reducir cribado manual con scoring y resumen IA. Tiene alto valor y alta complejidad por AI Service, cola y persistencia de evaluaciones. | PB-01 para seguridad y auditoria; PB-02 para contar con `Job` activo y criterios de evaluacion. |
| PB-04 | Gestion visual del funnel de candidatos | Must | 8 | Convierte los resultados del screening en una herramienta operativa diaria para HR. Es esencial para visualizar etapas, mover candidatos y disparar eventos de proceso. | PB-01 para RBAC y tenant; PB-02 para etapas por vacante; PB-03 para mostrar score IA en tarjetas cuando exista. |
| PB-05 | Revision de candidatos por Hiring Manager | Should | 8 | Es clave para adopcion colaborativa y reduce desalineacion entre HR y managers. Se prioriza despues del flujo recruiter-core porque depende de pipeline, permisos y candidatos evaluados. | PB-01 para RBAC; PB-03 para score/resumen; PB-04 para mover candidatos a revision de manager. |
| PB-06 | Mensajeria automatica por cambio de etapa | Should | 8 | Mejora candidate experience y reduce ghosting, pero el producto puede validar el core inicialmente con mensajes manuales o plantillas simples. Se vuelve prioritaria una vez existan cambios de etapa confiables. | PB-01 para tenant y permisos; PB-04 para evento `application.stage_changed`; PB-05 para notificaciones relacionadas con decisiones si aplica. |

## Priorizacion MoSCoW por alcance

### Must

- **PB-01 — Registro auditable de acciones criticas:** base de seguridad, cumplimiento y confianza para operar un ATS con datos sensibles.
- **PB-02 — Publicacion centralizada de vacantes:** habilita la creacion de procesos y entrada de candidatos.
- **PB-03 — Evaluacion automatica de candidatos con IA:** principal propuesta de valor y mayor hipotesis de producto a validar.
- **PB-04 — Gestion visual del funnel de candidatos:** superficie operativa principal para reclutadores.

### Should

- **PB-05 — Revision de candidatos por Hiring Manager:** importante para colaboracion, pero puede entrar tras el primer flujo operativo de HR.
- **PB-06 — Mensajeria automatica por cambio de etapa:** aporta eficiencia y experiencia de candidato, aunque puede tener version reducida en MVP temprano.

### Could

- **Publicacion completa en LinkedIn e Indeed desde el dia 1:** deseable para alcance comercial, pero puede iniciar como portal propio y evolucionar a conectores nativos.
- **Actualizacion en tiempo real del Kanban:** valiosa para equipos colaborativos; si hay presion de alcance, puede resolverse primero con polling o refresh visible.
- **SMS como canal de comunicacion:** util para ciertos mercados, pero email transaccional cubre el caso base.

### Won't

- **Assessments tecnicos integrados:** queda fuera del MVP y pertenece al roadmap 9-15 meses.
- **Gestion de oferta y onboarding:** queda fuera del MVP y pertenece al roadmap 12-18 meses.
- **Analitica predictiva avanzada:** no entra en el primer backlog operativo; requiere datos historicos suficientes.
- **Co-piloto IA completo para redaccion:** puede incorporarse despues del core de screening, pipeline y comunicaciones.

---

# PROMPT 3 — Desglose Técnico de User Story Seleccionada

## User Story seleccionada

**PB-03 — Evaluacion automatica de candidatos con IA**

**Motivo de seleccion:** Es la historia mas relevante del backlog porque representa el diferenciador principal de LTI: transformar el cribado manual en un flujo asistido por IA. Aunque PB-01 y PB-02 son habilitadores, PB-03 valida la hipotesis central del producto y genera valor visible para el reclutador desde el MVP.

## Tickets técnicos tipo Jira

### LTI-101 — Crear modelo de datos para evaluaciones IA

**Descripción técnica:**  
Extender el esquema de base de datos para soportar evaluaciones IA de candidaturas. Deben existir campos en `Application` para score actual y una tabla `AIEvaluation` para historial auditable de cada evaluacion.

**Criterios de aceptación técnicos:**

- La tabla `Application` incluye `ai_score`, `ai_summary`, `ai_score_detail`, `discard_reason` y timestamps.
- La tabla `AIEvaluation` incluye `application_id`, `model_version`, `ai_score`, `ai_summary`, `score_detail`, `embedding`, `ai_tags`, `triggered_by` y `created_at`.
- Existen indices por `application_id`, `ai_score` y `created_at`.
- Las migraciones pueden ejecutarse en entorno local sin errores.
- La relacion `Application 1:N AIEvaluation` queda validada por claves foraneas.

**Tecnologías sugeridas:** PostgreSQL 16, pgvector, Prisma ORM o migraciones SQL, Node.js + TypeScript.

**Dependencias:** PB-01 para modelo base multi-tenant; PB-02 para `Job`, `Candidate` y `Application`.

**Estimación:** 6 horas.

### LTI-102 — Implementar endpoint de creación de candidatura con CV

**Descripción técnica:**  
Crear endpoint backend para recibir una candidatura, asociarla a una vacante publicada, almacenar el CV y crear una `Application` en estado `active`.

**Criterios de aceptación técnicos:**

- Existe endpoint `POST /public/jobs/:jobId/applications` o equivalente.
- El endpoint valida que el `Job` exista, pertenezca al tenant correcto y tenga estado `published`.
- El CV se almacena en S3/GCS o storage mock local mediante URL segura.
- Se crea o reutiliza un `Candidate` por email dentro del tenant.
- Se crea una `Application` asociada a `job_id`, `candidate_id` y etapa inicial del pipeline.
- La respuesta no expone datos internos sensibles ni credenciales de storage.

**Tecnologías sugeridas:** Fastify, TypeScript, Prisma ORM, AWS S3/GCS SDK, Zod o JSON Schema para validacion.

**Dependencias:** LTI-101; existencia de `Job` publicado y `PipelineStage` inicial.

**Estimación:** 8 horas.

### LTI-103 — Publicar evento `application.created` en la cola

**Descripción técnica:**  
Agregar publicacion de evento asincrono cuando se crea una candidatura, para desacoplar el procesamiento IA del request principal.

**Criterios de aceptación técnicos:**

- Al crear una `Application`, el backend publica evento `application.created`.
- El payload incluye `application_id`, `job_id`, `candidate_id`, `company_id`, `cv_url` y `triggered_by`.
- El evento se publica solo despues de persistir correctamente la candidatura.
- Si la publicacion falla, el error se registra y queda trazabilidad para reintento.
- Existe prueba automatizada que valida que el evento se emite con el payload esperado.

**Tecnologías sugeridas:** AWS SQS o Cloud Tasks, Node.js + TypeScript, Fastify, logger estructurado.

**Dependencias:** LTI-102.

**Estimación:** 5 horas.

### LTI-104 — Crear worker del AI Service para procesar CV

**Descripción técnica:**  
Implementar un worker en el AI Service que consuma eventos `application.created`, descargue el CV, extraiga texto y ejecute pipeline de evaluacion contra la descripcion de la vacante.

**Criterios de aceptación técnicos:**

- El worker consume mensajes `application.created` desde la cola.
- Descarga el CV usando `cv_url` o credenciales controladas del storage.
- Extrae texto de archivos PDF y DOCX soportados.
- Si el CV no tiene texto suficiente, genera resultado con estado `incomplete` o equivalente.
- Recupera descripcion y requisitos del `Job` o recibe contexto suficiente en el payload.
- Maneja errores con logs y evita perder mensajes sin trazabilidad.

**Tecnologías sugeridas:** Python, FastAPI, worker async, pdfplumber, python-docx, boto3/GCS SDK, SQS/Cloud Tasks client.

**Dependencias:** LTI-103; acceso controlado a storage; disponibilidad de datos de vacante.

**Estimación:** 13 horas.

### LTI-105 — Implementar motor de scoring y resumen IA

**Descripción técnica:**  
Construir el componente de scoring que evalua el CV contra la vacante y devuelve score global, desglose por dimensiones, tags y resumen ejecutivo orientado al reclutador.

**Criterios de aceptación técnicos:**

- El resultado incluye `ai_score` numerico entre 0 y 100.
- El resultado incluye `score_detail` con dimensiones minimas: skills, experiencia y fit.
- El resultado incluye `ai_summary` en lenguaje claro para reclutador.
- El resultado incluye `ai_tags` en formato JSON estructurado.
- El resultado incluye `model_version`.
- Para scores entre 50 y 70, el output marca recomendacion de revision manual.
- Existen tests unitarios con CVs de ejemplo para score alto, score medio e informacion insuficiente.

**Tecnologías sugeridas:** Python, LangChain o cliente directo OpenAI/Anthropic, Pydantic, pytest, pgvector/sentence-transformers si se genera embedding.

**Dependencias:** LTI-104.

**Estimación:** 13 horas.

### LTI-106 — Persistir resultados IA en backend

**Descripción técnica:**  
Crear consumidor o endpoint interno para recibir `ai.evaluation.completed`, actualizar la candidatura y registrar el historial en `AIEvaluation`.

**Criterios de aceptación técnicos:**

- El backend procesa evento `ai.evaluation.completed` de forma idempotente.
- Se actualiza `Application.ai_score`, `Application.ai_summary` y `Application.ai_score_detail`.
- Se crea un registro en `AIEvaluation` por cada evaluacion completada.
- Si la candidatura no existe o pertenece a otro tenant, el evento se rechaza y se registra el error.
- La actualizacion no sobreescribe manualmente notas o decisiones del reclutador.

**Tecnologías sugeridas:** Fastify, TypeScript, Prisma ORM, AWS SQS/Cloud Tasks, PostgreSQL.

**Dependencias:** LTI-101, LTI-105.

**Estimación:** 8 horas.

### LTI-107 — Mostrar score IA y resumen en el pipeline del reclutador

**Descripción técnica:**  
Actualizar la interfaz del pipeline para mostrar el score IA, resumen ejecutivo y estado de evaluacion en la tarjeta o detalle de candidatura.

**Criterios de aceptación técnicos:**

- La tarjeta de candidatura muestra nombre, score IA y estado: pendiente, evaluado, incompleto o error.
- El detalle del candidato muestra `ai_summary` y desglose por dimensiones.
- Los scores altos, medios y bajos tienen tratamiento visual diferenciable y accesible.
- Si la evaluacion aun esta pendiente, la UI muestra estado de carga sin bloquear acciones permitidas.
- La vista respeta permisos de `recruiter` y `hiring_manager`.

**Tecnologías sugeridas:** Next.js, TypeScript, Tailwind, React Query o SWR, API REST.

**Dependencias:** LTI-106; endpoint de consulta de pipeline/candidaturas.

**Estimación:** 8 horas.

### LTI-108 — Permitir sobrescritura manual del score con justificacion

**Descripción técnica:**  
Agregar funcionalidad para que el reclutador pueda avanzar, revisar o descartar un candidato aunque contradiga la recomendacion IA, solicitando justificacion obligatoria.

**Criterios de aceptación técnicos:**

- El reclutador puede confirmar una accion distinta a la recomendacion IA.
- La UI solicita justificacion obligatoria antes de guardar.
- El backend valida que la justificacion no este vacia.
- Se registra autor, timestamp, accion y motivo.
- La accion queda disponible para auditoria posterior.

**Tecnologías sugeridas:** Next.js, TypeScript, Fastify, Prisma ORM, PostgreSQL.

**Dependencias:** PB-01; LTI-107.

**Estimación:** 5 horas.

### LTI-109 — Pruebas end-to-end del flujo de Smart Screening

**Descripción técnica:**  
Crear pruebas integradas que cubran el flujo completo desde postulacion hasta visualizacion del score IA en el pipeline.

**Criterios de aceptación técnicos:**

- La prueba crea una vacante publicada con pipeline inicial.
- La prueba envia una candidatura con CV de ejemplo.
- Se valida que se crea `Application` y se publica `application.created`.
- Se simula o ejecuta respuesta `ai.evaluation.completed`.
- Se valida que `Application` y `AIEvaluation` quedan persistidas correctamente.
- Se valida que el frontend muestra score, resumen y estado de evaluacion.

**Tecnologías sugeridas:** Playwright, Vitest/Jest, pytest, testcontainers o base PostgreSQL de test, mocks de SQS y LLM.

**Dependencias:** LTI-102, LTI-103, LTI-106, LTI-107.

**Estimación:** 8 horas.

---

# PROMPT 4 — Estimación de Esfuerzo en Story Points

La siguiente estimación usa Fibonacci Scrum: 1, 2, 3, 5, 8, 13, 21. Como referencia inicial para planificacion, se considera una equivalencia aproximada de **1 Story Point = 4 a 6 horas**, ajustada segun incertidumbre, riesgo tecnico y dependencias.

| Ticket | Story Points | Justificación | Horas estimadas |
|---|---:|---|---:|
| LTI-101 — Crear modelo de datos para evaluaciones IA | 3 | Complejidad tecnica moderada por cambios de esquema, relaciones e indices. Riesgo bajo-medio si el modelo base multi-tenant ya existe. Tiene dependencia conceptual de `Application` y `AIEvaluation`, pero es ejecutable por un backend developer con alcance claro. | 12-18 h |
| LTI-102 — Implementar endpoint de creación de candidatura con CV | 5 | Requiere validaciones de negocio, manejo de archivos, creacion o reutilizacion de candidato y asociacion con vacante publicada. Riesgo medio por storage, seguridad del CV y reglas multi-tenant. Depende de LTI-101 y de la estructura base de jobs/pipeline. | 20-30 h |
| LTI-103 — Publicar evento `application.created` en la cola | 3 | Alcance acotado, pero con riesgo medio por asincronia, errores de publicacion e idempotencia inicial. Depende de LTI-102 porque el evento debe emitirse despues de persistir la candidatura. | 12-18 h |
| LTI-104 — Crear worker del AI Service para procesar CV | 8 | Alta complejidad por consumo de cola, descarga segura de CV, extraccion de texto PDF/DOCX y manejo de errores. Riesgo alto por formatos de CV, latencia y trazabilidad de fallos. Depende de LTI-103 y del acceso a storage. | 32-48 h |
| LTI-105 — Implementar motor de scoring y resumen IA | 13 | Es el ticket con mayor incertidumbre funcional y tecnica: prompts, consistencia del output, score multidimensional, tags, model version y pruebas con casos representativos. Riesgo alto porque impacta directamente la propuesta de valor del producto. Depende de LTI-104. | 52-78 h |
| LTI-106 — Persistir resultados IA en backend | 5 | Complejidad media por procesamiento idempotente, actualizacion transaccional de `Application` y creacion historica en `AIEvaluation`. Riesgo medio por eventos duplicados, tenant incorrecto o resultados incompletos. Depende de LTI-101 y LTI-105. | 20-30 h |
| LTI-107 — Mostrar score IA y resumen en el pipeline del reclutador | 5 | Incluye trabajo frontend, estados de carga/error, visualizacion accesible y consumo de API. Riesgo medio por dependencia del endpoint de pipeline y por representar correctamente estados asincronos. Depende de LTI-106. | 20-30 h |
| LTI-108 — Permitir sobrescritura manual del score con justificacion | 3 | Alcance pequeno-medio, con frontend y backend acotados. El riesgo principal es asegurar validacion obligatoria y registro auditable sin romper decisiones del pipeline. Depende de PB-01 y LTI-107. | 12-18 h |
| LTI-109 — Pruebas end-to-end del flujo de Smart Screening | 5 | Requiere orquestar backend, eventos, mocks de IA/cola y validacion frontend. Riesgo medio-alto por fragilidad de entornos integrados, aunque el alcance es claro. Depende de LTI-102, LTI-103, LTI-106 y LTI-107. | 20-30 h |
| **Total estimado** | **50 SP** | Esfuerzo total inicial para entregar la User Story PB-03 con backend, AI Service, frontend, persistencia y pruebas. El mayor riesgo se concentra en scoring IA, extraccion de CV y flujo asincrono end-to-end. | **200-300 h** |

## Lectura Agile de la estimación

- **Tickets recomendados para Sprint 1:** LTI-101, LTI-102, LTI-103 y preparacion parcial de LTI-104.
- **Tickets recomendados para Sprint 2:** LTI-104, LTI-105 y LTI-106.
- **Tickets recomendados para Sprint 3:** LTI-107, LTI-108 y LTI-109.
- **Riesgo principal:** LTI-105 debe tener spike tecnico temprano si el equipo no tiene prompts, datasets de CV o criterios de scoring suficientemente claros.

---

# PROMPT 5 — Flujo Completo Product Management + Engineering

## 1. User Stories estructuradas

### US-01 — Smart Screening con IA

**Como** Reclutador / HR  
**Quiero** que LTI analice automaticamente el CV de cada candidato contra los criterios de la vacante  
**Para** priorizar perfiles con mayor compatibilidad y reducir el tiempo de cribado manual.

**Trazabilidad PRD:** Seccion 1.3 MVP "Smart Screening con IA"; Seccion 2.1 "Smart Screening con IA"; entidades `Application`, `Candidate`, `AIEvaluation`.

**Criterios de aceptación:**

- Given una vacante publicada con descripcion y requisitos, When un candidato aplica con CV valido, Then LTI crea una candidatura asociada a la vacante.
- Given una candidatura creada, When se publica `application.created`, Then el AI Service procesa el CV contra la Job Description.
- Given que la evaluacion IA finaliza, When el backend recibe `ai.evaluation.completed`, Then actualiza `Application` y crea un registro `AIEvaluation`.
- Given un candidato evaluado, When el reclutador abre el pipeline, Then visualiza score 0-100, resumen ejecutivo y desglose por skills, experiencia y fit.
- Given un CV con informacion insuficiente, When la IA no puede evaluar con confianza, Then la candidatura queda marcada para revision manual.
- Given que el reclutador contradice la recomendacion IA, When confirma la accion, Then debe registrar una justificacion auditable.

**Notas técnicas:** Flujo asincrono con queue, AI Service separado en Python/FastAPI, almacenamiento de CV en S3/GCS y persistencia en PostgreSQL + pgvector.

### US-02 — Pipeline Kanban de candidaturas

**Como** Reclutador / HR  
**Quiero** gestionar candidatos en un pipeline Kanban por vacante  
**Para** tener visibilidad del estado del proceso y coordinar decisiones sin hojas externas.

**Trazabilidad PRD:** Seccion 1.3 MVP "Pipeline Visual Kanban"; Seccion 2.2 colaboracion HR + Manager; entidades `PipelineStage` y `Application`.

**Criterios de aceptación:**

- Given una vacante con etapas configuradas, When el reclutador abre el pipeline, Then ve columnas ordenadas por `PipelineStage.order`.
- Given una candidatura activa, When se mueve a otra etapa valida, Then LTI actualiza `Application.stage_id`.
- Given una transicion invalida, When el usuario intenta mover la tarjeta, Then LTI bloquea la accion y muestra el motivo.
- Given un cambio de etapa exitoso, When el backend confirma la actualizacion, Then publica `application.stage_changed`.
- Given un candidato con score IA, When aparece en el Kanban, Then la tarjeta muestra nombre, etapa, score, fuente y estado.

**Notas técnicas:** Validar transiciones en backend, emitir eventos de dominio y respetar RBAC por rol.

### US-03 — Feedback estructurado del Hiring Manager

**Como** Hiring Manager  
**Quiero** revisar candidatos preseleccionados y dejar feedback por competencias  
**Para** alinear decisiones con HR de forma trazable.

**Trazabilidad PRD:** Seccion 1.3 MVP "Colaboracion basica HR + Manager"; Seccion 2.2 "Colaboracion HR + Hiring Manager"; entidad `Feedback`.

**Criterios de aceptación:**

- Given un candidato movido a revision de manager, When se guarda el cambio, Then LTI notifica al Hiring Manager.
- Given que el manager abre el perfil, When revisa la candidatura, Then ve datos relevantes, resumen IA y contexto de la vacante.
- Given que el manager envia feedback, When completa la evaluacion, Then LTI guarda scores, recomendacion, comentarios, autor y fecha.
- Given un rechazo sin comentario, When el manager intenta enviarlo, Then LTI bloquea la accion y solicita justificacion minima.
- Given que el manager no responde en 48 horas, When vence el plazo, Then LTI alerta al reclutador.

**Notas técnicas:** RBAC para que el manager solo vea vacantes asignadas; feedback persistido y auditado.

### US-04 — Comunicaciones automatizadas con candidatos

**Como** Reclutador / HR  
**Quiero** configurar plantillas y reglas de comunicacion por etapa  
**Para** mantener informados a los candidatos sin mensajes manuales repetitivos.

**Trazabilidad PRD:** Seccion 1.3 MVP "Automatizacion de comunicaciones"; Seccion 2.3; entidades `CommunicationTemplate` y `Message`.

**Criterios de aceptación:**

- Given una plantilla activa para una etapa, When una candidatura entra a esa etapa, Then LTI genera un mensaje personalizado.
- Given una regla sin revision previa, When ocurre el trigger, Then LTI envia el mensaje automaticamente.
- Given una regla con revision previa, When ocurre el trigger, Then el reclutador puede editar y aprobar antes de enviar.
- Given que el proveedor confirma envio, When LTI recibe la respuesta, Then registra estado y timestamp en `Message`.
- Given que el email rebota, When el proveedor reporta fallo, Then LTI alerta al reclutador.

**Notas técnicas:** Motor de reglas por etapa, rendering con Handlebars/Mustache, SendGrid para email y webhook de respuestas.

### US-05 — Publicacion centralizada de vacantes

**Como** Reclutador / HR  
**Quiero** publicar una vacante en multiples canales desde LTI  
**Para** ampliar el alcance de candidatos sin duplicar trabajo operativo.

**Trazabilidad PRD:** Seccion 1.3 MVP "Job posting multicanal"; entidad `Job`; integraciones LinkedIn, Indeed y portal propio.

**Criterios de aceptación:**

- Given una vacante en draft con campos obligatorios, When el reclutador selecciona canales, Then puede elegir portal propio, LinkedIn e Indeed segun integraciones disponibles.
- Given que al menos un canal publica correctamente, When finaliza la publicacion, Then el `Job` cambia a `published`.
- Given que un canal devuelve URL externa, When LTI recibe la respuesta, Then la guarda en `Job.channels`.
- Given que un canal falla, When otros canales fueron exitosos, Then LTI muestra resultado parcial y permite reintento del canal fallido.

**Notas técnicas:** Publicacion idempotente, conectores en modulo `integrations` y URL publica para portal propio.

## 2. Product Backlog priorizado MoSCoW

| ID | User Story | Prioridad | Story Points | Justificación | Dependencias |
|---|---|---:|---:|---|---|
| PB5-01 | US-01 — Smart Screening con IA | Must | 13 | Es el diferenciador central de LTI y valida la promesa de reducir el cribado manual. Alto valor de producto y alto riesgo tecnico por IA, cola y persistencia. | US-05 para vacantes publicadas; base de seguridad y tenant. |
| PB5-02 | US-02 — Pipeline Kanban de candidaturas | Must | 8 | Es la superficie operativa principal del reclutador y permite accionar los resultados del screening. | US-01 para score visible; US-05 para pipeline por vacante. |
| PB5-03 | US-05 — Publicacion centralizada de vacantes | Must | 8 | Habilita entrada de candidaturas. Para MVP puede iniciar con portal propio y evolucionar a canales externos. | Modelo `Company`, `User`, `Job`; permisos de recruiter. |
| PB5-04 | US-03 — Feedback estructurado del Hiring Manager | Should | 8 | Aumenta colaboracion y adopcion del manager, pero puede entregarse despues del flujo recruiter-core. | US-01 y US-02. |
| PB5-05 | US-04 — Comunicaciones automatizadas con candidatos | Should | 8 | Mejora candidate experience y reduce ghosting; depende de eventos de etapa estables. | US-02; plantillas por tenant. |
| PB5-06 | Analitica predictiva de reclutamiento | Could | 13 | Valiosa para roadmap, pero requiere datos historicos suficientes y no bloquea MVP. | Uso sostenido de pipeline, feedback y mensajes. |
| PB5-07 | Assessments tecnicos integrados | Won't | 13 | Fuera del alcance MVP; corresponde a roadmap 9-15 meses. | Integraciones externas y madurez del proceso. |

## 3. User Story más importante seleccionada

**Seleccion:** PB5-01 / US-01 — Smart Screening con IA.

**Razonamiento de producto y delivery:** Esta historia concentra la propuesta de valor unica de LTI: "el ATS que hace el trabajo, no solo lo registra". Permite validar la hipotesis critica de confianza en IA para screening, reduce tiempo operativo del reclutador y alimenta el pipeline con informacion accionable. Aunque requiere habilitadores como vacantes y seguridad, es la historia que mas diferencia a LTI de un ATS tradicional.

## 4. Tickets técnicos tipo Jira para US-01

| Ticket | Título | Descripción técnica | Criterios de aceptación técnicos | Tecnologías sugeridas | Dependencias |
|---|---|---|---|---|---|
| LTI5-101 | Modelo de datos para Smart Screening | Crear o extender tablas `Application` y `AIEvaluation` para guardar score actual, resumen, detalle, tags, version de modelo e historial de evaluaciones. | Migraciones ejecutan sin error; `AIEvaluation` referencia `Application`; existen indices por `application_id` y `ai_score`; campos soportan score 0-100 y JSON estructurado. | PostgreSQL 16, pgvector, Prisma ORM, TypeScript. | Modelo base `Company`, `Job`, `Candidate`. |
| LTI5-102 | Endpoint de postulacion con CV | Implementar endpoint publico para recibir candidatura, validar vacante publicada, guardar CV y crear `Candidate` + `Application`. | Valida `Job.published`; guarda CV con URL segura; crea/reutiliza candidato por email; asigna etapa inicial; no expone credenciales. | Fastify, TypeScript, Prisma, S3/GCS SDK, Zod/JSON Schema. | LTI5-101; US-05. |
| LTI5-103 | Evento `application.created` | Publicar evento asincrono despues de crear la candidatura para disparar evaluacion IA. | Payload incluye `application_id`, `job_id`, `candidate_id`, `company_id`, `cv_url`; se publica solo tras commit; errores quedan logueados para reintento. | AWS SQS/Cloud Tasks, TypeScript, logger estructurado. | LTI5-102. |
| LTI5-104 | Worker de procesamiento de CV | Consumir `application.created`, descargar CV, extraer texto y preparar input de evaluacion. | Consume mensajes; soporta PDF/DOCX; detecta texto insuficiente; maneja errores sin perder trazabilidad; obtiene contexto de la vacante. | Python, FastAPI worker, pdfplumber, python-docx, boto3/GCS SDK. | LTI5-103; storage. |
| LTI5-105 | Motor de scoring IA | Evaluar CV contra Job Description y producir score, resumen, detalle y tags en formato estable. | Devuelve `ai_score` 0-100; `score_detail` con skills, experiencia y fit; `ai_summary`; `ai_tags`; `model_version`; marca revision manual para zona gris 50-70. | Python, Pydantic, OpenAI/Anthropic API, pytest. | LTI5-104. |
| LTI5-106 | Persistencia de resultado IA | Procesar `ai.evaluation.completed`, actualizar `Application` y crear `AIEvaluation`. | Procesamiento idempotente; actualiza score/resumen/detalle; crea historial; rechaza tenant inconsistente; no sobrescribe decisiones humanas. | Fastify, TypeScript, Prisma, PostgreSQL, SQS/Cloud Tasks. | LTI5-101, LTI5-105. |
| LTI5-107 | UI de score IA en pipeline | Mostrar score, resumen y estado de evaluacion en tarjeta/detalle del candidato. | Estados pendiente/evaluado/incompleto/error; score visible y accesible; resumen y desglose disponibles; respeta permisos de recruiter/manager. | Next.js, TypeScript, Tailwind, React Query/SWR. | LTI5-106; US-02. |
| LTI5-108 | Sobrescritura manual con justificacion | Permitir al reclutador contradecir recomendacion IA registrando motivo obligatorio. | UI solicita justificacion; backend valida no vacio; guarda autor, timestamp, accion y motivo; queda auditable. | Next.js, Fastify, Prisma, PostgreSQL. | LTI5-107; auditoria/RBAC. |
| LTI5-109 | Pruebas E2E Smart Screening | Validar flujo completo: postulacion, evento, evaluacion, persistencia y visualizacion. | Test crea vacante; envia CV; valida `application.created`; simula `ai.evaluation.completed`; verifica `Application`, `AIEvaluation` y UI. | Playwright, Vitest/Jest, pytest, mocks de SQS y LLM. | LTI5-102, LTI5-103, LTI5-106, LTI5-107. |

## 5. Estimación de tickets con Fibonacci

| Ticket | Story Points | Justificación | Horas estimadas |
|---|---:|---|---:|
| LTI5-101 | 3 | Complejidad media-baja por migraciones y relaciones conocidas. Riesgo moderado por pgvector y estructura historica, pero el alcance es claro. | 12-18 h |
| LTI5-102 | 5 | Requiere backend, validaciones, storage y reglas de negocio. Riesgo medio por seguridad de CV y tenant. | 20-30 h |
| LTI5-103 | 3 | Ticket acotado de mensajeria, con riesgo medio por publicacion confiable y manejo de fallos. | 12-18 h |
| LTI5-104 | 8 | Mayor esfuerzo por worker, formatos de CV, descarga segura y errores asincronos. Riesgo alto por variabilidad de documentos. | 32-48 h |
| LTI5-105 | 13 | Mayor incertidumbre por calidad del scoring, prompts, consistencia JSON y validacion con casos reales. Es el punto tecnico de mas riesgo. | 52-78 h |
| LTI5-106 | 5 | Complejidad media por idempotencia, actualizacion transaccional y validacion de tenant. | 20-30 h |
| LTI5-107 | 5 | Trabajo frontend con estados asincronos y visualizacion clara del score. Riesgo medio por dependencia del pipeline. | 20-30 h |
| LTI5-108 | 3 | Alcance pequeno con UI + backend, pero requiere auditoria obligatoria y validaciones. | 12-18 h |
| LTI5-109 | 5 | Pruebas integradas con varios componentes y mocks. Riesgo medio por estabilidad del entorno E2E. | 20-30 h |
| **Total US-01** | **50 SP** | Incluye backend, AI Service, frontend, persistencia, eventos y pruebas para entregar Smart Screening usable en MVP. | **200-300 h** |

## 6. Matriz de trazabilidad PRD → User Story → Tickets

| Fuente PRD | Requisito de producto | User Story | Tickets relacionados |
|---|---|---|---|
| 1.3 MVP Smart Screening con IA | Analizar CVs y generar score de compatibilidad por posicion. | US-01 | LTI5-101, LTI5-104, LTI5-105, LTI5-106 |
| 2.1 Flujo Smart Screening | Candidato aplica, IA analiza, score aparece en pipeline y reclutador decide. | US-01 | LTI5-102, LTI5-103, LTI5-106, LTI5-107, LTI5-108 |
| 3.1 Modelo de datos | `Application`, `Candidate`, `AIEvaluation`, `ai_score`, `ai_summary`, `ai_score_detail`. | US-01 | LTI5-101, LTI5-106 |
| 4.3 Flujo de datos principal | Evento `application.created`, AI Service, evento `ai.evaluation.completed`. | US-01 | LTI5-103, LTI5-104, LTI5-105, LTI5-106 |
| 1.3 Pipeline Visual Kanban | Mostrar estado de candidatos y score en tiempo real. | US-02 | LTI5-107 |
| 1.3 Colaboracion HR + Manager | Decisiones trazables y feedback compartido. | US-03 | LTI5-108 |
| 4.4 Seguridad | Multi-tenant, RBAC y datos sensibles protegidos. | US-01, US-02, US-03 | LTI5-101, LTI5-102, LTI5-106, LTI5-108 |

## 7. Recomendación de ejecución Scrum

- **Sprint 1:** LTI5-101, LTI5-102, LTI5-103. Objetivo: aceptar candidaturas y disparar evaluacion asincrona.
- **Sprint 2:** LTI5-104, LTI5-105, LTI5-106. Objetivo: procesar CV, generar score IA y persistir resultado.
- **Sprint 3:** LTI5-107, LTI5-108, LTI5-109. Objetivo: entregar experiencia visible al reclutador y validar flujo end-to-end.

**Riesgo principal:** La calidad del scoring IA debe validarse con CVs reales o sintéticos representativos antes de comprometer criterios de descarte automatico. La recomendacion para MVP es usar la IA como apoyo y mantener intervencion humana obligatoria en zona gris o descarte.
