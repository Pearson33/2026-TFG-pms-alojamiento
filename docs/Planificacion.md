# Planificación del TFG — PMS Cayesh Guest House

Versión de referencia del proyecto. Última actualización: 10/12/2026 (el Comité de Ética resolvió que el TFG no tiene que pasar por el comité ni necesita consentimiento informado; ver `decisiones.md`, D-04). Anterior: 23/11/2026 (Fase 1 reorganizada: la semana 1 se dedica a entender el problema y la sincronización con canales; la entrevista pasa a la semana 2).

El proyecto se organiza en 7 fases: definición y análisis, configuración técnica, tres versiones de la aplicación (v0.1, v0.2 y v1.0), memoria y defensa. Las duraciones son estimaciones en semanas y se ajustarán cuando se conozca la fecha de entrega. La memoria se escribe en paralelo desde el principio.

**Antes de seguir:** BetSphere se apoya en una guía docente de la universidad ("Desarrollo de una aplicación web como TFG v4"). Hay que pedírsela al tutor en la primera reunión y ajustar esta planificación a lo que exija.

## Metodología

Se sigue una metodología **iterativa e incremental** con un tablero **Kanban**. Se elige porque hay un cliente real (la propietaria de Cayesh Guest House) que puede validar cada versión, y porque los requisitos se irán afinando al ver la aplicación funcionando.

### Fases e iteraciones

- Una **fase** es un bloque grande del proyecto con un objetivo propio: analizar, preparar el entorno, desarrollar, escribir la memoria, defender.
- Una **iteración** es un ciclo que se repite y que termina con una versión que funciona.

El proyecto se organiza por fases, y **cada fase de desarrollo (3, 4 y 5) es una iteración**: repite el mismo ciclo y termina con una versión publicada. Las fases 1, 2, 6 y 7 no son iteraciones porque no producen una versión de la aplicación.

Ciclo de cada iteración:

1. **Revisión de requisitos** con la propietaria y reajuste de prioridades MoSCoW.
2. **Análisis y diseño** de las funcionalidades de la fase.
3. **Implementación.**
4. **Pruebas** de lo implementado.
5. **Documentación**: registro de uso de IA y borrador de la parte de la memoria que corresponde.
6. **Versión y validación**: tag en Git, demo a la propietaria y reunión con el tutor.

### Prácticas y herramientas

| Práctica | Para qué | Dónde |
| --- | --- | --- |
| GitHub Projects | Tablero Kanban: cada tarea es un issue, cada fase un milestone | Repositorio |
| Git | Rama `main` estable y una rama por funcionalidad | Repositorio |
| Pruebas | Unitarias, de integración y de concurrencia | `backend/`, `frontend/` |
| Integración continua básica | Ejecutar las pruebas automáticamente en cada push | `.github/workflows/` |
| Docker | Arrancar todo el proyecto con un comando | `docker/` |
| Versión por iteración | Tag en Git y notas breves de qué incluye | Releases de GitHub |
| Priorización MoSCoW | Alcance en la Fase 1, revisado al inicio de cada iteración | `docs/requisitos.md` |
| Registro de decisiones | Un único documento: contexto, opciones, decisión y consecuencias | `docs/decisiones.md` |
| Registro de uso de IA | Fecha, fase, objetivo, herramienta, cómo se usó y cómo se validó | `docs/AI_USAGE.md` |
| Validación | Demo a la propietaria y reunión con el tutor al cerrar cada fase | Notas de cada fase |

### Documentación del repositorio

```
README.md               presentación del proyecto e índice de la documentación
docs/
  objetivos.md          objetivos funcionales y técnicos
  estado-del-arte.md    PMS existentes y justificación
  requisitos.md         requisitos con prioridad MoSCoW e historial de cambios
  analisis.md           pantallas, navegación, entidades y permisos
  metodologia.md        fases, ciclo de cada iteración y herramientas
  decisiones.md         registro de decisiones
  AI_USAGE.md           registro de uso de IA
  guia-desarrollo.md    cómo arrancar y probar el proyecto (desde la Fase 2)
  fases/                notas de trabajo de cada fase
```

### Registro de uso de IA

`docs/AI_USAGE.md` recoge el uso de IA en **todo el TFG**, no solo en el desarrollo: investigación, análisis, planificación, código, pruebas, documentación y memoria. No se anota cada pregunta, sino cada uso que haya influido de verdad en el proyecto.

El documento empieza con los criterios de uso:

- **Apoyo, no sustitución:** la IA complementa el trabajo y el aprendizaje propios, no los reemplaza.
- **Supervisión y validación:** todo lo generado se revisa, se entiende y se prueba antes de incluirlo.
- **Responsabilidad:** la autoría y la responsabilidad del resultado final son del autor.

