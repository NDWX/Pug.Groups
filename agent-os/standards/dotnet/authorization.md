# Authorization

Uses `Pug.Application.Security` / `Pug.Application.Security.Abstractions`.

## Package selection

| Context | Package |
|---|---|
| Domain service implementation | `Pug.Application.Security` (full) |
| API / abstraction layers | `Pug.Application.Security.Abstractions` |

`WebApi` and other consumer-facing layers reference only `Pug.Application.Security.Abstractions` so host applications can supply their own `ISecurityManager` implementation.

## Where authorization is enforced

Authorization checks live **inside domain service methods**, before any data access. Never in the API layer alone.

```csharp
// Always check before touching data
await CheckAuthorizationAsync(
    SecurityOperations.Create,
    ResourceQualifiers.AnyGroup(domain)
).ConfigureAwait(false);

return await ApplicationDataProvider.ExecuteAsync(...);
```

This ensures any caller — HTTP request, background job, or test — is subject to the same rules. Services started within the run-time host context may be exempted by confirming `ISecurityManager.CurrentUser` is null, which should be the case if all API endpoints require authentication to begin with.

## Resource qualifiers

Use `ResourceQualifiers` (collection-level) for operations on a set, and `NounQualifier` (object-level) for operations on a specific instance:

```csharp
// Collection — caller needs permission over any group in domain
ResourceQualifiers.AnyGroup(domain)

// Specific object
new NounQualifier { Domain = domain, Type = SecurityObjectTypes.Group, Identifier = id }
```

## Operation constants

Always use `SecurityOperations.*` constants — never inline strings:

```
CREATE, LIST, GET_INFO, GET_DEFINITION, DELETE,
LIST_MEMBERSHIPS, CREATE_MEMBERSHIP, CHECK_MEMBERSHIP, DELETE_MEMBERSHIP
```
