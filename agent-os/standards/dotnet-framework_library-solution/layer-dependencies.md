# Layer Dependency Rules

Dependencies flow in one direction only:

```
Models
  └── Common
        └── Data.Common
              └── Data.<Provider>   (Postgres, SQLite)
        └── Pug.Groups (impl)
              └── DependencyInjection
```

`WebApi` sits beside the implementation, not above it:

```
Common ◄── WebApi
```

## Rules

- Each layer may only reference layers below it in the chain above
- `Pug.Groups.WebApi` references `Pug.Groups.Common` only — never `Pug.Groups` (the implementation)
  - Host applications register their own `IGroups` via DI; the WebApi layer stays swappable
- `Data.<Provider>` references `Data.Common` only — not `Common` or `Models` directly
- `Pug.Groups` (impl) references `Common` and `Data.Common` — not any concrete `Data.<Provider>`
- `DependencyInjection` is the only project that wires everything together
