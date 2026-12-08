# Build guardrails for .NET repositories

Put these next to the `.sln`/`.slnx`. They make the compiler enforce what reviews used to argue about, and they
work for every IDE and every AI agent without spending prompt tokens.

## Directory.Build.props

```xml
<Project>
  <PropertyGroup>
    <TargetFramework>net10.0</TargetFramework>
    <Nullable>enable</Nullable>
    <ImplicitUsings>enable</ImplicitUsings>
    <AnalysisLevel>latest</AnalysisLevel>
    <AnalysisMode>All</AnalysisMode>
    <TreatWarningsAsErrors>true</TreatWarningsAsErrors>
    <CodeAnalysisTreatWarningsAsErrors>true</CodeAnalysisTreatWarningsAsErrors>
    <EnforceCodeStyleInBuild>true</EnforceCodeStyleInBuild>
    <GenerateDocumentationFile>true</GenerateDocumentationFile>
  </PropertyGroup>
  <ItemGroup>
    <PackageReference Include="SonarAnalyzer.CSharp" PrivateAssets="all" />
    <PackageReference Include="Meziantou.Analyzer" PrivateAssets="all" />
    <PackageReference Include="Roslynator.Analyzers" PrivateAssets="all" />
  </ItemGroup>
</Project>
```

- Test projects add `xunit.analyzers`. Analyzers run at build time and don't ship in the published output.
- A legacy project with hundreds of warnings: switch `TreatWarningsAsErrors` off in that `.csproj` only and log it
  as debt with a ticket. Don't lower the bar for the whole solution.
- `GenerateDocumentationFile` with `CS1591` as a suggestion (not error) on internal code, error on public packages.
- Nullable is on everywhere. Changing `string` to `string?` should surface every place to fix; don't silence them
  with `!`.

## Directory.Packages.props (Central Package Management)

```xml
<Project>
  <PropertyGroup>
    <ManagePackageVersionsCentrally>true</ManagePackageVersionsCentrally>
    <CentralPackageTransitivePinningEnabled>true</CentralPackageTransitivePinningEnabled>
  </PropertyGroup>
  <ItemGroup Label="Azure">
    <PackageVersion Include="Azure.Identity" Version="x.y.z" />
  </ItemGroup>
</Project>
```

- Every version lives here, grouped (framework, Azure SDK, HTTP, data, tests, analyzers). `.csproj` files have
  `<PackageReference Include="..." />` without a version; a version there fails the build.
- Look versions up on nuget.org; never write one from memory. Agents invent versions.
- Upgrade shared internal packages everywhere at once; never mix an old and a new major of the same library, also
  not transitively.

## .editorconfig

- `root = true`, UTF-8, LF or CRLF consistently, 4 spaces for `.cs`, 2 for json/xml/props, final newline,
  trim trailing whitespace.
- Nullable warnings `CS8600`-`CS8604`, `CS8618` as `error`.
- `csharp_prefer_braces = true:error`, `csharp_style_namespace_declarations = file_scoped:error`,
  `dotnet_style_predefined_type_for_locals_parameters_members = true:error`, `dotnet_sort_system_directives_first = true`.
- Naming rules as errors: interfaces `I` + PascalCase, async methods end in `Async`, private fields `_camelCase`,
  constants PascalCase.
- `CA2007` (ConfigureAwait) off in app code, on in libraries.
- Everything config can express goes into config; review covers only what config can't.

## CI

Build once in Release, run tests on that output, fail on any warning, publish test results. Restore with a lock or
cache. The same commands run locally.

## CLAUDE.md in the repository

Under about 100 lines of facts that are always true: stack and versions, project layout, build/test/run commands,
patterns used and **patterns forbidden**, domain glossary, where secrets come from. No formatting rules (that is
`.editorconfig`), no long procedures (those are skills), no secrets.
