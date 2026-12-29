# Hyperbee.Resources

`Hyperbee.Resources` reads embedded resource files in .NET by short name, through dependency injection or a static helper.

```
dotnet add package Hyperbee.Resources
```

1. Embed the files in your project file:

```xml
<ItemGroup>
  <EmbeddedResource Include="Templates\**\*.txt" />
</ItemGroup>
```

2. Add a locator class in the same folder. Its namespace tells the library where the files are:

```csharp
using Hyperbee.Resources;

namespace MyApp.Templates;

public class TemplateLocator : IResourceLocator
{
    public string Namespace => typeof( TemplateLocator ).Namespace!;
}
```

3. Read a file by name. Here `Templates/welcome.txt` contains `Welcome`:

```csharp
using Hyperbee.Resources;
using MyApp.Templates;

var text = ResourceHelper.GetResource<TemplateLocator>( "welcome.txt" );

Console.WriteLine( text ); // Welcome
```

Targets `net11.0`, `net10.0`, and `netstandard2.1`. MIT licensed. [Read the documentation](https://stillpoint-software.github.io/hyperbee.resources/).

## When to use it

**Use Hyperbee.Resources when:**

- Your library or application ships text files, such as SQL scripts, templates, or test data, inside the assembly.
- You want to read them by short name or path, without writing the full manifest resource name.
- You want to inject resources, so that tests can supply their own.

**Use something else when:**

- **You need translated text.** Use [`IStringLocalizer`](https://learn.microsoft.com/dotnet/core/extensions/localization) or `.resx` files.
- **You need directory listings or an `IFileProvider`.** Use [`ManifestEmbeddedFileProvider`](https://learn.microsoft.com/aspnet/core/fundamentals/file-providers).
- **The files change after deployment.** Read them from disk instead.

## Dependency injection

Register a provider for each locator, then inject `IResourceProvider<TemplateLocator>`:

```csharp
using Hyperbee.Resources;
using Microsoft.Extensions.DependencyInjection;
using MyApp.Templates;

var services = new ServiceCollection();
services.AddSingleton<IResourceProvider<TemplateLocator>, ResourceProvider<TemplateLocator>>();

using var serviceProvider = services.BuildServiceProvider();

var templates = serviceProvider.GetRequiredService<IResourceProvider<TemplateLocator>>();

Console.WriteLine( templates.GetResource( "welcome.txt" ) ); // Welcome
```

See [Resource Locator](https://stillpoint-software.github.io/hyperbee.resources/resource-locator.html) for subfolders, streams, and file names that need care.

## Build requirements

* Building this repository requires the **.NET 11 SDK**. It cross-targets `net11.0`,
  `net10.0` and `netstandard2.1`, and the older targeting packs come from NuGet, so
  one SDK covers every target.
* Consuming the package requires .NET 8 or later. A `net8.0` or `net9.0` project
  resolves the `netstandard2.1` asset.

### Building the project

* With the .NET 11 SDK installed, build the project using the standard `dotnet build` command.

### Running tests

* Run tests using the `dotnet test` command as usual.

## Status

| Branch     | Action                                                                                                                                                                                                                      |
|------------|-----------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------|
| `main`     | [![Build status](https://github.com/Stillpoint-Software/hyperbee.resources/actions/workflows/manage_package.yml/badge.svg?event=release)](https://github.com/Stillpoint-Software/hyperbee.resources/actions/workflows/manage_package.yml)                 |
