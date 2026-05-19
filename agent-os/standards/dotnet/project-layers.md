# Project Layers

All projects follow `Pug.Groups.<Layer>`.

| Project | Role |
|---|---|
| `Pug.Groups.Models` | Domain entity types only — no logic |
| `Pug.Groups.Common` | Domain abstractions: interfaces, exceptions |
| `Pug.Groups.Data.Common` | Data access abstractions (IDataSession) |
| `Pug.Groups.Data.<Provider>` | Concrete data access (Postgres, SQLite) |
| `Pug.Groups` | Core business logic implementation |
| `Pug.Groups.WebApi` | ASP.NET Core minimal API endpoints |
| `Pug.Groups.DependencyInjection` | IServiceCollection wiring for the default stack |

## When to add a new project

Create a new project when either applies:
- **NuGet boundary** — needs independent versioning or optional adoption
- **Dependency isolation** — adding to an existing project would pull in unwanted transitive dependencies for consumers
