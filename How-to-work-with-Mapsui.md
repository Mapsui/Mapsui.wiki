Mapsui is work in progress, there will be frequent breaking interface changes. This makes it hard to use.

But:
- All projects should compile all the time
- The unit tests should succeed
- All samples should run properly

If you find they don't please report it. I will fix it.

For most scenario's you can work with the NuGet package.

A common scenario is that you need more functionality from the MapControl. In that case you can still use the NuGet package but don't add a reference to Mapsui.UI. Instead copy it's files to your own project (MapControl.cs and a few others). You can customize these for your own needs. 

It is also possible to extend functionality by adding your own ILayer or IProvider implementation.

If you project is stable point to a specific NuGet version and do not update.

If you encounter breaking changes please look at the commit messages for hints on what is going on.

There is no documentation. To get things working look at the samples, tests and try to read through the code.