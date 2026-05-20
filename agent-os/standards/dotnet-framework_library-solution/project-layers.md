# Project Layers

## Naming convention

- **Solution:** `<Org>.<Product>` — e.g. `Pug.Groups`
- **Projects:** `<Org>.<Product>.<Layer>` — e.g. `Pug.Groups.Common`
- The root implementation project omits the layer suffix: `<Org>.<Product>` (same name as the solution)

All projects in this solution follow `Pug.Groups.<Layer>`.

| Project | Role |
|---|---|
| `<Org>.<Product>.Models` | Domain entity types only — no logic |
| `<Org>.<Product>.Common` | Domain abstractions: interfaces, exceptions |
| `<Org>.<Product>.Data.Common` | Data access abstractions (IDataSession) |
| `<Org>.<Product>.Data.<Provider>` | Concrete data access (Postgres, SQLite) |
| `<Org>.<Product>` | Core business logic implementation |
| `<Org>.<Product>.WebApi` | ASP.NET Core minimal API endpoints |
| `<Org>.<Product>.DependencyInjection` | IServiceCollection wiring for the default stack |

## When to add a new project

Create a new project when either applies:
- **NuGet boundary** — needs independent versioning or optional adoption
- **Dependency isolation** — adding to an existing project would pull in unwanted transitive dependencies for consumers of either the project or the new addition to the project; the reason a transitive may be unwanted depends on the relevance of the new dependency to the purpose of the project itself.
