It is not easy to write proper unit tests for rendering. You could test the exact output of a method but often that is a too detailed level of testing. In many situations changes in your output are expected.

What I am using now for Mapsui.Rendering.Gdi is a combination of two types of testing. The project can be run as a nunit test. In that case it will render the output of a test to a bitmap and compare that bitmap to a bitmap that was previously generated and accepted as the expected result.

The original images are in:

```{test project folder}\bin\Debug\Resources\Images\Original\```

The generated images are in:

```{test project folder}\bin\Debug\Resources\Images\Generated\```

If there are changes to the the generated files that you expect copy them to the solution so that that will be committed to git. That is:

```{test project folder}\Resources\Images\Original\```

