# Multi-Targeting Strategy

Target framework selection is driven by consumer compatibility:
* Domain abstraction layer use older TFMs to allow API clients to be created as implementation of the same abstraction and therefore support the widest range of host applications can consume them
* Other abstraction relevant implementation layers targets the same TFMs as core business logic implementation layer

| Layer | Target Frameworks |
|---|---|
| `<Org>.<Product>.Models` | `netstandard2.0;netcoreapp3.1;net5.0` |
| `<Org>.<Product>.Common` | `netstandard2.0;netcoreapp3.1;net5.0` |
| `<Org>.<Product>.Data.Common` | `net6.0;net8.0;net10.0` |
| `<Org>.<Product>.Data.<Provider>` | `net6.0;net8.0;net10.0` |
| `<Org>.<Product>` (impl) | `net6.0;net8.0;net10.0` |
| `<Org>.<Product>.WebApi` | `net6.0;net8.0;net10.0` |
| `<Org>.<Product>.DependencyInjection` | `net6.0;net8.0;net10.0` |

## Rules

- `Models` and `Common` must remain on `netstandard2.0` multi-target — do not add net6.0+ only APIs to these projects
- Implementation projects drop `netstandard` — they may use modern runtime features freely
- When adding a new TFM to the implementation tier, add it to all implementation projects together
- `DependencyInjection` must use per-TFM `Condition` for framework-versioned packages (e.g. `Microsoft.Extensions.DependencyInjection.Abstractions`)
