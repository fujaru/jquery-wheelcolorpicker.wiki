Static Functions
----------------

Static functions can be called without selecting any jQuery object. The syntax is:
```javascript
$.fn.wheelColorPicker.staticFunctionName()
```

### colorToStr
`since 2.0`
```
string colorToStr(object color, string format)
```
Convert color object to string in specified format.

Available formats to be passed to `format` parameter:
<br />`hex` Sequence of RGB values in hex. E.g. `ffffff`
<br />`css` CSS color format. E.g. `#ffffff`
<br />`rgb` Set of RGB values ranging from 0 to 255. E.g. `rgb(255,255,255)`
<br />`rgb%` Set of RGB values in percentages. E.g. `rgb(100%,100%,100%)`
<br />`rgba` Set of RGB values with alpha. E.g. `rgba(255,255,255,1)`
<br />`rgba%` Similar to rgb% with alpha. E.g. `rgba(100%,100%,100%,100%)`
<br />`hsv` Set of HSV values with Hue in degree and SV ranging from 0 to 1. E.g. `hsv(360,0,1)`
<br />`hsv%` Set of HSV values with SV in percentages. E.g. `hsv(100%,0%,100%)`
<br />`hsva` Similar to hsv with alpha. E.g. `hsva(360,0,1,1)`
<br />`hsva%` Similar to hsv% with alpha. E.g. `hsva(100%,0%,100%,100%)`
<br />`hsb` Similar to hsv.
<br />`hsb%` Similar to hsb%.
<br />`hsba` Similar to hsva.
<br />`hsba%` Similar to hsba%.

### hsvToRgb
`since 2.0`
```
string hsvToRgb(number h, number s, number v)
```
Convert HSV values to RGB.

**Example**
```javascript
$.fn.wheelColorPicker.hsvToRgb(0.8, 0.6, 1);
/*
return: {
  b: 1,
  g: 0.4,
  r: 0.8800000000000003
}
*/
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