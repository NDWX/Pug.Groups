![develop - build](https://github.com/NDWX/Pug.Groups/workflows/develop%20-%20build/badge.svg?branch=develop) ![main - build and NuGet publish](https://github.com/NDWX/Pug.Groups/workflows/main%20-%20build%20and%20NuGet%20publish/badge.svg?branch=main)

[![Lines of Code](https://sonarcloud.io/api/project_badges/measure?project=NDWX_Pug.Groups&metric=ncloc)](https://sonarcloud.io/summary/new_code?id=NDWX_Pug.Groups) [![Duplicated Lines (%)](https://sonarcloud.io/api/project_badges/measure?project=NDWX_Pug.Groups&metric=duplicated_lines_density)](https://sonarcloud.io/summary/new_code?id=NDWX_Pug.Groups)

[![Maintainability Rating](https://sonarcloud.io/api/project_badges/measure?project=NDWX_Pug.Groups&metric=sqale_rating)](https://sonarcloud.io/summary/new_code?id=NDWX_Pug.Groups) [![Code Smells](https://sonarcloud.io/api/project_badges/measure?project=NDWX_Pug.Groups&metric=code_smells)](https://sonarcloud.io/summary/new_code?id=NDWX_Pug.Groups) [![Technical Debt](https://sonarcloud.io/api/project_badges/measure?project=NDWX_Pug.Groups&metric=sqale_index)](https://sonarcloud.io/summary/new_code?id=NDWX_Pug.Groups)

[![Vulnerabilities](https://sonarcloud.io/api/project_badges/measure?project=NDWX_Pug.Groups&metric=vulnerabilities)](https://sonarcloud.io/summary/new_code?id=NDWX_Pug.Groups) [![Security Rating](https://sonarcloud.io/api/project_badges/measure?project=NDWX_Pug.Groups&metric=security_rating)](https://sonarcloud.io/summary/new_code?id=NDWX_Pug.Groups)  [![Reliability Rating](https://sonarcloud.io/api/project_badges/measure?project=NDWX_Pug.Groups&metric=reliability_rating)](https://sonarcloud.io/summary/new_code?id=NDWX_Pug.Groups)

[![Quality Gate Status](https://sonarcloud.io/api/project_badges/measure?project=NDWX_Pug.Groups&metric=alert_status)](https://sonarcloud.io/summary/new_code?id=NDWX_Pug.Groups)

# Pug.Groups

Pug.Groups is a multi-tenant group membership management framework for .NET. Groups are scoped to a domain, enabling fully isolated membership hierarchies across tenants in a single deployment.

Core capabilities:

- **Group management** — create and delete groups, each identified by domain and name
- **Membership management** — add and remove subjects (users or other groups), query memberships, and check membership recursively through nested groups
- **Authorization-aware** — every group operation (create, delete, list members, add member, etc.) is gated by `ISecurityManager` from [Pug.Application.Security](https://github.com/NDWX/Pug.Application.Security), so the host can plug in any authorization backend
- **Principal role provider** — `InternalPrincipalRoleProvider`, implements `Pug.Application.Security.IPrincipalRoleProvider`, allows an authorization provider to resolve group membership when evaluating ACL entries
- **Built-in Minimal API** — `Pug.Groups.WebApi` package exposes the full group management surface over HTTP; mount it anywhere with a single `MapGroupsEndpoints()` call
- **Pluggable data layer** — ready-made implementations for SQLite (`Pug.Groups.Data.SQLite`) and PostgreSQL (`Pug.Groups.Data.Postgres`)

## Projects Structure

- Pug.Groups.Models: Domain entity models (`GroupDefinition`, `GroupInfo`, `Subject`, `Membership`)
- Pug.Groups.Common: Domain-level abstractions (`IGroups`, `IGroup`, `IDataSession`, `Options`, `IdentifierGenerator`, `SecurityOperations`)
- Pug.Groups.Data.Common: Abstractions for the data access layer
- Pug.Groups.Data.Postgres: PostgreSQL data access implementation
- Pug.Groups.Data.SQLite: SQLite data access implementation
- Pug.Groups.DependencyInjection: `IServiceCollection` extension methods (`AddGroups`, `AddPrincipalRoleProvider`)
- Pug.Groups.WebApi: ASP.NET Core Minimal API endpoints (`MapGroupsEndpoints`)

## Dependencies

Pug.Groups is built on the security abstractions from [Pug.Application.Security](https://github.com/NDWX/Pug.Application.Security). The following must be registered in the DI container before calling `AddGroups`:

- **`ISecurityManager`** ([Pug.Application.Security](https://www.nuget.org/packages/Pug.Application.Security)) — provides authorization check for Groups operations.

- **`IApplicationData<IDataSession>`** ([Pug.Application.Data](https://www.nuget.org/packages/Pug.Application.Data))— the data access abstraction Groups uses to persist groups and memberships. Existing implementations include `Pug.Groups.Data.SQLite` and `Pug.Groups.Data.Postgres` packages.
- **`IdentifierGenerator`** — provides identifier generator implementation

## Setup

#### Data store

Register `IApplicationData<IDataSession>` using whichever data provider suits your environment:

```csharp
// SQLite
using Pug.Groups.SQLiteData;
using System.Data.SQLite;

services.AddSingleton<IApplicationData<IDataSession>>(
    new DapperData("data source=groups.sqlite", SQLiteFactory.Instance));
```

```csharp
// PostgreSQL
using Pug.Groups.PostgresData;
using Npgsql;

services.AddSingleton<IApplicationData<IDataSession>>(
    new DapperData(connectionString, NpgsqlFactory.Instance));
```

### Security manager

Groups does not mandate a particular authorization backend. For simple cases — or while standing up a new service — a role-based provider that maps operations to required roles is sufficient:

```csharp
// in ASP.NET Core
services
    .AddHttpContextAccessor()
    .AddOAuth20IdentityAccessor()                        // IPrincipalIdentityAccessor from JWT claims
    .AddSingleton<IPrincipalRoleProvider, MyRoleProvider>()
    .AddSingleton<IAuthorizationProvider, MyAuthorizationProvider>()
    .AddSecurityManager("MyApp");                        // from Pug.Application.Security.DependencyInjection
```

### Registering Groups

`IdentifierGenerator` is an interface from `Pug.Groups.Common`; supply an implementation appropriate to your environment (e.g. GUID-based, sequential, NanoId).

```csharp
using Pug.Groups.Common;

services.AddGroups(
    new Options
    {
        AdministratorUser  = "admin",
        AdministratorGroup = "ADMINISTRATORS"
    },
    new MyIdentifierGenerator()
);
```

## Usage

### Using `IGroups` and `IGroup`

```csharp
// Create a group
string groupId = await groups.AddGroupAsync(new GroupDefinition
{
    Domain      = "acme",
    Name        = "editors",
    Description = "Content editors"
});

// List groups in a domain
IEnumerable<GroupInfo> all = await groups.GetGroupsAsync("acme");

// Add members
IGroup group = await groups.GetGroupAsync(groupId);
await group.AddMembersAsync(new[]
{
    new Subject { Type = SubjectTypes.USER,  Identifier = "alice" },
    new Subject { Type = SubjectTypes.GROUP, Identifier = "contractors-group-id" }
});

// Check membership (recursive — walks nested groups)
bool isMember = await group.HasMemberAsync(
    new Subject { Type = SubjectTypes.USER, Identifier = "alice" },
    recursive: true);

// Query memberships for a subject across a domain
IEnumerable<Membership> memberships = await groups.GetMemberships(
    "acme",
    new Subject { Type = SubjectTypes.USER, Identifier = "alice" });

// Remove a member
await group.RemoveMemberAsync(new Subject { Type = SubjectTypes.USER, Identifier = "alice" });

// Delete a group
await groups.DeleteGroupAsync(groupId);
```

## REST API

`Pug.Groups.WebApi` package provides a ready-made Minimal API surface.

**Inject minimal API**
```csharp
// Program.cs
using Pug.Groups.WebApi;

// ... register services ...

var app = builder.Build();
app.MapGroup("/groups").MapGroupsEndpoints();
```

All endpoints require an authenticated caller. The following routes are registered relative to the mount path:

| Method | Path | Description |
|--------|------|-------------|
| `GET`    | `/`                        | List groups in a domain (`?domain=`) |
| `GET`    | `/memberships`             | Get memberships for a subject |
| `GET`    | `/{id}`                    | Get a group's definition |
| `GET`    | `/{id}/memberships`        | List members of a group |
| `PUT`    | `/`                        | Create a group |
| `PUT`    | `/memberships`             | Add a subject to multiple groups |
| `PUT`    | `/{id}/memberships`        | Add members to a group |
| `DELETE` | `/{id}`                    | Delete a group |
| `DELETE` | `/{id}/memberships`        | Remove a member from a group |

## Integration with Pug.Authorized

Pug.Groups and [Pug.Authorized](https://github.com/NDWX/Authorized) [![NuGet](https://img.shields.io/badge/NuGet-004880?logo=nuget&logoColor=fff)](https://www.nuget.org/packages/Pug.Authorized) form a mutually reinforcing pair. Groups can supply Authorized with group membership data as role information, so ACL decisions account for a user's group memberships. Authorized can in turn serve as the authorization backend for Groups, so group management operations are governed by fine-grained, runtime-configurable access control entries rather than simple role checks. Both directions are independent — each can be enabled without the other — but together they provide a complete, runtime-administrable authorization model.

### Groups as `IPrincipalRoleProvider` for Pug.Authorized

Pug.Authorized resolves a principal's effective permissions by accumulating ACEs across the principal's own entries and the entries of every role it belongs to. It discovers those roles through `IPrincipalRoleProvider`. Pug.Groups maps group membership directly to roles: a principal in a group whose identifier is `"editors-group-id"` is considered to be in role `"editors-group-id"`. `InternalPrincipalRoleProvider` implements this translation against the Groups data store.

Calling `AddPrincipalRoleProvider` registers `InternalPrincipalRoleProvider` as `IPrincipalRoleProvider` in the container. Because `AddAuthorized` resolves `IPrincipalRoleProvider` from the container automatically, this is the only wiring needed to connect the two:

```csharp
services
    .AddSingleton<IApplicationData<IDataSession>>(groupsDataStore)
    .AddPrincipalRoleProvider(new Options(), new MyIdentifierGenerator());

// AddAuthorized will pick up the IPrincipalRoleProvider registered above
services
    .AddSingleton<IApplicationData<IAuthorizedDataStore>>(authorizedDataStore)
    .AddAuthorized(
        new Pug.Authorized.Options
        {
            AdministratorRole                = "ADMINISTRATORS",
            AdministrativeUser               = string.Empty,
            AdministrativeActionGrantees     = AdministrativeActionGrantees.AllowedUsers
        },
        new DefaultIdentifierGenerator()
    );
```

### Pug.Authorized as `IAuthorizationProvider` for Groups

Groups enforces authorization on every operation by calling through `ISecurityManager` → `IAuthorizationProvider`, passing the current principal, the operation name (from `SecurityOperations`), and a `NounQualifier` describing the target resource. Pug.Authorized is the natural backend here because it supports per-object, runtime-configurable ACEs.

`IAuthorizationProvider` (from `Pug.Application.Security`) and `IAuthorized` (from `Pug.Authorized`) have different signatures, so a thin adapter bridges them. The adapter resolves the principal as a group-type noun — Authorized's ACL model treats groups as first-class subjects, so role-based ACEs assigned to a group apply to any member of that group.

```csharp
using Pug.Application.Security;
using Pug.Authorized;

public class AuthorizedAuthorizationProviderAdapter : IAuthorizationProvider
{
    private readonly IAuthorized _authorized;

    public AuthorizedAuthorizationProviderAdapter(IAuthorized authorized)
        => _authorized = authorized;

    public bool PrincipalIsAuthorized(
        IDictionary<string, string> context,
        IPrincipal principal,
        string operation,
        NounQualifier resource,
        string purpose = "") =>
        PrincipalIsAuthorizedAsync(context, principal, operation, resource, purpose)
            .GetAwaiter().GetResult();

    public async Task<bool> PrincipalIsAuthorizedAsync(
        IDictionary<string, string> context,
        IPrincipal principal,
        string operation,
        NounQualifier resource,
        string purpose = "")
    {
        return await _authorized.IsAuthorizedAsync(
            new Noun { Type = SubjectTypes.Group, Identifier = principal.Identity.Identifier },
            operation,
            resource,
            context.ToDictionary(x => x.Key, x => (IEnumerable<string>)new[] { x.Value }),
            purpose
        ).ConfigureAwait(false) >= Permissions.Allowed;
    }

    public bool UserIsAuthorized(IDictionary<string, string> context, IUser user, string operation, DomainObject resource, string purpose = "")
        => throw new NotImplementedException();

    public Task<bool> UserIsAuthorizedAsync(IDictionary<string, string> context, IUser user, string operation, DomainObject resource, string purpose = "")
        => throw new NotImplementedException();
}
```

### Full combined registration

The Groups data store and `IPrincipalRoleProvider` must be registered first because `AddAuthorized` resolves them from the container. The Authorized data store and `IAuthorized` must exist before the adapter can be created. `ISecurityManager` ties everything together and must be registered before `AddGroups`.

```csharp
services
    // Groups data store
    .AddSingleton<IApplicationData<IDataSession>>(groupsDataStore)
    // Groups-backed role provider — used by Authorized to resolve group membership as roles
    .AddPrincipalRoleProvider(new Options(), new MyIdentifierGenerator())
    // Authorized data store
    .AddSingleton<IApplicationData<IAuthorizedDataStore>>(authorizedDataStore)
    // Authorized picks up IPrincipalRoleProvider registered above
    .AddAuthorized(authorizedOptions, new DefaultIdentifierGenerator())
    // Adapter: IAuthorized → IAuthorizationProvider consumed by Groups' SecurityManager
    .AddSingleton<IAuthorizationProvider>(sp =>
        new AuthorizedAuthorizationProviderAdapter(sp.GetRequiredService<IAuthorized>()))
    // Identity accessor (ASP.NET Core with JWT)
    .AddHttpContextAccessor()
    .AddOAuth20IdentityAccessor()
    // SecurityManager wires identity accessor, role provider, and authorization provider
    .AddSecurityManager("MyApp.Groups")
    // Groups service
    .AddGroups(new Options { AdministratorGroup = "ADMINISTRATORS" }, new MyIdentifierGenerator());
```

The two sides use separate data stores and have no circular data dependency. Authorized calls back into Groups data (via `IPrincipalRoleProvider`) only to resolve role memberships during an ACL evaluation; Groups calls into Authorized data (via `IAuthorizationProvider`) only to check whether an operation is permitted. The wiring is circular only in the registration order sense, which the DI container resolves lazily.