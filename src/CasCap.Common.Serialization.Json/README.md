# CasCap.Common.Serialization.Json

`System.Text.Json` serialization helpers and custom `JsonConverter` implementations.

## Installation

Upgrading from 5.2? Read the [5.3 migration guide](https://github.com/f2calv/CasCap.Common/blob/main/docs/migrating-to-5.3.md); this minor release includes breaking public API changes.

```bash
dotnet add package CasCap.Common.Serialization.Json
```

**Target frameworks:** `netstandard2.0`, `net10.0`, `net11.0`

## Usage

```csharp
using System;
using System.Collections.Generic;
using CasCap.Common.Extensions;

var original = new Dictionary<string, string> { ["theme"] = "dark" };
var json = original.ToJson();
var restored = json.FromJson<Dictionary<string, string>>();

Console.WriteLine(restored?["theme"]); // dark
```

`ToJson` and `FromJson<T>` accept optional `JsonSerializerOptions`. Serialization errors propagate
unlogged, so the caller that handles them logs them once. `TryFromJson<T>` logs the failure at
`Debug` and returns `false` on deserialization failure; a null input still throws. A valid JSON `null` can deserialize successfully to a null result.

## Custom Converters

Register converters explicitly on the options used for the call:

```csharp
using System;
using System.Text.Json;
using CasCap.Common.Converters;
using CasCap.Common.Extensions;

var options = new JsonSerializerOptions();
options.Converters.Add(new ParseEnumConverter<DayOfWeek>());

var day = "\"friday\"".FromJson<DayOfWeek>(options);
Console.WriteLine(day); // Friday
```

| Converter | Purpose |
| --- | --- |
| `Array2DConverter` | Rectangular two-dimensional arrays represented as nested JSON arrays |
| `MicrosecondEpochConverter` | Nullable `DateTime` values represented as Unix microseconds |
| `MillisecondEpochConverter` | Nullable `DateTime` values represented as Unix milliseconds |
| `ParseEnumConverter<TEnum>` | Case-insensitive enum names |
| `RawJsonStringConverter` | Embed valid JSON held in a string without double encoding; .NET 10+ only |
| `StringToIntConverter` | Nullable integers supplied as JSON strings |

`To2D()` also converts rectangular lists of lists into a two-dimensional array; inconsistent row
lengths throw. Conversion does not change the default `System.Text.Json` options globally.
