# Registro de uso de inteligencia artificial

Este documento recoge cómo se han utilizado herramientas de inteligencia artificial (IA)
a lo largo de este Trabajo de Fin de Grado: una aplicación web de gestión y reservas
para un alojamiento turístico pequeño.

Su objetivo es que cualquier persona que revise el proyecto pueda saber en qué partes
ha intervenido la IA, con qué finalidad y cómo se ha comprobado lo que aportó. El
registro abarca todo el TFG, no solo el código: investigación, análisis, planificación,
desarrollo, pruebas, documentación y memoria.

## Criterios de uso

- **Apoyo, no sustitución.** La IA se usa para contrastar ideas, estudiar temas nuevos
  y agilizar tareas, pero las decisiones del proyecto y el aprendizaje son propios.
  Si no entiendo algo que me propone, no lo incluyo.
- **Supervisión y validación.** Los modelos de IA pueden equivocarse, inventar
  información o proponer soluciones desactualizadas. Por eso cada registro indica cómo
  se validó el resultado: revisión propia, pruebas, documentación oficial o consulta
  con el tutor.
- **Responsabilidad.** La autoría del trabajo y la responsabilidad sobre el resultado
  final son del autor, independientemente de la ayuda recibida.
- **Privacidad.** El proyecto trabaja con un negocio real. No se introducen en
  herramientas de IA datos personales de la propietaria ni de los huéspedes; cuando
  hace falta un ejemplo, se usan datos ficticios o anonimizados.


A lo largo del proyecto se irán añadiendo los registros en orden cronológico. Cada uno
describe un uso concreto de la IA: en qué fase, con qué objetivo, qué herramienta y
versión, cómo se utilizó, cómo se validó el resultado y qué contexto se le proporcionó.

## Registro de actividades

### [Registro 1] - Planificación y organización del proyecto

- **Fecha:** desde 09/11/2026 hasta 11/11/2026
- **Fase:** 1: Definición y análisis
- **Objetivo:** apoyo para revisar la planificación inicial y definir la metodología,
  las fases, la organización de tareas y la estructura de la documentación.
- **Herramienta:** Claude
- **Versión concreta:** Claude Opus 5.5
- **Configuración de la herramienta:** modo chat dentro de un proyecto de claude.ai
- **Cómo ha sido usada:**
  - Como apoyo para revisar la planificación inicial, detectar carencias y contrastar
    alternativas de metodología y organización en fases.
  - Para resolver dudas sobre GitHub Projects mientras organizaba el tablero y
    desglosaba las tareas de la Fase 1.
  - Para comparar la documentación de TFG de referencia, a partir de la cual definí
    una estructura propia adaptada al proyecto.
- **Cómo se validó el resultado:** revisión propia de las propuestas, quedándome solo
  con lo que se ajustaba al proyecto, y contraste con los TFG de referencia
- **Complementos a la herramienta:** búsqueda web.
- **Ficheros de contexto:** planificación inicial y memorias de TFG de referencia.
- **Herramientas basadas en ficheros (Spec Driven Development):** No aplica.

### [Registro 2] - Investigación de la sincronización con canales y elección de Channex

- **Fecha:** desde 13/11/2026 hasta 20/11/2026
- **Fase:** 1: Definición y análisis
- **Objetivo:** decidir cómo sincronizar la disponibilidad y las reservas del PMS con
  los portales de reserva (Booking, etc.).
- **Herramienta:** Claude
- **Versión concreta:** Claude Opus 5.5
- **Configuración de la herramienta:** modo chat dentro de un proyecto de claude.ai
- **Cómo ha sido usada:**
  - Para comparar las alternativas de sincronización: calendarios iCal, API de Booking
    y un *channel manager*.
  - Para entender el funcionamiento de Channex y preparar una prueba manual en su
    entorno de pruebas (sandbox).
  - Para actualizar la planificación con la decisión tomada (D-05).
- **Cómo se validó el resultado:** contraste con la documentación oficial de Channex y
  de Booking, y prueba manual propia en el sandbox de Channex.
- **Complementos a la herramienta:** búsqueda web.
- **Ficheros de contexto:** planificación del proyecto.
- **Herramientas basadas en ficheros (Spec Driven Development):** No aplica.

### [Registro 3] - Estado del arte de la memoria

- **Fecha:** desde 03/12/2026 hasta 10/12/2026
- **Fase:** 1: Definición y análisis
- **Objetivo:** apoyo en la búsqueda de fuentes y en la redacción del estado del arte.
- **Herramienta:** Claude
- **Versión concreta:** Claude Opus 5.5
- **Configuración de la herramienta:** modo chat dentro de un proyecto de claude.ai
- **Cómo ha sido usada:** como apoyo para buscar fuentes y preparar borradores del
  estado del arte, que orienté y revisé en varias versiones hasta fijar el enfoque y la
  estructura, de lo general al problema concreto del alojamiento.
