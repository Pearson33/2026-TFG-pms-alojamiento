# Registro de decisiones del TFG

Recoge las decisiones que impactan directamente en el proyecto, con su justificación.

**Última actualización:** 12/12/2026

## Cómo se usa este documento (leer antes de añadir nada)

### Qué es una decisión

Solo se apuntan decisiones que **impactan directamente en el proyecto**: en cómo se desarrolla o en qué se construye. Por ejemplo: metodología, organización del trabajo, alcance, tecnologías, arquitectura, estrategias técnicas (concurrencia, sincronización con canales), uso de datos reales o ficticios, despliegue.

### Qué NO se apunta

- Convenciones y formatos: idioma, nombres, formato de issues o de documentos, estructura de carpetas.
- Tareas o cosas por hacer (van al tablero de GitHub).
- Información investigada sin elección.
- Recomendaciones de Claude que el autor no ha adoptado. Solo se apunta lo que el autor confirma que ha decidido.
- Ideas sin decidir: van en "Decisiones pendientes".

No se mencionan otros TFG como referencia.

### Cómo se actualiza

- Cada decisión tiene un ID correlativo (D-01, D-02…).
- Si una decisión cambia, se marca como **Sustituida por D-XX** y se crea una nueva explicando qué cambió y por qué.
- Estados: **Propuesta** (pendiente de confirmar), **Aceptada**, **Sustituida**.
- Al crear o cambiar una decisión, se actualiza el índice y la fecha de "Última actualización".
- Cada entrada debe ser breve.

### Plantilla

```
### D-XX — Título corto

- **Fecha:** dd/mm/aaaa
- **Estado:** Propuesta | Aceptada | Sustituida por D-XX

**Contexto:** qué obliga a decidir.

**Opciones consideradas:** alternativas, con su ventaja o inconveniente principal.

**Decisión:** qué se elige.

**Motivos:** por qué.
```

## Índice

| ID | Decisión | Estado | Fecha |
| --- | --- | --- | --- |
| D-01 | Metodología iterativa e incremental con Kanban | Aceptada | 04/11/2026 |
| D-02 | Organización del trabajo con GitHub Projects | Aceptada | 06/11/2026 |
| D-03 | Alcance organizado en niveles por iteración | Aceptada | 11/11/2026 |
| D-04 | Datos de prueba en lugar de datos reales durante el TFG | Propuesta | 13/11/2026 |
| D-05 | Sincronización con canales mediante un channel manager (Channex) en lugar de iCal | Aceptada | 20/11/2026 |
| D-06 | Stack tecnológico: Spring Boot, React y PostgreSQL | Aceptada | 11/12/2026 |
| D-07 | Recepción de reservas de Channex mediante el feed con una tarea programada | Aceptada | 11/12/2026 |
| D-08 | Autenticación con sesión y cookie | Aceptada | 11/12/2026 |
| D-09 | Sin pago online en el motor de reservas: se registran los pagos en el PMS | Aceptada | 12/12/2026 |

## Decisiones

### D-01 — Metodología iterativa e incremental con Kanban

- **Fecha:** 04/11/2026
- **Estado:** Aceptada

**Contexto:** proyecto individual, con una usuaria real (la propietaria del alojamiento) cuyos requisitos pueden cambiar, y con una fecha de entrega fija.

**Opciones consideradas:**
- Cascada: sencilla de planificar, pero la propietaria no vería nada hasta el final y los cambios serían costosos.
- Scrum: pensado para equipos, con roles y reuniones que no tienen sentido para una sola persona.
- Iterativa e incremental con Kanban: versiones parciales que se pueden validar y tareas gestionadas por flujo, sin sprints fijos.

**Decisión:** 7 fases; las fases 3, 4 y 5 son iteraciones que terminan cada una en una versión (v0.1.0, v0.2.0 y v1.0.0). Las tareas se gestionan con un tablero Kanban.

**Motivos:** permite validar cada versión con la propietaria y ajustar el alcance al inicio de la siguiente iteración. Kanban se adapta al trabajo individual sin la sobrecarga de Scrum.

### D-02 — Organización del trabajo con GitHub Projects

- **Fecha:** 06/11/2026
- **Estado:** Aceptada

**Contexto:** hay que reflejar en una herramienta las fases y las iteraciones del proyecto y seguir el avance de las tareas.

**Opciones consideradas:**
- Campo "Iteration" de GitHub Projects: pensado para sprints de duración fija; no encaja con Kanban ni con fases de distinta duración.
- Un milestone por fase: agrupa las tareas de cada fase y muestra su avance.

**Decisión:** GitHub Projects con tablero Kanban, un milestone por fase (los de las fases 3, 4 y 5 son las iteraciones), un issue por tarea y etiquetas por tipo de trabajo.

**Motivos:** está integrado con el repositorio, es coherente con la metodología y permite ver el avance de cada fase.

### D-03 — Alcance organizado en niveles por iteración

