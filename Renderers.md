### Renderers

At the moment Skia rendering is implemented to replace all others except Xaml rendering for WPF. Skia can be used as an alternative for WPF and may replace it at some point.

There are four supported platforms:
- Windows Wpf
- Windows Uwp
- Xamarin Android
- Xamarin iOS

Current renderers:
- Skia: **Mapsui.Rendering.Skia** PCL. Used in Wpf, Uwp, iOS and Android. New but quite complete.
- Wpf: **Mapsui.Rendering.Xaml**. Used only in Wpf. Stable, Most complete. Most used.

Skia is nearly equivalent to WPF but is lacking on a couple points:
- Rotation of the map
- Symbols displayed in world units (scale with the map).
- Image brushes for polygons
- Aligning label style
- Labels on polygons

Note, Xamarin.Forms is not supported but is on the wish list.