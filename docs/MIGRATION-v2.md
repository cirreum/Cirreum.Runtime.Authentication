# Cirreum.Runtime.Authentication v1 → v2 Migration

v2 moves the package's extension methods (`AddAuthentication()`) into the `Cirreum.Runtime` namespace, the one
`DomainApplication` is declared in. Every Cirreum runtime extension now registers from that namespace.

Nothing else changed: method names, parameters, behaviour and configuration are the same.

---

## Breaking change

| v1.x | v2.0 |
| --- | --- |
| `Microsoft.Extensions.Hosting.HostApplicationBuilderExtensions` (`AddAuthentication`) | `Cirreum.Runtime.HostApplicationBuilderExtensions` |

This is a binary break: an assembly compiled against v1.x must be recompiled.

---

## Migration

1. Update the package reference to 2.0.0.
2. Rebuild.

An application that calls the methods from a file that imports `Cirreum.Runtime` needs no source
change. A file that does not import it adds:

```csharp
using Cirreum.Runtime;
```
