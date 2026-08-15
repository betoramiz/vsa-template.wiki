# El handler de un caso de uso

Cada caso de uso es una clase de instancia con **inyección por constructor**
(primary constructors de C#): `CreateProductHandler(AppDbContext db, IEventDispatcher eventDispatcher)`.
Su nombre debe terminar en `Handler` — `Composition/UseCaseRegistration.cs`
los registra **por convención** con Scrutor (`services.Scan(...)` filtrando
clases públicas no abstractas cuyo nombre termina en `Handler`), así que un
handler nuevo no toca ningún archivo de registro: alcanza con crear la clase.

`UseCaseRegistration` vive fuera de `Common` (en `Composition/`, junto con
`Program.cs`) porque es la raíz de composición de toda la app, aunque el scan
en sí no genera una dependencia de tipo hacia ningún slice (no hay
`using Features.X`, ningún `CreateProductHandler` referenciado en el código):
por eso `ArchitectureTests` no lo marca como violación de "Common no usa los
casos de uso de los slices" aunque viviera ahí.

Un test de arquitectura (`Todo_handler_de_caso_de_uso_queda_registrado_por_AddUseCaseHandlers`)
cierra el hueco que deja la convención: reconstruye la lista de handlers por
reflection y falla si alguno no quedó capturado por el filtro de Scrutor —
protege contra un handler que, por typo en el nombre, se registra por
convención pero nunca es descubierto.

Ninguno usa interfaces para los handlers: una interfaz sirve para intercambiar
implementaciones, y un caso de uso solo tiene una. Las interfaces se reservan
para **fronteras del sistema** (email, pagos, reloj — ver `TimeProvider` o
`IEventDispatcher`), donde sí existe una segunda implementación: la real y la
de test.

---
Ver también: [[Estructura-del-Proyecto]] · [[Agregar-un-Caso-de-Uso-Nuevo]] · [[Home]]
