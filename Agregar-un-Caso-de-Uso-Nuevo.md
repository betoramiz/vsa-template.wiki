# Agregar un caso de uso nuevo

1. Crear `Features/<Feature>/<CasoDeUso>.cs` con `Request`, `Response`, un
   `Validator` anidado si el request requiere validación, y la clase
   `XxxHandler` con sus dependencias por constructor (el nombre debe terminar
   en `Handler` — así lo encuentra `AddUseCaseHandlers()`).
2. Agregar una línea de mapeo en `Endpoints.cs` del feature (con
   `.WithName()` para el cliente TypeScript, y `.WithValidation<T>()` si hay
   validator). Si es un listado, hacer que `Request` implemente
   `IPagedRequest` y devolver `PagedResponse<Response>` (ver [[Paginacion]]).

Un feature nuevo completo no toca ningún archivo de composición: su
`XxxEndpoints : IFeatureEndpoints` se descubre por reflection al arrancar
(`MapFeatureEndpoints()`) y su `XxxHandler` se registra por convención de
nombre (`AddUseCaseHandlers()`).

---
Ver también: [[El-Handler-de-un-Caso-de-Uso]] · [[Validacion]] · [[Home]]
