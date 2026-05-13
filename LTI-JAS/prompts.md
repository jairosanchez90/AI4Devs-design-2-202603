1. PROMPT BASE — GENERAR USER STORIES (PRD → Historias de Usuario)

Prompt 1: User Stories desde PRD

Actúa como un Product Manager senior y Business Analyst.

A partir del siguiente PRD (LTI-JASS.MD), genera User Stories completas.

Requisitos:
- Mínimo 2 User Stories (puedes generar más si es necesario).
- Usa formato estándar:

Título:
Como [tipo de usuario]
Quiero [acción]
Para [beneficio]

Criterios de aceptación:
- Deben ser claros, medibles y testeables.
- Usa formato Given / When / Then cuando sea posible.

Notas técnicas:
- Incluye consideraciones técnicas si aplican.
- Mantén enfoque en producto digital LTI.

Organiza las historias de forma clara y numerada.

Salida LTI-JAS/UserStories-JAS.md

# Conclusion:

Este prompt fue útil para transformar el PRD en historias de usuario claras y accionables. Generó una base funcional para el trabajo posterior, especialmente porque separó actores, beneficios, criterios de aceptación y notas técnicas. Su principal fortaleza fue ordenar el alcance inicial del producto; su limitación fue que no incluía priorización ni desglose técnico.


2. PROMPT PARA PRODUCT BACKLOG PRIORITIZADO


Prompt 2: Product Backlog con priorización

Actúa como Product Manager experto en Agile Scrum.

Usando las User Stories generadas a partir del PRD LTI-JASS.MD, crea un Product Backlog priorizado.

Requisitos:
- Ordena las User Stories por prioridad usando metodología MoSCoW (Must, Should, Could, Won't).
- Justifica brevemente cada prioridad.
- Añade una estimación inicial de esfuerzo (Story Points usando Fibonacci: 1,2,3,5,8,13).
- Identifica dependencias entre historias si existen.

Formato de salida:
- Tabla o lista estructurada
- Incluye: ID, User Story, Prioridad, Story Points, Justificación

Salida en LTI-JAS/UserStories-JAS.md, secciona el resultado como PROMPT 2 para que quede separado 

# Conclusion:

Este prompt aportó visión de producto y ayudó a ordenar las User Stories según valor, urgencia y dependencias. La metodología MoSCoW permitió distinguir qué debía entrar en el MVP y qué podía quedar para fases posteriores. Fue especialmente útil para convertir historias en un backlog gestionable por Scrum.



3. PROMPT PARA DESGLOSE DE TICKETS TÉCNICOS (SLICING)

Prompt 3: Tickets técnicos (Task Breakdown)

Actúa como Tech Lead y Product Manager en un equipo Scrum.

Selecciona la User Story más relevante del backlog LTI-JASS.

Desglósala en Tickets técnicos implementables.

Requisitos:
- Cada ticket debe ser pequeño, ejecutable por un desarrollador.
- Deben incluir frontend, backend, base de datos si aplica.
- Usa formato tipo Jira:

Título del ticket
Descripción técnica
Criterios de aceptación técnicos
Tecnologías sugeridas
Dependencias
Estimación (horas o story points)

Incluye mínimo 5 tickets.

Salida en LTI-JAS/UserStories-JAS.md, secciona el resultado como PROMPT 3 para que quede separado 

# Conclusion:

Este prompt fue clave para bajar la estrategia de producto a trabajo ejecutable por ingeniería. El desglose en tickets tipo Jira permitió identificar tareas de backend, frontend, base de datos, AI Service y pruebas. Su principal valor fue hacer visible el esfuerzo real necesario para implementar la User Story más importante.


🎯 4. PROMPT PARA ESTIMACIÓN (FIBONACCI / POKER)


Prompt 4: Estimación de esfuerzo

Actúa como Agile Coach y Scrum Master.

A partir de los tickets técnicos de la User Story seleccionada del sistema LTI-JASS, realiza una estimación de esfuerzo.

Requisitos:
- Usa Story Points con la serie Fibonacci (1,2,3,5,8,13,21).
- Justifica cada estimación considerando:
  - Complejidad técnica
  - Riesgo
  - Dependencias
  - Esfuerzo de desarrollo

Opcional:
- Traduce Story Points a horas aproximadas.

Entrega en formato tabla:
Ticket | Story Points | Justificación | Horas estimadas

Salida en LTI-JAS/UserStories-JAS.md, secciona el resultado como PROMPT 4 para que quede separado 

# Conclusion:

Este prompt complementó el desglose técnico con una estimación más realista del esfuerzo. Al usar Fibonacci y justificar cada ticket por complejidad, riesgo, dependencias y esfuerzo, permitió entender mejor la capacidad necesaria del equipo. También ayudó a detectar que los tickets relacionados con IA y procesamiento asincrónico concentran la mayor incertidumbre.


🚀 5. PROMPT AVANZADO (MEJOR RESULTADO — RECOMENDADO)


Actúa como un equipo completo de Product Management y Engineering (Product Manager + Business Analyst + Tech Lead).

A partir del PRD LTI-JASS.MD realiza el siguiente flujo completo:

1. Genera User Stories bien estructuradas (mínimo 3).
2. Construye un Product Backlog priorizado usando MoSCoW.
3. Selecciona la User Story más importante.
4. Desglósala en Tickets técnicos tipo Jira.
5. Estima cada ticket usando Story Points (Fibonacci).

Requisitos:
- Mantén consistencia entre todas las partes.
- Asegura trazabilidad PRD → User Story → Ticket.
- Incluye claridad técnica suficiente para desarrollo real.
- Evita ambigüedad.

Formato:
- Secciones claras
- Tablas cuando aplique
- Lenguaje profesional de producto y software

Salida en LTI-JAS/UserStories-JAS.md, secciona el resultado como PROMPT 5 para que quede separado 

# Conclusion:

Este prompt produjo el resultado más completo porque integró todo el flujo de Product Management y Engineering en una sola entrega coherente. Aseguró trazabilidad desde el PRD hasta las User Stories, el backlog, la historia seleccionada, los tickets técnicos y las estimaciones. Su mayor fortaleza fue mantener consistencia entre producto, negocio y desarrollo.

# Mejor prompt / mejor resultado

El mejor resultado fue el del **Prompt 5**, porque consolidó el trabajo de los prompts anteriores en un flujo completo y trazable. A diferencia de los prompts individuales, no solo generó una parte del proceso, sino que conectó PRD → User Stories → Product Backlog → User Story prioritaria → Tickets técnicos → Estimación. Esto lo hace más útil para un equipo Scrum real, ya que entrega una visión integral y lista para planificación.


**LLM**: chatGPT  
**Fecha**: 2026-05-12
