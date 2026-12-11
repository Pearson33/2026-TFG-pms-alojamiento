# Stack tecnológico

Tecnologías elegidas para desarrollar el PMS y motivo de cada una. Las decisiones y sus alternativas están en [decisiones.md](decisiones.md) (D-06, D-07 y D-08).

**Última actualización:** 11/12/2026

## Resumen

| Capa | Tecnología | Por qué |
| --- | --- | --- |
| Backend | Spring Boot 4.1 con Java 25 (LTS) | Transacciones y bloqueos para el control anti-overbooking, Spring Security y tareas programadas incluidas |
| Frontend | React + TypeScript con Vite | Una sola aplicación para el panel del administrador y el motor de reservas público, separada de la API |
| Base de datos | PostgreSQL con migraciones Flyway | La restricción `EXCLUDE` sobre rangos de fechas impide reservas solapadas en la propia base de datos |
| Autenticación | Spring Security con sesión y cookie `HttpOnly` | Aplicación web de un solo origen: revocación inmediata y protección CSRF sin código extra |
| Integración con Channex | Cliente HTTP propio dentro del adaptador de canales | El resto del PMS no depende de Channex (D-05) |
| Recepción de reservas | Feed de revisiones leído por una tarea programada, con confirmación (`ack`) | Funciona en local con el sandbox, sin URL pública |
| Emails | Spring Mail; Mailpit en local | Ver los emails en desarrollo sin enviarlos de verdad |
| Gráficos | Recharts | Dashboard de ocupación e ingresos |
| Imágenes | Fotos de las habitaciones en disco (volumen de Docker) | Sencillo y suficiente para un alojamiento pequeño |

## Integración con Channex

- **Salida (PMS → Channex):** disponibilidad, precios y restricciones calculados por el PMS y enviados a la API REST de Channex, agrupando cambios para respetar los límites de peticiones (ver `channex.md`).
- **Entrada (Channex → PMS):** una tarea programada consulta cada pocos segundos el feed de revisiones no confirmadas (`GET /booking_revisions/feed`), guarda cada reserva comprobando que no esté ya guardada (idempotencia) y la confirma (`POST /booking_revisions/{id}/ack`). Channex guarda la reserva hasta que se confirma, así que no se pierde aunque el PMS esté parado.
- **Webhook (más adelante):** si se despliega con dominio público (decisión de la Fase 4), se puede añadir el webhook de Channex como aviso que dispara la lectura del feed, para recibir la reserva al instante.
- La URL del servidor y la clave de API van en variables de entorno, nunca en el repositorio.

## Pruebas

| Tipo | Herramienta |
| --- | --- |
| Unitarias (backend) | JUnit y Mockito |
| Integración con base de datos real | Testcontainers (PostgreSQL) |
| API REST | MockMvc |
| Integración con Channex sin depender del sandbox | WireMock |
| Frontend | Vitest y React Testing Library |

## Infraestructura

- **Docker Compose:** arranca en local backend, frontend, PostgreSQL y Mailpit con un comando.
- **Integración continua:** GitHub Actions ejecuta las pruebas en cada push.
- **Despliegue:** pendiente; se decide al cerrar la Fase 4. Mientras tanto, todo en local con Docker.

---

[Volver al README](../README.md)
