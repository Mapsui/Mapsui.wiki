It is not easy to write proper unit tests for rendering. You could compare the output of the rendering to the expected output but often such tests are too detailed. If you compare bitmaps or vector formats the smallest changes can lead to a change in output while it is the bigger picture of how the image looks that matters. Often a human observer needs to judge weather a change in output is valid.

What we are using for Mapsui.Rendering.Gdi is a combination of two types of testing. You can run it: 
- **Unit Tests**. In that case it will render the output of a test to a bitmap and compare that bitmap to a bitmap that was previously generated.
- **Visual Tests**. If you run the test project as an application it will draw the output of the unit test samples to the screen. You can toggle through the images by pressing enter.

'unit tests' are useful during refactoring when you expect no changed. Visual tests are useful when you are working on a change in how the image should look.

##Working with the unit test images
The generated images are written to:
    {test project folder}\bin\Debug\Resources\Images\Generated\
Those will be compared to the original images in:
    {test project folder}\bin\Debug\Resources\Images\Original\
If after code changes there are expected changes in the generated files they should be committed to git so they need to be copied to:
    {test project folder}\Resources\Images\Original\

##State of the rendering tests
Right now (16 nov 2014) only Gdi rendering has both tests. This is a list of all the renderers and the state of their tests:
- Mapsui.Rendering.Android - none (will probably be replaced with Mapsui.Rendering.OpenTK-A)
- Mapsui.Rendering.Gdi - unit tests and visual tests
- Mapsui.Rendering.iOS - none (will probably be replaced with Mapsui.Rendering.OpenTK-iOS)
- Mapsui.Rendering.OpenTK - visual tests, no unit tests because cannot render to bitmap yet
- Mapsui.Rendering.OpenTK-A - none, and perhaps needs none if regular one suffices.
- Mapsui.Rendering.OpenTK-iOS - none, and perhaps needs none if regular one suffices.
- Mapsui.Rendering.Xaml - unit tests
- Mapsui.Rendering.Xaml-SL - none, not investing it this. WPF suffices. 
- Mapsui.Rendering.Xaml-W8 - none but might need it at some point 
- Mapsui.Rendering.Xaml-WP8 - none (This is Windows Phone Silverlight which will be replace with Windows Phone)

What I need most:
- Visual tests in Mapsui.Rendering.Xaml.Tests.
- Rendering to bitmap for OpenTK to allow unit tests.




