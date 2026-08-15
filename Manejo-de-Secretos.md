# Manejo de secretos

`appsettings.json` trae un `Jwt:SigningKey` de desarrollo commiteado, a
propósito con nombre de placeholder (`dev-only-signing-key-...`), para que
el proyecto arranque out-of-the-box sin configuración adicional. No lo uses
tal cual fuera de tu máquina — así es como se reemplaza en cada entorno:

- **Dev**: `dotnet user-secrets set "Jwt:SigningKey" "tu-valor" --project src/VsaTemplate`.
  El proyecto ya trae `<UserSecretsId>` en el `.csproj`, así que
  `WebApplication.CreateBuilder` carga el secrets.json asociado
  automáticamente cuando el entorno es `Development` — no hay que tocar
  código. Vive fuera del repo (`~/.microsoft/usersecrets/<id>/secrets.json`
  en Linux/macOS), así que cada dev puede tener su propio valor sin
  pisarle el de nadie más ni arriesgar un commit accidental.
- **Prod**: variables de entorno con la sintaxis `Jwt__SigningKey` (doble
  guion bajo = separador jerárquico que `IConfiguration` traduce a
  `Jwt:SigningKey`). Es el mecanismo nativo de ASP.NET Core, sin paquetes
  adicionales, y funciona igual en Docker, Kubernetes (secrets como env
  vars) o App settings de cualquier PaaS.
- **Secret store real** (Azure Key Vault, AWS Secrets Manager, etc.): punto
  de extensión marcado en `Program.cs`, justo después de
  `WebApplication.CreateBuilder(args)`. Deliberadamente no incluido por
  defecto — agregarlo ata el template a un proveedor de nube específico.

---
Ver también: [[Autenticacion-y-Autorizacion]] · [[Home]]
