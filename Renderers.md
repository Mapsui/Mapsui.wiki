### Renderers

There are many renderers at the moment. This is in part because we support multiple platforms but also because some are work in progress.

There are four supported platforms:
- Windows Desktop
- Windows Store
- Xamarin Android
- Xamarin iOS

You would expect just one renderer for each platform, or better, one renderer compiled for all platforms.

Note, Xamarin.Forms is not supported but is on the wish list.

These are all renderers:
- Windows Desktop: Mapsui.Rendering.Xaml - Most complete. Most used
- Windows Desktop: Mapsui.Rendering.Gdi - Old renderer inherited from SharpMap
- Windows Desktop: Mapsui.Rendering.OpenTK - New, cross platform. Not complete.
- Windows Store: Mapsui.Rendering.Xaml-UA - Code sharing with WPF, not as complete.
- Xamarin Android: Mapsui.Rendering.Android - Old, no labels, no polygons
- Xamarin Android: Mapsui.Rendering.OpenTK-A - New, no labels or polygons, OpenTK reuse 
- Xamarin iOS: Mapsui.Rendering.iOS  - Old, not complete
- Xamarin iOS: Mapsui.Rendering.OpenTK-iOS - New, no labels or polygons, OpenTK reuse

OpenTK was later introduced as a solution that would work for multiple platforms. There is not that much support for OpenTK though and it is hard to find samples. Initially it was developed by Xamarin itself but now it is it on it's own. There seems to be somewhat of a revival though judging from the gitter activity. 

An alternative would be SkiaSharp.
