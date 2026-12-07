# Octo Construction Kit

Domain-specific data model packages for the [OctoMesh](https://www.meshmakers.io) platform. Each **Construction Kit** (CK) defines a bounded context with types, records, attributes, enumerations and associations — all described in YAML and compiled into NuGet packages at build time.

For a comprehensive guide on Construction Kits, see the [official documentation](https://docs.meshmakers.cloud/docs/technologyGuide/constructionKits/intro).

## Available Construction Kits

| Package | Model ID | Depends On | Description |
|---------|----------|------------|-------------|
| **Basic** | `Basic-2.9.0` | System | Core domain model (Asset, Employee, Document, TreeNode, ...) |
| **Basic.Accounting** | `Basic.Accounting-1.14.0` | Basic | Accounting and billing domain |
| **Basic.Energy** | `Basic.Energy-2.1.0` | Basic | Base energy domain types (metering points, EDA, energy measurements) |
| **Industry.Basic** | `Industry.Basic-2.7.0` | Basic | Extended industrial domain model |
| **Industry.Energy** | `Industry.Energy-3.7.0` | Industry.Basic | Energy sector specific types |
| **Industry.Fluid** | `Industry.Fluid-2.6.0` | Industry.Basic | Fluid system management |
| **Industry.Logistics** | `Industry.Logistics-3.7.0` | Basic | Logistics/fulfillment orders, shipments and stock, inbound file markers and failure state |
| **Industry.Maintenance** | `Industry.Maintenance-2.7.0` | Industry.Basic | Maintenance operations and scheduling |
| **Industry.Manufacturing** | `Industry.Manufacturing-2.7.0` | Industry.Basic | Production orders and manufacturing |
| **Environment** | `Environment-3.7.0` | Basic | Environmental data and monitoring |
| **EnergyCommunity** | `EnergyCommunity-5.1.0` | Basic, Basic.Energy | Energy community management (community/billing types on top of Basic.Energy; metering data lives in stream-data archives since 4.0.0) |

Every package in this table is a CK language 2 model (`ckLanguage: 2`, `derivable: Any` on every type and record, except `Basic/CompanyProfile` (`derivable: Model`; one instance per tenant by convention, well-known name `CompanyProfile`); Basic since 2.6.0 (AB#8868), the others since their AB#8869/AB#8870 releases). The demo package stays on CK language 1.

### Demo Packages

| Package | Model ID | Description |
|---------|----------|-------------|
| **Octo.Sdk.Demo** | `OctoSdkDemo-2.5.0` | General SDK demo |

### Dependency Graph

```
System
  └── Basic
        ├── Basic.Accounting
        ├── Basic.Energy
        │     └── EnergyCommunity
        ├── Environment
        ├── Industry.Logistics
        ├── OctoSdkDemo
        └── Industry.Basic
              ├── Industry.Energy
              ├── Industry.Fluid
              ├── Industry.Maintenance
              └── Industry.Manufacturing
```

## Project Structure

```
octo-construction-kit/
├── src/
│   ├── ConstructionKits/       # All CK implementations
│   ├── Blueprints/             # Installable blueprints (locations, samples)
│   ├── Samples/                # Leftovers that are not installable as a blueprint
│   └── grafana/                # Grafana dashboard definitions
├── tests/                      # System tests
├── devops-build/               # Azure Pipelines CI/CD
├── assets/                     # Brand assets (icons)
├── Directory.Build.props       # Global MSBuild properties
└── Octo.ConstructionKit.sln    # Solution file
```

### Construction Kit Layout

Each CK project follows the same structure:

```
Octo.Sdk.Packages.XXX/
├── ConstructionKit/
│   ├── ckModel.yaml            # Metadata: modelId, dependencies
│   ├── types/                  # Entity definitions (e.g. Asset.yaml)
│   ├── records/                # Value objects (e.g. Address.yaml)
│   ├── attributes/             # Attribute specifications
│   ├── enums/                  # Enumerations
│   └── associations/           # Relationship definitions
└── Octo.Sdk.Packages.XXX.csproj
```

## Technology Stack

- **.NET 10.0** / C# (latest major)
- **YAML** for model definitions (validated against [JSON schemas](https://schemas.meshmakers.cloud/construction-kit-meta.schema.json))
- **MSBuild Tasks** compile YAML into C# source code and CK library artifacts
- **NuGet** for package distribution
- **xUnit** + FakeItEasy for testing
- **Azure Pipelines** for CI/CD

## How It Works

1. Domain models are authored as YAML files inside `ConstructionKit/` directories
2. At build time, `Meshmakers.Octo.ConstructionKit.MsBuildTasks` validates the YAML against schemas
3. `Meshmakers.Octo.ConstructionKit.SourceGeneration` generates C# classes (entities, attributes, enums, associations)
4. A compiled CK library (`ck-*.yaml`) is produced as a build artifact
5. NuGet packages are generated automatically (`GeneratePackageOnBuild`)

## Getting Started

### Prerequisites

- [.NET 10.0 SDK](https://dotnet.microsoft.com/download)

### Build

```bash
# Restore and build
dotnet build Octo.ConstructionKit.sln --configuration Release

# Local development build (uses version 999.0.0, includes local nuget folder)
dotnet build Octo.ConstructionKit.sln --configuration DebugL

# With private NuGet server
dotnet build Octo.ConstructionKit.sln --configuration Release /p:OctoNugetPrivateServer=https://your-nuget-server
```

### Test

```bash
# Run all tests (excluding system tests)
dotnet test Octo.ConstructionKit.sln --configuration Release --filter "FullyQualifiedName!~SystemTests"
```

## Creating a New Construction Kit

1. Create a project folder under `src/ConstructionKits/`
2. Add a `.csproj` referencing:
   - `Meshmakers.Octo.Runtime.Contracts`
   - `Meshmakers.Octo.ConstructionKit.SourceGeneration` (analyzer)
   - `Meshmakers.Octo.ConstructionKit.MsBuildTasks`
   - a `<ProjectReference>` to every sibling CK model project listed in `ckModel.yaml` `dependencies`
     (directly or transitively) — otherwise parallel builds can resolve the dependency against a stale
     local catalog
3. Create a `ConstructionKit/` directory with a `ckModel.yaml`:
   ```yaml
   $schema: https://schemas.meshmakers.cloud/construction-kit-meta.schema.json
   modelId: YourModelId
   dependencies:
     - Basic-[2.0,3.0)
   ```
4. Add YAML definitions in `types/`, `records/`, `attributes/`, `enums/`, `associations/` subdirectories
5. Add the project to `Octo.ConstructionKit.sln`
6. Update `devops-build/azure-pipelines.yml` for CI artifact publishing

## Sample Data

Sample data ships as blueprints in `src/Blueprints/` — install one instead of
running an import script:

```bash
octo-cli -c InstallBlueprint -b Samples.EnergyEnvironment-1.0.0
```

`Samples.PipelineBasics`, `Samples.Maintenance`, `Samples.Photovoltaics`,
`Samples.Simulator.Energy`, `Samples.Simulator.EnergyCommunity` and
`Samples.EnergyEnvironment` cover pipeline wiring, maintenance master data,
photovoltaics, stream-data archives, an energy community and a full
energy-management dashboard. See [`src/Blueprints/README.md`](src/Blueprints/README.md)
for what each one seeds, the prerequisites, and the follow-up steps a blueprint
cannot perform (`DeployDataFlow`, `ActivateArchive`).

The `om_*.ps1` import scripts are gone; `src/Samples/` now holds only material
that cannot be a blueprint — see [`src/Samples/README.md`](src/Samples/README.md).

## Build Configurations

| Configuration | Version | NuGet Sources | Purpose |
|---------------|---------|---------------|---------|
| **Debug** | Default | nuget.org | Development |
| **Release** | `3.3.*` | nuget.org | Production builds |
| **DebugL** | `999.0.0` | nuget.org + local `../nuget/` | Local cross-repo development |

## License

[MIT](LICENSE) -- Copyright (c) 2026 [meshmakers.io](https://www.meshmakers.io)
