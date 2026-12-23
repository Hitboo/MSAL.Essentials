# Microsoft.Identity.Client - dependency notes

> **Current version:** 4.94.0, published on NuGet **2026-12-16** (checked 2026-12-23). This is the version bundled in `src/lib`.  
> Supported versions: 4.77.1 and newer. Older versions are unsupported.
> Source: <https://www.nuget.org/packages/Microsoft.Identity.Client>

## Dependency timeline

| Version | Dependencies |
|---|---|
| Older than 4.45.0 | Not verified per target framework. Some older versions list `Microsoft.CSharp` on certain targets. |
| **4.45.0** | `Microsoft.IdentityModel.Abstractions` (6.18.0) added for the net45 and net461 targets. The `netstandard2.0` target also lists `Microsoft.CSharp` 4.5.0. |
| Later 4.x | `System.Text.Json`, `System.Diagnostics.DiagnosticSource` and `System.Formats.Asn1` were added. *The exact version was not verified.* |
| 4.90.1 to 4.93.0 | The same direct dependencies on every target: `System.Formats.Asn1` ≥ 8.0.1, `System.ValueTuple` ≥ 4.5.0 on net462, no `Microsoft.Bcl.Cryptography`. |
| **4.94.0 (current)** | `Microsoft.Bcl.Cryptography` ≥ 10.0.16 added on every target, `System.Formats.Asn1` raised to ≥ 10.0.16, `System.ValueTuple` raised to ≥ 4.6.2 on net462. See the per-target table below. |

### Direct dependencies of 4.94.0, per target

The targets differ, so the lists are **not** identical across frameworks.

| Target | Direct dependencies |
|---|---|
| net462 | `Microsoft.Bcl.Cryptography` ≥ 10.0.16, `Microsoft.IdentityModel.Abstractions` ≥ 8.14.0, `System.Diagnostics.DiagnosticSource` ≥ 6.0.1, `System.Formats.Asn1` ≥ 10.0.16, `System.Text.Json` ≥ 6.0.10, `System.ValueTuple` ≥ 4.6.2 |
| net472 | the same as net462, **without** `System.ValueTuple` |
| netstandard2.0 | the same as net472, plus **`System.Security.Cryptography.Cng` ≥ 5.0.0** |
| net8.0 | `Microsoft.Bcl.Cryptography`, `Microsoft.IdentityModel.Abstractions`, `System.Formats.Asn1` |

Minimum versions are the same on every target where the package appears.

## TL;DR — why the lib folder has so many DLLs

MSAL used to ship with few external dependencies on .NET Framework. Newer versions rely on shared Microsoft packages instead of their own copies of that code:

- **`Microsoft.IdentityModel.Abstractions`**: shared interfaces and types used across Microsoft's identity libraries, including logging.
- **`System.Text.Json`**: the standard JSON library.
- **`Microsoft.Bcl.Cryptography`**: newer cryptographic primitives from .NET, made available on .NET Framework and .NET Standard. New in 4.94.0. What MSAL uses it for isn't stated on NuGet.
- **`System.Diagnostics.DiagnosticSource`** and **`System.Formats.Asn1`**: pulled in as direct dependencies. What MSAL uses them for isn't stated on NuGet. Likely uses are diagnostics/telemetry hooks and certificate/crypto parsing, but that is an assumption.

.NET Framework 4.x doesn't ship the modern base class library types these packages rely on (`Span<T>`, `Memory<T>`, `ArrayPool<T>`, `ValueTask`, and so on). Microsoft publishes them as separate NuGet packages, and they get installed as **transitive** dependencies.

## Why the net472 folder has 13 DLLs

That is MSAL itself, 5 direct dependencies and 7 transitive ones.

| DLL | Role |
|---|---|
| `Microsoft.Identity.Client.dll` | The library itself |
| `Microsoft.IdentityModel.Abstractions.dll` | **Direct.** Shared identity interfaces and logging types |
| `Microsoft.Bcl.Cryptography.dll` | **Direct.** Newer cryptographic primitives on .NET Framework |
| `System.Text.Json.dll` | **Direct.** JSON serialization |
| `System.Diagnostics.DiagnosticSource.dll` | **Direct.** Diagnostics hooks |
| `System.Formats.Asn1.dll` | **Direct.** ASN.1 reading and writing |
| `Microsoft.Bcl.AsyncInterfaces.dll` | Transitive. `IAsyncEnumerable<T>` / `IAsyncDisposable` for `System.Text.Json` |
| `System.Buffers.dll` | Transitive. `ArrayPool<T>`. Required by `System.Formats.Asn1` and `System.Text.Json` |
| `System.Memory.dll` | Transitive. `Span<T>` / `Memory<T>`. Required by `Microsoft.Bcl.Cryptography`, `System.Formats.Asn1` and `System.Text.Json` |
| `System.Numerics.Vectors.dll` | Transitive. Dependency of `System.Memory` |
| `System.Runtime.CompilerServices.Unsafe.dll` | Transitive. Low-level memory operations used by `Span<T>`. Required by `Microsoft.Bcl.Cryptography` |
| `System.Text.Encodings.Web.dll` | Transitive. A real library (not a polyfill) that `System.Text.Json` needs for text encoders |
| `System.Threading.Tasks.Extensions.dll` | Transitive. `ValueTask` / `ValueTask<T>` |

`System.ValueTuple.dll` is no longer in the folder since 4.94.0. NuGet still resolves `System.ValueTuple` 4.6.2, but that package has no DLL for net472, because the tuple types are part of .NET Framework 4.7 and later. On Windows PowerShell 5.1 every reference to it resolves to the framework's copy (checked 2026-12-23).

> **Verification note:** the links `System.Formats.Asn1` → `System.Buffers`, `System.Memory` and `Microsoft.Bcl.Cryptography` 10.0.16 → `System.Formats.Asn1`, `System.Memory`, `System.Runtime.CompilerServices.Unsafe` were checked against NuGet. The other parent/child relationships in the table come from general knowledge of those packages. The transitive packages are pulled in by several of the direct dependencies, not only by `System.Text.Json`.

## netstandard2.0 (PowerShell 7)

The `netstandard2.0` target is **not** the same as net472. It has an additional direct dependency (`System.Security.Cryptography.Cng`), and which transitive DLLs end up in the folder depends on how the dependencies were resolved. Check the actual contents of `lib/netstandard2.0` instead of assuming it matches `lib/net472`. With 4.94.0 it holds 14 DLLs.
## Pinning an old version

Rolling back to a pre-4.45.0 version to avoid these dependencies is **not recommended**:

- The `netstandard2.0` target is not dependency-free even in 4.45.0 (`Microsoft.CSharp`).
- Versions older than 4.77.1 are unsupported, and for example 4.49.1 is flagged as deprecated with a moderate-severity vulnerability.