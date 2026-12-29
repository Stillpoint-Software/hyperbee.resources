---
layout: default
title: Embedded resources for .NET
description: "Read embedded resource files in .NET by short name, through dependency injection or a static helper. Install, set up, and first example."
nav_order: 1
tableOfContents: false
hero:
  title: Embedded resources, by name
  tagline: Ship files inside your assembly and read them with one call, through dependency injection or a static helper.
  image:
    alt: Hyperbee logo
    light: ../starlight/src/assets/hyperbee-light.svg
    dark: ../starlight/src/assets/hyperbee-dark.svg
  actions:
    - text: Get started
      link: resource-locator.html
      icon: right-arrow
    - text: View on GitHub
      link: https://github.com/Stillpoint-Software/hyperbee.resources
      icon: external
      variant: minimal
---

## Getting Started

```bash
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

See [Resource Locator](resource-locator.html) for dependency injection, subfolders, streams, and file names that need care.

## When to use it

**Use Hyperbee.Resources when:**

- Your library or application ships text files, such as SQL scripts, templates, or test data, inside the assembly.
- You want to read them by short name or path, without writing the full manifest resource name.
- You want to inject resources, so that tests can supply their own.

**Use something else when:**

- **You need translated text.** Use [`IStringLocalizer`](https://learn.microsoft.com/dotnet/core/extensions/localization) or `.resx` files.
- **You need directory listings or an `IFileProvider`.** Use [`ManifestEmbeddedFileProvider`](https://learn.microsoft.com/aspnet/core/fundamentals/file-providers).
- **The files change after deployment.** Read them from disk instead.

## Credits

- [Starlight](https://starlight.astro.build/) for the documentation theme.

## Contributing

We welcome contributions! Please see our [Contributing Guide](https://github.com/Stillpoint-Software/.github/blob/main/.github/CONTRIBUTING.md)
for more details.
