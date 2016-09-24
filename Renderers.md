### Renderers

There are many renderers at the moment. This is in part because we support multiple platforms but also because some are work in progress.

There are four platforms we support:
- Windows Desktop
- Windows Store
- Xamarin Android
- Xamarin iOS  
(not Xamarin.Forms)

These are all renderers:
- Windows Desktop: Mapsui.Rendering.Xaml - Most complete. Most used
- Windows Desktop: Mapsui.Rendering.Gdi - Older renderer inherited from SharpMap
- Windows Desktop: Mapsui.Rendering.OpenTK - Newer, cross platform. Not complete.
- Windows Store: Mapsui.Rendering.Xaml-UA - Uses code sharing with WPF but is not as complete.
- Xamarin Android: Mapsui.Rendering.Android - Older, no labels, no polygons
- Xamarin Android: Mapsui.Rendering.OpenTK-A - Newer, no labels or polygons, code reuse of OpenTK
- Xamarin iOS: Mapsui.Rendering.iOS  - Older, not complete
- Xamarin iOS: Mapsui.Rendering.OpenTK-iOS - Newer, no labels or polygons, code reuse of OpenTK
