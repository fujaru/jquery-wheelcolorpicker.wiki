Options
-------

There are various way to get or set options.

#### 1. To set multiple options at initialization:
```js
$(elm).wheelColorPicker( options )
``` 

#### 2. To set options via HTML:
```html
<input type="text" data-wheelcolorpicker data-wcp-option1="value" data-wcp-option2="value" />
```
where `option1` and `option2` (and so on) are option names you could find below.

#### 3. To set one option value: 
```js
$(elm).wheelColorPicker('optionName', value)
```

#### 4. To get option value: 
```js
$(elm).wheelColorPicker('optionName')
```

### format
`since 1.x`<br />
`string` Color naming style. See [colorToStr](#colortostr) for all available formats.

### live 
`since 2.0`<br />
`boolean` Enable dynamic slider gradients.

### preview
`since 1.x`<br />
`boolean` Enable live color preview on input field

### userinput 
`deprecated by 2.0`<br />
`boolean` Enable picking color by typing directly. Instead of using this option, please use `readonly="readonly"` attribute on the input field.

### validate 
`deprecated by 2.0`<br />
`boolean` When userinput is enabled, always convert the input value to a specified format. This option is deprecated. use autoConvert instead.

### autoConvert 
`todo`<br />
`boolean` Automatically convert inputted value to speified format.

### color 
`deprecated by 2.0`<br />
`mixed` Initial value in any of supported color value format or as an object. Setting this value will override the current input value.

### alpha 
`deprecated by 2.0`<br />
`boolean` Force the color picker to use alpha value despite its selected color format. This option is deprecated. Use sliders = "a" instead.

### inverseLabel 
`deprecated by 2.0`<br />
`boolean` use inverse color for input label instead of black/white color.

### preserveWheel
`since 1.x`<br />
`boolean` preserve color wheel shade when slider position changes. If set to true, changing color wheel from black will reset selectedColor.val (shade) to 1.

### cssClass 
`since 2.0`<br />
`string` CSS Classes to be added to the color picker. Separated by space.

### width 
`todo`<br />
`mixed` Color picker width, either in px or 'stretch' to fit the input width. If null then the default CSS size will be used.

### height 
`todo`<br />
`integer` Color picker height in px. If null then the default CSS size will be used.

### layout 
`since 2.0`<br />
`string [block|popup]`
Layout mode.

### hideKeyboard
`since 2.4`<br />
`boolean`
Keep input blurred to avoid on screen keyboard appearing. This option is useful for mobile browser, but desktop user will not be able to type on the input element if this option is enabled.

### animDuration 
`since 2.0`<br />
Number Duration for transitions such as fade-in and fade-out.

### quality 
`since 2.0`<br />
`number` Rendering details quality. The normal quality is 1. Setting less than 0.2 may make the sliders ugly, while setting the value too high might affect performance.

### sliders 
`since 2.0`<br />
`string [whsvrgbap]` String combination of sliders. If null then the color picker will show default values, which is "wvp" for normal color or "wvap" for color with alpha value. Note that the order of letters does not affect the slider positions.

`w` color wheel<br />
`h` hue slider<br />
`s` saturation slider<br />
`v` value slider<br />
`r` red slider<br />
`g` green slider<br />
`b` blue slider<br />
`a` alpha slider<br />
`p` color preview<br />

### showSliderLabel 
`todo`<br />
`boolean` Show labels for each slider.

### showSliderValue 
`todo`<br />
`boolean` Show numeric value of each slider.

### rounding
`since 2.3`<br />
`number` Round the alpha value to N decimal digits. Default is 2. Set -1 to disable rounding.

### htmlOptions
`since 2.3`<br />
`boolean` Load options from HTML attributes. To set options using HTML attributes, prefix these options with 'data-wcp-' as attribute names.


Methods
-------

Methods can be called by first selecting jQuery objects. The syntax is:
`$(elm).wheelColorPicker('methodName', arg1, arg2, ...)`

### alpha
`since 2.0` `deprecated by 2.0`
```
$(elm).wheelColorPicker('alpha' [, number value])
```
This function is made to maintain compatibility with deprecated alpha option.

### color
`since 1.x` `deprecated by 2.0`
```
$(elm).wheelColorPicker('color' [, string value])
```
Get/set color. This function is deprecated. To get color, use `getValue()` and to set color, use `setValue()` instead of this function.

### destroy
`since 1.x`
```
$(elm).wheelColorPicker('destroy')
```
Destroy the color picker and return an element to its normal state.

### getColor
`since 2.0`
```
object $(elm).wheelColorPicker('getColor')
```
Return color components as an object. The object consists of:
```
{
  r: red,
  g: green,
  b: blue,
  h: hue,
  s: saturation,
  v: value,
  a: alpha
}
```

### getValue
`since 1.x`
```
string $(elm).wheelColorPicker('getValue' [, string format])
```
Return the color value as string in specified format. If format is not provided, it will use the format specified in `format` option. See colorToStr() for more information regarding available formats.

### hide
`since 1.x`
```
$(elm).wheelColorPicker('hide', event e)
```
Hide the color picker dialog. This function is only applicable to popup mode color picker layout.

### init
`since 1.x`
```
$(elm).wheelColorPicker('init')
```
Initialize wheel color picker. There's no need to explicitly call init function as this function is automatically called during first time `$(elm).wheelColorPicker([options])` is executed.

### redrawSliders
`since 2.0`
```
$(elm).wheelColorPicker('redrawSliders' [, string sliders [, boolean force]])
```

### setColor
`since 2.0`

### setHsv
`since 2.0`

### setRgb
`since 2.0`

### setValue
`since 1.x`
```
$(elm).wheelColorPicker('setValue', string value)
```
Set color value by providing string. Various formats are accepted. See strToColor() for available formats.

### show
`since 1.x`
```
$(elm).wheelColorPicker('show')
```
Show the color picker dialog. This function is only applicable to popup mode color picker layout.

### staticInit
`since 2.0`
```
void $(elm).wheelColorPicker('staticInit)
```
Initialization for all color pickers. This function is called automatically during initialization of any first color picker. No need to call this function explicitly.

### updateSelection
`since 1.x` `deprecated by 2.0`
```
$(elm).wheelColorPicker('updateSelection')
```
Update color dialog selection to match current selectedColor value. This function is deprecated since it can be replaced by executing the following lines:
```
$(elm).wheelColorPicker('redrawSliders');
$(elm).wheelColorPicker('updateSliders');
```

### updateSliders
`since 2.0`
```
$(elm).wheelColorPicker('updateSliders')
```
Update slider positions.

Events
------

When an element is converted into wheel color picker, there are a few events you can bind.

### change
`since 2.1`<br />
```
$(elm).on('change', function);
```
The change event is sent to an element when its value changes, either by typing directly or by using the color picker. The event handler will be triggered once the element loses focus.

### focus
`since 2.2` `buggy`<br />
```
$(elm).on('focus', function);
```
The focus event is sent to an element when it receives focus. 

**Note:** there's known bug where the input triggers focus event everytime user clicks on the popup (moving sliders). This only happens to color picker with `layout="popup"` option with jQuery 1.9+ due to an issue with jQuery focus event in version 1.9+.

### blur
`since 2.2` `buggy`<br />
```
$(elm).on('blur', function);
```
The blur event is sent to an element when it loses focus.

**Note:** the blur event is currently buggy on color picker with `layout="popup"`, where it receives blur event when user clicks on the popup (moving sliders).

### sliderdown
`since 2.2`<br />
```
$(elm).on('sliderdown', function);
```
The sliderdown event occurs when user presses mouse down over a slider or a wheel.

### sliderup
`since 2.2`<br />
```
$(elm).on('sliderup', function);
```
The sliderup event occurs when user release mouse click over a slider or a wheel.

### slidermove
`since 2.2`<br />
```
$(elm).on('slidermove', function);
```
The slidermove event occurs when user moves a slider cursor by holding mouse button.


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