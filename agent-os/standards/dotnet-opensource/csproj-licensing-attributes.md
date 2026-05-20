# Project File (.csproj) Licensing Attributes

## Licensing attributes (open-source projects)

```xml
<PackageLicenseExpression>Apache-2.0</PackageLicenseExpression>
<PackageRequireLicenseAcceptance>true</PackageRequireLicenseAcceptance>
```

- Default license is **Apache-2.0**; use a different [SPDX identifier](https://spdx.org/licenses/) only when there is a specific reason
- Use `<PackageLicenseExpression>` (the official NuGet attribute), not a custom `<License>` element
- `<PackageRequireLicenseAcceptance>true</PackageRequireLicenseAcceptance>` is required so NuGet clients prompt users to accept the license on install