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
