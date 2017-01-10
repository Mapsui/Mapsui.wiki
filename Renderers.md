### Renderers

At the moment Skia rendering is implemented to replace all others except Xaml rendering for WPF. Skia can be used as an alternative for WPF and may replace it at some point.

There are four supported platforms:
- Windows Wpf
- Windows Uwp
- Xamarin Android
- Xamarin iOS

List of renderer projects:
- PCL used in Uwp, iOS and Android: Mapsui.Rendering.Skia-PCL - New, Quite complete.
- Windows Wpf: Mapsui.Rendering.Skia - New, Quite complete.
- Windows Wpf: Mapsui.Rendering.Xaml - Stable, Most complete. Most used.
- Windows Wpf: Mapsui.Rendering.OpenTK - Old, not complete.
- Xamarin Android: Mapsui.Rendering.Android - Old, not complete.
- Xamarin Android: Mapsui.Rendering.OpenTK-A - Old, not complete.
- Xamarin iOS: Mapsui.Rendering.iOS  - Old, not complete.
- Xamarin iOS: Mapsui.Rendering.OpenTK-iOS - Old, not complete.

Note, Xamarin.Forms is not supported but is on the wish list.