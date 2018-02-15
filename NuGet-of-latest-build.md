Every commit triggers the build server which publishes a NuGet package of the latest version followed by a build number.

There are three ways you can add this:

## Package Manager Console

```
nuget install-package mapsui -source https://ci.appveyor.com/nuget/mapsui -pre
```

## Add the feed in Visual Studio

Add the feed in tools | options | nuget | package sources 

https://ci.appveyor.com/nuget/mapsui 

And under 'manage nuget packages' select this as source on the top right.

## Add an .nuget\NuGet.Config xml

In you sln folder add a .nuget folder and in it a NuGet.Config file with content:

```
<?xml version="1.0" encoding="utf-8"?>

<configuration>
  <solution>
    <add key="disableSourceControlIntegration" value="true" />
  </solution>
  <packageSources>
    <add key="AppVeyor" value="https://ci.appveyor.com/nuget/mapsui " />
    <add key="nuget.org" value="https://www.nuget.org/api/v2/" />
  </packageSources>
</configuration>
```
