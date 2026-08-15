# Estructura

```
src/VsaTemplate/
  Program.cs                      ← composición: builder.Services.Add...() encadenado + Map...()
  Composition/
    UseCaseRegistration.cs          ← AddUseCaseHandlers(): registra los handlers de instancia de los slices
  Common/                          ← solo lo que se repite en 3+ features
    Endpoints/
      IFeatureEndpoints.cs           ← contrato + descubrimiento automático por reflection
      ValidationFilter.cs            ← .WithValidation<T>(): valida antes del handler
    Events/                          ← pub/sub in-process (sin durabilidad)
    OpenApi/
      OpenApiRegistration.cs         ← AddOpenApiDocument() + MapOpenApiDocument() (solo Dev/Staging)
    Pagination/
      IPagedRequest.cs                ← contrato de un Request paginado
      PagedResponse.cs                ← wrapper genérico de la respuesta (Items, TotalCount...)
      PagedRequestValidator.cs        ← reglas base: PageNumber >= 1, PageSize en rango
      PaginationExtensions.cs         ← IQueryable<T>.ToPagedResponseAsync()
    Persistence/
      AppDbContext.cs
      AppDbContextRegistration.cs    ← AddAppDbContext() + ApplyPendingMigrations()
      Migrations/                    ← generadas, globales del DbContext (no de un slice)
  Features/
    Products/
      Endpoints.cs                  ← solo enrutamiento (delgado, cero lógica)
      CreateProduct.cs              ← request + response + Validator + handler, todo junto
      GetProducts.cs                 ← listado paginado (ver sección Paginación)
      GetProductById.cs
      DeleteProduct.cs
      Contracts/ProductCreated.cs    ← evento publicado: contrato público del slice
      Domain/
        Product.cs
        ProductConfiguration.cs     ← config de la tabla, junto a su entidad (opt-in)
    Notifications/                  ← slice consumidor: se suscribe a ProductCreated
      ProductCreatedNotification.cs
tests/VsaTemplate.Tests/
  Architecture/ArchitectureTests.cs ← las reglas de abajo, codificadas (NetArchTest)
  Common/TestDb.cs                 ← SQLite in-memory con schema real (sin mocks de DbContext)
  Common/ApiFactory.cs             ← WebApplicationFactory con la DB reemplazada
  Common/EventDispatcherTests.cs
  Features/                        ← tests unitarios por slice
  Integration/                     ← tests HTTP de extremo a extremo
Directory.Build.props             ← propiedades MSBuild comunes a todos los proyectos
Directory.Packages.props          ← versiones de paquetes centralizadas (Central Package Management)
```

---
Ver también: [[El-Handler-de-un-Caso-de-Uso]] · [[Reglas-que-Mantienen-el-Orden]] · [[Home]]
