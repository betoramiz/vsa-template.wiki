# Fallas al guardar (`AppDbContext.TrySaveChangesAsync`)

Un caso de uso que escribe llama `db.TrySaveChangesAsync(ct)` en vez de
`db.SaveChangesAsync(ct)`. Devuelve un `SaveResult`:

```csharp
public enum SaveResult { Success, ConcurrencyConflict, DuplicateKey }
```

La idea es distinguir **fallas esperables de negocio** (el caller sabe qué
status code corresponde) de **todo lo demás**, que se sigue propagando sin
tocar — `GlobalExceptionHandler` ([[Manejo-Global-de-Errores]]) sigue siendo
la única red de seguridad para lo inesperado (conexión caída, timeout, un
bug). `TrySaveChangesAsync` no reemplaza al manejo global de errores, lo
complementa: solo atrapa `DbUpdateConcurrencyException` y la violación de
constraint única (`DbUpdateException` + `SQLITE_CONSTRAINT` con "UNIQUE" en
el mensaje), loguea cada caso como `Warning` (son condiciones esperables,
no bugs) y devuelve el resultado — cualquier otro `DbUpdateException` sigue
subiendo tal cual.

**Concurrencia optimista en SQLite**: a diferencia de SQL Server, SQLite no
tiene un tipo rowversion que la base actualice sola. Una entidad que
necesita el chequeo implementa `IHasRowVersion` (`byte[] RowVersion`) y se
configura con `.IsConcurrencyToken()` (no `.IsRowVersion()`) — ver
`Product`/`ProductConfiguration`. `TrySaveChangesAsync` genera un nuevo
valor para cada entidad `Modified` antes de guardar, así el chequeo
optimista (el `UPDATE`/`DELETE` incluye el valor original en el `WHERE`)
puede fallar de verdad cuando otro proceso ya cambió la fila entre el read
y el write.

Ninguno de los dos casos tiene hoy un caso de uso público que los dispare
(no hay un `UpdateProduct`, y `Product.Name` no tiene un constraint único) —
es infraestructura lista para cuando la necesites, verificada con
condiciones de carrera reales entre dos `AppDbContext` sobre la misma
conexión (`TrySaveChangesAsyncTests.cs`), no simulada.

## Qué de todo esto es específico de SQLite

De las tres piezas de `TrySaveChangesAsync`, una es agnóstica de proveedor y
dos son un workaround puntual de SQLite — importa saber cuál es cuál antes
de migrar a otro motor (ver [[Correr-el-Proyecto]] sobre cambiar el provider):

| Pieza | ¿Cambia con el proveedor? |
|---|---|
| Catch de `DbUpdateConcurrencyException` | No — es un tipo de EF Core, no de SQLite. |
| Detección de clave duplicada (`IsUniqueConstraintViolation`) | Sí — SQLite no tiene un código de error específico para "unique violation" (usa `SQLITE_CONSTRAINT` genérico + hay que parsear el mensaje); Postgres sí (`PostgresException.SqlState == "23505"`, documentado, sin parseo). |
| Concurrency token manual (`IHasRowVersion`, el loop que lo bumpea) | Sí — SQLite no tiene un tipo rowversion que la base actualice sola; Postgres sí (columna de sistema `xmin`), así que en Postgres este mecanismo entero sobra. |

Las dos versiones (SQLite activa, PostgreSQL comentada al lado) ya están en
el código con el paso a paso de qué comentar/descomentar:

- `Common/Persistence/AppDbContext.cs` — `IsUniqueConstraintViolation`.
- `Features/Products/Domain/ProductConfiguration.cs` — el concurrency token
  (`IsConcurrencyToken()` manual vs. `xmin` nativo).

Al migrar el provider (`AppDbContextRegistration.cs`, `UseSqlite` →
`UseNpgsql`), seguí las instrucciones en esos dos comentarios: agregan el
paquete `Npgsql`, comentan la versión SQLite, descomentan la de Postgres, y
—en el caso del concurrency token— borran `Product.RowVersion`,
`IHasRowVersion` y el loop de bump en `TrySaveChangesAsync`, que ya no
hacen falta.

---
Ver también: [[Manejo-Global-de-Errores]] · [[Persistencia]] · [[Home]]
