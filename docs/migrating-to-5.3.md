# Migrating to CasCap.Common 5.3

The intended release is **5.3.0**, by an explicit release-version decision. Although the number is
minor, it contains breaking public namespace and registration-class changes. Do not treat it as
source- or binary-compatible with 5.2.1. These changes remain unreleased until packages are published.

## Upgrade Together

Keep all consumed `CasCap.Common.*` packages on the same release. Package IDs, assemblies and
supported target frameworks are unchanged; types remain in their original packages. A shared
namespace does not mean a type moved into the similarly named NuGet package.

Update imports, aliases, fully qualified names, explicit static calls and Razor `@using` statements,
then rebuild every consumer. Reflection-based type names and application-owned serializer metadata
that embed CLR names also need review. No forwarding types preserve the retired identities.

## Registration Classes

Import `CasCap.Common.Extensions`. Extension-method names and extension-call syntax are unchanged.
For explicit static calls, replace `ServiceCollectionExtensions` in the relevant original package:

| Package suffix | New registration class |
| --- | --- |
| Caching | `CachingServiceCollectionExtensions` |
| Configuration.Runtime | `RuntimeServiceCollectionExtensions` |
| Configuration.PostgreSql | `PostgresServiceCollectionExtensions` |
| Configuration.Sqlite | `SqliteServiceCollectionExtensions` |
| Configuration.Redis | `RedisServiceCollectionExtensions` |
| Configuration.Management | `ManagementServiceCollectionExtensions` |
| Testing | `TestingServiceCollectionExtensions` |

Logging's `ServiceProviderExtensions` becomes `LoggingServiceProviderExtensions` in the same namespace.
Library-owned Sink and Serilog extensions also use `CasCap.Common.Extensions`.

## Public Namespace Moves

| Public surface | Namespace |
| --- | --- |
| `ApplicationLogging`, `TestLogProvider` | `CasCap.Common.Logging` |
| HTTP endpoint health-check base | `CasCap.Common.HealthChecks` |
| Health-check configuration contract, runtime store/publisher and management interfaces | `CasCap.Common.Abstractions` |
| Runtime options, revisions and scope; management requests/responses/results; browser client outcomes | `CasCap.Common.Models` |
| Runtime codecs, readers and stores; typed browser HTTP client | `CasCap.Common.Services` |
| SQLite storage constants, management routes/policies and browser client status constants | `CasCap.Common.Constants` |
| Management controller | `CasCap.Common.Controllers` |
| Blazor inputs and runtime editor | `CasCap.Common.Components` |

Provider-specific contexts, design-time factories, entities, generated models/queries and migrations
keep their existing namespaces. Blazor's generated `_Imports` identity is retained.
HTTP routes, JSON shapes, authorization policies and component markup contracts are unchanged.

## Dependencies and Configuration

- Stable dependencies advance while retaining the existing framework conditions: Microsoft and EF
  10.x assets remain available for .NET 10; .NET 11 uses their 11.x assets. Npgsql's EF provider stays
  aligned with the corresponding EF major.
- MessagePack advances to 4.0.0. The buffer helper retains its public `ReadOnlyMemory<byte>` overload
  and passes its span to the serializer without an intermediate array. Verify your own persisted
  payloads, custom resolvers and custom formatters before upgrading producers and consumers.
  The separately released analyzer remains on its newest available stable 3.1.12.
- Serilog ASP.NET Core, hosting, logging and configuration integrations advance to 11.0.1;
  xUnit's v3 packages advance within their existing 4.x line. Revalidate application-owned logging
  configuration and custom test extensions.
- Stable OpenTelemetry packages advance to 1.21.0. The existing Prometheus, Process and Redis
  prerelease dependencies stay on their current lines; no stable replacement is assumed.
- Local test PostgreSQL advances to 19. Its storage is disposable; this is not a database
  upgrade procedure for retained or production data.
- Configuration adds global-tool local overlays without reload watchers and supports local overlays
  with modern host defaults while keeping User Secrets, environment and command-line overrides
  higher priority. See the
  [configuration package](https://github.com/f2calv/CasCap.Common/tree/main/src/CasCap.Common.Configuration#readme)
  for the exact provider order and host setup.
