# CasCap.Common.Configuration

Configuration bootstrapping helpers for .NET applications — standard `IConfiguration` pipeline setup, Azure Key Vault integration, and validated `IOptions<T>` binding for `IAppConfig` records.

## Installation

Upgrading from 5.2? Read the [5.3 migration guide](https://github.com/f2calv/CasCap.Common/blob/main/docs/migrating-to-5.3.md); this minor release includes breaking public API changes.

```bash
dotnet add package CasCap.Common.Configuration
```

**Target frameworks:** `netstandard2.0`, `net10.0`, `net11.0`

## Usage

In a .NET 10+ host, register an
[`IAppConfig`](https://github.com/f2calv/CasCap.Common/blob/main/src/CasCap.Common.Abstractions/Abstractions/_IAppConfig.cs)
record to bind and validate its named section:

```csharp
using System.ComponentModel.DataAnnotations;
using CasCap.Common.Abstractions;
using CasCap.Common.Extensions;
using Microsoft.Extensions.Hosting;

var builder = Host.CreateApplicationBuilder(args);
builder.Services.AddCasCapConfiguration<ExampleConfig>();
await builder.Build().RunAsync();

public sealed record ExampleConfig : IAppConfig
{
    public static string ConfigurationSectionName => "Example";

    [Required]
    public string Greeting { get; init; } = "Hello";
}
```

Consumers inject `IOptions<ExampleConfig>` or `IOptionsMonitor<ExampleConfig>`.
The explicit-section overload, `AddCasCapConfiguration<ExampleConfig>("Example")`, also works on
.NET Standard 2.0.

On .NET 10+, `GetCasCapConfiguration<TConfig>()` eagerly binds and validates without registering DI
services. `AddAndGetCasCapConfiguration<TConfig>(configuration)` combines registration with that
eager read. A configuration delegate applies to registered options, not the separately bound
instance returned by the eager read.

## Configuration Examples

### Minimal Options

Add this section to the application's configuration:

```json
{
  "Example": {
    "Greeting": "Hello"
  }
}
```

### Standard Configuration Sources

For applications constructing their own configuration pipeline:

```csharp
using System.Reflection;
using CasCap.Common.Extensions;
using Microsoft.Extensions.Configuration;

var configuration = new ConfigurationBuilder()
    .AddStandardConfiguration("Development", Assembly.GetExecutingAssembly())
    .Build();
```

The base path is `AppDomain.CurrentDomain.BaseDirectory`. The base `appsettings.json` is required;
make sure it is copied to the output directory. Environment, local and test-local files are optional.
Pass no assembly to skip user secrets. Environment variables are added last by this helper;
it does not add command-line arguments.

### Local Overrides for an Existing Host

For a host whose default providers are already configured, use `AddLocalConfiguration` from the
current source checkout:

```csharp
using CasCap.Common.Extensions;
using Microsoft.Extensions.Hosting;

var builder = Host.CreateApplicationBuilder(args);
builder.Configuration.AddLocalConfiguration(builder.Environment.EnvironmentName);
```

The helper uses the existing file provider and inserts optional local, environment-local and
test-local JSON files immediately after the environment appsettings source. Existing User Secrets,
environment variables and command-line providers retain their higher priority, without being
duplicated. Development-only User Secrets behavior is unchanged.

For a standalone builder without an environment appsettings source, local files are appended.
Set its base path first and add User Secrets or other higher-priority providers afterward.
JSON reload is enabled, matching the standard application profile.

### Global Tool Configuration Sources

For a global tool with optional installed defaults and per-project settings, use
`AddGlobalToolConfiguration` from the current source checkout:

```csharp
using CasCap.Common.Extensions;
using Microsoft.Extensions.Configuration;

var configuration = new ConfigurationBuilder()
    .AddGlobalToolConfiguration(
        typeof(Program).Assembly,
        AppContext.BaseDirectory,
        Directory.GetCurrentDirectory())
    .Build();
```

Both `appsettings.json` files and the working-directory `appsettings.Local.json` are optional.
Working-directory settings override installed settings, then the local file overrides both.
Optional User Secrets and environment variables override the local file. JSON reload is disabled.
Unlike `AddStandardConfiguration`, this helper adds no environment-specific or test-local overlays
and does not add command-line arguments. The directories are explicit so callers and tests can
select their configuration roots without changing the process working directory.

### Optional Key Vault Provider

Call `AddKeyVaultConfiguration(vaultUri, credential)` after adding the base sources. The caller
supplies an Azure `TokenCredential`. A null URI or credential leaves the provider unregistered.
`AddKeyVaultConfigurationFrom` obtains that tuple from a snapshot of the sources already added.

Use a prefix manager when one vault serves several configuration sections:

```csharp
using CasCap.Common.Extensions;

var secretManager = new PrefixKeyVaultSecretManager(
    sourcePrefix: "Example--Worker",
    destinationPrefix: "Example",
    exclusiveRootPrefix: "Example");
```

Pass the manager to either Key Vault helper. `Example--Worker--Greeting` maps to `Example:Greeting`.
Other `Example--*` prefixes are excluded, while names outside that reserved root retain the default
Key Vault mapping. Without `exclusiveRootPrefix`, only the selected source prefix is loaded.

## Configuration Hierarchy

For a pipeline built with `AddStandardConfiguration` followed by a Key Vault helper, later
providers override earlier ones:

```mermaid
flowchart TD
    START["ConfigurationBuilder"]

    subgraph StandardConfig["AddStandardConfiguration()"]
        BASE["SetBasePath(contentRoot)"]
        APPSETTINGS["appsettings.json"]
        ENV_FILE["appsettings.{Environment}.json"]
        LOCAL["appsettings.Local.json"]
        LOCAL_ENV["appsettings.Local.{Environment}.json"]
        TEST_LOCAL["appsettings.Tests.Local.json"]
        SECRETS["User Secrets<br/>(optional)"]
        ENV_VARS["Environment Variables"]
    end

    subgraph KeyVaultConfig["AddKeyVaultConfiguration()"]
        PARTIAL["Partial Build Config"]
        EXTRACT["Extract Key Vault URI<br/>+ TokenCredential"]
        KV["Azure Key Vault<br/>(secrets override)"]
    end

    subgraph Binding["IOptions Binding"]
        VALIDATE["AddCasCapConfiguration<TConfig>()<br/>ValidateDataAnnotations<br/>ValidateOnStart"]
        OPTIONS["IOptions<TConfig><br/>(DI injectable)"]
    end

    START --> BASE
    BASE --> APPSETTINGS
    APPSETTINGS --> ENV_FILE
    ENV_FILE --> LOCAL
    LOCAL --> LOCAL_ENV
    LOCAL_ENV --> TEST_LOCAL
    TEST_LOCAL --> SECRETS
    SECRETS --> ENV_VARS

    ENV_VARS --> PARTIAL
    PARTIAL --> EXTRACT
    EXTRACT -."if URI and credential present".-> KV

    KV --> VALIDATE
    ENV_VARS -."if no Key Vault".-> VALIDATE
    VALIDATE --> OPTIONS
```

**Layering Priority** (later sources override earlier ones):

1. `appsettings.json`
2. `appsettings.{Environment}.json`
3. `appsettings.Local.json` (optional)
4. `appsettings.Local.{Environment}.json` (optional)
5. `appsettings.Tests.Local.json` (optional)
6. User Secrets (when an assembly is supplied)
7. Environment Variables
8. Azure Key Vault (if configured)

This is the helper's ordering, not a replacement for the defaults of every .NET host builder.
Adding providers later can change precedence. Keep local overrides and credentials outside Git.
