# Gestión centralizada de paquetes y build

- **`Directory.Packages.props`** (raíz del repo): activa
  `ManagePackageVersionsCentrally` y define la versión de cada paquete una
  sola vez; los `.csproj` solo declaran `<PackageReference Include="..." />`
  sin versión.
- **`Directory.Build.props`** (raíz del repo): centraliza las propiedades
  MSBuild comunes a ambos proyectos (`TargetFramework`, `Nullable`,
  `ImplicitUsings`).

Ambos aplican automáticamente por convención de carpeta (MSBuild los busca
subiendo desde cada `.csproj`); están además listados como Solution Items en
`VsaTemplate.slnx` para que sean visibles en Rider/Visual Studio.

---
Ver también: [[Correr-el-Proyecto]] · [[Home]]
