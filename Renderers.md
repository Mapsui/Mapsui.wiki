### Renderers

Mapsui has two renderers:
- **Xaml** In the Mapsui.Rendering.Xaml assembly. Used only in WPF. Stable and most complete. 
- **WPF**: In the eMapsui.Rendering.Skia assembly. Used in all supported platforms. Newer.

### Differences
Skia is nearly equivalent to WPF but there are some differences:
1. Skia has no image brushes for polygons. 
1. Skia does not have the option to displayed symbols in world units (scale with the map). This is an exotic feature.
1. There is a difference in the way halo symbolization is implemented. 
1. Skia vector rendering is somewhat faster
1. Skia raster rendering is somewhat blockier (higher quality is available in skia but slower in the software renderer currently used). 
1. Skia does not support pen styles yet.
1. There are probably some more differences I missed.

### Check it out
The project Mapsui.Samples.Wpf has a dropdown on the top left to select between skia and WPF rendering.