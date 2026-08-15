# Las reglas que mantienen el orden

1. **Un slice no usa los casos de uso de otro slice.** Lo público de un slice
   es su `Domain/` (consultas vía el DbContext compartido) y sus `Contracts/`
   (eventos publicados, ej. `ProductCreated`). Los casos de uso — los tipos en
   la raíz del slice — son privados; para coordinarte con ellos, comunícate
   por eventos.
2. **Nada entra a `Common` hasta que se repite 3 veces.**
3. **El archivo de endpoints se mantiene tonto**: solo mapea ruta → handler.
   Validación, mapeos y lógica viven en el archivo del caso de uso.
4. **La complejidad es opt-in por slice**: domain model rico, paginación,
   specifications… solo en el slice que lo amerite.
5. **Camino de crecimiento**: feature grande → módulo (proyecto propio) →
   modular monolith → y solo si hace falta, servicio separado. Sin saltar etapas.

Estas reglas son convenciones, no muros físicos como los proyectos separados de
una arquitectura por capas — por eso las estructurales (que un code review no
ve: son un `using` inocente) están codificadas en
`tests/Architecture/ArchitectureTests.cs` y **rompen el build** en el PR que
las viola, con un mensaje que explica la regla. Las reglas de juicio (endpoints
tontos, qué amerita `Common`) siguen siendo trabajo del code review.

---
Ver también: [[Estructura-del-Proyecto]] · [[El-Handler-de-un-Caso-de-Uso]] · [[Home]]