**Cuándo se registra:**

- Influye en una decisión del proyecto: tecnologías, arquitectura, estrategia de concurrencia, alcance.
- Genera algo que entra en el proyecto: código no trivial, configuración (Docker, integración continua), pruebas, diagramas.
- Ayuda a estructurar o redactar documentación o la memoria.
- Ayuda a estudiar un tema que luego se aplica (channel manager, concurrencia, Spring Security).
- Resuelve un problema que bloqueaba el avance.
- Ayuda a planificar u organizar el proyecto.

**Cuándo no se registra:** dudas puntuales de sintaxis, autocompletado trivial del editor, traducir una palabra o preguntas generales que no cambian nada del proyecto.

**Reglas prácticas:**

- Si el tribunal preguntara cómo se hizo algo y la respuesta incluye la IA, se registra.
- Un registro por tema o tarea, aunque abarque varias conversaciones o días (se indica el rango de fechas).
- Se anota al terminar la sesión, mientras se recuerda qué se hizo.

**Plantilla de cada registro:**

```
### [Registro N] - Título breve de la actividad

- **Fecha:** dd/mm/aaaa (o rango: desde dd/mm/aaaa hasta dd/mm/aaaa)
- **Fase:** número y nombre de la fase
- **Objetivo:** qué se quería conseguir
- **Herramienta:** nombre de la herramienta
- **Versión concreta:** modelo o versión utilizada
- **Configuración de la herramienta:** modo de uso (chat, agente, editor...)
- **Cómo ha sido usada:**
  - Qué se le proporcionó y qué se le pidió
  - Qué aportó
  - Qué se ajustó o descartó
- **Cómo se validó el resultado:** revisión, pruebas, contraste con documentación oficial...
- **Complementos a la herramienta:** búsqueda web, lectura de documentos... o "Ninguno"
- **Ficheros de contexto:** documentos o código que se le dieron, o "Ninguno"
- **Herramientas basadas en ficheros (Spec Driven Development):** cuáles, o "No aplica"
```

**Ejemplo, primer registro del proyecto:**

```
### [Registro 1] - Revisión de la planificación y estructura del proyecto

- **Fecha:** desde 04/11/2026 hasta 06/11/2026
- **Fase:** 1: Definición y análisis
- **Objetivo:** revisar la planificación inicial y definir la metodología, las fases,
  la organización del repositorio y las prácticas de trabajo del TFG.
- **Herramienta:** Claude
- **Versión concreta:** Claude Opus 5.5
- **Configuración de la herramienta:** modo chat dentro de un proyecto de claude.ai
- **Cómo ha sido usada:**
  - Se le proporcionó el contexto del TFG, la planificación inicial y TFG de referencia.
  - Se le pidió revisar la planificación, detectar carencias y proponer una estructura.
  - Se compararon dos repositorios de TFG de la universidad para adaptar su estructura.
  - Se ajustó la propuesta varias veces hasta quedarse con lo esencial.
- **Cómo se validó el resultado:** revisión propia y pendiente de validar con el tutor.
- **Complementos a la herramienta:** búsqueda web y documentos de Claude.
- **Ficheros de contexto:** documento de contexto del TFG, Planificacion.md y memorias
  de TFG de referencia.
- **Herramientas basadas en ficheros (Spec Driven Development):** No aplica.
```

## Fases

| Fase | Duración estimada | Resultado |
| --- | --- | --- |
| 1 — Definición y análisis | 3 semanas | Requisitos, análisis y decisiones tecnológicas |
| 2 — Configuración técnica | 2 semanas | Proyecto base funcionando con pruebas y Docker |
| 3 — Versión básica | 4 semanas | v0.1.0 |
| 4 — Versión intermedia | 4 semanas | v0.2.0 |
| 5 — Versión avanzada | 4 semanas | v1.0.0 |
| Margen | 1 semana | Absorber retrasos |
| 6 — Memoria | 3 semanas | Memoria completa |
| 7 — Defensa | 1 semana | Presentación |

En todas las fases: cada tarea se crea como issue en GitHub Projects, cada uso de IA se anota en `AI_USAGE.md` y cada decisión se anota en `decisiones.md`.

### Fase 1 — Definición y análisis (3 semanas)

**Objetivo:** entender el problema y las herramientas disponibles y, a partir de ahí, decidir qué se va a construir, con qué tecnologías y cómo. Los diagramas y bocetos son una primera versión; se refinan en las fases siguientes.

**Semana 1 — Entender el problema y organizarse**

