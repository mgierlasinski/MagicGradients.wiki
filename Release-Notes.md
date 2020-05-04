## Magic Gradients 1.1.0
[New features blog post](https://link.medium.com/4uRScSzdd6)
### Features
* `GradientView`, `LinearGradient` and `RadialGradient` properties are now dynamic, they will trigger repainting of `GradientView` when any data changes. It can be usefull to change gradients in runtime or even **do some animations** with  [Xamarin.Forms animation system](https://docs.microsoft.com/en-us/xamarin/xamarin-forms/user-interface/animation/custom) (look into `Playground` project for examples).
* Added Bindable Properties - bind gradient data with your View Model
* Added `[ContentProperty]` attribute to `GradientSource` property - gradient(s) can be defined as direct children of `GradientView` control
* Calculate color offsets if not defined in XAML, similar to CSS gradients ([Details](https://github.com/mgierlasinski/MagicGradients/issues/51) | [Pull Request](https://github.com/mgierlasinski/MagicGradients/pull/52))
### Bug fixes
* CSS color stops defined in pixels are now drawn correctly
* Fixed bug with converting double values for HSL and HSLA Colors ([Details](https://github.com/mgierlasinski/MagicGradients/issues/40) | [Pull Request](https://github.com/mgierlasinski/MagicGradients/pull/55))