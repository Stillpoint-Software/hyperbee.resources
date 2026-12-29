---
layout: default
title: Resource Locator
description: "Point a resource locator at a folder of embedded files, register it for dependency injection, and read the files as text or streams."
nav_order: 2
---

# Resource Locator

A resource locator tells the library where a group of embedded files is. Implement `IResourceLocator` and return the namespace
that matches the folder. The files must be in the same assembly as the locator.

```csharp
using Hyperbee.Resources;

namespace MyApp.Templates;

public class TemplateLocator : IResourceLocator
{
    public string Namespace => typeof( TemplateLocator ).Namespace!;
}
```

The files themselves need to be embedded:

```xml
<ItemGroup>
  <EmbeddedResource Include="Templates\**\*.txt" />
</ItemGroup>
```

.NET names an embedded file after the project's root namespace and its folder. In a project named `MyApp`, `Templates/welcome.txt`
becomes `MyApp.Templates.welcome.txt`. A locator class in the `Templates` folder normally has the matching namespace already.

## Dependency injection

Register `ResourceProvider<TLocator>` for each locator:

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

In your own classes, inject `IResourceProvider<TemplateLocator>`:

```csharp
public class WelcomeService( IResourceProvider<TemplateLocator> templates )
{
    public string GetMessage() => templates.GetResource( "welcome.txt" );
}
```

## Without dependency injection

`ResourceHelper` reads a resource directly:

```csharp
var text = ResourceHelper.GetResource<TemplateLocator>( "welcome.txt" );

// or with a locator you already have
var locator = new TemplateLocator();
var sameText = ResourceHelper.GetResource( locator, "welcome.txt" );

// list the full names of all embedded resources in the locator's assembly
foreach ( var name in ResourceHelper.GetResourceNames( locator ) )
    Console.WriteLine( name );
```

## Provider methods

| Method | Description |
|--------|-------------|
| `string GetResource(string name)` | Reads a resource as text. |
| `Stream GetResourceStream(string name)` | Opens a resource as a stream. Dispose the stream when you are done. |
| `string GetResourceName(string name)` | Returns the full resource name that `name` maps to. |

`GetResource` and `GetResourceStream` throw `FileNotFoundException` when the resource does not exist. The message contains the full name that was used.

## Subfolders

Use `/` for files in subfolders:

```csharp
var text = ResourceHelper.GetResource<TemplateLocator>( "email/subject.txt" );
```

## File names

The library replaces spaces, dashes, and most other punctuation in a name with `_`, and adds `_` before a name that starts with a digit.
.NET does this for folder names, but not for file names. So `my-file.txt` is embedded as `my-file.txt`, but the library looks for `my_file.txt`
and does not find it.

Use letters, digits, dots, and underscores in file names, and don't start them with a digit. If you can't rename a file, set its resource name in the project file:

```xml
<EmbeddedResource Include="Templates\my-file.txt" LogicalName="MyApp.Templates.my_file.txt" />
```