- **Fecha:** 11/11/2026
- **Estado:** Aceptada

**Contexto:** hay que definir cómo se reparte el alcance de la aplicación entre las iteraciones y cómo se prioriza.

**Opciones consideradas:**
- Priorización MoSCoW de cada funcionalidad: más detallada, pero más pesada de mantener.
- Funcionalidades agrupadas en tres niveles, cada uno asociado a una iteración.

**Decisión:** las funcionalidades se agrupan en básica (Fase 3, v0.1.0), intermedia (Fase 4, v0.2.0) y avanzada (Fase 5, v1.0.0), por rol. El reparto se revisa con la propietaria al inicio de cada iteración y los cambios se anotan en el historial de `features.md`.

**Motivos:** es más sencillo y deja claro qué entrega cada versión. La prioridad la marca el nivel: lo imprescindible va en la básica y lo descartado queda fuera de alcance.

### D-04 — Datos de prueba en lugar de datos reales durante el TFG

- **Fecha:** 13/11/2026
- **Estado:** Aceptada (acordada con el tutor el 13/11/2026; el 10/12/2026 el Comité de Ética resolvió que el TFG no tiene que pasar por el comité ni necesita consentimiento informado)

**Contexto:** la sincronización con canales (Booking.com, etc.) y el motor de reservas manejan reservas y datos de huéspedes. Usar los datos reales del alojamiento obligaría a anonimizarlos antes de mostrarlos o guardarlos. En un principio se pensó que también podría requerir pasar por el Comité de Ética; el comité resolvió después que no hace falta (ver "Resolución del Comité de Ética" más abajo).

**Opciones consideradas:**
- Datos reales extraídos del canal + sistema de anonimización: más realista, pero añade un desarrollo extra y trámites de ética.
- Datos de prueba (fuente de pruebas para la sincronización y datos generados para huéspedes y reservas directas): no se tratan datos personales reales; a cambio, la validación es menos realista.

**Decisión:** durante el TFG se trabaja solo con datos de prueba. La puesta en marcha real con el alojamiento queda fuera del TFG y consiste en sustituir la fuente de pruebas por la del alojamiento.

**Motivos:** elimina el tratamiento de datos personales reales y el sistema de anonimización, sin impedir demostrar que la sincronización funciona.

**Resolución del Comité de Ética (10/12/2026):** el tutor comunicó, tras reunirse con el Comité de Ética, que el TFG no tiene que pasar por el comité y que no hay que recoger consentimiento informado (tampoco para la entrevista con la propietaria). La decisión de trabajar con datos de prueba se mantiene por los motivos anteriores, que no dependían solo del trámite de ética.

### D-05 — Sincronización con canales mediante un channel manager (Channex) en lugar de iCal

- **Fecha:** 20/11/2026
- **Estado:** Aceptada (pendiente de comentarla con el tutor)

**Contexto:** el alojamiento vende las mismas habitaciones en su web y en portales como Booking.com. Si un portal tarda en enterarse de una reserva hecha en otro sitio, puede venderse la misma noche dos veces (overbooking entre canales).

**Opciones consideradas:**
- iCal (.ics): gratuito y estándar, pero Booking lee el calendario cuando quiere (cada pocas horas), no hay confirmación de recepción, el calendario no lleva datos de la reserva y hay indicios de que Booking ya no importa calendarios de webs externas.
- API directa de Booking.com: casi en tiempo real, pero solo accesible para empresas certificadas como Connectivity Partner.
- Channel manager por API (Channex): el PMS solo habla con Channex y Channex, como Connectivity Partner certificado, habla con Booking y otros portales. Actualizaciones casi en tiempo real y reservas con cola y confirmación. Entorno de pruebas gratuito con hoteles de prueba de Booking; producción de pago (desde 130 $/mes) y con certificación.
- Solo un canal simulado propio: control total, pero no demuestra nada sobre un portal real.

**Decisión:** la sincronización con canales se hace con Channex por API, a través de un adaptador de canales en el PMS. Durante el TFG se usa el entorno de pruebas de Channex; el paso a producción (certificación, contratación y autorización del alojamiento en Booking) queda fuera del alcance y se documenta. Se descarta iCal.

**Motivos:** reduce la ventana de riesgo de horas a segundos y sigue el mismo modelo que usan los alojamientos reales. El entorno de pruebas es gratuito y encaja con D-04 (datos de prueba). Con el adaptador, pasar a producción o cambiar de canal solo exige cambiar la configuración. Cómo se prueba (hotel de prueba de Booking, portal simulado propio o ambos) queda como decisión pendiente.

### D-06 — Stack tecnológico: Spring Boot, React y PostgreSQL

- **Fecha:** 11/12/2026
- **Estado:** Aceptada

**Contexto:** hay que elegir las tecnologías antes de la Fase 2. La aplicación necesita transacciones y control de concurrencia (anti-overbooking), seguridad por roles, tareas programadas (sincronización con Channex) y una interfaz para el administrador y para los huéspedes.

