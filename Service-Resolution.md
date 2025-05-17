# Custom Resolvers

It is possible to provide custom services to aspects by registering a custom resolver. This is a way to communicate any overrides to services used within aspects. The resolver can be set by assinging an instance of `IServiceResolver` to `AspectServiceResolver.Resolver`.

## ⚙️ Configurarion

> **Note** If the custom resolver cannot provide the instance, the framework will resort to the default resolver to find the instance so the custom resolver is not required to be exhaustive.

### 🔍 Example Custom Resolver

```csharp
/// <summary>
/// Custom resolver used to locate services in aspects.
/// </summary>
public class CustomServiceResolver : IServiceResolver
{
    private readonly IHttpContextAccessor httpContextAccessor;

    /// <summary>
    /// Initializes a new instance of the <see cref="CustomServiceResolver"/> class.
    /// </summary>
    /// <param name="httpContextAccessor">An instance of <see cref="IHttpContextAccessor"/> to access the current <see cref="HttpContext"/>.</param>
    public CustomServiceResolver(IHttpContextAccessor httpContextAccessor)
    {
        this.httpContextAccessor = httpContextAccessor;
    }

    /// <inheritdoc/>
    public T? Resolve<T>() where T : class
    {
        HttpContext? context = httpContextAccessor.HttpContext;
        T? service = context?.RequestServices.GetService<T>();
        return service;
    }
}
```