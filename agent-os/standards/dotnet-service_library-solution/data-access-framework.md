# Data Access Framework

This solution uses the `Pug.Application.Data.*` family for data access infrastructure.

## Package selection

| Context | Package |
|---|---|
| Abstraction / contract projects | `Pug.Application.Data.Common` |
| Concrete data provider projects | `Pug.Application.Data` |
| Business logic layer | `Pug.Application.Data.Extensions` |

- `Pug.Application.Data.Common` — abstractions only (`IApplicationData<T>`, `IApplicationDataSession`); use in any project that defines interfaces or depends on the session contract without owning a provider
- `Pug.Application.Data` — full implementation base classes (`ApplicationData<T>`); use only in concrete `Data.<Provider>` projects
- `Pug.Application.Data.Extensions` — helpers for `ExecuteAsync` / `PerformAsync`; use in the business logic implementation project

## Key types

```csharp
// In Data.Common / Common layers
IApplicationData<IDataSession>          // injected into business logic
IApplicationDataSession                 // base for IDataSession

// In Data.<Provider> projects
ApplicationData<IDataSession>           // base class for DapperData

// In business logic
ApplicationDataProvider.ExecuteAsync(...)   // returns a value
ApplicationDataProvider.PerformAsync(...)   // void action
```
