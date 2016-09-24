Mapsui is work in progress, there will be frequent breaking interface changes. This makes it hard to use.

But:
- All projects should compile all the time
- The unit tests should succeed
- All samples should run properly

If this is not the case please report it. It will be fixed.

For most scenario's you can work with the NuGet package.

```Install-Package Mapsui```

A common scenario is that you need more functionality from the MapControl. In that case you can still use the NuGet package but don't add a reference to Mapsui.UI. Instead copy it's files to your own project (MapControl.cs and a few others). You can customize these for your own needs. 

It is also possible to extend functionality by adding your own ILayer or IProvider implementation.

If you project is stable point to a specific NuGet version and do not update.

If you encounter breaking changes please take a look at the [release notes](https://github.com/pauldendulk/Mapsui/releases). You can check the related related commits by clicking the 'x commits to masters since this release' of the previous release (yeah, thats odd).

To get started look at the samples and in some cases the tests and try to read through the code.