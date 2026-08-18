# `Nullable<T>.GetType()` returns `Nullable\`1` on Blazor WebAssembly (.NET 9 / .NET 10)

Minimal reproduction for a Mono interpreter regression: calling `GetType()` on a `Nullable<T>`
returns `System.Nullable\`1[[T]]` instead of the underlying type `T`.

This is a regression of [dotnet/runtime#61007](https://github.com/dotnet/runtime/issues/61007),
which was fixed in November 2021 by [dotnet/runtime#61020](https://github.com/dotnet/runtime/pull/61020).
It works correctly on .NET 8 and is broken again on .NET 9 and .NET 10.

## Documented contract being violated

The [Nullable value types](https://learn.microsoft.com/en-us/dotnet/csharp/language-reference/builtin-types/nullable-value-types)
reference states, under *How to identify a nullable value type*:

> Because boxing a non-null instance of a nullable value type is equivalent to boxing a value of the
> underlying type, `GetType` returns a `Type` instance that represents the underlying type of a
> nullable value type.

and publishes this sample, which is expected to print `System.Int32`:

```csharp
int? a = 17;
Type typeOfA = a.GetType();
Console.WriteLine(typeOfA.FullName);
```

That sample fails on .NET 9 and .NET 10 WebAssembly.

## Repro

Three identical Blazor WebAssembly apps, differing only in `TargetFramework` and the matching
`Microsoft.AspNetCore.Components.WebAssembly` version. `src/Net8`, `src/Net9`, `src/Net10` share
byte-identical `Root.razor`.

```bash
dotnet run --project src/Net10
```

Open the page and read the `<pre id="result">` block.

## Results

| check | .NET 8.0.25 | .NET 9.0.14 | .NET 10.0.5 |
| --- | --- | --- | --- |
| `int? a = 17; a.GetType()` | `System.Int32` | `System.Nullable\`1[[System.Int32]]` | `System.Nullable\`1[[System.Int32]]` |
| `M<T>(T? v) => v.GetType()` | `Style` | `System.Nullable\`1[[Style]]` | `System.Nullable\`1[[Style]]` |
| `[Description]` resolved via `value.GetType().GetField(name)` | `p24-bd` | miss, falls back to `extralargebold` | miss, falls back to `extralargebold` |
| `typeof(T).GetField(name)` | `p24-bd` | `p24-bd` | `p24-bd` |
| `value.Value.GetType()` | `Style` | `Style` | `Style` |
| box stored in an `object` local, then `.GetType()` | `System.Int32` | `System.Int32` | `System.Int32` |

The last three rows are the workarounds, and they also isolate the mechanism.

## Mechanism

Roslyn emits a plain `box !T?` followed by `callvirt instance Type Object::GetType()` in both the
failing and the working shapes. Verified by dumping method bodies with `System.Reflection.Metadata`:
each contains exactly one `box` (`0x8C`) and zero `constrained.` prefixes (`0xFE 0x16`).

The interpreter statically folds `box <nullable>` immediately consumed by `GetType()` into "return the
constrained class type", which is wrong for a nullable. Storing the box into an `object` local first
splits that pattern up, the fold no longer applies, and the correct underlying type comes back.

This is precisely what #61020 described and fixed:

> We were statically optimizing this call to return the actual constrained class type, which is
> incorrect for nullables, because boxing of a nullable (as part of the constrained call) actually
> creates an object with the type of the nullable's value (or null if there is no value).

## It is the runtime, not the compiler

The IL of the failing method is **byte-identical between the `Net8` and `Net9` builds** (same SHA-256
over the method body, same SDK 10.0.201 compiling both), yet the two runtimes disagree. A language or
codegen change could not produce that.

For the same reason the C# 14 `field` contextual keyword is not involved: `.NET 9` defaults to C# 13,
which predates the feature, and the failing generic method here declares no identifier named `field`
at all. The locals in this repro are named `enumField` specifically to remove that question.

## Not enum-specific

`int?`, `Guid?`, `DateTime?` and `decimal?` all reproduce identically.

## Real-world impact

The failure is silent. A very common helper shape maps an enum to a CSS class or localization key
through `[Description]`:

```csharp
var enumField = value.GetType().GetField(value.ToString());
return enumField is null
    ? value.ToString().ToLower()          // <- silently taken on .NET 9 / .NET 10 WASM
    : enumField.GetCustomAttribute<DescriptionAttribute>()!.Description;
```

`GetField` misses, the fallback returns the lowercased member name, and every styled element in the
application renders with a class that does not exist. No exception, no log entry.

## Environment

- Windows 11, SDK 10.0.201 (also present: 9.0.312)
- Chrome, Blazor WebAssembly, Debug builds, interpreter (no AOT)
- `RuntimeInformation.FrameworkDescription` as reported by each app is in the table above