**Opciones consideradas:**
- Backend: Spring Boot (Java), NestJS (Node, TypeScript en todo el proyecto) o Django (Python). Spring Boot ofrece transacciones, bloqueos, seguridad y tareas programadas maduras y es lo más trabajado en la carrera.
- Frontend: React con TypeScript (aplicación separada de la API) o Thymeleaf (páginas generadas en el servidor, más simple pero menos interactivo y más acoplado al backend).
- Base de datos: PostgreSQL o MySQL. PostgreSQL permite una restricción `EXCLUDE` sobre rangos de fechas que impide reservas solapadas en la propia base de datos.

**Decisión:** Spring Boot 4.1 con Java 25, React con TypeScript y Vite, y PostgreSQL con migraciones Flyway. Pruebas con JUnit, Mockito, Testcontainers, WireMock y Vitest; Docker Compose y GitHub Actions. El detalle está en `stack.md`.

**Motivos:** cubre bien la parte crítica del proyecto (concurrencia y transacciones), separa frontend y API y permite reforzar el anti-overbooking en la base de datos, sea cual sea la estrategia que se elija.

### D-07 — Recepción de reservas de Channex mediante el feed con una tarea programada

- **Fecha:** 11/12/2026
- **Estado:** Aceptada

**Contexto:** las reservas de los portales llegan a Channex y el PMS tiene que recogerlas. Durante el TFG el PMS se ejecuta en local contra el sandbox de Channex.

**Opciones consideradas:**
- Feed: una tarea programada pregunta cada pocos segundos por las reservas no confirmadas y las confirma. Funciona en local sin nada extra.
- Webhook: Channex avisa al instante, pero necesita una URL pública; en local obliga a usar un túnel (ngrok o similar).
- Ambos: webhook como aviso y feed como respaldo.

**Decisión:** se usa el feed con una tarea programada y confirmación (`ack`). Si en la Fase 4 se decide desplegar con dominio, se valorará añadir el webhook como aviso que dispara la lectura del feed.

**Motivos:** es sencillo de probar con el sandbox y no se pierden reservas, porque Channex las guarda hasta que el PMS las confirma.

### D-08 — Autenticación con sesión y cookie

- **Fecha:** 11/12/2026
- **Estado:** Aceptada

**Contexto:** el administrador (y los roles que salgan del análisis) tienen que iniciar sesión en la aplicación.

**Opciones consideradas:**
- Sesión en el servidor con cookie `HttpOnly`: incluida en Spring Security, con protección CSRF y cierre de sesión inmediato.
- JWT: habitual en APIs con varios clientes (por ejemplo, apps móviles), pero un token sigue siendo válido hasta que caduca salvo que se añadan listas negras o tokens de refresco.

**Decisión:** sesión en el servidor con cookie `HttpOnly`, gestionada por Spring Security.

**Motivos:** es una única aplicación web que habla con su propio backend. La cookie no es accesible desde JavaScript (protege frente a XSS) y permite revocar sesiones al momento sin código extra. Si en el futuro hubiera otros clientes, se podría añadir JWT.

### D-09 — Sin pago online en el motor de reservas: se registran los pagos en el PMS

- **Fecha:** 12/12/2026
- **Estado:** Aceptada

**Contexto:** había que decidir tras la entrevista si el motor de reservas cobra online. La propietaria preferiría que los clientes pagaran en la web, siempre que no les cueste más; hoy no acepta tarjeta por la comisión del banco y cobra en efectivo, Yape/Plin o transferencia, con una señal en las reservas directas de temporada alta.

**Opciones consideradas:**
- Pasarela de pago en modo pruebas: cubre lo que querría la propietaria, pero añade trabajo, las pasarelas cobran comisión y hay que encontrar una que funcione en Perú.
- Registrar en el PMS la señal, el resto y el método de pago, sin cobrar online.

**Decisión:** el motor de reservas no cobra online. El PMS registra los pagos (señal, resto y método) y muestra lo pendiente de cobro. El pago online queda como trabajo futuro.

**Motivos:** se ajusta a cómo cobra hoy el alojamiento, evita la comisión que la propietaria rechaza y mantiene el alcance asumible junto con la integración con Channex.

## Decisiones pendientes

| Tema | Opciones | Cuándo se decide |
| --- | --- | --- |
| Fuente de pruebas de la sincronización con Channex | Hotel de prueba de Booking (sistema real, por turnos de unas horas) / portal simulado propio mediante la Open Channel API de Channex (siempre disponible, sin Booking) / ambos. Ver `claude/preguntas-pendientes.md` y `claude/channex.md` | Fase 1, semana 3 (investigación técnica), tras comentarlo con el tutor |
| Estrategia anti-overbooking | Bloqueo pesimista / bloqueo optimista / restricción en la base de datos | Fase 1, semana 3 |
| Despliegue en producción | Sí / No | Al cerrar la Fase 4 |
