# Manejo global de errores (`Common/ErrorHandling`)

Toda respuesta de error de la API tiene la forma estándar RFC 9457
(`application/problem+json`) — no solo los 400 de validación, también
cualquier excepción no controlada. Dos piezas:

- `AddProblemDetails()` — la de `Microsoft.AspNetCore.Http`, que le da forma
  ProblemDetails a las respuestas de error existentes (`ValidationProblem`,
  `NotFound` con body, etc.) y agrega un `traceId` a todas vía
  `CustomizeProblemDetails`, para poder correlacionar una respuesta con la
  entrada del log correspondiente.
- `GlobalExceptionHandler` (`IExceptionHandler`, registrado con
  `AddExceptionHandler<T>()` + `app.UseExceptionHandler()`) — la red de
  seguridad para lo que **no** se maneja explícitamente. Los casos
  esperables (recurso no encontrado, validación) ya se resuelven en el
  handler con `TypedResults` o el filtro de validación, nunca lanzando
  excepciones; llegar al `GlobalExceptionHandler` siempre es un bug o una
  falla de infraestructura (DB caída, etc.). Registra el error completo en
  el log y responde 500 genérico — nunca el stack trace, salvo en
  `Development`, donde se agrega como extensión del ProblemDetails para
  facilitar debug local.

`app.UseExceptionHandler()` va primero en el pipeline (antes de auth y del
mapeo de endpoints) para envolver todo lo que corre después.

---
Ver también: [[Validacion]] · [[Fallas-al-Guardar]] · [[Home]]
