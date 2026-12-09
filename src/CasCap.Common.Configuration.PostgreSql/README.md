# CasCap.Common.Configuration.PostgreSql

.NET 10/11 EF Core PostgreSQL authority for typed runtime configuration.

## Installation

Upgrading from 5.2? Read the [5.3 migration guide](https://github.com/f2calv/CasCap.Common/blob/main/docs/migrating-to-5.3.md); this minor release includes breaking public API changes.

```bash
dotnet add package CasCap.Common.Configuration.PostgreSql
```

## Usage

Register `AddPostgresRuntimeConfiguration(settings, connectionString, baselineDto)` before dependent
hosted services. `RuntimeConfigurationOptions` fixes the application, arbitrary environment name,
stable DTO contract identifier and version for the host lifetime. Inject the standard
`IOptionsMonitor<T>` to observe validated reloads. The initial scope must already have a revision.
Only non-secret operational controls belong here.

The context owns the fixed `cascap_config` schema in either a dedicated or existing database.
It never migrates at startup; apply reviewed EF migrations externally. Reader-only deployments
need SELECT on this schema. Keep migration permissions separate from operator publication rights.

`PostgresRuntimeConfigurationStore<T>.PublishAsync` appends a complete validated snapshot and
advances its head in one transaction, using the expected current revision. `ReadRevisionAsync`
provides historical typed reads. Direct operator SQL must use the same atomic journal/head shape;
invalid payloads are rejected by readers, not activated. Database privileges must prevent UPDATE
or DELETE of journal rows; EF mappings alone do not enforce append-only permissions.

## Initial Slice Limits

An [experimental source-build AOT pilot](https://github.com/f2calv/CasCap.Common/blob/main/docs/runtime-configuration.md#experimental-native-aot)
adds generated-metadata/explicit-validator registration and precompiled fixed query sites.
Published JIT and .NET 11 Linux amd64 native processes exercise the real PostgreSQL adapter.
EF emits substantial compatibility warnings; retain managed external migrations and do not infer
production or normal prebuilt NuGet AOT support from this probe.

One typed contract per host, full snapshots, bounded payloads and direct polling are supported.
Schema customization, idempotent command retries, paginated/as-of history, typed restore commands,
store-generation recovery and outbox-backed Redis projection remain follow-up ADR phases.
SQLite is available through the separate [SQLite provider](../CasCap.Common.Configuration.Sqlite/README.md).
Do not use this provisional slice for safety-critical controls or restore a database under running
readers. First-publication and existing-scope races produce explicit concurrency failures.

See the [consumer and operations guide](../../docs/runtime-configuration.md) for setup, typed
publication, permissions and failure behavior; the [optional Redis cache-aside trial](../CasCap.Common.Configuration.Redis/README.md)
for bounded read acceleration; and [the ADR](../../docs/adr-0001-runtime-configuration.md) for
the full intended scope.
