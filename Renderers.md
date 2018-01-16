### Renderers

At the moment Skia rendering is implemented to replace all others except Xaml rendering for WPF. Skia can be used as an alternative for WPF and may replace it at some point.

Current renderers:
- **Mapsui.Rendering.Xaml**. Used only in Wpf. Stable, Most complete. Most used.
- **Mapsui.Rendering.Skia** PCL. Used in Wpf, Uwp, iOS and Android. Newer.

Skia is nearly equivalent to WPF but there are some differences:
- Skia has no image brushes for polygons. 
- Skia does not have the option to displayed symbols in world units (scale with the map). This is an exotic feature.
- There is a difference in the way halo symbolization is implemented. 
- Skia vector rendering is somewhat faster
- Skia raster rendering is somewhat blockier (higher quality is available in skia but slower in the software renderer currently used). 
- Skia does not support pen styles yet.

The project Mapsui.Samples.Wpf has a dropdown on the top left to select between skia and WPF rendering.

Note, Xamarin.Forms is not supported but is on the wish list.