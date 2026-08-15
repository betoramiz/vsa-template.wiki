# Correr

```bash
dotnet run --project src/VsaTemplate    # API en http://localhost:5xxx
dotnet test                                 # unitarios + integración
```

La base es SQLite (archivo `vsatemplate.db`); las migraciones pendientes se
aplican al arrancar (`ApplyPendingMigrations()`, ver
`Common/Persistence/AppDbContextRegistration.cs` — en producción considera
aplicarlas en el deploy). Para otro motor, cambia el provider ahí mismo y
regenera las migraciones.

---
Ver también: [[Gestion-de-Paquetes-y-Build]] · [[Persistencia]] · [[Home]]
