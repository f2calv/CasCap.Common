# CasCap.Common.Configuration.Runtime

.NET 10/11 typed runtime configuration support. It uses the standard
configuration-provider and complete dictionary-replacement approach, with validation before reload,
an isolated root and the standard `IOptionsMonitor<T>`. It is not a custom monitor implementation.

## Installation

Upgrading from 5.2? Read the [5.3 migration guide](https://github.com/f2calv/CasCap.Common/blob/main/docs/migrating-to-5.3.md); this minor release includes breaking public API changes.

```bash
dotnet add package CasCap.Common.Configuration.Runtime
```

Add a durable provider package for PostgreSQL or SQLite; this package defines the runtime contract,
not a database authority.

## Generated Metadata and Native AOT

`AddRuntimeConfiguration` also accepts generated `JsonTypeInfo<T>` and a required
`IValidateOptions<T>` validator covering the complete DTO graph. That path avoids reflective JSON
and DataAnnotations while retaining byte/depth limits, strict shape checks and registered validators.
The existing overload retains its managed validation behavior and now explicitly declares its
trimming/dynamic-code requirements.

See the [source-build AOT pilot](https://github.com/f2calv/CasCap.Common/blob/main/docs/runtime-configuration.md#experimental-native-aot)
for usage, published JIT/native integration checks and the separate EF/provider limitations.
This is not a production AOT or prebuilt NuGet compatibility promise.

## Contract

Register one DTO per host through `AddRuntimeConfiguration<T>` and supply an
`IRuntimeConfigurationStore<T>` implementation. A complete initial durable revision is required:
missing data or unavailable storage fails startup. Expired revisions return to the supplied startup
baseline. Each newly activated revision logs one `Information` line with its revision number, and
an accepted revision that expires logs once when the baseline is restored. Invalid refreshes retain
the previous accepted snapshot: the first failure logs one sanitized `Error`, repeats log at
`Debug`, and the next successful refresh logs one `Information` recovery with the failure count and
duration.
Consumers must not mutate returned options; capture one aggregate per operation.

Durable adapters also expose [`IRuntimeConfigurationPublisher<T>`](Abstractions/IRuntimeConfigurationPublisher{T}.cs)
for typed expected-revision publication and authoritative reads. Optional caching decorates only
the reader contract, never this publisher.

Expiry of an already accepted override is checked locally before polling and after failed refreshes;
a newer invalid durable revision cannot extend that override indefinitely. Scheduling and in-flight
store operations can delay reconciliation, so expiry is not a hard real-time safety deadline.

The initial slice supports one contract, complete snapshots, direct polling and .NET 10/11.
It does not merge arbitrary deployment overrides, implement cross-contract atomicity or promise
rollback of failing application callbacks. Deployment settings and credentials stay immutable.
Register runtime configuration before consumers' hosted services.

No network access occurs during ordinary options reads. Polling currently reads one complete
bounded snapshot per interval; revision-only optimization is deferred until measured load warrants it.
See the [consumer and operations guide](../../docs/runtime-configuration.md),
[PostgreSQL adapter](../CasCap.Common.Configuration.PostgreSql/README.md),
[SQLite adapter](../CasCap.Common.Configuration.Sqlite/README.md),
[optional cache-aside trial](../CasCap.Common.Configuration.Redis/README.md) and
[design](../../docs/adr-0001-runtime-configuration.md).
