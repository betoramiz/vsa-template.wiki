# Composición en `Program.cs`

`Program.cs` se mantiene como una lista corta de pasos: cada bloque de
configuración vive en su propio método de extensión (`AddOpenApiDocument()`,
`AddAppDbContext()`, `AddUseCaseHandlers()`, `ApplyPendingMigrations()`,
`MapOpenApiDocument()`), encadenados sobre `IServiceCollection`/`WebApplication`.
El comentario que explica el "por qué" de cada pieza vive como XML-doc junto
al método que la implementa, no flotando en `Program.cs` — así el archivo se
lee de un vistazo y el detalle está a un "ir a definición".

---
Ver también: [[Contrato-OpenAPI-TypeScript]] · [[Agregar-un-Caso-de-Uso-Nuevo]] · [[Home]]