- Reunión con el tutor: pedir la guía docente y acordar fechas y estructura de la memoria.
- Crear el repositorio y GitHub Projects (milestones por fase, etiquetas e issues de la Fase 1), y `docs/` con `AI_USAGE.md` y `decisiones.md`.
- Entender la problemática: cómo se gestionan hoy las reservas del alojamiento y qué herramientas existen (PMS y channel managers).
- Empezar a redactar el estado del arte con lo que se va investigando: PMS existentes, cómo los usan los alojamientos pequeños y cómo se sincronizan con los portales (iCal frente a channel manager).
- Sincronización con los portales: comprobar por qué iCal no es suficiente (retraso entre portales y riesgo de overbooking), comparar iCal, la API de Booking y un channel manager, y elegir Channex (D-05).
- Primera prueba de Channex en el entorno de pruebas (staging): crear la propiedad, conectar un hotel de prueba de Booking y hacer una reserva de prueba.

**Semana 2 — Qué se construye**

- Preparar las preguntas de la entrevista a partir de lo aprendido en la semana 1, hacerla a la propietaria y pasar las notas a limpio. No hace falta consentimiento informado ni pasar por el Comité de Ética (resolución del 10/12/2026); basta con pedirle permiso para grabar o tomar notas.
- Terminar el estado del arte y la justificación de una solución propia.
- Objetivos funcionales y técnicos.
- Funcionalidades por rol, repartidas en los tres niveles: básica, intermedia y avanzada (Fases 3, 4 y 5; D-03). Decidir si hay pago online.
- Bocetos sencillos de las pantallas principales y navegación por rol.
- Validar funcionalidades y bocetos con la propietaria.

**Semana 3 — Con qué y cómo se construye**

- Estudio tecnológico: backend, frontend, base de datos, pruebas, Docker, integración continua y opciones de despliegue. Comparar alternativas y decidir.
- Estudio en detalle de la integración con Channex, continuando la semana 1: API de disponibilidad y de reservas (feed, webhooks y confirmación), mapeo, límites y paso a producción. Diseñar la comunicación PMS–Channex (adaptador de canales) y decidir la fuente de pruebas: hotel de prueba de Booking, portal simulado propio o ambos.
- Estudio de concurrencia: bloqueo pesimista, optimista o restricción en PostgreSQL. Decidir la estrategia anti-overbooking.
- Modelo de dominio (diagrama entidad-relación inicial), permisos por rol y arquitectura general.
- Comprobar que el análisis cubre los elementos de la tabla de abajo.
- Crear los issues de la Fase 2 y cerrar la fase con el tutor.

| Elemento | En Cayesh Guest House |
| --- | --- |
| Imágenes | Fotos de las habitaciones subidas por el administrador |
| Gráficos | Dashboard de ocupación e ingresos |
| Tecnología complementaria | Integración con un channel manager (Channex) por API, envío de emails, tareas programadas |
| Algoritmo o consulta avanzada | Cálculo de disponibilidad, control anti-overbooking y detección de conflictos |

**Entregables:** README, `objetivos.md`, `estado-del-arte.md`, `requisitos.md`, `analisis.md`, `metodologia.md`, `decisiones.md` y `AI_USAGE.md`.
**Memoria:** introducción, estado del arte, metodología y requisitos (borrador).

### Fase 2 — Configuración técnica (2 semanas)

**Objetivo:** tener la base técnica funcionando antes de desarrollar funcionalidades.

**Semana 1 — Proyecto base**

- Crear el backend con Spring Boot y sus dependencias.
- Crear el frontend con React.
- PostgreSQL en Docker.
- Una entidad de ejemplo de extremo a extremo: base de datos, API y pantalla.
- `docker-compose` para arrancar todo el entorno local.

**Semana 2 — Pruebas y pruebas de concepto**

- Una prueba unitaria, una de integración con base de datos real y una de la API.
- Integración continua básica con GitHub Actions.
- Prueba de concepto de Channex desde el backend: enviar disponibilidad y recoger una reserva de prueba del feed, confirmándola. Clave y servidor en configuración.
- Prueba de concepto de concurrencia: dos reservas simultáneas sobre una tabla simple.
- Escribir `guia-desarrollo.md` y cerrar la fase.

### Fase 3 — Versión básica, v0.1.0 (4 semanas)

**Objetivo:** funcionalidades básicas de gestión.

**Semana 1** — Revisar los requisitos de la fase con la propietaria. Diseñar entidades y endpoints. Implementar usuarios con Spring Security y roles (registro e inicio de sesión).

**Semana 2** — Gestión de habitaciones (backend y panel del administrador) y subida de fotos.

**Semana 3** — Consulta de disponibilidad por rango de fechas. Gestión de reservas desde el panel del administrador: alta, consulta y estados básicos.

