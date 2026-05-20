# Project File (.csproj) Attributes

## Required attributes

- `<Product>` — set to the solution name for every project; groups all NuGet packages under one product identity
- `<Title>` — set to the full project name; becomes the NuGet package display name
- `<PackageTags>` — include each word in the solution name, domain concepts, and the nature of the package

**Example**
```xml
<!-- Solution name: Pug.Groups -->
<Product>Pug.Groups</Product>               <!-- always the solution name, not the project name -->
<Title>Pug.Groups.Common</Title>            <!-- full project / assembly name -->
<PackageTags>Pug Groups Role Group Membership Framework Implementation</PackageTags>
```

## RootNamespace

Do **not** set `<RootNamespace>` unless deliberately overriding the default. The namespace must match the assembly name.

```xml
<!-- Wrong — do not do this -->
<RootNamespace>Pug.Groups.PostgresData</RootNamespace>

<!-- Correct — omit the element; namespace defaults to assembly name Pug.Groups.Data.Postgres -->
```
