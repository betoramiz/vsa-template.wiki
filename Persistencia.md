# Persistencia: dónde vive cada cosa

- **Configuración de tablas (Fluent API)**: junto a su entidad, en el
  `Domain/` del slice (`ProductConfiguration.cs`) — cambian juntas, viven
  juntas. `AppDbContext` las descubre con `ApplyConfigurationsFromAssembly`;
  agregar una no toca `Common`. Es opt-in: solo existe cuando las
  convenciones de EF no alcanzan (`ProductConfiguration` fija `MaxLength` y
  precisión decimal; una entidad sin necesidades especiales no tiene
  configuración propia).
- **Migraciones**: `Common/Persistence/Migrations`. Son globales por
  necesidad — cada migración es un diff del modelo completo con un único
  `ModelSnapshot` lineal por DbContext; no se pueden partir por feature. Son
  un artefacto generado de la base compartida, como el `openapi.json` lo es
  del contrato HTTP. Para crear una (dotnet-ef es tool local del repo):

  ```bash
  dotnet tool restore   # una vez por clon
  dotnet ef migrations add <Nombre> --project src/VsaTemplate -o Common/Persistence/Migrations
  ```

- **Tests**: los unitarios (`TestDb`) construyen el schema directo del modelo
  con `EnsureCreated` — rápidos e independientes de las migraciones. Los de
  integración (`ApiFactory`) arrancan `Program`, así que aplican la cadena de
  migraciones real: si una migración está rota, lo detectan. Si un día extraes
  un módulo con DbContext propio (modular monolith), se lleva sus
  configuraciones (ya viven en su carpeta) y nace su propia cadena de
  migraciones.

---
Ver también: [[Fallas-al-Guardar]] · [[Correr-el-Proyecto]] · [[Home]]
