# Usage

## ⚙️ Configuration

The attribute works out of the box, but you can customize:

- [**`ICacheKeyFactory`**](#ICacheKeyFactory) — Service to generate cache keys  
- [**`ICachingBackend`**](#ICachingBackend) — Methods to get and set values in the cache

For more information on how to configure these for use by the aspect please refer to the [IServiceResolver docs](https://github.com/kalebakeits/AspectLib/wiki/Service-Resolution)

## 🔧 Caching Options

Options that can be passed to the **📦 `CachingBackendEntryOptions`**

| Property                            | Type             | Default  | Description                                                                               |
|-------------------------------------|------------------|----------|-------------------------------------------------------------------------------------------|
| `AbsoluteExpirationRelativeToNow`   | `TimeSpan?`      | `null`   | Absolute expiration relative to now; `null` means no expiration.                          |
| `SlidingExpiration`                 | `TimeSpan?`      | `null`   | Resets expiration timer on each access.                                                   |
| `Priority`                          | `CachePriority`  | `Normal` | Cache eviction priority.                                                                  |
| `Region`                            | `string?`        | `null`   | Region or partition name for grouping entries.                                            |
| `EnableCompression`                 | `bool`           | `false`  | Compress cached value if above threshold.                                                 |
| `CompressionThresholdBytes`         | `int`            | `10240`  | Compression threshold in bytes (10 KB).                                                   |
| `CacheNullValues`                   | `bool`           | `false`  | Whether to cache `null` results.                                                          |
| `EnableBackgroundRefresh`           | `bool`           | `false`  | Refresh entry in background before expiration.                                            |
| `BackgroundRefreshThresholdPercent` | `int`            | `80`     | Percentage (0–100) of TTL elapsed to trigger refresh.                                     |
| `EnableMetrics`                     | `bool`           | `false`  | Track hit/miss metrics for this entry.                                                    |
| `Tags`                              | `string[]?`      | `null`   | Labels for monitoring and categorization.                                                 |
| `SerializerName`                    | `string?`        | `null`   | Custom serializer identifier or name.                                                     |

## 🔑 Key & Backend Interfaces

###### **`ICacheKeyFactory`**

Defines how cache keys are generated. The default implementation uses method name and arguments.  
Implement a custom version if your method's result depends on instance properties or external context.

###### **`ICachingBackend`**

Defines how to interact with the cache store. The default implementation uses an in-memory cache.

## ⚠️ Known Limitations

- **🧩 Local Functions**  
  Attributes on local functions with constructor parameters may not weave correctly:

  ```csharp
  public void OuterMethod()
  {
      [Cache(absoluteExpirationSeconds: 600, ...)]
      int InnerMethod() => 1;
  }
  ```