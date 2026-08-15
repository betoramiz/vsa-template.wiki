# Paginación (`Common/Pagination`)

Los listados (`GET` de colecciones) implementan `IPagedRequest`
(`PageNumber`, `PageSize`) en su `Request` y devuelven `PagedResponse<Response>`
en vez de una lista pelada. Toda la mecánica común vive en `Common/Pagination`:

- `IPagedRequest` — interfaz, no clase base: el `Request` de cada caso de uso
  sigue siendo un record anidado simple (regla de nombres de `ArchitectureTests`),
  solo agrega `: IPagedRequest`.
- `PagedResponse<T>` — envuelve el `Response` del caso de uso con
  `Items`, `TotalCount`, `TotalPages`, `HasNextPage`. Vive en `Common` porque
  es genérico; el `Response` anidado del slice sigue describiendo un solo ítem.
- `PagedRequestValidator<TRequest>` — clase base de FluentValidation con las
  reglas comunes (`PageNumber >= 1`, `PageSize` entre 1 y un máximo). El
  `Validator` de cada caso de uso hereda de ella y solo agrega lo propio.
- `PaginationExtensions.ToPagedResponseAsync()` — extension sobre
  `IQueryable<T>` que hace `CountAsync` + `Skip`/`Take` en una línea.

Ejemplo completo en `Features/Products/GetProducts.cs`. Como es un `GET`, el
`Request` se bindea desde la query string con `[AsParameters]`
(`/products?pageNumber=2&pageSize=10`), no desde el body.

---
Ver también: [[Agregar-un-Caso-de-Uso-Nuevo]] · [[Home]]
