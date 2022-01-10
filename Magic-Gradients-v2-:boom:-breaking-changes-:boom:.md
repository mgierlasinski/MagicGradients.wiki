# NuGet packages

- `MagicGradients` - core package with native controls, no UI framework dependency
- `MagicGradients.Forms` - controls for `Xamarin.Forms`, no SkiaSharp dependency
- `MagicGradients.Forms.Skia` - controls for `Xamarin.Forms` with SkiaSharp drawing, equivalent to MagicGradients 1.*

# API changes

## Radial Gradient

- `Center` property type changed from `Point` to `Position`
- `RadiusX` and `RadiusY` properties merged into `Radius` of type `Dimensions`
- `Flags` property has been removed

## Xaml

- `CssGradientsSource` renamed to `CssGradient`

## Gradient Builder

- `Radius` method renamed to `Resize`