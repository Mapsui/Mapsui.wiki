Mapsui is work in progress, there will be frequent breaking interface changes. This makes it hard to use.

But:
- All projects should compile all the time
- The unit tests should succeed
- All samples should run properly
If you find they don't please report it. I will fix it.

For most scenario's you can work with the NuGet package.

For some scenario's you will need more functionality from the MapControl. In that case you could still use the NuGet package but make a copy of the Mapsui MapControl to customize it to your needs. You can also insert your own functionality by adding your own ILayer or IProvider implementation.

If you project is stable point to a specific NuGet version and do not update unless you are prepared to fix the breaking changes.

If you encounter breaking changes please look at the commit messages for hints how to solve it.

There is no documentation. To get things working look at the samples and tests and try to read through the code.