- **Cómo se validó el resultado:** revisión propia de cada versión, consulta de las
  fuentes originales y estructura acordada con el tutor.
- **Complementos a la herramienta:** búsqueda web.
- **Ficheros de contexto:** planificación del proyecto y TFG de referencia, usados solo
  como modelo de estructura.
- **Herramientas basadas en ficheros (Spec Driven Development):** No aplica.

### [Registro 4] - Guion de la entrevista con el alojamiento

- **Fecha:** 10/12/2026
- **Fase:** 1: Definición y análisis
- **Objetivo:** apoyo en la formulación de las preguntas de la entrevista con la
  propietaria.
- **Herramienta:** Claude
- **Versión concreta:** Claude Opus 5.5
- **Configuración de la herramienta:** modo chat dentro de un proyecto de claude.ai
- **Cómo ha sido usada:** como apoyo para formular un borrador de preguntas a partir de
  la planificación y del estado del arte, que después seleccioné y adapté al
  alojamiento.
- **Cómo se validó el resultado:** revisión y selección propia de las preguntas.
- **Complementos a la herramienta:** ninguno.
- **Ficheros de contexto:** planificación del proyecto y estado del arte, sin datos
  personales.
- **Herramientas basadas en ficheros (Spec Driven Development):** No aplica.

### [Registro 5] - Elección del stack tecnológico

- **Fecha:** 11/12/2026
- **Fase:** 1: Definición y análisis
- **Objetivo:** apoyo para comparar y elegir las tecnologías del PMS.
- **Herramienta:** Claude
- **Versión concreta:** Claude Opus 5.5
- **Configuración de la herramienta:** modo agente dentro de un proyecto de claude.ai, con
  acceso a la carpeta local del repositorio
- **Cómo ha sido usada:** le pedí una propuesta de stack con alternativas a partir de la
  documentación del proyecto. Elegí Spring Boot, React y PostgreSQL, pedí que me explicara
  feed frente a webhook y JWT frente a sesión, y decidí feed y sesión con cookie (D-06 a D-08).
- **Cómo se validó el resultado:** revisión propia de cada alternativa y contraste con la
  documentación oficial de Spring Boot y de Channex.
- **Complementos a la herramienta:** búsqueda web.
- **Ficheros de contexto:** documentación de `docs/`, planificación y notas de Channex.
- **Herramientas basadas en ficheros (Spec Driven Development):** No aplica.

### [Registro 6] - Transcripción de la entrevista y extracción de requisitos

- **Fecha:** 12/12/2026
- **Fase:** 1: Definición y análisis
- **Objetivo:** apoyo para transcribir la entrevista con la propietaria y ordenar sus respuestas en requisitos.
- **Herramienta:** Claude
- **Versión concreta:** Claude Opus 5.5
- **Configuración de la herramienta:** modo agente dentro de un proyecto de claude.ai, con
  acceso a la carpeta local del repositorio
- **Cómo ha sido usada:** hice la entrevista y le di la grabación. La IA la transcribió con
  Whisper, separó quién hablaba, asignó las respuestas al guion.
- **Cómo se validó el resultado:** revisión propia contrastando con lo que se dijo en la
  entrevista; las respuestas dudosas quedan para confirmarlas con la propietaria.
- **Complementos a la herramienta:** transcripción local con Whisper y separación de
  hablantes con pyannote (modelos de sherpa-onnx).
- **Ficheros de contexto:** grabación de la entrevista, guion, estado del arte y `docs/`. La
  transcripción y las cifras del negocio no se suben al repositorio.
- **Herramientas basadas en ficheros (Spec Driven Development):** No aplica.

### [Registro 7] - Revisión del alcance y del formato de objetivos y funcionalidades

- **Fecha:** 12/12/2026
- **Fase:** 1: Definición y análisis
- **Objetivo:** apoyo para reescribir los objetivos y las funcionalidades con un formato más breve.
- **Herramienta:** Claude
- **Versión concreta:** Claude Opus 5.5
- **Configuración de la herramienta:** modo agente dentro de un proyecto de claude.ai, con
  acceso a la carpeta local del repositorio
- **Cómo ha sido usada:** elegí un formato de referencia, añadí al alcance las cuentas de
  huésped con registro y fijé WhatsApp y Booking como canales principales y el riesgo de
  overbooking como uno de los obejtivos. 
- **Cómo se validó el resultado:** revisión propia antes de subir los cambios.
- **Complementos a la herramienta:** ninguno.
- **Ficheros de contexto:** `docs/`, extracción de requisitos de la entrevista y estado del arte.
- **Herramientas basadas en ficheros (Spec Driven Development):** No aplica.
