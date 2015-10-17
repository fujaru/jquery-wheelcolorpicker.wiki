Static Functions
----------------

Static functions can be called from without selecting any jQuery object. The syntax is:
`$.fn.wheelColorPicker.staticFunctionName()`

### colorToStr
`since 2.0`
```
string colorToStr(object color, string format)
```
Convert color object to string in specified format.

Available formats to be passed to `format` parameter:
* hex
* css
* rgb
* rgb%
* rgba
* rgba%
* hsv
* hsv%
* hsva
* hsva%
* hsb
* hsb%
* hsba
* hsba%

### hsvToRgb
`since 2.0`
```
string hsvToRgb(number h, number s, number v)
```
Convert HSV values to RGB.

**Example**
```
$.fn.wheelColorPicker.hsvToRgb(0.8, 0.6, 1);
/*
return: {
  b: 1,
  g: 0.4,
  r: 0.8800000000000003
}
```

### rgbToHsv
`since 2.0`
```
string rgbToHsv(number r, number g, number b)
```
Convert RGB values to HSV.

### strToColor
`since 2.0`
```
object strToColor(string val)
```
Convert string to color object containing R, G, B values (or additional H, S, V values).
Please note that if RGB color is supplied, the returned value will only contain RGB.
If invalid string is supplied, FALSE will be returned.

Supported string formats are:
* #ffffff
* ffffff
* rgb(100%,100%,100%)
* rgba(100%,100%,100%,100%)
* rgba(255,255,255,1)
* rgba(100%,1, 0.5,.2)
* hsv(100%,100%,100%)
* hsva(100%,100%,100%,100%)
* hsv(360,1,1,1)
* hsva(360,1, 0.5,.2)
* hsb(100%,100%,100%)
* hsba(100%,100%,100%,100%)
* hsb(360,1,1,1)
* hsba(360,1, 0.5,.2)