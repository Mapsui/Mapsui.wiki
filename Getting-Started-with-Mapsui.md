Mapsui is mapping component. This page will show the steps to add a Mapsui map to your WPF application.

### Step 1
Start a new WPF application in Visual Studio.

### Step 2
In the package manager console type:
```
PM> Install-Package Mapsui
```

These assemblies are added to your project:
- Mapsui.UI.Xaml - The assembly that contains the MapControl that you are going to use
- Mapsui.Rendering.Xaml - The renderer used by the MapControl
- Mapsui.Rendering.Skia - The alternative renderer used by the MapControl
- Mapsui - The core assembly.
- Mapsui.Geometries - The geometries used by Mapsui.
- A number of nuget dependencies

### Step 3
In WpfApplication1.MainWindow.xaml add this in the Grid element:
```
<xaml:MapControl Name="MyMapControl"></xaml:MapControl>
```
And add the namespace: ```xmlns:xaml="clr-namespace:Mapsui.UI.Xaml;assembly=Mapsui.UI.Xaml"```

### Step 4
In WpfApplication1.MainWindow.xaml.cs add in the constructor:
```
MyMapControl.Map.Layers.Add(new TileLayer(KnownTileSources.Create()));
```
And add the namespaces: ```using BruTile.Predefined; using Mapsui.Layers; ```

### Step 5
Run!

## Samples
There are quite a few samples in Mapsui. Run the WPF sample app ([Mapsui.Samples.Wpf][https://github.com/pauldendulk/Mapsui/tree/master/Samples/Mapsui.Samples.Wpf)) in the samples folder to see them in action. Check out the [Samples\Mapsui\Mapsui.Samples.Common\Maps](https://github.com/pauldendulk/Mapsui/tree/master/Samples/Mapsui.Samples.Common/Maps) folder for the source of the samples. Each sample there creates a Map object that corresponds to a sample in the app.

