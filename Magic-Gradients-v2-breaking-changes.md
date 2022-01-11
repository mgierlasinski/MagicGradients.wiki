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
Builder is now using interfaces instead of concrete implementations: `IGradient`, `ILinearGradient`, `IRadialGradient`, `IGradientStop`. By default builder is constructing gradients with `GradientFactory` from Core. Gradients created with this type of factory are not `BindableObject`, it can be overridden by using `XamlGradientFactory` available in `MagicGradients.Forms` package:

``` c#
GlobalSetup.Current.UseFactory(new XamlGradientFactory());
```
- `IGradient`- `Stops` property changed to `GetStops()` method
- `Radius()` method renamed to `Resize()`
- `ToSource()` extension method renamed to `BuildSource()`