### Renderers

There are many renderers at the moment. This is in part because we support multiple platforms but also because some are work in progress.

There are four platforms we support:
- Windows Desktop
- Windows Store
- Xamarin Android
- Xamarin iOS  

Note, Xamarin.Forms is not supported.

These are all renderers:
- Windows Desktop: Mapsui.Rendering.Xaml - Most complete. Most used
- Windows Desktop: Mapsui.Rendering.Gdi - Old renderer inherited from SharpMap
- Windows Desktop: Mapsui.Rendering.OpenTK - New, cross platform. Not complete.
- Windows Store: Mapsui.Rendering.Xaml-UA - Uses code sharing with WPF but is not as complete.
- Xamarin Android: Mapsui.Rendering.Android - Old, no labels, no polygons
- Xamarin Android: Mapsui.Rendering.OpenTK-A - New, no labels or polygons, code reuse of OpenTK
- Xamarin iOS: Mapsui.Rendering.iOS  - Old, not complete
- Xamarin iOS: Mapsui.Rendering.OpenTK-iOS - New, no labels or polygons, code reuse of OpenTK
