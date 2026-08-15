# Autenticación y autorización (`Common/Auth`)

El template valida JWTs — **no los emite**. No hay tabla de usuarios ni
endpoint de login: se asume que un IdP externo (Auth0, Entra ID, Keycloak, un
servicio de identidad propio) emite el token y esta API solo lo valida. Si tu
proyecto necesita emitir sus propios tokens, agrega un slice `Features/Auth`
con su propia entidad `User` y endpoints de registro/login; la validación de
`Common/Auth` no cambia.

- `AddJwtAuthentication()` — registra `AddAuthentication().AddJwtBearer()`
  leyendo la sección `Jwt` (`Issuer`, `Audience`, `SigningKey`) de la
  configuración, más `AddAuthorization()` y `ICurrentUser`.
- `ICurrentUser` — abstrae `HttpContext.User` para que un caso de uso pueda
  leer el usuario autenticado (`UserId`, `Roles`, `IsAuthenticated`) sin
  depender de ASP.NET Core directamente, lo que lo mantiene testeable sin un
  host web.

**Policies por slice, no centralizadas.** Cada slice declara sus propias
reglas de autorización implementando `ISlicePolicies` — el mismo patrón de
descubrimiento por reflection que `IFeatureEndpoints`: `Common/Auth` nunca
importa tipos de `Features`, solo escanea el assembly e invoca
`Configure(AuthorizationOptions)` de cada implementación al arrancar
(`ConfigureSlicePolicies()`, enchufado dentro de `AddJwtAuthentication()`).
Ver `Features/Products/Policies.cs`:

```csharp
public sealed class Policies : ISlicePolicies
{
    public const string DeleteProducts = "Products.Delete";

    public static void Configure(AuthorizationOptions options) =>
        options.AddPolicy(DeleteProducts, policy => policy.RequireRole("Admin"));
}
```

y en `Endpoints.cs`: `.RequireAuthorization(Policies.DeleteProducts)`. Un
slice nuevo con sus propias reglas no toca `Program.cs` ni `Common`.

`appsettings.json` trae una `SigningKey` de desarrollo para que el proyecto
arranque out-of-the-box y los tests de integración puedan firmar tokens con
`TestJwt.CreateToken()`. En producción, sobreescribe `Jwt:SigningKey` (y
`Issuer`/`Audience` si aplica) vía variables de entorno o un secret store —
nunca dejes la llave real en un archivo commiteado.

## Cuando las reglas se vuelven dinámicas (PBAC)

Las policies de `ISlicePolicies` son estáticas: se resuelven una vez al
arrancar. Alcanzan mientras los roles/claims sean fijos y estén en el token.
Cuando "qué usuario puede hacer qué en qué módulo" empieza a vivir en base de
datos y a poder cambiar en runtime (un admin asigna permisos sin deploy), el
camino de escalamiento es dejar de declarar policies por nombre y moverse a
autorización basada en **requirements**: un `IAuthorizationRequirement`
(p. ej. `PermissionRequirement("products:delete")`) resuelto por un
`IAuthorizationHandler` que consulta la tabla de permisos en cada
evaluación, usando `ICurrentUser` para saber quién pregunta. Dos cosas a
tener en cuenta en ese punto:

- **Caching**: consultar la DB en cada request es caro; normalmente se
  cachea el set de permisos del usuario por la duración del token, o se
  emiten como claims en el JWT si controlas el IdP que lo emite.
- **Ya no es infra genérica de `Common`**: la tabla de permisos y su lectura
  tienen lógica de negocio propia (quién asigna permisos, jerarquías de
  roles), así que pasan a ser un slice propio (`Features/Authorization` o
  similar), no algo que viva en `Common/Auth`.

---
Ver también: [[Manejo-de-Secretos]] · [[CORS]] · [[Home]]