**Semana 4** — Completar pruebas (unitarias, integración y seguridad) y corregir errores. Borrador de memoria: diseño (arquitectura, modelo de dominio, API). Versión v0.1.0, demo a la propietaria y reunión con el tutor.

### Fase 4 — Versión intermedia, v0.2.0 (4 semanas)

**Objetivo:** el núcleo del PMS, reservas sin overbooking.

**Semana 1** — Revisar requisitos con la propietaria. Diseñar el flujo de reserva. Implementar el control de concurrencia elegido en la Fase 1.

**Semana 2** — Pruebas de concurrencia (varias reservas simultáneas de la misma habitación). Ciclo de vida de la reserva: pendiente, confirmada, cancelada y completada.

**Semana 3** — Motor de búsqueda y reserva público (B2C).

**Semana 4** — Emails de confirmación y de cambio de estado. Pruebas de integración del flujo completo. Borrador de memoria: reservas y concurrencia. Versión v0.2.0, validación y decisión sobre el despliegue real.

### Fase 5 — Versión avanzada, v1.0.0 (4 semanas)

**Objetivo:** conectar con los portales a través de Channex, dar visión del negocio y dejar una versión estable.

**Semana 1** — Revisar requisitos con la propietaria. Adaptador de canales con Channex: estructura del alojamiento y mapeo, sincronización completa de disponibilidad y precios, actualizaciones incrementales cuando cambia una reserva y extensión diaria del horizonte con tareas programadas.

**Semana 2** — Recepción de reservas, modificaciones y cancelaciones desde los canales (feed o webhook), con confirmación y sin duplicados. Detección y aviso de conflictos entre canales. Pruebas con el hotel de prueba de Booking y, si se decide, con el portal simulado propio.

**Semana 3** — Dashboard de ocupación e ingresos. Respuestas y mensajes de error homogéneos en la API.

**Semana 4** — Pulido de la experiencia de usuario y ampliación de las pruebas de los flujos críticos. Despliegue con dominio y HTTPS si se decidió; si no, todo en local con Docker. Borrador de memoria: integración con canales (incluido el paso a producción de Channex), pruebas y despliegue. Versión v1.0.0 y visto bueno de la propietaria.

### Margen (1 semana)

Reservada para absorber retrasos. Si no hace falta, se dedica a la memoria.

### Fase 6 — Memoria (3 semanas)

**Semana 1** — Consolidar los borradores de cada fase y completar los capítulos que falten.

**Semana 2** — Conclusiones, trabajo futuro y anexos (manual de usuario e instalación).

**Semana 3** — Revisión del tutor y correcciones.

### Fase 7 — Defensa (1 semana)

- Preparar la presentación y ensayar la defensa.

## Riesgos

| Riesgo | Impacto | Plan B |
| --- | --- | --- |
| La guía docente exige algo no previsto | Alto | Pedirla en la primera reunión con el tutor y ajustar la planificación |
| La Fase 4 (concurrencia) se alarga | Alto | Usar la semana de margen; recortar requisitos Could |
| La Fase 1 no cabe en 3 semanas | Medio | Dejar bocetos y diagramas en versión inicial y refinarlos en la Fase 3 |
| No hay hotel de prueba de Booking libre (se prestan por turnos) o el canal de prueba se borra, también el día de la defensa | Medio | Guardar capturas y grabaciones de las pruebas; portal simulado propio como respaldo; pruebas repetibles desde cero |
| El entorno de pruebas de Channex cambia o deja de estar disponible | Medio | Adaptador de canales: el resto del PMS no depende de Channex; portal simulado como alternativa |
| Queda un retardo residual de segundos entre canales | Bajo | Aviso de conflictos y documentarlo como limitación |
| Requisitos nuevos de la propietaria a mitad de proyecto | Medio | Repriorizar con MoSCoW al inicio de cada iteración |
| La memoria se acumula al final | Alto | Borrador de su parte al cerrar cada fase |
| Problemas con hosting, dominio o HTTPS | Bajo | Docker desde la Fase 2; el despliegue real es opcional |

## Seguimiento

Fechas reales al empezar y terminar cada fase.

| Fase | Versión | Inicio real | Fin real | Estado |
| --- | --- | --- | --- | --- |
| 1 — Definición y análisis | — | | | En progreso |
| 2 — Configuración técnica | — | | | Pendiente |
| 3 — Versión básica | v0.1.0 | | | Pendiente |
| 4 — Versión intermedia | v0.2.0 | | | Pendiente |
| 5 — Versión avanzada | v1.0.0 | | | Pendiente |
| Margen | — | | | Pendiente |
| 6 — Memoria | — | | | Pendiente |
| 7 — Defensa | — | | | Pendiente |

Pendiente: fecha de entrega o convocatoria, para ajustar las duraciones.
