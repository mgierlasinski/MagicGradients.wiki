| Icon | Description |
| ---- | ----------- |
| :heavy_check_mark: | Completed |
| :x: | Not implemented | 

### Gradient Stop
| Property | Native | Skia | Notes |
| -------- | ------ | ---- | ----- |
| Color | :heavy_check_mark: | :heavy_check_mark: | Microsoft.Maui.Graphics.Color |
| Offset | :heavy_check_mark: | :heavy_check_mark: | |

### Linear Gradient
| Property | Native | Skia | Notes |
| -------- | ------ | ---- | ----- |
| Angle | :heavy_check_mark: | :heavy_check_mark: | |
| IsRepeating | :x: | :heavy_check_mark: | Missing property in LinearGradientPaint |

### Radial Gradient
| Property | Native | Skia | Notes |
| -------- | ------ | ---- | ----- |
| Center | :heavy_check_mark: | :heavy_check_mark: | Microsoft.Maui.Graphics.Point |
| RadiusX | :heavy_check_mark: | :heavy_check_mark: | |
| RadiusY | :x: | :heavy_check_mark: | RadialGradientPaint allows only Circle |
| IsRepeating | :x: | :heavy_check_mark: | Missing property in RadialGradientPaint |

### Masks
| Type | Native | Skia | Notes |
| ---- | ------ | ---- | ----- |
| RectangleMask | :heavy_check_mark: | :heavy_check_mark: | |
| EllipseMask | :heavy_check_mark: | :heavy_check_mark: | |
| PathMask | :heavy_check_mark: | :heavy_check_mark: | |
| TextMask | :x: | :heavy_check_mark: | Convert text to path not supported |
| MaskCollection | :heavy_check_mark: | :heavy_check_mark: | |
| ClipMode | :x: | :heavy_check_mark: | Supported only for Path and Text in Skia rendering |